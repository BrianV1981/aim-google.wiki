# Welcome to the aim-google Wiki

**`aim-google`** is a high-performance, strictly sovereign Go CLI designed to act as the primary Google Workspace gateway for the **A.I.M. Swarm OS**.

Unlike consumer-facing applications, `aim-google` is intentionally architected to remain in Google's "Testing" mode. We refuse to provide a global, verified OAuth Client ID. **True data sovereignty means owning your own gateway.** 

By forcing users to provision their own private credentials, `aim-google` guarantees that no third-party developer can ever revoke your Swarm's access or passively read your data.

## Key Capabilities

This single, statically compiled binary seamlessly orchestrates:
- **Communication:** Gmail API, Google Chat API, Google Contacts (People API)
- **Scheduling:** Google Calendar API, Google Tasks API
- **Documents & Storage:** Google Drive API, Google Docs API, Google Sheets API, Google Slides API, Google Keep API
- **Administration:** Google Classroom API, Cloud Identity API (Groups), Google Workspace Admin (Directory API)

## Why a CLI?

While the broader A.I.M. Swarm ecosystem relies on Python-based agents and orchestration, interfacing with Google Workspace requires raw speed, flawless concurrency, and strict type safety. 

`aim-google` is built in **Go (Golang)**. It compiles down to a single binary (`~/.local/bin/aim-google`) that can ingest massive JSON payloads from Google APIs exponentially faster than a Python script, transforming them into compressed, LLM-friendly outputs before handing them back to the Swarm.

---

## Navigating the Wiki

- **[Authentication Guide](Authentication-Guide.md)**: How to generate and import your sovereign Google Cloud credentials.
- **[Swarm Integration (Agent Mode)](Swarm-Integration.md)**: How to utilize the `--agent` flag to conserve LLM token context.
- **[Core Commands](Core-Commands.md)**: A high-level overview of the capabilities unlocked by this CLI.