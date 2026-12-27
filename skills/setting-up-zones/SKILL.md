---
name: setting-up-zones
description: "Finds the zone that covers a folder of files, or proposes a new one and makes it once the user agrees, with the DeltaForge MCP tools: a landing zone over a folder on a disk, a network share or cloud storage, and a zone or schema for the tables. Use when the files to load lie where no zone covers them yet, or when tables need a new zone or schema."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Setting up zones

Every file and every table is reached through a zone: a name for a folder on a disk or in cloud storage. Look before you propose, and make nothing without a yes. When the tools can read the files, go on with `building-pipelines`.

## Is there a zone already?

**`browse_catalog`** with nothing given. Hold the folder the user named against the `base_path` of each zone:

| In the answer | Do |
|---|---|
| the folder is a zone's `base_path`, or lies below it | use that zone. `path` is the rest of the folder's name: `browse_files` with `zone` and `path`, and go on |
| the user named no folder, and the name or `description` of a zone fits | `browse_files` with `zone`, and ask whether these are the files |
| no zone covers it | propose one, as below |

Never make a second zone over a folder that a zone covers. If `browse_files` is refused because the user may not read the zone, they need READ on it, from whoever has ADMIN on it.

## Files on a disk or a network share

1. **Ask whether the DeltaForge engine can reach the folder.** A path such as `D:/deliveries` is read on the machine the engine runs on, which may not be the user's own. If it cannot, the user puts the files where it can. Do not move them yourself.
2. **Propose** a landing zone on the smallest folder that holds the files, with a name by the project's `CLAUDE.md`. Say that it is only read from, and that the tables go in another zone.
3. **After a yes,** `run_pipeline_file` with only this statement:

   ```sql
   CREATE ZONE IF NOT EXISTS sales_landing
     STORAGE_ROOT = 'D:/deliveries/sales'
     COMMENT 'Sales files as delivered';
   ```

4. **`browse_files`** must list the files. If it does not, read "When it does not work".

## Files in S3, Azure Data Lake or Google Cloud Storage

An administrator has set up the storage connection and how it signs in. **Never ask for a key, a token or a secret, and never copy files to the cloud:** the user or the source system puts them there.

1. **Find the connection.** The answer of `browse_catalog` lists all `connections` by name and type. One storage connection fits: propose it. Several: ask which. None: an administrator has to make it first. Say so and stop.
2. **`test_connection`** with `connection`. If it fails, give the message to the administrator and stop.
3. **Propose** a landing zone on it, on the smallest folder that holds the files. The folder is counted from the connection's root, the bucket or container: `deliveries/sales`, not an address. Say that the zone is only read from, and that the tables go in another zone.
4. **After a yes,** `run_pipeline_file` with only this statement:

   ```sql
   CREATE ZONE IF NOT EXISTS sales_landing
     CONNECTION company_storage
     STORAGE_ROOT = 'deliveries/sales'
     COMMENT 'Sales files as delivered';
   ```

5. **`browse_files`** must list the files. If it is refused, give the message to the administrator and stop.

## A zone or schema for the tables

`browse_catalog` says where the other zones are stored: `connection` and `base_path`. Propose a name by the project's `CLAUDE.md`, and say plainly that it is new. Never put tables in the landing zone.

- **A zone** goes where its neighbours are: on the same connection, in a folder of its own beside theirs. Do they lie in the folder DeltaForge gives every zone? Then leave `CONNECTION` and `STORAGE_ROOT` out. After a yes, `run_pipeline_file` with only `CREATE ZONE`.
- **A schema** goes in the pipeline file, as `CREATE SCHEMA IF NOT EXISTS` after `PIPELINE`. The user agrees to it with the plan, and the run makes it.

## When it does not work

| What you see | It means | Do |
|---|---|---|
| `CREATE ZONE` is refused, and the message names `config.zones.create` or `config.zones.storage` | the user has no right to make this zone. The second right is for a zone on a connection or a path | give the user the statement, for an administrator to run, and stop |
| `CREATE SCHEMA` is refused | the user has no WRITE on its zone | the same, for whoever has ADMIN on the zone |
| `browse_files` lists nothing, or cannot open the folder | the path is wrong, or the engine cannot reach it. `CREATE ZONE` does not check its folder | say which path the zone has, and ask |
| the new zone has another `base_path` than you gave | there was a zone of that name. `CREATE ZONE IF NOT EXISTS` leaves it as it is and gives no error | propose another name |

Running `CREATE ZONE IF NOT EXISTS` again does not correct a path. The user corrects it on the Zones page.

Pages: `CREATE_CATALOG_ZONE`, `CREATE_CATALOG_SCHEMA`.
