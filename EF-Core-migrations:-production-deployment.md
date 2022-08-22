"Once your migrations have been added, they need to be deployed and applied to your databases. There are various strategies for doing this, with some being more appropriate for production environments, and others for the development lifecycle. *The recommended way to deploy migrations to a production database is by generating SQL scripts.*" [1]

Package manager Console                             | CLI                                        | Description
------------------------------                      | -----------------------------------------  | ----------------------
`Script-Migration`                                  | `` | Generate script from blank db to the latest migration
`Script-Migration <migrationName>`                  | `` | Generates script from the given migration to the latest migration
`Script-Migration <migrationName> <migrationName>`                  | `` | Generates script from one specified migration to another specified migration.

[1]: https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying?tabs=dotnet-core-cli

