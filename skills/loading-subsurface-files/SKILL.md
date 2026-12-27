---
name: loading-subsurface-files
description: "Checks subsurface files (LAS, DLIS, SEG-Y, WITSML and other well log, seismic, drilling and reservoir formats) by quality rules and loads those that pass into Delta tables with the DeltaForge MCP tools: surveying a folder, choosing how strict the check is, and the list to send back. Use when suppliers or operators deliver such files and people will interpret them."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading subsurface files

Follow the steps of `building-pipelines`. This skill says what to look for in the answers when the files are well logs, seismic or models.

**A file is checked before it is loaded, and one file gives several tables.** A wrong depth unit or a missing curve looks like good data in a table.

## Step 2. Know the source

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
- Is a file sent again under a new name the same document? Then the load needs `KEY`, and keeps the newest.
- Who gets the list of what to send back?

**Rules of your own** are only for what the business requires. The built-in rules run by themselves.

1. Read the pages first: `list_ssqc_docs`, then `get_ssqc_doc` with `SSQC_RULE_PACKS`.
2. `ssqc_validate_rules` with all the rule files, until it answers `sound: true`.
3. The user saves the files in a folder of the zone.
4. `run_ssqc` with `rules` = those files, to see what they find before anything is loaded.

## Step 4. Load bronze

- One pipeline, in this order: the flow of type `qc`, then the flow of type `subsurface`, with `CHECKED BY`. The check loads no rows. It keeps the findings, and a verdict for each version of a file.
- Change `HOLD AT` in the draft to what the user decided, and name the folder of rules in `RULES` of the `qc` flow.
- Write no `COLUMNS` and no `KEYS`: both flows are refused with them.
- There are no rules for PRODML and GeoJSON. Load them without `CHECKED BY`, and tell the user that nothing checked them.
- `flow_plan` cannot say which files pass before the check has run once. `run_ssqc` has told it.
- `flow_status` for the table and for its check. `flow_explain_file` with the check's table and a held file gives the rules it broke.
- To let one file past, the user names that file, and it goes in `ACCEPT`. Never loosen `HOLD AT` for all of them.
- A file that is replaced after the check waits for the next run. That is right: the check judged other bytes.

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
- Say which unit and which depth reference a column has, in its name or its description. Never convert a value without naming the unit it had.
- Keep the well's identifier as text, exactly as the master list writes it.

## Step 7. Prove it

- `run_ssqc` with `reconcile` = the loaded table: every file that was loaded must answer `match`.
- One curve of one well, a few values, against the file. The user opens the file.
- The list for the supplier, from `<table>_qc_findings` where `outcome` is `fail`: the file, the rule, what was wrong.

Pages: `PATTERN_SUBSURFACE_QC_GATE`, `PATTERN_VENDOR_FILE_DROP`, and `SSQC_RULE_PACKS` with `get_ssqc_doc`.
