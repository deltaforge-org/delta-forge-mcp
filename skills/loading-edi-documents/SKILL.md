---
name: loading-edi-documents
description: "Loads EDI documents (X12, EDIFACT, TRADACOMS) into bronze, silver and gold Delta tables with the DeltaForge MCP tools: documents, their lines, and documents that are sent again. Says what to read from each tool's answer about dialect, partners, document kinds and line segments. Use when trading partners send orders, invoices or shipping notices as EDI."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading EDI documents

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are EDI.

**A document can be sent again as a whole, with fewer lines than before.** One row is one document. Lines that are updated by key would keep the ones that were taken out, so keep every version and show the newest.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. Look in `folders` for a folder per partner or per kind of document, and in `kinds` for the endings.

**`scaffold_flow`** with `zone`, `path` and `into`. In `source.detected.inside`, `what` says the dialect, `names` the kinds of document and `counts` how many of each were read. The columns are the envelope:

| | X12 | EDIFACT | TRADACOMS |
|---|---|---|---|
| One row is | a transaction set (`ST` to `SE`) | a message (`UNH`) | a message (`MHD`) |
| Kind of document | `st_1`, such as `850` | `unh_2`, such as `ORDERS:D:96A:UN` | `mhd_2`, such as `ORDERS:9` |
| Partner who sent it | `isa_6` | `unb_2` | `stx_2` |

| In the answer | It means | What to do |
|---|---|---|
| no number, date or line of the document | right: the body is whole in `df_transaction_json` | nothing. The fields come in step 6 |
| `inside`: more than one kind in `names` | several kinds in one folder | a folder for each: choose a deeper `path`, or ask the user to separate them |
| the partner has more than one `distinct` | several partners | the partner must be in the key |
| `isa_15` has more than one `distinct` | test documents (`T`) lie beside production (`P`) | ask whether to leave the test ones out |
| "could not be read" in `columns_from` | the file is cut short, or its trailer counts otherwise than it holds | tell the user which file. The partner sends it again. Do not read it leniently |
| another format, or low `confidence` | an ending that is not known | `format` = `edi`, and `{"file_filter": "*.txt"}` in `options` |

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Which partners are these, and does each have its own way of filling the segments?
- Does a partner send a changed document again as a whole, or only the change?
- What should a cancelled document do to the reports?

## Step 4. Load bronze

- One table with all documents, as `scaffold_flow` drafted it, and no key. Every version that was sent stays.
- `flow_status` afterwards, and `flow_explain_file` for a held file. Give the user the reason to send to the partner.

## Step 5. Know the rows

The body is a list of segments, counted from 0, and so are their elements. The third element of the first segment, `BEG_3` of an 850, is `json_extract_path_text(df_transaction_json, '0', 'elements', '2', 'value')`. Ask bronze, with `prepare_query` and `run_query`:

| Question | What to select |
|---|---|
| Which kinds in all files, and from whom? | the partner, the kind and `count(*)` |
| Where is the document's number? | that element for a few documents. The user confirms it is the number |
| Is a document there more than once? | the partner and the number, with `count(*)` above 1 |
| New, replacement or cancellation? | the first element of `BEG`, with `count(*)`: `00` original, `05` replacement, `01` cancellation |
| Which segment is a line? | the documents where `df_transaction_json LIKE '%"segment":"PO1"%'`. `PO1` in an 850, `IT1` in an 810, `LIN` in EDIFACT |
| Does the partner write a count of the lines? | the same with `"CTT"` |

## Step 6. Silver

Two flows over the **same files**. Name the fields in `EDI_CONFIG`: write it in the script, or give it to `scaffold_flow` as `edi_config` in `options`, whose answer then has the columns with their counts. `get_doc` with `PATTERN_EDI_DOCUMENTS` has the whole script.

- **Documents:** a row for each, with the partner **and** the number as the key, such as `isa_6`, `beg_3`. A number is unique for one partner only. The number is `big_2` in an 810, `bgm_2` in EDIFACT and `ord_1_1` in a TRADACOMS order.
- **Lines:** a row for each line segment, with `"repeating_segments": ["PO1"]` and `"repeating_segment_mode": "explode"`, and **no key**. `df_segment_occurrence` is the line's number, because the partner's own (`po1_1`) may be left out.
- **The lines that count** are a view: those of the newest version of each document. Leave out or mark the cancelled ones, as the user decided.
- In EDIFACT, quantity (`QTY`) and price (`PRI`) are segments after their `LIN`. Name them too, and hand the line down to them in a view, as `PATTERN_HL7_MESSAGES` does with an order.
- Everything is text until `COLUMNS` types it. Some amounts have no decimal point in the file, and dates of 6 or 12 digits need a `FORMAT`: read the dialect's page before you declare them.
- **The check:** `ASSERT` that each document has as many lines as the partner counted, `ctt_1` in an 850. It stops the pipeline before gold.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- `loaded_rows` of one file in `flow_status`, against the number of documents the user knows is in it.
- One document from the view, with its lines and its total, next to the original the user has.
- One document that was sent again with fewer lines: the view has only the lines of the last one.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_EDI_DOCUMENTS`, `PATTERN_VENDOR_FILE_DROP`, `PATTERN_LOAD_CHECKS`. The dialects: `x12`, `edifact`, `tradacoms`.
