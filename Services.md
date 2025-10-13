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

Example of how a service may be defined:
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

## Calling Service Operations
A service operation is simply just a function that is called with an object as its sole parameter.

For example, the `sayHello` operation from above may be called like this:
```
const greeting = await sayHello({ 
  data: {
    name: "Harambe",
  },
})

// `greeting` will be 'Hello, Harambe!' 
``` 
