---
name: loading-fhir-resources
description: "Loads FHIR resources from a storage folder into bronze and silver Delta tables with the DeltaForge MCP tools: a table per resource type, which values become columns, codes with their systems, and references between resources. Use when an electronic health record gives its data as FHIR, as a bulk export (NDJSON), as Bundles or as XML."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading FHIR resources

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are FHIR.

**Each resource type is a table of its own,** tied to the others by references. The source has many types and hundreds of values: load what the question needs, and begin with those types.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. Names such as `Patient_001.ndjson` are a bulk export, with a file per type: the names tell you the types. Names without a type: the files may be Bundles, with many types in one file.

**`scaffold_flow`** with `zone`, `path` and `into`. Hold the answer against this list:

| In the answer | It means | Do |
|---|---|---|
| only columns such as `df_resource_id`, `resourcetype`, `id`, `meta_lastupdated` and `df_resource_json` | nothing is wrong: no value is a column before you name it. The whole resource is in `df_resource_json` | name the type and its values, as below |
| `inside`: `names` and `counts` | the types in the files that were read, and how many of each | one call for each type you need |
| a column `bundle_type` | the files are Bundles, and each resource in them is a row | nothing: `inside` has the types all the same |

Then call it again, once for each type you need, with `options`:

| Option | Example | What it does |
|---|---|---|
| `resource_types` | `Observation` | keeps this type. Write it exactly as FHIR does: `observation` is refused |
| `file_pattern` | `Observation*.ndjson` | bulk export only: opens only this type's files. Without it every other type's file is opened and listed as failed |
| `materialized_paths` | `id, status, code_coding_0_system, code_coding_0_code, subject_reference` | the values that become columns. Parts are joined with `_`, and a number is a place in a list, counted from 0 |

- A value that can have several types has the type in its name: `valueQuantity_value`, `effectiveDateTime`.
- A column with every value `missing`: the source does not use it, or the path is misspelt. Ask the user which.
- `columns` is null, and `columns_from` says a path meets several values: take the path with a number that it names.

**Are these all the types?** `inside` has only those of the rows that were read, of at most 3 files. Show them to the user and ask what is missing. They do not know: `run_discover` with mode `print`, and `execute` when they agree. Then `prepare_query` and `run_query` count the rows of each `resourcetype`.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- **Who may see this data?** Settle it before the first load: it is about patients.
- Which types, and which values of each?
- Which profile does the source follow, and which extensions does it use? Extensions become no columns: they stay in `df_resource_json`.
- Which coding systems count: LOINC, SNOMED CT, a local one?

## Step 4. Load bronze

- One flow for each type, with the resource's id as the key: `KEYS (id)`. A resource that is exported again replaces its row.
- Take a code together with its system. A code alone means nothing.
- Declare no date here. Everything is text until silver.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`, one question at a time. Ask for counts and codes, never for rows of people:

| Question | What to select |
|---|---|
| Which values does the source fill? | the distinct `json_object_keys(df_resource_json)`: names only, no values |
| Is a value there that has no column yet? | how often `get_json_object(df_resource_json, '$.code.coding[1].system')` is not null |
| Which coding systems are used? | the count for each `code_coding_0_system` |
| Are there dates with only a year or a month? | the count for each length of the date column |
| Which units does a measurement have? | the count for each code and unit |

A value that turns out to be needed goes into `MATERIALIZED_PATHS`. Files that are loaded already are not read again by themselves: `RELOAD = 'all'` in the flow for one run, and then out again.

## Step 6. Silver

- Declare the measured values and the dates. FHIR allows a date with only a year or a month: such a column stays text, or the files that hold one are held.
- A reference holds the type and the id (`Patient/123`). Take the type off in a view, with `split_part(subject_reference, '/', 2)`, so that the tables can be joined.
- Gold: views with the columns each reader needs, and no more.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The rows of each table against the number of resources of that type in the export. The user has that number, or the system that made the export.
- The references that lead to no row: count them, and tell the user. The type they point to may not be loaded, or the export is not whole.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_FHIR_RESOURCES`, `PATTERN_FILE_SELECTION`, `fhir_json`, `fhir_xml`.
