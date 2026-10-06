Project Next employs a so called service layer architecture to keep backend logic separate from the frontend.

# Service Operations
At the core of services is what we call "service operations". A service operation is essentially just a wrapper around your average function which does three things for you:
1. It validates the user input using provided Zod schemas.
2. Authorizes the user using provided rules.
3. Handles raised errors appropriately.

## Defining a Service Operation
To define a service operation the function `defineOperation` is used. (Wow!)

| Name | Required? | Description |
|------|-----------|-------------|
| `authorizer` | Yes | A function, which may be async, returning the `Require` chain used to verify that the user calling the operation is allowed to do so. It receives `params`, `data` and `prisma`, so it can look up whatever the rule needs and supply it with `.data({ ... })`. See [Authorizers](#authorizers). |
| `paramsSchema` | No | A Zod schema which is used to define the structure of the `params` argument. If not provided `params` will not be available. |
| `dataSchema` | No | Same behavior as `paramsSchema`, just applies to the `data` argument. |
| `opensTransaction` | No | A boolean value specifying whether or not the provided `prisma` instance to the implementation can open transaction. |
| `operation` | Yes | The actual business logic of the operation. It is a function, which may be async, which is proivded a single object as its argument. This always contains the following properties: `prisma`, `session` and `bypassAuth`. And, depending on whether `paramsSchema` or `dataSchema` are defined: `params` and `data`. | 

Example of how a simple service may be defined:
```ts
const sayHello = defineOperation({
  // No requirements for authorization, anyone can call it.
  authorizer: () => Require.nothing(),
  // We expect to receive an object with a single field "name" which should be a string.
  dataSchema: z.object({
    name: z.string(),
  }),
  // The actual business logic of the operation.
  // In this case it simply returns a string.
  operation: ({ data }) => {
    return `Hello, ${data.name}!`
  },
})
```

Another example of a more advanced operation:
```ts
/**
 * Operation which updates a hypothetical cake rating model.
 */
const createCakeRating = defineOperation({
  // Only users with the 'CAKE_RATER' permission may create cake ratings.
  authorizer: () => Require.permission('CAKE_RATER'),
  paramsSchema: z.object({
    // The ID of the cake to create a rating for.
    cakeId: z.string(),
  }),
  dataSchema: z.object({
    // Cake scores may be a number between -10 and 10.
    score: z.number().min(-10).max(10),
    // Optional comment to complement the score.
    comment: z.string().optional(),
  }),
  operation: async ({ prisma, params, data, session }) => {
    return await prisma.cakeRating.create({
      data: {
        cakeId: params.cakeId,
        score: data.score,
        comment: data.comment,
        // Optionally, tie the score to a user.
        userId: session.user?.id,
      },
    })
  }
})
```

## Calling Service Operations
A service operation is simply just a function that is called with an object as its sole parameter.

For example, the `sayHello` operation from above may be called like this:
```ts
const greeting = await sayHello({ 
  data: {
    name: "Harambe",
  },
})

// `greeting` will be 'Hello, Harambe!' 
``` 

# Authorizers
Authorizers are built with the `Require` chain from `src/auth/authorizer/Require.ts`. They are defined once in the service's `auth.ts`, so the same rule can be checked on the server (by the operation) and in the frontend (with the `useAuthorizer` hook). `operations.ts` only supplies data to them; it never builds a chain itself.

```ts
// auth.ts
export const cakeRatingAuth = {
  // Cake admins may update any rating, everyone else only their own.
  update: Require.permission('CAKE_ADMIN').or().userId(),
} as const

// operations.ts
const update = defineOperation({
  paramsSchema: z.object({ id: z.number() }),
  dataSchema: cakeRatingSchemas.update,
  authorizer: async ({ params, prisma }) => {
    const rating = await prisma.cakeRating.findUniqueOrThrow({ where: { id: params.id }, select: { userId: true } })
    return cakeRatingAuth.update.data({ userId: rating.userId })
  },
  operation: async ({ prisma, params, data }) => prisma.cakeRating.update({ where: { id: params.id }, data }),
})
```

The building blocks:

| Method | Passes when |
|--------|-------------|
| `.nothing()` | Always. For operations with genuinely no access rule. |
| `.user()` | Someone is logged in. |
| `.permission('X')` | The session holds permission `X`. |
| `.userId()` | The logged-in user is the one in `{ userId }`. |
| `.userField()` | The logged-in user matches `{ userField: { id?, username?, email? } }`. |
| `.groupAdmin()` | The user is an active admin of the group in `{ groupId }`. |
| `.levelOfDoubleVisibility({ level })` | The user satisfies `level` (`regularLevel` or `adminLevel`) of `{ visibility }`. |
| `.ownership<Data>(check)` / `.custom<Data>(check)` | The synchronous `check` returns true. `Data` is supplied later with `.data()`. |
| `.visibilityFilter()` | Always, but attaches a Prisma `where` filter that the operation receives as its second argument, for list queries that should hide invisible rows rather than fail. |

Conditions in a chain are ANDed. `.or()` starts a new group which is OR'd with everything before it. `.anyOf(a, b, ...)` and `.allOf(a, b, ...)` combine chains that are already built. Note that, like every method, `chain.allOf(extra)` only extends the last OR group of `chain`; use `Require.allOf(chain, extra)` to require `extra` on every branch.

A chain that still needs data is a type error until `.data({ ... })` has supplied all of it.

# Sub-operations
Some services, such as CMS paragraphs, images and links, provide resources that other services embed. Their operations are defined with `defineSubOperation`, which has no authorizer of its own. Each owning service turns it into a callable operation with `.implement`:

```ts
export const careerOperations = {
  updateSpecialCmsParagraphContentCareerInfo: cmsParagraphOperations.updateContent.implement({
    // May this user edit the career page?
    authorizer: () => careerAuth.updateSpecialCmsParagraphContentCareerInfo,
    // Does this paragraph actually belong to the career page?
    ownershipCheck: ({ params }) => cmsParagraphOperations.isSpecial.internalCall({
      params: { paragraphId: params.paragraphId, special: ['CAREER_INFO'] },
    }),
  }),
}
```

- `authorizer` decides whether the user may act on the owning resource.
- `ownershipCheck` decides whether the sub-resource belongs to the owning resource. If it returns false the call is rejected. It is about the integrity between resources, not about the user.
- `beforeRun` is optional. It runs after both and may throw to abort the call.

# Calling operations from server code
- `operation.internalCall({ params, data })` runs a sub-operation with no authorizer and no ownership check. Use it only from other operations or server code that has already authorized the user.
- `operation({ params, data, bypassAuth: true })` skips the authorizer of a top-level operation, for trusted server code such as NextAuth callbacks and seeders. Clients cannot set it.
- An operation called from inside another operation inherits its context (the Prisma client or transaction, the session and `bypassAuth`). Pass `prisma: tx` explicitly to run it inside a transaction you opened.
- An operation that opens its own transaction must declare `opensTransaction: true`. It then cannot be called from inside another transaction.

# Conventions
To keep the project sane we try to follow a few conventions as to how services should be structured.

## Folder Structure
Each service should have its own folder in the `src/services` folder. The name should preferably be a plural noun representing service's domain. For example `users`, `committees`, `articles`. Nesting of services is allowed so long as there is a clear link between them. For example `lockers` and `lockerReservations`.

Within a folder the following files are standardized:
```
src/services/[name]/
├── actions.ts // Where operations are converted to actions.
├── auth.ts // Contains all the `Require` chains (authorizers) used by this service.
├── constants.ts // Contains both configuration constants/object and prisma helpers (includers, selectors) used by this service.
├── operations.ts // The operations this service provides.
├── schemas.ts // Zod schemas relevant to this service.
└── types.ts // Exported types relevant to this service.
```
All these files are not required to be present, only the ones that are relevant for the service. Other files than the ones mentioned above are of course allowed. Just remember to give them descriptive names!

## File Exports
For services (or in general really) do not use `export default`, always use named exports in stead.

For `operations.ts` it is expected that all operations are exported on a single object like so:
```ts
export const [name]Operations = {
  create: defineOperation({ ... }),
  read: defineOperation({ ... }),
  update: defineOperation({ ... }),
  delete: defineOperation({ ... }),
  // and so forth...
} as const
```
Nothing else should be exported from this file.

For `auth.ts` and `schemas.ts` it is expected that one authorizer/schema is exported per operation. The authorizer/schema should have the same name as the operation it is being used in. 
So `auth.ts` may look something like this:
```ts
export const [name]Auth = {
  create: Require...,
  read: Require...,
  update: Require...,
  delete: Require...,
  // and so forth...
} as const
```
And `schemas.ts` may look something like this: 
```ts
const [name]Schema = z.object({ ... })

export const [name]Schemas = {
  create: [name]Schema.pick({ ... }),
  update: [name]Schema.,
  // and so forth...
}
```
