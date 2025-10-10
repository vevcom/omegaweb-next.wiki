Project Next employs a so called service layer architecture to keep backend logic separate from the frontend.

# Service Operations
At the core of services is what we call "service operations". A service operation is essentially just a wrapper around your average function which does three things for you:
1. It validates the user input using proivded Zod schemas.
2. Authorizes the user using provided rules.
3. Handles raised errors approriatly.

## Defining a Service Operation
To define a service operation the function `defineOperation` is used. (Wow!)

A simple service may be defined like so:
```ts
const sayHello = defineOperation({
  dataSchema: z.object({
    name: string,
  }),
  operation: ({ data }) => {
    return `Hello, ${data.name}!`
  },
})
```