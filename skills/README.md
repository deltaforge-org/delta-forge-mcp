# Skills for DeltaForge

Skills for AI assistants that build data pipelines with the DeltaForge MCP server. Each one says how a job is done: which
tool to call, in which order, what to take from its answer, and what to ask you before it goes on.

## Install them in your project

Ask your assistant: "Install the DeltaForge skills in this project." It asks which ones you want, and whether to add a
section to `CLAUDE.md` or `AGENTS.md` with your project's zones, names and rules. Your MCP server can do this when
`project_skills` is among its tools.

Two other ways do the same:

- In VS Code, the command **DeltaForge: Install Assistant Skills in This Project**.
- On the command line, in the project's folder: `deltaforge-cli skills add all --project-file`.

What you change in the files stays when they are updated.

To install them by hand, copy the folders to `.claude/skills/` for Claude Code, or to `.agents/skills/` for Codex, Copilot,
Cursor and others. Take `building-pipelines` along with any of them: the others build on it.

## What there is

| Skill | What it does |
|---|---|
| [building-pipelines](building-pipelines/SKILL.md) | Takes a source (files, an API, a database or another lake) to bronze, silver and gold Delta tables |
| [designing-data-lakes](designing-data-lakes/SKILL.md) | Holds the 20 ground rules for a data lake on DeltaForge (what belongs in bronze, silver and gold, what a row and a key are, what is checked, what only the user decides) and names the MCP tool that shows whether a lake keeps each one |
| [handling-source-changes](handling-source-changes/SKILL.md) | Finds out what changed in a source, which tables and reports read it, and how the pipeline must change |
| [loading-api-data](loading-api-data/SKILL.md) | Loads a REST or other HTTP API into bronze and silver Delta tables |
| [loading-csv-files](loading-csv-files/SKILL.md) | Loads CSV, TSV, fixed-width and other delimited text files from a storage folder into bronze and silver Delta tables |
| [loading-database-tables](loading-database-tables/SKILL.md) | Loads tables of SQL Server, PostgreSQL, MySQL or Oracle into bronze and silver Delta tables |
| [loading-edi-documents](loading-edi-documents/SKILL.md) | Loads EDI documents (X12, EDIFACT, TRADACOMS) into bronze, silver and gold Delta tables |
| [loading-excel-workbooks](loading-excel-workbooks/SKILL.md) | Loads Excel workbooks into bronze, silver and gold Delta tables |
| [loading-fhir-resources](loading-fhir-resources/SKILL.md) | Loads FHIR resources from a storage folder into bronze and silver Delta tables |
| [loading-hl7-messages](loading-hl7-messages/SKILL.md) | Loads HL7 v2 messages into bronze, silver and gold Delta tables |
| [loading-json-files](loading-json-files/SKILL.md) | Loads JSON documents and JSON lines (NDJSON) from a storage folder into bronze and silver Delta tables |
| [loading-lake-tables](loading-lake-tables/SKILL.md) | Builds on Delta or Iceberg tables that another team or engine keeps |
| [loading-parquet-files](loading-parquet-files/SKILL.md) | Loads Parquet, Avro and ORC files into bronze, silver and gold Delta tables, and tells when no load is needed |
| [loading-protobuf-files](loading-protobuf-files/SKILL.md) | Loads binary Protobuf files from a storage folder into bronze and silver Delta tables |
| [loading-subsurface-files](loading-subsurface-files/SKILL.md) | Checks subsurface files (LAS, DLIS, SEG-Y, WITSML and other well log, seismic, drilling and reservoir formats) by quality rules and loads those that pass into Delta tables |
| [loading-xml-files](loading-xml-files/SKILL.md) | Loads XML documents from a storage folder into bronze and silver Delta tables |
| [repairing-loads](repairing-loads/SKILL.md) | Finds out why a load failed, held a file or gave wrong numbers, then mends the cause and loads the smallest part again without double rows |
| [setting-up-zones](setting-up-zones/SKILL.md) | Finds the zone that covers a folder of files, or proposes a new one and makes it once the user agrees |

Written for DeltaForge 1.8.0. `skills.json` holds the same texts in one file, for the programs that install them.

Something wrong or missing? [Open an issue](https://github.com/deltaforge-org/delta-forge-mcp/issues).
