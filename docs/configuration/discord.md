# Configuring Discord

Janus connects to Discord as a bot and watches configured channels. This is the
**outward, untrusted face** of the bridge: Janus assumes anyone it talks to may
be anonymous or unverified.

---

## Bot setup

1. Create a Discord application and bot, and obtain a **bot token**.
2. Provide the token to Janus via **environment variable or secret store** —
   never in a committed config file.
3. Invite the bot to your server with the **minimum permissions** it needs.

### Minimum permissions

Janus should be granted only what a read-and-reply relay requires, typically:

- View the target channels
- Read message history in those channels
- Send messages in those channels

Janus does **not** need — and should not be granted — server-management
permissions (managing roles, channels, bans, etc.). A public-facing relay with
broad server permissions is an unnecessary risk. Grant the least that works.

---

## Listening

Janus responds when **addressed** — it does not read and comment on everything.

Configure which channels it watches:

```
discord:
  token:            <from environment / secret>
  listen_channels:  [ <channel ids> ]
```

Within watched channels, Janus responds to:

- messages that **mention** it, and/or
- messages in channels explicitly designated as always-listen (optional).

Janus does not post unprompted. See the "listen and interact" principle in
[`../architecture/overview.md`](../architecture/overview.md).

---

## The sender handle

Every Discord message carries a **stable, unique identifier** for its author.
Janus captures this and forwards it to the backend as an **opaque token**.

Important:

- Janus treats the handle as meaningless to itself — just a token to pass along.
- What the handle *means* (whether it maps to a known user, what that user may
  access) is resolved **entirely inside the backend**, never by Janus.
- This keeps Janus blind to identity: it forwards a token, the backend does the
  rest.

If the backend supports associating Discord handles with known users, that
association is established and stored **on the backend side**, through the
backend's own trusted enrollment — not by Janus. Janus never builds or holds
such a mapping.

---

## Permissions and access (Discord side)

Janus can restrict who and where it responds using Discord-native controls:

```
discord:
  listen_channels:  [ <channel ids> ]
  allow:
    users:          [ ... ]   # optional allowlist
    roles:          [ ... ]   # optional allowlist
  block:
    users:          [ ... ]   # optional blocklist
```

These are **coarse, front-door filters** — useful for keeping Janus quiet in the
wrong places or muting bad actors. They are **not** the real access-control
mechanism. Genuine authorization (what a given user may actually access through
the backend) is the backend's responsibility, resolved from the forwarded
handle.

Think of the Discord-side controls as "where and to whom Janus will bother
replying," and the backend as "what any given reply is actually allowed to
contain."

---

## Direct messages

If enabled, Janus may respond to direct messages. The same rules apply:

- incoming DM content is untrusted,
- the sender handle is forwarded as an opaque token,
- the backend resolves identity and access.

DMs are useful for private interactions, but change nothing about the trust
model: Janus stays blind, the backend stays in charge.

---

## Presentation

How Janus *sounds* in Discord — its persona and tone — is covered separately in
[`persona.md`](persona.md). By default Janus presents a fixed, friendly,
business-casual persona and maintains it regardless of how it is spoken to.
