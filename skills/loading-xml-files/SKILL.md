---
name: loading-xml-files
description: "Loads XML documents from a storage folder into bronze and silver Delta tables with the DeltaForge MCP tools: how to choose the element that is a row, keep the column names short, read attributes and namespaces, and give repeating children a table of their own. Use when the source is XML exports, messages or API answers in XML."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading XML files

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are XML.

**You choose which element is a row.** That choice decides the name of every column and what the table means.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`scaffold_flow`** with `zone`, `path` and `into`. The draft guesses the row: a document that has an id of its own, or else the outermost element that repeats. The lines of `evidence` that begin with "rows:" say which element a row is now, which values no row has, and what else a row could be, each with its count and the configuration that reads it. **Tell the user in their own words, and ask.** Hold the rest against this list:

| In the answer | It means | Do |
|---|---|---|
| names that carry the whole way from the top, such as `orders_order_attr_id` | the draft writes paths from the top of the document | write them from the row's element, as below |
| the element's id is no column, and `evidence` says that no row has it | the row is a part of the element | the configuration of the element, from `evidence` |
| `evidence`: a row is an element right under the root | nothing repeats in the files that were read | name the element that is one thing |
| `attr_` in a name | the value is in an attribute. The id often is | `"attribute_prefix": ""` takes it off |
| a column that `holds` "a JSON list in some rows" | a child that repeats | nothing yet: step 5 |
| `columns` is null, and `columns_from` gives a reason | nothing was found at `row_xpath`, or a setting is misspelt | correct the configuration |
| `format` is `fhir`, `witsml` or `prodml` | XML with a standard of its own | go to `loading-fhir-resources` or `loading-subsurface-files` |

Then call `scaffold_flow` again with your own configuration in `options`, as text. The first draft is seldom the one to keep, if only for its long names:

`{"xml_flatten_config": "{\"row_xpath\": \"//order\", \"row_relative_paths\": true, \"attribute_prefix\": \"\"}"}`

- `row_xpath` is a path of the document. All other paths start at the row: `/customer/name`, `/@id`, `/lines/line/@no`.
- Write paths without a namespace prefix. Prefixes are taken off, and only the name itself is compared.
- The answer has the columns and the counts of those rows (`id`, `customer_name`), and its `script` holds your configuration. Long names mean that `row_relative_paths` is missing.
- An element that comes in a later file becomes a column by itself, unless `include_paths` leaves it out.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Which element is one row: `order`, `invoice`, `reading`? Say it in one sentence.
- What identifies the element, and what tells its children apart?
- Does a new document hold everything, or only changes?

## Step 4. Load bronze

- First one flow for the element, without a key.
- A document that is cut short does not load. `flow_status` gives the reason: the sender must send it again.

## Step 5. Know the rows

A child that repeats is no table yet. Its columns hold a JSON list (`["A","B"]`) where there are several, and the plain value where there is one. So a quantity may come as STRING. Ask bronze, with `prepare_query` and `run_query`, one question at a time:

| Question | What to select |
|---|---|
| Which children repeat? | `holds` said it in step 2, for the files that were read. For any other STRING column: the number of values that begin with `[` |
| How many are there? | the largest `json_array_length` of those values alone. It fails on plain text |
| What tells them apart? | the value of the attribute or element that numbers them, for one parent |

Then make **one more flow over the same files for each child that repeats** and that somebody needs. Call `scaffold_flow` with a new `into` and the configuration in `options`, and put its flow in the same file:

- `explode_paths` names the child, from the row on: `["/lines/line"]`. `include_paths` names the values to take, with the id of the parent: `["/@id", "/lines/line/@no", "/lines/line/sku"]`.
- A parent without such children gives no row here.
- Numbers that came as STRING in the first flow have a number type here. If they have not, the path leads to no repeating child.

## Step 6. Silver

- XML holds only text. A flow gives a column the type its values read as, so declare every date, amount and code.
- The key of a child holds the parent's id **and** what tells the children apart. With the parent's id alone, the lines of one order overwrite each other.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The rows of the element's table against the number of elements the sender says a document holds.
- The children of one parent, one by one, against what the user knows of it.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_XML_FILES`, `PATTERN_FILES_TO_TABLE`, `xml`.
