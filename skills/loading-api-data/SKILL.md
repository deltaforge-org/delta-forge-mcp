---
name: loading-api-data
description: "Loads a REST or other HTTP API into bronze and silver Delta tables with the DeltaForge MCP tools: finding or making the connection and the endpoint, and what to read from each tool's answer about pages, changes since the last run, lists inside records and deleted records. Use when the source is a web service that answers with JSON or XML, such as a CRM, a shop or a public data service."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading data from an API

Follow the steps of `building-pipelines`. This skill says what to look for in the answers when the source is an API.

**Fetching and loading are two steps.** `INVOKE API ENDPOINT` asks the API and keeps its pages in a zone, as they were sent. A `FLOW` loads those pages. A flow alone never calls the API, and a table can be built again without asking the API again.

## Step 2. Know the source

**`browse_apis`** with nothing, then with `connection`:

| In the answer | Do |
|---|---|
| the endpoint is there | go to `scaffold_flow`. `last_run_status` and `last_run_finished_at` say whether it is fetched already |
| its `settings` | hold them against the API's documentation. One left out has its default: no `pagination`, 50 `max_pages`, no watermark, 10 requests a second |
| only the connection | look up the API, then make the endpoint |
| neither | look up the API, then make the connection and the endpoint |

**Look up** in the API's own documentation, before you make anything. No tool knows it: ask the user where it is.

| Look up | It decides |
|---|---|
| how callers sign in | `auth_mode` of the connection: `PATTERN_API_AUTHENTICATION` |
| how pages follow each other, and how the last one is told | `pagination` of the endpoint: `PATTERN_API_PAGINATION` |
| where the list of records is in an answer | `records_path` |
| whether it can answer only what changed since a time, and tells what was deleted | the `watermark_` options: `PATTERN_API_INCREMENTAL`, and the first question of step 3 |
| whether one request gives all, or one per site, day or id | the `iterate` options: `PATTERN_API_FAN_OUT` |
| how many calls it allows | `rate_limit_rps`: `PATTERN_API_RESILIENCE` |

**Make what is missing.** First confirm the zone for the pages and the names (step 3).

- A connection with a sign-in: the user writes the address, the `auth_mode` and the secret in a file, and `connect_api` takes the file's path, a `name` and the `storage_zone`. Never ask for the secret, and never open the file. If the MCP server runs on another computer, the user makes the connection in the console.
- A connection without a sign-in, and every endpoint: `get_doc` on `CREATE_CONNECTION` or `CREATE_API_ENDPOINT`, then `run_pipeline_file` with that statement. An endpoint's name is the zone, the connection and a name of its own.

**`scaffold_flow`** with `endpoint`, `pages` and `into`. It sends real requests with the stored secret, so it also tries the sign-in. Error 401: the secret or the `auth_mode` is wrong. Error 403: the sign-in works, but has no right to this data. Hold the answer against this list:

| In the answer | It means | Do |
|---|---|---|
| `columns_from` counts as many rows as pages | a row is a page, not a record | set `records_path` |
| `evidence`: the answer names a next page, and no pagination is set | only the first page would be fetched | set `pagination` |
| `evidence`: more pages are most likely there | `max_pages` would end a run before the last page | raise `max_pages` |
| `evidence`: the API refused after some pages | a wrong page parameter, or too many calls | check both in the API's documentation |
| `evidence`: no watermark is set | each run asks for everything | right for a small API. Otherwise ask, step 3 |
| the column that identifies a record has `missing` values | the rows are not all records | check `records_path` |
| a column that `holds` "a JSON list" | a record has a list of records inside it | a table of its own, step 6. Ask the user which lists they need |

An endpoint is corrected with `ALTER API ENDPOINT` through `run_pipeline_file`. To create it again under the same name changes nothing. Then call `scaffold_flow` again.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Everything each time, or only what changed? Propose everything when it is small: it is simpler, and it shows what is gone.
- How far back should the first run begin?
- Can a record be published long after its time? Then a watermark passes it by.
- Is there personal data to protect before the pages are kept? It must be set before the first `INVOKE`: `PATTERN_API_PROTECT_LANDING`.

## Step 4. Load bronze

1. `run_pipeline_file` with the `INVOKE` alone, once the user agrees that the API is asked.
2. Read `note` in its answer. It is empty when the API gave its last page. When `max_pages` ended the run, it says that more pages are most likely there: raise `max_pages` and fetch again, with `FULL REFRESH` if the endpoint has a watermark.
3. `flow_plan`, then `run_pipeline_file` with the flow alone, so the API is not asked twice. Before the first `INVOKE` a plan finds no pages. The file you save has the `INVOKE` first, then the flows.
4. Leave out `KEYS`: bronze keeps every record as it was sent. If the flow is refused because two runs cannot be told apart, the message says what to write.

## Step 5. Know the rows

| Question | What to select |
|---|---|
| Is a row one record? | the rows, and the distinct values of the column that identifies a record |
| Is the newest record there? | the greatest change time, next to today's date. Paging that stops early looks like a quiet day |
| How late do records come? | the longest time between when it happened and when it was published, if the record has both |

## Step 6. Silver

- The key, and in `DATASET_COLUMN` the field that says when a record changed: its newest version wins, also when an older one comes in a later run. A record without such a field: `df_dataset`, as in `PATTERN_BRONZE_SILVER_GOLD`.
- A list is a table of its own: a second flow over the same endpoint. Never unfold two lists in one flow. See `loading-json-files`.
- Late records: a window that reaches back further than the longest delay.
- Deleted records: when the API sends them with a flag, `DELETE_WHEN` reads it: `PATTERN_CHANGE_FEED`. Otherwise they are simply missing from an answer with only changes, and are found by fetching everything now and then: `PATTERN_DELETES`.

## Step 7. Prove it

- The number of records against the total the API gives. No tool has it: ask the user for it.
- The second run asks the API again, and silver still reports no changed rows.
- After an error, run it again. Never move the starting point by hand: the records in between are then never fetched.

Pages: `PATTERN_API_TO_TABLE`, `PATTERN_API_AUTHENTICATION`, `PATTERN_API_PAGINATION`, `PATTERN_API_INCREMENTAL`, `PATTERN_API_FAN_OUT`, `PATTERN_API_PROTECT_LANDING`, `PATTERN_API_RESILIENCE`, `PATTERN_JSON_NESTED`, `PATTERN_CHANGE_FEED`, `PATTERN_DELETES`.
