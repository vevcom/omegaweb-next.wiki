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
import { RequireNothing } from "@/auth/auther/RequireNothing";
import { catRatingSchemas } from "./schemas";

export const catRatingOperations = {
    /**
     * Create a new cat rating. 
     */
    create: defineOperation({
        authorizer: () => RequireNothing.staticFields({}).dynamicFields({}),
        dataSchema: catRatingSchemas.create,
        operation: async ({ prisma, data }) => {
            return await prisma.catRating.create({
                data: {
                    catName: data.catName,
                    score: data.score,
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