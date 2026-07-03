# Janus — Security Model

Janus is designed to be **safe to expose to an untrusted crowd**. It connects a
public Discord community to an MCP backend, and it assumes the Discord side is
hostile: anonymous users, bad actors, and deliberate manipulation attempts are
all expected.

The security model rests on a single idea:

> **Make the most exposed component the least capable, the least trusted, and
> the least informed — so that compromising it is loud, low-value, and
> dead-ends.**

Janus is defined by what it *cannot* do. Each limitation below is a security
property.

---

## 1. Blind by design (the two faces)

Janus has two isolated faces: one toward Discord, one toward the backend. They
**do not share visibility.**

- The Discord face cannot inspect the backend's internals.
- The backend face is never directly exposed to the crowd.
- Information crosses only as explicit request/response — never as shared state.

**Consequence:** owning the Discord-facing surface reveals nothing about the
backend beyond what the backend deliberately returns in a response.

---

## 2. No privileged credentials

Janus holds only a **narrow, scoped connection** to its backend. It does not
hold broad or privileged backend capabilities.

- Expensive or sensitive backend operations are simply **not reachable** by
  Janus — not because a policy denies them, but because Janus was never given
  the means to invoke them.
- **Absence of capability beats permission-to-deny.** A policy can be
  misconfigured; a capability that was never granted cannot be talked around.

**Consequence:** a fully compromised Janus can only reach for the small, scoped
connection it was handed. The blast radius is bounded by how little it holds.

---

## 3. Scoped interface (the menu is the sandbox)

Janus is exposed to only a **minimal set of backend operations** — the few it
needs to relay a request and return a response. It is not shown, and cannot
reach, the backend's full capability surface.

**Consequence:** even a jailbroken Janus, trying its hardest, can only invoke the
handful of scoped operations it was presented. It cannot escalate to operations
it was never shown.

---

## 4. Opaque output

Janus relays **finished, flattened responses** from the backend. It does not
expose the backend's internal reasoning, tool usage, or mechanics.

- The crowd sees a **conclusion**, never the machinery that produced it.
- Exposed internal traces would be reconnaissance — a map of the backend's
  workings. Flattening the output closes that channel.

**Consequence:** Janus is opaque by output as well as blind by input. Observers
learn the backend's answers, not its architecture.

---

## 5. Stateless; owns no self

Janus keeps **no durable memory** and holds **no identity of its own**. All
state, knowledge, and identity live in the backend.

Critically, Janus is **read-only with respect to the backend's "self."** Nothing
that flows in from the untrusted Discord side may shape the backend's
personality, learning, memory, or user models *through Janus*:

- Untrusted input may be **consumed** (a user can ask a question and get an
  answer, or submit content the backend may choose to treat as an untrusted
  candidate).
- Untrusted input may **never author** the backend's identity, lessons, or
  persistent behavior through Janus.

Any decision to *learn from* or *act on* untrusted input is made **behind the
backend**, in a trusted context, subject to the backend's own review — never at
the Janus boundary.

**Consequence:** the worst a hostile crowd can do through Janus is ask annoying
questions and submit content that lands, at most, in an untrusted holding area
the backend may later reject. They cannot reach in and change what the backend
*is*.

---

## 6. Error and failure hygiene

Janus should never leak the backend's internals through **error messages** or
**failure patterns**:

- Backend errors must be surfaced to Discord as **generic, sanitized** messages,
  never raw internal errors. (A raw error can reveal internal structure,
  access rules, or capabilities.)
- Failures should be **uniform** — the *pattern* of what Janus refuses should
  not map out the backend's boundaries.

**Consequence:** probing Janus with malformed or unauthorized requests yields
generic responses, not a blueprint.

---

## 7. Graceful degradation (availability)

Under load, Janus **degrades response richness** rather than dropping requests,
and applies a concurrency cap so it cannot overwhelm the backend.

This is an availability property, but it is also a stability one: a public relay
must not become a lever for exhausting the backend. Janus paces and simplifies
rather than amplifying load.

---

## The privilege gradient

```
   MOST EXPOSED ──────────────────────────────────────▶ LEAST EXPOSED
   LEAST TRUSTED                                         MOST TRUSTED
   LEAST PRIVILEGED                                      MOST PRIVILEGED

     DISCORD  ───────────▶   JANUS   ───────────▶   MCP BACKEND
     (crowd)                 (gate)                 (mind)

     anonymous               no creds               all credentials
     unverified              no memory              all knowledge
     untrusted               no logic               all identity
                             blind                  all decisions
```

Janus sits at the exposed edge precisely *because* it is impoverished. Its lack
of capability is the point: there is little to steal and nothing privileged to
abuse.

---

## Threat summary

| Threat | Mitigation |
|---|---|
| Exfiltration of backend internals | Blind faces; opaque output; sanitized errors |
| Abuse of backend capabilities | No privileged creds; scoped interface |
| Manipulating what the backend *is* | Read-only-to-self; untrusted input never authors identity |
| Reconnaissance of architecture | Flattened responses; uniform failures |
| Tone/behavior manipulation | Fixed persona; tone-independence; de-escalation |
| Resource exhaustion | Concurrency cap; graceful degradation |
| Identity spoofing / impersonation | Identity resolved in backend, not Janus; handles treated as opaque |

---

## What Janus assumes of the backend

Janus's safety depends on the backend upholding its half:

- The backend **resolves identity and access** from the forwarded opaque handle.
- The backend **renders safe, finished, flattened responses** (no internal leaks
  in the output it hands Janus).
- The backend **decides what, if anything, to learn** from untrusted input, in
  its own trusted context.

Janus carries; the backend decides. The bridge is only as safe as this division
of labor is respected — which is why Janus is built to make crossing it
difficult and low-value in the first place.
