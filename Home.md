Welcome to the EntityFrameworkExample wiki!

## Summary of Commands used when working with EF Core migrations

Package manager Console                             | CLI                                        | Description
------------------------------                      | -----------------------------------------  | ----------------------
`add-migration <migrationName>`                     | `dotnet ef migrations add <migrationName>` | Creates migration
`update-databse`                                    | `dotnet ef database update`                | Updates the database based on the migration history
`update-database -migration:"<migrationname>"`      | ?                                          | Rollback to a specific version of the database 
`remove-migration`                                  | `dotnet ef migrations remove`              | Removes the last migration
`get-migration`                                     | `dotnet ef migrations list`                | See what migrations are applied in the database
`update-database -migration 0`                      | ?                                          | Reset and empty the database (all data and tables will be lost). To                                                                                                    get a completely new start all tables in the database needs to be                                                                                                      dropped and the migrations folder in the project needs to be                                                                                                            deleted.
`Script-Migration`                                  | `dotnet ef migrations script`              | --


## Other resources
Add _EFMigrationsHistory file: https://www.entityframeworktutorial.net/efcore/entity-framework-core-migration.aspx