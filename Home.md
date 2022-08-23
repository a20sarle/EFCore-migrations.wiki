Welcome to the EntityFrameworkExample wiki!

## Summary of Commands used when working with EF Core migrations

Package manager Console                             | CLI                                        | Description
------------------------------                      | -----------------------------------------  | ----------------------
`add-migration <migrationName>`                     | `dotnet ef migrations add <migrationName>` | Creates migration
`update-databse`                                    | `dotnet ef database update`                | Updates the database based on the migration history
`update-database -migration:"<migrationname>"`      | ?                                          | Rollback to a specific version of the database 
`remove-migration`                                  | `dotnet ef migrations remove`              | Removes the last migration
`get-migration`                                     | `dotnet ef migrations list`                | See what migrations are applied in the database
`update-database -migration 0`                      | ?                                          | Reset and empty the database (all data and tables will be lost). To get a completely new start all tables in the database needs to be dropped and the migrations folder in the project needs to be deleted.
`Script-Migration`                                  | `dotnet ef migrations script`                                 | Generate script from blank db to the latest migration
`Script-Migration <migrationName>`                  | `dotnet ef migrations script <migrationName>`                 | Generates script from the given migration to the latest migration
`Script-Migration <migrationName> <migrationName>`  | `dotnet ef migrations script <migrationName> <migrationName>` | Generates script from one specified migration to another specified migration. One can also use this command to generate rollback scripts, it is done setting a newer "from-script" than "to-script".
`Script-Migration -Idempotent`                      | `dotnet ef migrations script --idempotent`                    | Idempotent scripts checks which migrations have been applied to be able to only apply the ones missing. Use when you don't know which the latest applied migration was OR if you deploy multiple databases that may each be at different migrations.

## Other resources
Add _EFMigrationsHistory file: https://www.entityframeworktutorial.net/efcore/entity-framework-core-migration.aspx