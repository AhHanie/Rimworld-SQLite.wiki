# ORM Guide

## Overview

The ORM provides:

1. Model definitions and table creation.
2. Simple query builder.
3. Relationship joins.
4. Optional migrations.

## Model Definition

### Defining Columns

```csharp
using SQLiteMod.SqliteOrm;

var def = new SqliteModelDefinition("items")
    .AddColumn<long>("id", isPrimaryKey: true, isAutoIncrement: true)
    .AddColumn<string>("name")
    .AddColumn<int>("stack_count", isNullable: false, defaultValueSql: "0");
```

### Creating And Using A Model

```csharp
using SQLiteMod;
using SQLiteMod.SqliteOrm;

var db = SQLiteService.GetDatabase(dbName);
var model = new SqliteModel(db, def);

model.EnsureTable();
long id = model.Insert(new Dictionary<string, object>
{
    ["name"] = "Steel",
    ["stack_count"] = 75
});
```

## Querying

### Basic Query

```csharp
var rows = model.Query()
    .Where("stack_count", ">", 50)
    .OrderBy("name")
    .ToList();
```

### Typed Mapping

```csharp
var items = model.Query().ToList(row => new ItemRow
{
    Id = (long)row["id"],
    Name = row["name"] as string,
    StackCount = Convert.ToInt32(row["stack_count"])
});
```

### Async Queries

Async operations are queued on the worker.

```csharp
await model.EnsureTableAsync();
var rows = await model.Query().Where("stack_count", ">", 50).ToListAsync();
```

## Relationships

Relationships are explicit and defined on the model definition.

### One-to-Many

```csharp
var items = new SqliteModelDefinition("items")
    .AddColumn<long>("id", isPrimaryKey: true, isAutoIncrement: true)
    .AddColumn<long>("owner_id")
    .AddOneToMany("owner", relatedTable: "owners", localKey: "owner_id", foreignKey: "id");

var model = new SqliteModel(db, items);
var rows = model.JoinRelated("owner")
    .Where("owners.name", "=", "Colonist")
    .ToList();
```

### Many-to-Many

```csharp
var itemsDef = new SqliteModelDefinition("items")
    .AddColumn<long>("id", isPrimaryKey: true, isAutoIncrement: true)
    .AddManyToMany(
        name: "tags",
        relatedTable: "tags",
        joinTable: "item_tags",
        localKey: "id",
        joinLocalKey: "item_id",
        joinForeignKey: "tag_id",
        foreignKey: "id");

var model = new SqliteModel(db, itemsDef);
var rows = model.JoinRelated("tags").ToList();
```

## Migrations

```csharp
using SQLiteMod;
using SQLiteMod.SqliteOrm;

var migrations = new[]
{
    new SqliteMigration("create_items", ctx =>
    {
        ctx.Execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT);");
    })
};

SQLiteService.RegisterDatabase("my.mod.id", "MyDb", ns: null, migrations: migrations);
```

## Notes

1. `Where("table.column", ...)` works for joined queries.
2. Use `SqliteParameter` with `WhereRaw` for custom SQL.
3. Keep RimWorld/Unity objects off worker threads.