
# Modify database, examples
Afer each modification one will want to first run `add-migration` and check that the autocreated migration snapshots (only) cover the new changes, and then run `update-database` to transcribe the changes from the snapshots to the database.

## Add new field in table [#b7aa95f](https://github.com/a20sarle/EntityFrameworkExample/commit/b7aa95f507e6717d8affd88bf140709d7741ad30) 
Add to model
```
entity.Property(e => e.LastName)
    .HasColumnName("lastname")
    .HasMaxLength(255);
```
Add to context
```
public class SqlWorker
{
    public string? LastName { get; set; }
}
```
Run command `add-migration` and then `update-database`.

## Auto increment int key [#9a56da9](https://github.com/a20sarle/EntityFrameworkExample/commit/9a56da9faa55c38fa264132ff53341228a344845) 
Add to model
```
public class SqlWorker
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }
}
```
Add to context
```
entity.HasKey(e => e.Id);
entity.Property(e => e.Id)
        .HasColumnName("id");
```
## _Don't_ allow null values (empty strings allowed) [#10e5a31](https://github.com/a20sarle/EntityFrameworkExample/commit/10e5a31f323455afc4b1f2d270c5e349a7feca6b)
Add to model
```
public class SqlWorker
{
    public string FirstName { get; set; }
}
```
Add to context
```
entity.Property(e => e.FirstName)
    .HasColumnName("firstname")
    .IsRequired();
```

## Allow null values
Add to model
```
public class SqlWorker
{
    public string? FirstName { get; set; }
}
```
Add to context
```
entity.Property(e => e.FirstName)
    .HasColumnName("firstname")
    .IsRequired(false);
```


## Commands

Package manager Console                             | CLI                                        | Description
------------------------------                      | -----------------------------------------  | ----------------------
`add-migration <migrationName>`                     | `dotnet ef migrations add <migrationName>` | Creates migration
`update-databse`                                    | `dotnet ef database update`                | Updates the database based on the migration history
`update-database -migration:"<migrationname>"`      | ?                                          | Rollback to a specific version of the database 
`remove-migration`                                  | `dotnet ef migrations remove`              | Removes the last migration
`get-migration`                                     | `dotnet ef migrations list`                | See what migrations are applied in the database
`update-database -migration 0`                      | ?                                          | Reset and empty the database (all data and tables will be lost). To                                                                                                    get a completely new start all tables in the database needs to be                                                                                                      dropped and the migrations folder in the project needs to be                                                                                                            deleted.
`Script-Migration`                                  | `dotnet ef migrations script`              | --


## Update database Step by step
1. 

## Other resources
Add _EFMigrationsHistory file: https://www.entityframeworktutorial.net/efcore/entity-framework-core-migration.aspx