# Janus — Architecture Overview

Janus is a **bridge**: a small service that sits between a Discord community and
a Model Context Protocol (MCP) backend. Its design goal is to be maximally
useful as a relay while being minimally trusted and minimally capable on its
own.

This document describes the component boundaries and the reasoning behind them.
It is intentionally backend-agnostic — Janus does not know or care what backend
sits behind it, only that the backend speaks MCP.

---

## The two faces

Janus has exactly two interfaces, and they are deliberately isolated from one
another:

### Face 1 — Discord (outward)

- Connects to Discord as a bot.
- Watches a configured set of channels.
- Receives messages directed at it (mentions, or messages in watched channels).
- Delivers responses back into the channel or via direct message.
- Presents a fixed, friendly persona (see `configuration/persona.md`).

The Discord face treats all incoming content as **untrusted input**. Anyone in a
Discord server may be anonymous or unverified. Janus never assumes the Discord
side is trustworthy.

### Face 2 — MCP backend (inward)

- Connects to one or more configured MCP backends over a **scoped connection**.
- Forwards requests and receives responses.
- Holds only the narrow capability the backend chooses to expose to it.

The backend face is where the actual intelligence lives. Janus asks; the
backend answers. Janus never performs the reasoning itself.

### The blindness between faces

The two faces do not share state or visibility. The Discord face cannot inspect
the backend's internals; the backend face is never directly exposed to the
Discord crowd. Information crosses only as explicit, structured requests and
responses — never as shared memory.

This is the core property that makes Janus safe to expose: **owning the
Discord-facing surface reveals nothing about the backend beyond what the backend
deliberately returns in a response.**

---

## What Janus holds vs. what the backend holds

| Concern | Janus | Backend |
|---|---|---|
| Message transport | ✅ | — |
| Fixed persona / tone | ✅ | — |
| Channel routing config | ✅ | — |
| Load/degradation policy | ✅ (applies) | ✅ (may set) |
| Reasoning / answers | — | ✅ |
| Knowledge / memory | — | ✅ |
| User identity resolution | — | ✅ |
| Access control decisions | — | ✅ |
| Any privileged capability | — | ✅ |

The rule of thumb: **Janus carries; the backend decides.** If a concern involves
state, identity, trust, or intelligence, it belongs to the backend, not Janus.

---

## Request lifecycle

```
1. A Discord user sends a message in a watched channel (or mentions Janus).
2. Janus captures the message and the sender's Discord user identifier.
3. Janus forwards a structured request to the configured MCP backend:
      { sender_handle, message, channel_context }
4. The backend processes the request however it chooses and returns a
   finished, flattened response.
5. Janus delivers that response back to Discord, in-persona.
6. Janus retains nothing. The interaction is complete.
```

Note that Janus forwards the **Discord user identifier** (a stable, opaque
handle Discord provides on every message). What that handle *means* — whether it
maps to a known user, what that user may access — is entirely the backend's
business. Janus treats it as an opaque token.

---

## Why "listen and interact" (not autonomous)

Janus responds only when addressed. It does not:

- post messages on its own initiative,
- run background loops that watch and comment on all activity,
- decide who to message and when.

This is a deliberate simplification. A reactive request/response model:

- keeps Janus stateless and cheap,
- avoids Janus making autonomous decisions about *who* receives *what* and
  *when* (those decisions, if they happen at all, belong to the backend),
- makes behavior predictable and auditable.

If a use case requires proactive behavior, that logic belongs behind the
backend, which can decide — with full context — whether and how to act.

---

## Why stateless and CPU-bound

Janus's work is **I/O-bound**: receive a Discord event, call a backend, return a
reply. This waits on the network far more than it computes. As a result:

- Janus runs comfortably on modest CPU-only resources.
- Concurrency is bounded by the *backend's* capacity to answer, not by Janus.
- Janus can apply a simple concurrency cap and queue, degrading response
  richness under load rather than failing.

The expensive work — reasoning, synthesis, model inference — happens in the
backend, where it can be resourced appropriately. Janus stays light.

---

## Extensibility

Janus is designed so that:

- **The backend is pluggable.** Any MCP-compatible backend can sit behind it via
  a backend adapter. The reference/primary backend is configured, but the bridge
  itself is not tied to any one implementation.
- **Multiple backends** may be configured, with routing rules deciding which
  backend handles which channel or request type.

Because Janus is defined by a narrow interface rather than deep integration, it
remains a standalone product that *connects to* a backend rather than being
*part of* one.
