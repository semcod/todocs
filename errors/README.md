# Error Catalog — semcod/todocs

Consumer error catalog required by `wellmanifest/logs` for `semcod/todocs`.

## Operational Error Surface

`semcod/todocs` exposes CLI commands (`todocs/cli/commands.py`) and utility helpers (`todocs/utils/`). Runtime and validation failures surface through standard Python exceptions and non-zero exit codes (`SystemExit(1)`) rather than custom structured error codes.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `semcod/todocs` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
