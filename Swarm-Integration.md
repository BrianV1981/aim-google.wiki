# Swarm Integration & Resilience

The `aim-google` CLI is not just a human-friendly tool; it is explicitly engineered to serve as the highly resilient "Hands" of an autonomous A.I.M. Swarm agent.

## The Bundled `.skill` File

This repository comes pre-packaged with a native `aim-google.skill` file designed for the Gemini CLI framework. This `.skill` file acts as the "Instruction Manual" for an AI agent, explicitly teaching it how to utilize the Go binary, execute the `--agent` flag, and handle errors.

To install this skill globally or locally so your agents can interface with Google Workspace natively:

```bash
gemini skills install agent-skill/aim-google.skill --scope workspace
```
*(Remember to execute `/skills reload` in any active agent chats to activate it).*

---

## Token Efficiency: The `--agent` Flag

LLM context windows are expensive and finite. When an A.I.M. agent asks for a list of emails or drive files, traditional CLIs format the JSON with beautiful indentation, whitespace, and verbose metadata (like `nextPageToken` and deeply nested envelope structures).

For a machine, this is wasted context.

Whenever an A.I.M. agent executes a command, it is instructed to append the `--agent` flag:

```bash
aim-google gmail search "is:unread" --agent
```

This triggers a specialized formatter inside the Go codebase that:
1. Strips all indentation and whitespace (`json.Marshal` vs `json.MarshalIndent`).
2. Removes verbose envelope metadata.
3. Compresses the output into a single, dense string.

This mathematically halves the token footprint required to parse Google API responses, allowing the Swarm to process twice as much data per prompt.

## Exponential Backoff & Circuit Breakers

Autonomous Swarms operate at machine speed. If an agent rapidly iterates over 500 Google Drive documents, it will inevitably hit Google Workspace API rate limits (HTTP 429: Too Many Requests) or temporary server faults (HTTP 503: Service Unavailable).

If the CLI simply crashed on these errors, the entire Swarm orchestration would halt.

`aim-google` implements a custom, highly aggressive `http.RoundTripper` transport layer:
- **429 Too Many Requests**: Intercepts the error, respects the `Retry-After` header if present, and falls back to an exponential backoff sequence with randomized jitter. It will autonomously retry up to **7 times** before failing.
- **503 Service Unavailable**: Delays execution and retries up to 3 times to ride out temporary Google outages.

## The Execution Black Box

When deploying autonomous agents, silent failures are the enemy. 

`aim-google` wraps every single execution in a structured telemetry logger. Regardless of whether a command succeeds or panics, the CLI appends a JSON record to a local flight recorder:

`~/.config/aim-google/execution.log`

This allows human operators to audit exactly what arguments an agent passed, how long the command took, and what exit code it produced, ensuring complete transparency over Swarm operations.