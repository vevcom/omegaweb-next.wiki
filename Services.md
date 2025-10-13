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
| `authorizer` | Yes | A function which returns the `Auther` object which will be used to verify that the user calling the operation is allowed to do so. |
| `paramsSchema` | No | A Zod schema which is used to define the structure of the `params` argument. If not provided `params` will not be available. |
| `dataSchema` | No | Same behavior as `paramsSchema`, just applies to the `data` argument. |
| `opensTransaction` | No | A boolean value specifying whether or not the provided `prisma` instance to the implementation can open transaction. |
| `operation` | Yes | The actual business logic of the operation. It is a function, which may be async, which is proivded a single object as its argument. This always contains the following properties: `prisma`, `session` and `bypassAuth`. And, depending on whether `paramsSchema` or `dataSchema` are defined: `params` and `data`. | 

Example of how a simple service may be defined:
```ts
const sayHello = defineOperation({
  // No requirements for authorization, anyone can call it.
  authorizer: () => RequireNothing.staticfields({}).dynamicfields({}),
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
  authorizer: () => RequirePermission.staticfields({ permission: 'CAKE_RATER' }).dynamicfields({}),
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

# Conventions
To keep the project sane we try to follow a few conventions as to how services should be structured.

## Folder Structure
Each service should have its own folder in the `src/services` folder. The name should preferably be a plural noun representing service's domain. For example `users`, `committees`, `articles`. Nesting of services is allowed so long as there is a clear link between them. For example `lockers` and `lockerReservations`.

Within a folder the following files are standardized:
```
src/services/[name]/
├── actions.ts // Where operations are converted to actions.
├── auth.ts // Contains all the `Auther` object used by this service.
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
}
```
Nothing else should be exported from this file.

For `auth.ts` and `schemas.ts` it is expected that one auther/schema is exported per operation. The auther/schema should have the same name as the operation it is being used in. 
So `auth.ts` may look something like this:
```ts
export const [name]Auth = {
  create: Require...,
  read: Require...,
  update: Require...,
  delete: Require...,
  // and so forth...
}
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
