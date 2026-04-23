# Core Commands Reference

`aim-google` acts as a unified gateway to nearly every major Google Workspace API. 

## General Usage

The CLI follows a standard `aim-google <service> <command> [flags]` structure.

```bash
aim-google gmail search "is:unread"
aim-google drive ls --query "modifiedTime > '2025-01-01T12:00:00'"
aim-google calendar events list
```

## Global Flags

- `--account="you@gmail.com"`: Specify which authorized account to use for the request.
- `--agent`: Compress JSON output to save LLM tokens and strip unnecessary metadata.
- `--json`: Output standard, indented JSON.
- `--plain`: Output stable, parseable text (TSV format, no colors).
- `--dry-run`: Do not execute destructive changes; print intended actions.
- `--force`: Skip user confirmations for destructive commands (useful for automated agents).

## Supported Services

- `gmail` (mail, email)
- `drive` (drv)
- `calendar` (cal)
- `docs` (doc)
- `sheets` (sheet)
- `slides` (slide)
- `chat`
- `classroom` (class)
- `contacts` (contact)
- `people` (person)
- `tasks` (task)
- `keep` (Workspace only)
- `forms` (form)
- `appscript` (script, apps-script)
- `admin` (Google Workspace Directory API)
- `groups` (Cloud Identity API)

To see the exact flags and subcommands available for any service, use the `--help` flag:

```bash
aim-google docs export --help
```