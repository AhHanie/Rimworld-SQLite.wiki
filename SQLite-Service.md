# SQLiteService Guide

## Database Types

### Global Databases

Global databases live once per install and are shared by all saves.

Location: `Config/SQLite/`

### Per-Save Databases

Per-save databases are created and managed per save game, with an in-memory gameplay workflow that uses temp files.

Location: `Config/SQLite/saves/`

### Behavior Differences

1. Global DBs are opened directly from `Config/SQLite/` and stay stable across all saves.
2. Per-save DBs use a **temp DB while the game is running**. On save/autosave, the temp DB is copied to the save-specific DB file.
3. Deleting a save deletes only its per-save DB file. The temp DB remains for the currently loaded game session.

## Registration

### Register A Global Database

```csharp
using SQLiteMod;

string dbName = SQLiteService.RegisterDatabase(
    modId: "my.mod.id",
    databaseName: "MyGlobalDb");
```

### Register A Per-Save Database

```csharp
using SQLiteMod;

string dbName = SQLiteService.RegisterPerSaveDatabase(
    modId: "my.mod.id",
    databaseName: "MyPerSaveDb");
```

### Initialization Hook

Use `SqliteCommandContext` in the init callback.

```csharp
using SQLiteMod;

string dbName = SQLiteService.RegisterDatabase(
    modId: "my.mod.id",
    databaseName: "MyGlobalDb",
    ns: null,
    onInitialize: ctx =>
    {
        ctx.Execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT);");
    });
```

## Migrations

Global DB migrations are applied immediately when the database is registered.
Per-save DB migrations are stored and applied each time a temp DB is created or refreshed:

1. Load existing save: copy save DB to temp, then apply migrations to temp.
2. New game: create temp DB, then apply migrations to temp.
3. Save/autosave: temp is copied back into the save DB file.

```csharp
var migrations = new[]
{
    new SqliteMigration("create_items", ctx =>
    {
        ctx.Execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT);");
    })
};

// Global: migrations apply immediately.
SQLiteService.RegisterDatabase("my.mod.id", "GlobalDb", ns: null, migrations: migrations);

// Per-save: migrations apply on load/new game to the temp DB.
SQLiteService.RegisterPerSaveDatabase("my.mod.id", "PerSaveDb", migrations: migrations);
```

## Queries

### Execute

```csharp
SQLiteService.Execute(dbName, "INSERT INTO items (name) VALUES (@p0);", "Component");
```

### Query Rows

```csharp
var rows = SQLiteService.Query(dbName, "SELECT * FROM items WHERE name = @p0;", "Component");
foreach (var row in rows)
{
    var name = row["name"] as string;
}
```

### Scalar Query

```csharp
int count = SQLiteService.QuerySingle<int>(dbName, "SELECT COUNT(*) FROM items;");
```

## Transactions

```csharp
SQLiteService.ExecuteTransaction(dbName, ctx =>
{
    ctx.Execute("INSERT INTO items (name) VALUES (@p0);", "Steel");
    ctx.Execute("INSERT INTO items (name) VALUES (@p0);", "Plasteel");
});
```

## Backups

```csharp
string backupPath = SQLiteService.BackupDatabase(dbName);
SQLiteService.RestoreBackup(dbName, backupPath);
```

## Notes

1. All APIs are wrappers and do not expose `System.Data.SQLite`.
2. Use parameters (`@p0`, `@p1`, ...) to avoid SQL injection.
3. Per-save DBs use a temp database while the game is active, then copy to the save file on save/autosave.
