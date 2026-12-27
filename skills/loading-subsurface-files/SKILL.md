---
name: loading-subsurface-files
description: "Checks subsurface files (LAS, DLIS, SEG-Y, WITSML and other well log, seismic, drilling and reservoir formats) by quality rules and loads those that pass into Delta tables with the DeltaForge MCP tools: a short route for one file, and for a folder the survey, how strict the check is and the list to send back. Use when the user names such a file, or when suppliers or operators deliver them."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading subsurface files

**A file is checked before it is loaded, and one file gives several tables.** A wrong depth unit or a missing curve looks like good data in a table. **A verdict of `valid` says that the file is well formed, not that its readings are right:** hardly any built-in rule judges a reading.

- **The user named one file on this computer:** take "One file" below. It is complete, so open no other skill.
- **A folder, or files in the cloud:** Follow the steps of `building-pipelines`: open that skill too, before you call a tool. From "Step 2" on, this skill says what to look for in the answers.

## One file

Ask once, when everything is ready. Leave out the survey, `scaffold_flow`, `subsurface_formats`, `run_ssqc` and the pages: the calls below give what they would. Calls 1, 2 and 3 do not need each other, so make them together.

1. **`ssqc_metadata`** with `paths` = the file: the well, the depths, every curve with its unit, the names that a rule uses, and how a missing reading is written (`missing_value`, such as -999.25, and how many are `missing`). Is a unit odd for its curve: `subsurface_columns` with `format` and `column`.
2. **`ssqc_check`** with `paths` and `groups: "+Extended"`. It needs no zone and runs the rules the pipeline will run. Extended rules only warn, and the pipeline leaves them out. For LAS, most are about surveys, cores, mud and tests: say how many rules applied, not only that none failed.
3. **`browse_catalog`** with nothing given: a zone whose `base_path` covers the folder of the file, and the zone where well data is. Open no other zone.
4. **`ssqc_ask`** with `paths` and `rules` = the checks below, for the curves this file has, named as in call 1. A comparison has one `=`. The limits are proposals. It answers with the depths where each check fails.
5. **Write the pipeline** from the script below, with names by the project's `CLAUDE.md` and the file's format in `FORMAT`. A zone that is there: leave its `CREATE ZONE` out, and count `PATH` from its `base_path`. `validate_syntax`, save the file where the project keeps its pipelines, then `flow_plan` with the text. It plans zones that are not there yet, and its `note` names them. A `CREATE ZONE` that is refused: `setting-up-zones`.
6. **STOP: one message, one yes.** Say:
   - what the file is, its verdict, and what the curve checks found, with depths and units
   - whether it will be loaded: `HOLD AT 'errors'` holds a file with an error. The plan cannot say this, because it judges no file
   - the zones, the schema and the tables that the run makes, and where the script is saved
   - how many readings are missing and how the file writes them, and ask whether to preserve that value. Unless the user says so, it is not preserved: see "Missing readings"
   - when a check failed: whether to keep the checks with the load. The pipeline stores no finding of call 4 otherwise
   - who runs it: you with `run_pipeline_file`, or the user from the saved file, in VS Code or with `deltaforge-cli run`
7. **After the yes,** run it, then `flow_status` with the table. Held or failed: `flow_explain_file` with the check's table.

**To keep the checks,** save them as `qc/curves.yaml` in the zone of the file, and add `RULES = 'qc/curves.yaml'` to the `qc` flow before the run. As warnings they are stored in `<table>_qc_findings` and hold nothing.

```yaml
pack: curves
formats: [las]
rules:
  - { id: curves.flagged, title: 'No depth is flagged as bad data', severity: warning, category: data, dimension: accuracy, check: { kind: row_assert, that: 'LFP_BADDATA = 0' } }
  - { id: curves.density_correction, title: 'The density correction is within 0.15 g/cm3', severity: warning, category: data, dimension: accuracy, check: { kind: row_assert, that: 'abs(LFP_DRHO) <= 0.15' } }
  - { id: curves.washout, title: 'The caliper is within 2 inches of the bit size', severity: warning, category: data, dimension: accuracy, check: { kind: row_assert, that: 'LFP_CALI - LFP_BS <= 2' } }
  - { id: curves.gamma_ray, title: 'The gamma ray is from 0 to 300 API', severity: warning, category: data, dimension: accuracy, check: { kind: value_range, columns: [LFP_GR], min: 0, max: 300 } }
  - { id: curves.density, title: 'The bulk density is from 1.5 to 3.1 g/cm3', severity: warning, category: data, dimension: accuracy, check: { kind: value_range, columns: [LFP_RHOB], min: 1.5, max: 3.1 } }
  - { id: curves.neutron, title: 'The neutron porosity is from -0.15 to 1 v/v', severity: warning, category: data, dimension: accuracy, check: { kind: value_range, columns: [LFP_NPHI], min: -0.15, max: 1 } }
  - { id: curves.resistivity, title: 'The deep resistivity is above zero', severity: warning, category: data, dimension: accuracy, check: { kind: row_assert, that: 'LFP_RT > 0' } }
```

```sql
PIPELINE well_17_log DESCRIPTION 'The log of well 17, checked and loaded' LIFECYCLE DEVELOPMENT;

CREATE ZONE IF NOT EXISTS logs_landing STORAGE_ROOT = 'D:/deliveries/well_17' COMMENT 'Well logs as delivered';
CREATE ZONE IF NOT EXISTS wells;
CREATE SCHEMA IF NOT EXISTS wells.bronze;

FLOW las_qc
  TYPE qc
  SOURCE logs_landing PATH 'well_17.las'
  INTO wells.bronze.las_qc
  WITH (FORMAT = 'las');

FLOW las
  TYPE subsurface
  SOURCE logs_landing PATH 'well_17.las'
  INTO wells.bronze.las
  CHECKED BY wells.bronze.las_qc HOLD AT 'errors'
  WITH (FORMAT = 'las', BLANK_UNDEFINED = 'true');
```

## Missing readings

Most formats write a number where nothing was measured: -999.25 in a log, a blank node in a grid, nodata in an image. **Ask, for every format, whether to preserve that number. The default is no:** `BLANK_UNDEFINED = 'true'` in the `subsurface` flow loads it as NULL. `scaffold_flow` does not write this setting, so add it. The user wants to preserve the number: leave the setting out, and say that the number then counts in every average and least value. Ask before the first load: after it, a change is refused until every file is loaded again.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`: `kinds` and `folders`. A flow takes one format, so choose a folder that holds one. Folders named by field or wellbore can become columns: `PATH_LAYOUT` of `FLOW`. Zip archives are unpacked first by a flow that the user runs: `PATTERN_VENDOR_FILE_DROP`.

**`run_discover`** with `object` = the zone, `path`, `mode: "print"` and `options: {"survey": "true"}`. It registers nothing. It reads text files whole, so give it one folder of the delivery, not the whole zone:

| In the answer | It tells you |
|---|---|
| `format`, `version`, `version_files` | which formats and revisions the supplier uses |
| `part`, `grain`, `rows` | the tables one file becomes, what a row is in each, and how large they get |
| `detail` | what is inside, such as the curves of a log |
| a row `(unreadable)` | files that do not read as their format, with the first reason |

**`subsurface_formats`** with `format`: the standard, what one row is and what makes a record unique. **`subsurface_columns`** with `format` and `column`: what a curve or a column means. Never explain a mnemonic from memory.

**`run_ssqc`** with `zone` and `path`. It changes nothing. Call it twice:

| `result` | Take from the answer |
|---|---|
| `"metadata"` | the wells, the units, and where each curve starts and stops |
| `"findings"` | which built-in rules fail, in which files, and how severe they are. This is what the check will hold |

**`scaffold_flow`** with `zone`, `path` and `into`: the draft with both flows, the check and the load.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`. The key is not one of them here: the files are kept whole.

- What does the business require: curves, units, names, a well in the master list?
- How strict is the check? Propose to hold files with an error, `HOLD AT 'errors'`, and say how many files of step 2 that holds.
- Which parts are needed? A survey may show parts that nobody will ask for.
- Should the number for a missing reading be preserved? Propose no: see "Missing readings".
- Is a file sent again under a new name the same document? Then the load needs `KEY`, and keeps the newest.
- Who gets the list of what to send back?

**Rules of your own** are for what the business requires and for the readings: start from the curve checks of "One file". The built-in rules run by themselves.

1. Read the pages first: `list_ssqc_docs`, then `get_ssqc_doc` with `SSQC_RULE_PACKS`.
2. `ssqc_validate_rules` with all the rule files, until it answers `sound: true`.
3. The user saves the files in a folder of the zone.
4. `run_ssqc` with `rules` = those files, to see what they find before anything is loaded.

## Step 4. Load bronze

- One pipeline, in this order: the flow of type `qc`, then the flow of type `subsurface`, with `CHECKED BY`. The check loads no rows. It keeps the findings, and a verdict for each version of a file.
- Change `HOLD AT` in the draft to what the user decided, and name the folder of rules in `RULES` of the `qc` flow.
- Write no `COLUMNS` and no `KEYS`: both flows are refused with them.
- There are no rules for PRODML and GeoJSON. Load them without `CHECKED BY`, and tell the user that nothing checked them.
- `flow_plan` cannot say which files pass before the check has run once. `run_ssqc` has told it. After the run: `flow_status` for the table and for its check. `flow_explain_file` with the check's table and a held file gives the rules it broke.
- To let one file past, the user names that file, and it goes in `ACCEPT`. Never loosen `HOLD AT` for all of them. A file that is replaced after the check waits for the next run: the check judged other bytes.

## Step 5. Know the rows

**`subsurface_table_profile`** with `table` and `format`: each column with its meaning in the standard, wrong types, and columns the standard does not have. Ask the user what those are.

Then ask `<table>_metadata`, which has the header values, and the unit, the extremes and the depths of every curve of every file:

| Question | What to select |
|---|---|
| Which wells are there, and how are they written? | the distinct `value` of the well's identifier, where `source` is `header` |
| Does a curve come in more than one unit? | the distinct `unit` for each `name`, with the number of files |
| Does one curve have several names? | the distinct `name`, with the number of files. Look each up with `subsurface_columns` |
| Which depths does a curve cover? | `first_at`, `last_at` and `at_measures`, which says whether it is depth or time |

## Step 6. Silver

- Views and table flows over the loaded tables: one name for each curve, one unit, one row per well and depth. This is where the key comes in.
- Say which unit and which depth reference a column has, in its name or its description. Never convert a value without naming the unit it had. Keep the well's identifier as text, exactly as the master list writes it.

## Step 7. Prove it

- Every file is in, and whole, in every table: `flow_checks` with `statement` = the pipeline file, or with `table` once it is saved. Never write such checks yourself from values you read. Show the user its `script`; after the yes, `run_pipeline_file` runs it. Offer the checks of the whole load for the pipeline, after the flows. Those of single files hold until the file is replaced.
- `run_ssqc` with `reconcile` = the loaded table compares every column: every file that was loaded must answer `match`. Give the reader settings of the flow in its `options`, `blank_undefined` among them, or the file and the table are read differently.
- One curve of one well, a few values, against the file. The user opens the file.
- The list for the supplier, from `<table>_qc_findings` where `outcome` is `fail`: the file, the rule, what was wrong.

Pages: `PATTERN_SUBSURFACE_QC_GATE`, `PATTERN_VENDOR_FILE_DROP`, and `SSQC_RULE_PACKS` with `get_ssqc_doc`. Read one only for what the steps leave open.
