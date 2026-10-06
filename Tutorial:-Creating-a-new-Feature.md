In this tutorial of we'll walk through how to add a new feature. We'll build up from the bottom starting with the database, then creating relevant services, and finally creating the page.

To make this more concrete let's implement an actual feature. Let's for example make a cat rating system where a user should be able to create ratings for cats. A rating should consist of the name of the cat, a score between 0 and 10, and an optional comment. Let's also require each user to only be able to rate a given cat once.

# 1. Creating the Database Model

```prisma
model CatRating {
    id Int @id @default(autoincrement()) 
    score Int
    catName String
    comment String?
    user User @relation(fields: [userId], references: [id])
    userId Int

    @@unique([userId, catName])
}
```

```prisma

model User {
  // ...
  // [Many other fields]
  // ...
  catRatings CatRating[]
}
```

# 2. Creating the Service

```ts
import { defineOperation } from "@/services/serviceOperation";
import { catRatingAuth } from "./auth";
import { z } from "zod";
import { catRatingSchemas } from "./schemas";

export const catRatingOperations = {
    /**
     * Create a new cat rating. 
     */
    create: defineOperation({
        paramsSchema: z.object({ userId: z.number() }),
        // Users may only create ratings in their own name.
        authorizer: ({ params }) => catRatingAuth.create.data({ userId: params.userId }),
        dataSchema: catRatingSchemas.create,
        operation: async ({ prisma, params, data }) => {
            return await prisma.catRating.create({
                data: {
                    catName: data.catName,
                    score: data.score,
                    userId: params.userId,
                },
            })

            // NOTE: The above prisma call is kept explicit for clarity.
            // If all the names of the object properties match the
            // database column names, we can simplify to:
            //
            // return await prisma.catRating.create({ 
            //     data 
            // });
            //
        }
    }),

    // Creating the remaining read, update and delete operations
    // are left as an exercise for the reader. :)
}
```

```ts
import { Require } from "@/auth/authorizer/Require"

export const catRatingAuth = {
    // A logged-in user may rate cats in their own name.
    create: Require.userId(),
} as const
```

```ts
import { z } from "zod"

export const catRatingSchema = z.object({
    score: z.coerce.number().min(1).max(10),
    catName: z.string().min(1),
})

export const catRatingSchemas = {
    create: catRatingSchema,
}
```

```ts

```

```ts
"use server"

import { makeAction } from "../serverAction"
import { catRatingOperations } from "./operations"

export const createCatRationAction = makeAction(catRatingOperations.create)
```

# 3. Creating the Page

```ts

```