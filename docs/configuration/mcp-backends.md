# Configuring MCP Backends

Janus is a bridge to one or more **Model Context Protocol (MCP)** backends. The
backend is where all intelligence, knowledge, identity, and access control live.
Janus only forwards requests to it and returns its responses.

Janus is **backend-agnostic**: any MCP-compatible backend can sit behind it.

---

## The backend relationship

```
   JANUS  ──── scoped MCP connection ────▶  MCP BACKEND
   (relay)                                  (decides everything)
```

Janus asks; the backend answers. Specifically:

- Janus forwards a structured request containing the user's message, the
  sender's opaque Discord handle, and minimal channel context.
- The backend does whatever it chooses with that request and returns a
  **finished, flattened response**.
- Janus delivers that response back to Discord.

Janus does not reason, look anything up, or make decisions about a request. It
is a courier.

---

## Scoped connection (least privilege)

Janus should be given the **smallest possible connection** to its backend:

- Janus holds only the narrow capability the backend chooses to expose to it.
- Janus should **not** be handed broad or privileged backend capabilities.
- If the backend supports scoped/role-limited access, Janus should connect with
  the most limited role appropriate for a public-facing relay.

This is central to the Janus security model: because Janus faces an untrusted
crowd, its connection to the backend must be assumed to be a potential target.
The less that connection can do, the less a compromise is worth. See
[`../security/model.md`](../security/model.md).

---

## Single backend

The simplest setup: one backend handles everything.

```
backends:
  - name:      primary
    type:      mcp
    endpoint:  <how to reach it>
    # auth via environment / secret, if required

routing:
  default:     primary
```

All messages from all watched channels go to `primary`.

---

## Multiple backends

Janus can front several backends and route between them. Each connection is
**independently scoped and isolated** — Janus never mixes context between
backends.

```
backends:
  - name:      primary
    type:      mcp
    endpoint:  <...>
  - name:      specialized
    type:      mcp
    endpoint:  <...>

routing:
  default:     primary
  rules:
    - channels: [ <channel ids> ]
      backend:  specialized
```

Use cases for multiple backends:

- A general backend for most channels, a specialized one for a specific topic.
- Separating a public backend from a more capable internal one, so that only
  designated channels reach the more capable backend.

Whatever the arrangement, Janus keeps the connections separate. A request routed
to one backend carries nothing from another.

---

## What the backend is responsible for

Everything that matters. Janus deliberately offloads all of this to the backend:

| Responsibility | Owner |
|---|---|
| Interpreting the request | backend |
| Resolving who the sender is | backend |
| Deciding what the sender may access | backend |
| Reasoning / generating the answer | backend |
| Holding knowledge and state | backend |
| Rendering a safe, finished response | backend |

Janus assumes the backend handles identity, access control, and output safety.
Janus's job is only to carry messages and present the result in-persona.

---

## Response expectations

Janus expects the backend to return responses that are:

- **Finished** — ready to show a user as-is.
- **Flattened** — plain content, with no exposed internal reasoning, tool
  traces, or metadata. (Janus relays what it's given; a backend that leaks its
  internals in the response would leak them to Discord.)
- **Self-contained** — Janus adds only persona presentation, not content.

The contract is simple: the backend decides *what* to say and ensures it's safe
to say; Janus decides only *how* to say it (tone/persona) and delivers it.
