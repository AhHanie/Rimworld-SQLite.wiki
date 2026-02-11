# SQLite Mod Wiki

**What This Mod Does**

SQLite is a cross-platform SQLite runtime and API for RimWorld mods. It ships managed and native SQLite binaries and exposes a clean wrapper API so your mod does not need to reference `System.Data.SQLite` directly.

Key uses:

1. Persist mod data in SQLite files.
2. Run queries without blocking the main thread.
3. Use the built-in ORM for simple models and joins.

**Install And Reference**

1. Add the SQLite mod to your RimWorld mod list and load it before your mod.
2. Add a dependency to your mod’s `About/About.xml`.

```xml
<modDependencies>
  <li>
    <packageId>sk.sqlite</packageId>
    <displayName>SQLite</displayName>
  </li>
</modDependencies>
```

3. Reference `SQLiteMod.dll` from your mod project.

```xml
<Reference Include="SQLiteMod">
  <HintPath>..\..\Mods\SQLite\1.6\Assemblies\SQLiteMod.dll</HintPath>
  <Private>False</Private>
</Reference>
```

4. Add `using SQLiteMod;` in your code.

**Important Notes**

1. Public APIs do not expose `System.Data.SQLite` types. This mod is a wrapper over SQLite internals.
2. Global database files live under `Config/SQLite/`.
3. Per-save database files live under `Config/SQLite/saves/`.
4. Per-save databases use a temp DB while the game is running and copy to the save DB on save/autosave.

**Quick Start**

```csharp
using SQLiteMod;

// Register a global database.
string dbName = SQLiteService.RegisterDatabase("my.mod.id", "MyDb");

// Execute a query.
SQLiteService.Execute(dbName, "CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT);");
SQLiteService.Execute(dbName, "INSERT INTO items (name) VALUES (@p0);", "Steel");
var rows = SQLiteService.Query(dbName, "SELECT * FROM items;");
```