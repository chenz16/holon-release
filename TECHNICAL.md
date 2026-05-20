# Holon — Technical Overview

The engineering points behind [Holon](./README.md). For the product pitch, see the [README](./README.md).

---

## Architecture at a glance

- **Local-first, single-tenant.** The Personal edition runs entirely on *your* machine as a desktop app. There is no central Holon server in the loop — your conversations, contacts, and connected data are processed locally. "Multi-user" = run multiple isolated instances, not a shared cloud.
- **Desktop shell:** Tauri (Rust) wrapping a Next.js UI.
- **Agent runtime:** a local Hermes (ACP) runtime hosts your Desk AI + its tools. It runs as a managed sidecar of the app — no external orchestration service.
- **Bring your own key (BYOK):** plug in your own LLM provider (DeepSeek / OpenAI / … or a local model via Ollama). Beta builds may bundle a trial key.

## The model

- **A flat team.** Your desk owns a small, shallow roster of AI staff — no agent owns another agent. Easy to actually run and reason about.
- **Owner-mediated authority.** External work lands in your inbox first; nothing auto-acts on your behalf without you. A real human owner sits on every handoff.
- **Typed handoffs + connections (the "connected to everyone else's" layer).** Desks talk to other desks over typed, accountable handoffs — work is dispatched and returned with provenance, not lost in silent failures.

## Connectors (optional, mostly local)

- **WeChat (read):** reads your own WeChat history **locally** (decrypts the on-device DB via the running client) for digest/triage. Event-triggered, low-frequency — no cloud relay.
- **Telegram:** use a Telegram bot as a **remote terminal** into your own Desk AI — message your desk from your phone; replies come back condensed.
- **Email (Gmail):** read as context + draft replies (drafts only — never auto-sends).
- **Voice → text:** speech-to-text via your cloud key, or fully **on-device** with a local SenseVoice server (privacy mode).

## Privacy posture

- Personal edition: **data stays on your device.** Local model option (Ollama / local STT) means a workflow can run with **nothing leaving the machine**.
- Feedback: only what you explicitly submit via the in-app Feedback button is sent out.

## System requirements

- **Windows** (first target; macOS to follow).
- An LLM API key (or a local model) for the Desk AI.
- Optional: a logged-in WeChat desktop client for the WeChat connector.

## Status

Beta — shipping in the open. Expect rough edges; the in-app **Feedback** button goes straight to the tracker.
