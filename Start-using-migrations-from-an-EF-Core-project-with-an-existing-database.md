"In previous versions of Entity Framework, it was possible, once the model has been created, to add a migration that did not affect the schema of the existing database using the -ignorechanges option. This option does not exist in Entity Framework Core, so the workaround is to *create a first migration and then to delete or comment out the contents of the Up method prior to applying the migration to the database*. This will result in a model and a database schema that match." [1]

1. Create a first migration using one of the commands below depending on if you're using PMC or CLI.
> Package manager Console                             | CLI                                        | Description
> ------------------------------                      | -----------------------------------------  | ----------------------
> `add-migration <migrationName>`                     | `dotnet ef migrations add <migrationName>` | Creates init migration

2. Comment out all contents of the Up method in the migration.
> ![image](https://user-images.githubusercontent.com/81631818/185893755-dcf1b9c9-2771-48d6-8de1-40836a0b548c.png)

3. Update the database using the command below
> Package manager Console                             | CLI                                        | Description
> ------------------------------                      | -----------------------------------------  | ----------------------
> `update-databse`                                    | `dotnet ef database update`                | Updates the database 

[1]: https://www.learnentityframeworkcore.com/walkthroughs/existing-database 
