# 0005: Self-contained stack with Postgres, Python and Docker

Date: 2026-12-28 · Status: Proposed

Supersedes the hosting and provider choices in [ADR 0003](0003-willow-ai-backend.md) (Netlify Function, OpenAI). Removes the Google Fonts dependency that [ADR 0004](0004-voxel-art-direction-and-generated-graphics.md) added.

## Context

Willow Bend runs on four cloud services: Firebase for sign-in and data, a Netlify Function for Willow, EmailJS for the contact form and OpenAI for the model. The page also loads Google Fonts and a Google Maps embed, and Willow can report to an optional telemetry sink. With the network off, almost nothing works.

The rebuild turns Willow into a supervisor of agents that work through typed tools. That needs things the current stack doesn't give: database roles that can deny an agent write access, append-only history, a place to keep proposals and traces, and a way to run the same agents on a local model.

Lawrence decided on 2026-12-26 to replace Firebase, Netlify Functions and EmailJS with Postgres, a Python agent runtime and API, and Docker, and to keep the React front end. The model is chosen by config: local or frontier.

The target machine is one laptop: an i5-1235U, 15.7 GB of RAM, no dedicated GPU, Docker Desktop on WSL2 with a 12 GB cap.

## Decision

We will run the whole app from one Docker Compose file with five containers:

1. `web`: nginx serving the built React app and proxying `/api`.
2. `api`: a Python 3.13 FastAPI service for auth, domain routes, the approval service and metrics. It connects to Postgres as `wb_app`.
3. `agents`: a Python 3.13 worker that runs the agent loop, the MCP tools and the model adapters. It connects as `wb_agent`, a role with no write access to domain tables (ADR 0006).
4. `db`: Postgres 17, holding app data, proposals, the audit log and agent traces.
5. `model`: llama.cpp `llama-server` with one GGUF model, started only in local mode.

We will put one model interface in front of two adapters: Claude through the `anthropic` Python SDK, and `llama-server` over HTTP. `WB_MODEL_MODE` picks one. Agents don't know which is active.

We will write the agent loop ourselves, as one small module, and not use Claude Agent SDK. Anthropic's docs state that routing Claude Code to non-Claude models through a gateway is not supported (code.claude.com/docs/en/llm-gateway, read 2026-12-28), and the SDK runs on the Claude Code CLI.

We will sign users in with email and password, Argon2id hashes and server-side sessions. Google sign-in and emailed password resets go. A staff member issues a one-time reset code.

We will store contact form entries in Postgres, and write OpenTelemetry spans to Postgres from inside the `agents` process.

We will remove Google Fonts, the Google Maps embed and the Heimdall reporter.

We will remove each cloud dependency only after its replacement passes the same tests.

The local model is not named here. It is chosen from measurements on the target machine and recorded in the spec.

## Alternatives considered

- **Stay on Firebase and add agents in Netlify Functions.** Least work. Rejected because it can't run offline, Firestore rules can't express "this caller may only insert proposals" as cleanly as a database role, and functions have no place for a local model. Revisit never; it contradicts the goal.
- **SQLite in place of Postgres.** One file, no container. Rejected because it has no roles or row-level security, and those carry the approval and isolation guarantees. Revisit if the app ever has to ship as a single binary.
- **A Node backend, keeping one language.** The front end is already TypeScript. Rejected because Lawrence chose Python for the agent runtime, and the model and tool libraries we need are first-class there. Revisit if the Python side stays under a few hundred lines.
- **One Python container for API and agents.** Less memory and no internal hop. Rejected because the agent code would share a process with the credential that can write domain data. Revisit if memory on the target machine forces it; the database roles would still hold.
- **Claude Agent SDK as the harness.** It was the preferred default. Rejected for the unsupported-gateway reason above, and because it would bring shell and file tools into a clinic app. Two harnesses, one per model, would make the model comparison measure the harness too. Revisit if Anthropic documents support for non-Claude endpoints.
- **Ollama for the local model.** Easier model management. Rejected because `llama-server` is the stated default, ships an official image, and adds no second daemon. Revisit if model switching becomes a demo feature.

## Consequences

- The app starts with one command and runs with the network off, once the images and the model file are on the machine.
- The live Netlify site can't host this stack. Work merges into `menokog-agent/agentic-base`, and `main` stays as it is until Lawrence decides what the live site becomes.
- We now own things Firebase did for us: password storage, sessions, rate limits, backups and access rules. Each gets tests, and the access rules are rewritten from `firestore.rules.example` as an access matrix.
- Live updates become a 15-second poll. That is slower than Firestore's subscription and fine for a clinic demo.
- Memory is tight. Postgres, two Python services and a 2 to 3 GB model share a 12 GB WSL cap with whatever else runs. One model is loaded and agents run one at a time.
- Local runs are slow, likely a minute or more a turn on this CPU, so chat turns are asynchronous. That number is an estimate until measured.
- Two languages mean two toolchains in CI: Node for the front end, Python for the server.
- Frontier mode sends chat turns and tool results to Anthropic's API. The spec lists exactly what leaves the machine.
- Undoing this is expensive once Firebase code is removed. The integration branch keeps the old stack intact on `main` until then.

## Related

- ADR 0003: its hosting and provider choices are superseded; its guardrails stand.
- ADR 0006: supervised agent writes, which depends on the two database roles.
- ADR 0007: HORTUS, which removes the webfonts.
