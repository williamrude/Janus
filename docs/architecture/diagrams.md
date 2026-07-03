# Janus — Architecture Diagrams

Visual reference for how Janus sits between a Discord community and one or more
MCP backends. Janus is the gate in the middle: two faces, blind between them.

---

## 1. The big picture

```
        ┌───────────────────────┐                         ┌───────────────────────┐
        │                       │                         │                       │
        │   DISCORD COMMUNITY   │                         │     MCP BACKEND(S)    │
        │                       │                         │                       │
        │  • channels           │                         │  • reasoning          │
        │  • members            │                         │  • knowledge / state  │
        │  • messages           │                         │  • identity           │
        │  • (unverified crowd) │                         │  • access control     │
        │                       │                         │                       │
        └───────────┬───────────┘                         └───────────┬───────────┘
                    │                                                  │
                    │  Discord Gateway / API                scoped MCP connection
                    │  (untrusted side)                     (backend decides all)
                    │                                                  │
                    ▼                                                  ▼
        ╔═══════════════════════════════════════════════════════════════════════╗
        ║                                                                       ║
        ║                              J A N U S                                ║
        ║                        ( the blind gate )                            ║
        ║                                                                       ║
        ║      ┌─────────────────┐                   ┌─────────────────┐        ║
        ║      │  OUTWARD FACE   │      relay only    │  INWARD FACE    │        ║
        ║      │  → Discord      │◀ ─ ─ ─ ─ ─ ─ ─ ─ ▶ │  → MCP backend  │        ║
        ║      │                 │   (no shared state) │                 │        ║
        ║      │ • listen        │                    │ • forward req   │        ║
        ║      │ • reply         │                    │ • return resp   │        ║
        ║      │ • fixed persona │                    │ • scoped conn   │        ║
        ║      └─────────────────┘                    └─────────────────┘        ║
        ║                                                                       ║
        ║   holds: transport, persona, routing, load policy                    ║
        ║   holds NOT: knowledge, identity, reasoning, credentials, memory     ║
        ╚═══════════════════════════════════════════════════════════════════════╝

        │◀──────────── untrusted ─────────────▶│◀──────────── trusted ──────────▶│
                                          the wall
```

The two faces never see each other's world. The Discord face cannot look into
the backend; the backend face is never exposed to the crowd. Everything crosses
as explicit request/response — never as shared memory.

---

## 2. Message flow (request → response)

```
   Discord user                Janus                         MCP backend
        │                        │                                │
        │  "hey, question..."    │                                │
        ├───────────────────────▶│                                │
        │                        │  capture message +             │
        │                        │  sender's opaque handle         │
        │                        │                                │
        │                        │   { handle, message, context } │
        │                        ├───────────────────────────────▶│
        │                        │                                │  process
        │                        │                                │  (reason,
        │                        │                                │   look up,
        │                        │                                │   decide)
        │                        │      flattened response         │
        │                        │◀───────────────────────────────┤
        │                        │                                │
        │                        │  apply persona,                │
        │                        │  deliver in-channel             │
        │   friendly answer      │                                │
        │◀───────────────────────┤                                │
        │                        │                                │
        │                        │  ── forget everything ──        │
        │                        │  (Janus retains nothing)        │
```

Janus forwards the sender's **Discord identifier** as an opaque token. What that
token *means* — whether it maps to a known user, what they may access — is
resolved entirely inside the backend. Janus never interprets it.

---

## 3. Multiple MCP backends (routing)

Janus can front more than one MCP backend. Routing rules decide which backend
handles which channel or request.

```
   DISCORD                         JANUS                        MCP BACKENDS
 ┌───────────┐                 ┌──────────┐                  ┌─────────────────┐
 │ #general  │────────────────▶│          │─────────────────▶│  backend A      │
 │ #support  │────────────────▶│  router  │─────────────────▶│  (primary)      │
 └───────────┘                 │          │                  └─────────────────┘
                               │          │
 ┌───────────┐                 │  routes  │                  ┌─────────────────┐
 │ #data     │────────────────▶│  by      │─────────────────▶│  backend B      │
 │ #reports  │────────────────▶│  channel │─────────────────▶│  (specialized)  │
 └───────────┘                 │  / rule  │                  └─────────────────┘
                               └──────────┘
                                    │
                                    ▼
                        each backend is a separate,
                        independently-scoped connection.
                        Janus mixes nothing between them.
```

Each backend connection is independently scoped. Janus keeps them isolated — a
request routed to backend A never carries anything from backend B.

---

## 4. Trust & privilege gradient

```
   MOST EXPOSED                                                LEAST EXPOSED
   LEAST TRUSTED                                               MOST TRUSTED
   LEAST PRIVILEGED                                            MOST PRIVILEGED

   ┌────────────┐        ┌────────────┐        ┌────────────────────────┐
   │  DISCORD   │        │   JANUS    │        │      MCP BACKEND       │
   │  crowd     │───────▶│  the gate  │───────▶│      the mind          │
   │            │        │            │        │                        │
   │ anonymous  │        │ • no creds │        │ • all credentials      │
   │ unverified │        │ • no memory│        │ • all knowledge        │
   │ untrusted  │        │ • no logic │        │ • all identity         │
   │            │        │ • blind    │        │ • all access decisions │
   └────────────┘        └────────────┘        └────────────────────────┘
        input                relay                    intelligence

   Design intent: the most exposed component (Janus) is deliberately the
   least capable. Compromising it yields the least, because it holds the least.
```

Janus is impoverished on purpose. Its lack of capability *is* its security
value: there is very little to steal, and nothing privileged to abuse.

---

## 5. What crosses the wall (and what never does)

```
   DISCORD  ──────────────▶  JANUS  ──────────────▶  BACKEND
   ═══════                   ═════                   ═══════

   crosses inward:
     • the user's message text
     • the sender's opaque Discord handle
     • minimal channel context
                                              ─────────────────────────
   crosses outward:
     • a finished, flattened response         (rendered by the backend;
                                               no internal mechanics,
                                               no tool traces, no reasoning
                                               steps, no metadata)
                                              ─────────────────────────
   NEVER crosses (stays in backend):
     ✗ backend internal reasoning / tool usage
     ✗ knowledge, memory, or state
     ✗ user identity resolution
     ✗ access-control logic
     ✗ any privileged capability
```

The response Janus delivers is **opaque by output**: the crowd sees a
conclusion, never the machinery that produced it.
