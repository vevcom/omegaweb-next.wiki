# Migrations from omegaweb basic - DobbelOmega
Our system for migrating data from ow basic is called DobbelOmega and is located in prismaservice. Env-variables and a configfile migrationLimits control how migrotions are done.

## Prisma
We use a seperate prisma client to interact with the ow basic database its schema is in schema.ow.prisma and the schema can be pulled using 
```bash
npm run dobbelOmega:pull
```
This should however not be too neccesary as the ow schema probably will never change. However if prismaservice is configured to run migrations (see how to config prismaservice for migrations further down) it will pull from ow just in case. To generate the client run:
```bash
npm run dobbelOmega:generate
```
The ow prisma-client libary is generated to /generated besides the schema.

## Structure
The main entrypoint for dobbeOmega is the  function dobbelOmega. It calls many other functions responsible for migrating one part of the schema (usually one table). Each take in both ow Prisma Client and Pn Prisma Client. The functions also often take in the limit object and idMaps (see further down).

## Handeling relations
To handle relations many of the migrate* functions will return an IdMap. this is the type:
```ts 
export type IdMapper = {
    owId: number
    pnId: number
}[]
```
This holds old and new ids of the migrated rows. The reason this is usful is to create relations to other tables in later migrate functions. For example the migrateImages function will return a IdMap that is passed to migrateOmbul to find the correct coverImage.

The reason we cannot keep with old Ids is that they might interfer with seeding of standard data, and this is a safer way of going about it as it gives an explicit relation between old and new entries.

This IdMapper type comes with a utility function owIdToPnId to take an id relation field on ow and convert it to the correct id for PN.

## Config ad limits
To be able to test migrations without going crazy we have a migrationLimits function that returns an object to be used in the migrate* functions to limit fetching.
WARNING: null means, by convention, no limit.

Further we have 4 envs to configure DobbelOmega
1. OW_DB_URI - the uri (with user and password) where one can contact ow
2. OW_STORE_URL - where one can contact the /store e.g. "https://omega.ntnu.no/store"
3. MIGRATE_FROM_OW - should migrations be run. If it is true prismaservice will get drunk on DobbelOmega
4. MIGRATION_WITH_LIMITS - If this is false the getLimits function will create a object with all props being null, i.e. NO LIMITS.

## Logging of the migration
To keep a history of how the migration from ow to projectnext went we have a logger - NOT IMPLEMENTED
