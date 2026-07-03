# Getting Started with Janus

Janus connects a Discord community to one or more MCP backends. This guide
covers the minimum configuration to get the bridge running.

> Janus is a relay. It needs two things: a way to reach **Discord**, and a way
> to reach at least one **MCP backend**. Everything else is optional tuning.

---

## Prerequisites

- A **Discord bot token** (see [`discord.md`](discord.md)).
- At least one reachable **MCP backend** (see [`mcp-backends.md`](mcp-backends.md)).
- A host to run Janus on. Janus is CPU-bound and lightweight; modest resources
  are sufficient. No GPU is required by Janus itself — any heavy work happens in
  the backend.

---

## Configuration overview

Janus is configured with:

1. **Discord settings** — the bot token, and which channels to listen in.
2. **Backend settings** — one or more MCP backends and how to reach them.
3. **Routing** — (optional) which channels map to which backend.
4. **Persona** — (optional) how Janus presents itself. Defaults to a fixed,
   friendly business-casual persona.
5. **Load policy** — (optional) concurrency limits and degradation behavior.

A minimal configuration needs only #1 and #2.

---

## Minimal example (shape only)

The exact format is defined by the implementation; conceptually a minimal
configuration expresses:

```
discord:
  token:            <from environment / secret>
  listen_channels:  [ <channel ids or names> ]

backends:
  - name:           primary
    type:           mcp
    endpoint:       <how to reach the MCP backend>

# optional
routing:
  default:          primary

persona:
  preset:           friendly        # fixed, business-casual default

load:
  max_concurrent:   <n>             # cap in-flight backend requests
  on_overload:      degrade         # degrade richness, do not drop
```

> **Secrets** (the Discord token, any backend auth) should come from the
> environment or a secret store, never be committed to configuration files.

---

## First run checklist

1. Create and configure the Discord bot; invite it to your server with only the
   permissions it needs (read + send in the target channels). See
   [`discord.md`](discord.md).
2. Confirm the MCP backend is reachable and exposes the scoped interface Janus
   will use. See [`mcp-backends.md`](mcp-backends.md).
3. Set the Discord token and any backend credentials via environment/secrets.
4. Point Janus at the channels to watch.
5. Start Janus and send it a message in a watched channel (or mention it).
6. Confirm it relays to the backend and returns a response in-persona.

---

## Operating posture

- Janus **listens and interacts** — it responds when addressed, and does not
  post on its own.
- Janus is **stateless** — restarting it loses nothing important; all state
  lives in the backend.
- Janus **degrades under load** rather than failing — expect simpler/slower
  responses when busy, not dropped requests.

See [`../security/model.md`](../security/model.md) for the security posture and
why Janus is intentionally minimal.
