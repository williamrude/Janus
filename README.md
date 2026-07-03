# Janus

*A blind, two-faced bridge between Discord and a Model Context Protocol (MCP) backend.*

Janus is the god of gates, doorways, and thresholds — depicted with two faces
looking in opposite directions. This bridge is named for him because that is
exactly what it is: **one face turned toward Discord, one face turned toward an
MCP backend, and neither face able to see what the other sees.**

Janus lets a chat community interact with an MCP-connected backend through
Discord, while remaining deliberately minimal, low-privilege, and blind by
design. It carries messages. It does not think, and it does not remember.

---

## What Janus is

- A **relay**, not a brain. It receives Discord messages, forwards them to a
  configured MCP backend over a defined interface, and returns the backend's
  response.
- **Backend-agnostic.** Any MCP-compatible backend can sit behind Janus. The
  backend decides what to do with a request; Janus only carries it.
- **Configurable.** You point Janus at (a) a Discord bot token and (b) one or
  more MCP backends. Which channels it listens to, which backend handles what,
  and how it presents itself are all configuration.
- **Minimal by design.** Janus is intended to run as a small, CPU-bound,
  stateless service. It holds no long-term memory of its own.

## What Janus is not

- It is **not** an autonomous agent. It does not initiate conversations,
  post on its own, or run background reasoning loops.
- It does **not** hold backend credentials for expensive operations. It is a
  courier with a narrow, scoped connection to its backend — nothing more.
- It does **not** persist or learn from conversations. Interactions are
  handled and forgotten as far as Janus is concerned.
- It is **not** a place to run privileged or sensitive backend logic. All of
  that lives behind the backend, out of Janus's reach.

---

## Core design principles

Janus is defined as much by what it *cannot* do as by what it can.

| Principle | What it means |
|---|---|
| **Two-faced, blind** | The Discord-facing side and the backend-facing side never share visibility. Each face sees only its own direction. |
| **Listen-and-interact** | Janus responds when spoken to (mention or a watched channel). It does not push unsolicited messages. |
| **Least privilege** | Janus is given the smallest possible connection to its backend. It cannot reach capabilities it was not explicitly handed. |
| **Opaque output** | Janus relays finished responses from the backend. It does not expose the backend's internal reasoning, tool usage, or mechanics. |
| **Stateless courier** | Janus keeps no durable memory. The backend owns all state, identity, and knowledge. |
| **Graceful degradation** | Under load, Janus degrades response richness rather than dropping requests. Availability over verbosity. |

---

## How it works (high level)

```
   Discord community
        │  ▲
        ▼  │         (a message arrives / a reply goes back)
   ┌──────────────────────────────────────────┐
   │  JANUS                                    │
   │   - watches configured channels           │
   │   - relays messages to the MCP backend    │
   │   - returns the backend's flattened reply  │
   │   - applies a fixed, friendly persona      │
   └──────────────────────────────────────────┘
        │  ▲
        ▼  │         (scoped MCP interface only)
   ┌──────────────────────────────────────────┐
   │  MCP BACKEND (any MCP-compatible system)  │
   │   - decides how to answer                  │
   │   - owns all state, identity, and logic    │
   └──────────────────────────────────────────┘
```

Janus is the gate. The backend is the mind behind it. Janus never becomes the
mind, and the mind is never exposed through the gate.

---

## Documentation

- [`docs/architecture/overview.md`](docs/architecture/overview.md) — the bridge model and component boundaries
- [`docs/configuration/getting-started.md`](docs/configuration/getting-started.md) — configuring Discord + MCP backends
- [`docs/configuration/mcp-backends.md`](docs/configuration/mcp-backends.md) — connecting one or more MCP backends
- [`docs/configuration/discord.md`](docs/configuration/discord.md) — Discord bot setup, channels, permissions
- [`docs/configuration/persona.md`](docs/configuration/persona.md) — presentation (friendly by default; the backend has final say)
- [`docs/security/model.md`](docs/security/model.md) — the blind-bridge security posture

---

## Status

Design stage. This repository currently contains the design and documentation
for Janus. Implementation is tracked separately.

## License

TBD.
