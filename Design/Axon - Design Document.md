# Axon — Design Document

**Project:** Yvonta Axon server (https://github.com/Yvonta/axon)
**Status:** Design for review — read, fine-tune, approve step by step before building
**Author of project:** Dirk Jan Buter (Yvonta)
**License:** CC0 1.0
**Companion document:** `yvonta-api-design.md` — the Yvonta API as it really
exists, reverse-engineered from EgoLink. Where this document needs API
details, it cross-references that document instead of duplicating it.

> **Revision 2026-12-12 — Axon as basic as possible.**
> Dirk's correction: API keys, sessions and such are managed by the
> **Yvonta API**, a separate service. A client connecting to Axon delivers
> an API key and a user key; Axon forwards them to the Yvonta API, where
> all clones and other session data are stored. Axon itself holds no
> accounts, no clone database, no session database and no memory storage.

> **Revision 2026-12-12 (later) — updated throughout with the real
> Yvonta API.** Dirk pointed at EgoLink, his Unity client, and confirmed
> the missing facts. The guessed contract from the previous revision is
> removed everywhere, not just patched. What is true now:
>
> - The Yvonta API already exists: a **PHP gateway** under `appapi/v2/`
>   with JSON-RPC 2.0 methods (`register`, `login`, `logout`,
>   `isloggedin`, `balance`, `userstats`, `presona`, remote storage
>   `getcats`/`putcat`/`putdata`/`getdata`) and form endpoints
>   (`llm.php` streaming, `tts.php`, STT, voice cloning, avatar).
>   See `yvonta-api-design.md` §1, §3, §4.
> - Auth is **`Api-Token` header** (the app/developer key) plus
>   **`sessionid` cookie** (the user key). No Bearer tokens.
>   See `yvonta-api-design.md` §2.
> - There is **no session-start endpoint**. Axon assembles its session
>   context from creature resolve + `presona(name, invars)` +
>   `getdata` + `balance` (§5).
> - The API is a **proxy**: Cortex (Whisper/Chatterbox/Ollama) primary,
>   **Grok and ElevenLabs as backup depending on server load**, routing
>   invisible outside the gateway (`yvonta-api-design.md` §5.1). Axon
>   calls the gateway (`llm.php`/`tts.php`/STT) and **never** talks to
>   Grok, ElevenLabs or Cortex directly. **No provider keys in Axon.**
> - **Clone data is added to the API request server-side**: Axon sends
>   `personaName` + `personaVars`/`invars` and conversation messages;
>   the gateway injects personality, memories and voice mapping
>   (`yvonta-api-design.md` §5.2). Axon does not assemble clone prompts.
> - **Credits**: developers buy usage credits; Axon sessions are
>   metered through the same gateway and debit the Api-Token owner's
>   balance (`yvonta-api-design.md` §8). Axon must handle
>   insufficient-credits gracefully (§5.5).
> - Build order per Dirk: **Yvonta API first, then Axon, then Womb,
>   then Aura** (§15).

> **Revision 2026-12-12 (evening) — Dirk's protocol, movement and
> style decisions.** Hello stays exactly as Aura prepared it:
> `BUSPACKAGEMT_HELLO` (type **5**) with packed
> `apikey[128] + creatureid[128]`. **`creatureid` is not a session
> id** and no `sessionid` field is added: it is a token identifying
> the user *within the Api-Token holder's app*; Axon forwards
> `apikey + creatureid` to the Yvonta API to resolve user/clone/
> session context (§5.1, §10). **Bye is new**: type **6**,
> `BUSPACKAGEMT_BYE`, empty payload. Audio is **PCM 16000**
> everywhere (the Yvonta API does not support it yet; implementing
> it is API-side work, §9). Cortex is currently offline, so Axon is
> built and tested with debug logging via `log.h`'s `E(...)` macro
> and a mock gateway while Dirk sets Cortex up in the cloud
> (§5.6, §13). Dirk's C style rules are now stated as the contract
> in §14. New design: Axon **maintains avatar/user state
> authoritatively** inside a reality — position, direction, speed,
> acceleration, animation/player-or-clone state — clients send
> movement intent, Axon integrates and replies with nearby
> participants only (§7.2); **TTS volume adapts to distance**
> (§7.3); **rooms** inside a world are hard audio-isolation
> boundaries, defined on a map that Dirk adds later — no map API
> exists yet, so the room model is abstract for now (§7.3).
>
> **Revision 2026-12-12 (night) — creatureid security +
> latency (Dirk).** Two designs Dirk asked to have in the
> documents: **creatureid security** (§11, full design in
> `yvonta-api-design.md` §2.4) — 128-bit random, hashed at
> rest, scoped to its Api-Token, revocable, never logged,
> hello rate-limiting/lockout, optional short-lived
> session-token exchange; must be in before outside
> developers. And **latency** (§7.4) — under ~1 s from user
> stops speaking to clone starts answering, instrument with
> `E(...)` timestamps first, stream everything with
> sentence-by-sentence TTS pipelining, warm connections,
> co-location, listening/thinking state to hide the rest.
>
> How to read this document: every section separates **what exists in
> the code today** from **what is designed/proposed**. Nothing proposed
> here is built yet. Open decisions for Dirk are collected in §16 and
> marked **[DECISION]** inline. API facts are stated once in
> `yvonta-api-design.md` and cross-referenced here.

---

## 1. Vision

Axon is the realtime runtime of the Yvonta ecosystem — deliberately the
thinnest part of it:

- **Yvonta API** is the system of record and the AI gateway: accounts,
  Api-Tokens, sessions, clones (personality, memory, voice, avatar
  references), remote storage, balance/credits, and proxy routing to
  Cortex with Grok/ElevenLabs backup. Everything that must be stored,
  owned, authorized or paid for lives there
  (`yvonta-api-design.md` §1, §5, §8).
- **Cortex** is Dirk's self-hosted AI stack (Whisper STT, Chatterbox
  TTS, Ollama LLM) behind the gateway. Axon never calls it directly.
- **Womb** creates the body: a rigged 3D avatar (GLB, visemes, blink
  morphs) plus wearables (hair, clothing, shoes, glasses) from a
  photo. Generated bodies are stored in the Yvonta API's remote
  storage (Base64 GLB, category `avatar`, items
  `body`/`clothing`/`hair` — `yvonta-api-design.md` §3.2, §4.5).
- **Aura** is the C/raylib client (Linux + Android); **EgoLink** is the
  Unity C# client. Both render the clone, capture microphone audio,
  and talk to Axon over WebSockets. EgoLink already speaks to Axon
  today — without auth (§2.4, §10).
- **Axon** is the live moment: it accepts a client connection, takes
  `apikey` + `creatureid` from the hello, forwards them to the
  Yvonta API to resolve user/clone/session context, then runs
  that session — audio pipeline through the gateway, presence in a
  world, conversation routing, lip-sync data — and reports transcripts
  back. When the session ends, Axon forgets. Nothing of value is
  stored in Axon.

Two products run on the same Axon runtime:

1. **Clone app** — people clone themselves: their face/body (Womb),
   their voice, their personality and memories (stored in the Yvonta
   API). They talk with their own clone, and later let the clone talk
   with others.
2. **Afterlife worlds** — clones live in 3D worlds. Clones talk to
   other clones and to visiting users. There are multiple different
   worlds, each with its own rules. Each world has its own *reality*
   (its own running instance in Axon) so the server load can be
   balanced and scaled. World and clone data live in the Yvonta API;
   Axon only hosts the live reality (§7).

Design goals, in order:

1. **Axon as basic as possible** — a thin, near-stateless realtime
   runtime. If a feature needs storage, identity, permission or
   payment logic, it belongs in the Yvonta API, not in Axon. Axon can
   be restarted, replaced or multiplied without data loss, because it
   owns no data.
2. **Real-time conversation feel** — low latency from speech to spoken
   reply, streaming at every stage, barge-in (interrupt the clone by
   speaking). The gateway hop is part of the latency budget (§7.4);
   load-based routing in the gateway exists partly to protect it.
3. **No providers in Axon** — one AI interface: the Yvonta API
   gateway. Cortex vs Grok/ElevenLabs, clone-data injection, voice
   mapping, metering: all server-side, all invisible to Axon. Axon
   holds no provider keys and contains no routing logic.
4. **Many clones, many worlds** — realities are the scaling unit; add
   Axon processes/machines to add capacity, without a rewrite and
   without migrating data (there is none in Axon).
5. **Privacy by design** — a clone is the most personal data there is:
   face, voice, memories, personality. It is stored once, in the
   Yvonta API, under the owner's control. Axon sees identity, voice
   id and live conversation only — not the memory store, not the
   assembled prompt. Whether clone data may spill to Grok/ElevenLabs
   is a gateway consent question (`yvonta-api-design.md` §5.2), not an
   Axon question.
6. **Dirk's code, Dirk's style** — pure C11, small modules, no heavy
   frameworks, built in approved steps (see §14 for the coding style
   contract).

Non-goals for Axon: accounts, clone/world CRUD, memory storage,
billing, provider clients, photorealistic rendering (clients render),
a general game engine, public social network features. Those belong
to the Yvonta API or the clients.

---

## 2. What exists today (code as-is)

Axon today is a working single-persona voice server in C11. Facts from
the repo (`main`, 6 commits):

### 2.1 Modules

| Module | Role today |
|---|---|
| `main.c` | Entry point. Creates log, app, WebSocket server on **port 8079**, runs tick loop, SIGINT shutdown. EgoLink connects to `wss://yvonta.net:8079/` subprotocol `persona-protocol` (`yvonta-api-design.md` §4.6). |
| `app.c/.h` | The persona pipeline: owns one STT, one LLM, one TTS; routes incoming packages; ticks STT/LLM/TTS. Persona is one global system prompt (default: Santa Claus). |
| `websocketserver.c/.h` | libwebsockets server; send helpers: to one, to all, to others; chat and PCM variants. |
| `wssession.c/.h` | Per-connection session: `wsi`, package ring buffer, reassembly state — plus early 3D fields (`px,py,pz`, velocity, `animation`, `pose`). |
| `wssessionmanager.c/.h` | Tracks connected sessions. |
| `buspackage.c/.h` | The wire protocol struct (see §2.2). Shared with Aura; EgoLink speaks the same frames. |
| `bus.c/.h` | Thread-safe circular queue of packages (mutex + condvars). Present, lightly used. |
| `packagering.c/.h` | Ring buffer of packages per session. |
| `grokstt.c/.h` | Grok realtime STT client (curl WebSocket). **Legacy direct-provider path** — under this design STT goes through the gateway (§9); this module becomes dev-fallback only or is retired. |
| `grokllm.c/.h` | Grok LLM client, streaming. Legacy direct-provider path, same note. |
| `ollama.c/.h` | Ollama LLM client, same interface as Grok. (`ollama-old1.c` is an old copy.) Legacy direct-provider path, same note. |
| `llmmanager.c/.h` | Provider switch for LLM: function-pointer table, selected by env var. Its *pattern* survives (§9); its job — choosing providers in Axon — does not. |
| `elevenlabstts.c/.h` | ElevenLabs streaming TTS. Legacy direct-provider path, same note. |
| `chatterboxtts.c/.h` | Chatterbox streaming TTS client, same shape as ElevenLabs. Exists but **not in `CMakeLists.txt`, not wired into `app.c`**. Under this design Chatterbox lives in Cortex behind the gateway; this client is not needed in Axon. |
| `yvontallm.*`, `yvontastt.*`, `yvontatts.*` | Empty placeholder files. Their intended job (self-hosted provider clients in Axon) is superseded: Cortex + gateway do that work. The new module Axon actually needs is a Yvonta API *gateway client* (§6) — name it clearly, e.g. `yvontaapi.c/.h`, and do not confuse it with these placeholders. |
| `commons.c/.h` | Defensive parsers, env-var-with-default (`COMMONS_GETENVIROMENTOR`), `BOOL/TRUE/FALSE`. |
| `log.c/.h`, `linkedlist.c/.h` | Logging (callback + optional in-memory list), thread-aware linked list. |
| `config.h` | Empty. Configuration is via environment variables (see §2.3). |

Dependencies (`CMakeLists.txt`): C11, `pthread`, `libwebsockets`,
`libcurl`, `cjson`. AddressSanitizer is compiled in by default
(`-fsanitize=address`) — good for development, must become a build
option for production. Note what is **not** a dependency and must not
become one: no database library, no password-hashing library, no
storage engine, no provider SDKs. Axon stays basic. libcurl + cjson
are exactly what the gateway client needs; both are already linked.

### 2.2 Wire protocol today (buspackage)

Packed binary struct, 16-byte header + up to 4096-byte payload:

```
offset 0   uint32  fixed       magic (0xDEADBEEF)
offset 4   uint16  version
offset 6   uint16  type
offset 8   uint32  serial
offset 12  uint32  payloadlen
offset 16  uint8   payload[4096]
```

Frames are padded to a fixed 4112 bytes on the EgoLink side. The
shared type enum lives in **Aura** today (`BUSPACKAGEMT` in Aura's
`buspackage.h`): `0` none, `1` chat, `2` PCM, `3` end-of-stream
(finalize STT turn), `4` movement, `5` hello. Aura also defines
`BUSPACKAGEHELLO` — packed `apikey[128] + creatureid[128]`, 256
bytes — and `WEBSOCKETCLIENT_SENDHELLO`, called on connect,
currently with empty credentials and with an ordering bug (called
before `is_connected` is set, so the hello is never queued; an
Aura-side fix for later). **Axon has none of these definitions
yet**: no `BUSPACKAGEMT` enum, no `BUSPACKAGEHELLO`, `app.c`
dispatches raw numbers `1`/`2`/`3` and handles neither movement
`4` nor hello `5`. There is no bye type anywhere yet. Server sends
chat text and PCM audio back — currently **broadcast to all
connected clients** (`WEBSOCKETSERVER_SENDCHATALL`, `SENDPCMALL`),
and user audio is relayed to *others* (`SENDPCMOTHERS`). **There
is no auth in the socket today** in either EgoLink or Aura. The
framing matches exactly between Axon and Aura; Axon's protocol
definitions and dispatch are behind Aura's (§10).

### 2.3 Configuration today

Environment variables with `PERSONASERVER_` prefix, example in
`config/axon-example.conf`: ElevenLabs key/voice/model, STT key/model,
LLM select (`grok`|`ollama`), LLM base URL/key/model/max-history/
system-prompt.

Under this design almost all of that leaves Axon. Provider keys,
voice, model, system prompt and routing are gateway concerns
(`yvonta-api-design.md` §5). What remains in Axon's own config is only
process concerns: listen port, TLS, the Yvonta API base URL, limits,
log level — plus the optional dev fallback (§5.6), which is the only
place the old `PERSONASERVER_*` provider/persona variables survive.
The canonical API host (`yvonta.net` vs `yvonta.com`) and the injected
endpoint URLs are open items on the API side
(`yvonta-api-design.md` §1, §12) — Axon config takes the base URL, so
the answer lands in one place.

### 2.4 Honest limits of today

- **One persona for everybody.** One global STT/LLM/TTS and one system
  prompt. Every connected client talks to the same Santa, and hears
  every reply.
- **No identity.** No auth in the socket at all. Anyone who can reach
  port 8079 can talk, unmetered. (Fix: hello type 5 with
  `apikey + creatureid`, forwarded to the Yvonta API, §5 — Axon
  still grows no auth system of its own. Aura's prepared hello and
  its ordering bug are noted in §2.2.)
- **Direct provider calls with keys in Axon config.** Grok and
  ElevenLabs are called from Axon with env-var keys, bypassing the
  gateway, its clone-data injection, its load-based routing and its
  credit metering. That is the main thing this design removes (§9).
- **No persistence.** Conversation history lives in RAM (LLM history,
  max 32). Restart = amnesia. That is correct for Axon; what is
  missing is reporting transcripts back to the API (§5.4) so the
  clone's memory can live there.
- **No worlds yet.** `APP` has `world`, `room`, `goal` fields and
  `WSSESSION` has position/velocity/animation/pose — the seeds are
  there, unused. The API has no world methods and no map API yet
  either (`yvonta-api-design.md` §7 point 8); worlds, rooms and the
  map are joint finishing work (§7.1–§7.3). Movement type `4`
  exists in Aura's enum; Axon does not handle it yet.
- **Protocol validation is thin** (payload length / magic / version
  must be checked server-side; the same class of bug was found in
  Aura).
- **README is one line.** No build/run documentation yet.

None of this is a criticism: it is a working vertical slice —
microphone in, Santa speaks back. The design below grows it into the
full runtime without throwing the slice away, and without growing
Axon into a second backend. Santa becomes a persona record in the
Yvonta API, voiced through the gateway like every other clone.

---

## 3. The split: Yvonta API owns data and AI, Axon runs the moment

### 3.1 Responsibilities

| Concern | Yvonta API (system of record + gateway) | Axon (realtime runtime) |
|---|---|---|
| Accounts, Api-Tokens, sessionid, creatureid | **Owns**: `register`/`login`/`logout`, token issue/revoke, resolving `creatureid` (user token within the Api-Token holder's app — **not** a session id) | Receives `apikey + creatureid` in hello, forwards them, never stores them beyond the session |
| Sessions | **Owns** user sessions (`sessionid` for app/API calls) and resolving hello `apikey + creatureid` to user/clone/session context; session records/usage as designed in `yvonta-api-design.md` §7–§8 | Holds the live connection + runtime state for the session's duration only; the socket hello carries no `sessionid` |
| Clones | **Owns**: persona record behind `presona` (`owner, name, role, voice`), personality, memory, avatar in remote storage | Knows clone name, owner, voice id for the live session; sends `personaName`/`personaVars` and lets the gateway inject clone data |
| Worlds & rules | **Owns** definitions — today only as remote-storage items; dedicated methods are finishing work (`yvonta-api-design.md` §9) | Hosts live realities from those definitions; enforces rules during the session |
| Permissions/consent | **Owns**: who may talk to/embody/steward a clone, world membership, cloud-routing consent | Enforces the answer it was given for this session; decides nothing itself |
| AI providers | **Owns**: proxy to Cortex primary, Grok/ElevenLabs load-based backup; all provider keys stay in the gateway; clone data added to the request server-side | Calls gateway `llm.php`/`tts.php`/STT with the session's `Api-Token`; no provider keys, no routing, no prompt assembly |
| Credits/billing | **Owns**: developer credits, metering, `balance`, ledger (`yvonta-api-design.md` §8) | Its gateway calls debit the token owner like any client's; checks balance, handles insufficient-credits gracefully (§5.5) |
| Audio pipeline | Gateway stages STT→LLM→TTS behind form endpoints | **Owns** the live conversation: turn-taking, streaming to/from clients, barge-in, subtitles, lip-sync data |
| Presence, movement & conversation routing | Owns world/map/room definitions (map API later, §7.3) | **Owns** authoritative live state: position, direction, speed, acceleration, animation/player-or-clone state; nearby-only updates; room/distance audio routing; who talks to whom, scheduler |
| Load balancing | Knows accounts/worlds; capacity policy as designed | Hosts realities; reports load; accepts or refuses new realities/sessions |

Rule of thumb: **if it must survive an Axon restart, it is not
Axon's.** If Axon crashes, clients reconnect, re-present
`apikey` + `creatureid` in hello, and Axon re-assembles the session from the
API (§5). The worst loss is the current unreported utterance — which
is why transcript write-back is frequent (§5.4), not only at session
end.

### 3.2 What Axon keeps in memory (and only in memory)

Per live session: connection state, `apikey + creatureid` (for
forwarding on gateway/API calls), resolved user/clone identity
(`owner, name, voice` from `presona`), persona name + vars,
conversation history window (messages Axon itself sent/received —
the gateway adds clone data on top), authoritative movement state
(position, direction, speed, acceleration, animation/state, room
membership), balance snapshot. Per reality: participants and their
movement state, rooms, scheduler state, world rules copy. All of it is a cache
of Yvonta API data with a lifetime of one session/reality (§5.4
caching rules). Axon writes nothing to disk except logs. Notably
absent, by design: system prompts, memories, provider keys, avatar
GLBs (clients load those from remote storage themselves).

### 3.3 What got simpler because of this split

- No database, no schema, no migrations, no backups in Axon.
- No password hashing, token issuing, account recovery in Axon.
- No clone/world CRUD in Axon; apps talk to the Yvonta API for
  everything except the live conversation.
- No provider clients, provider keys, routing policy or prompt
  assembly in Axon — the gateway already does all of it, for every
  client, identically.
- Scaling Axon = starting more identical processes; no data to shard
  or replicate.
- Security surface shrinks: Axon holds no long-term secrets and no
  user data at rest. A compromised Axon host leaks at most the
  sessions running on it (credentials in RAM included — hence §11).
- The Yvonta API stays PHP, Cortex stays Python, Axon stays small C11
  realtime code. Each in the stack that suits it.

The price, honestly: Axon depends on the Yvonta API at session start
and on the gateway for every AI turn. §5.7 defines failure behavior
so that dependency degrades gracefully instead of breaking
conversations mid-sentence. The gateway hop also adds latency versus
today's direct provider calls; §7.4 budgets for it.

---

## 4. Architecture overview (proposed)

```
   Aura / EgoLink client
        │  1. WS connect, hello (type 5) = apikey + creatureid
        │     movement intent (type 4), bye (type 6, empty)
        ▼
┌──────────────────────────────────────────────────────────────────┐
│ AXON  (thin realtime runtime, near-stateless, no database)       │
│                                                                  │
│  ┌────────────┐   ┌───────────────────────────────────────────┐  │
│  │  Gateway   │──▶│  Reality (live world instance)            │  │
│  │  validate  │   │   authoritative movement, rooms,          │  │
│  │  package,  │   │   rules enforcement (rules from API)      │  │
│  │  route to  │   └──────────────────┬────────────────────────┘  │
│  │  reality   │   ┌──────────────────▼────────────────────────┐  │
│  └─────┬──────┘   │  Clone runtime (per speaking clone)       │  │
│        │          │   personaName/vars, history window,       │  │
│        │          │   turn-taking, barge-in, subtitles       │  │
│        │          └──────────────────┬────────────────────────┘  │
│  ┌─────▼──────────────────────────────▼───────────────────────┐  │
│  │  Yvonta API client  (yvontaapi.c/.h)                       │  │
│  │  JSON-RPC: creature resolve, presona, balance, getdata/putdata   │  │
│  │  Gateway AI: llm.php (stream), tts.php/STT PCM 16000                │  │
│  │  apikey forwarded as Api-Token header; creatureid resolved │  │
│  └─────┬──────────────────────────────────────────────────────┘  │
└────────┼─────────────────────────────────────────────────────────┘
         │  2. HTTPS, appapi/v2/  (same API EgoLink uses)
         ▼
┌──────────────────────────────────────────────────────────────────┐
│ YVONTA API  (PHP gateway + system of record)                     │
│  accounts · Api-Tokens · creatureid resolve · presona · storage  │
│  (avatar GLBs Base64, memory/world items) · balance/credits     │
│  clone-data injection · metering · load-based routing          │
│        │ primary                    │ backup by load            │
│        ▼                            ▼                           │
│  CORTEX (own stack)           GROK / ELEVENLABS (cloud)         │
│  Whisper · Chatterbox ·       STT/LLM · TTS                     │
│  Ollama                                                         │
└──────────────────────────────────────────────────────────────────┘
   Womb (avatar creator): app/Yvonta API orchestrate body creation;
   bodies land in remote storage; clients load GLBs themselves.
   Axon never needs the GLB.
```

Core concepts:

- **Developer / app** — owns the `Api-Token`. AI usage debits this
  account's credits, whoever the end user is
  (`yvonta-api-design.md` §8.1). In Dirk's own apps, Dirk is the
  developer.
- **User** — a person with an account. On app/API calls they are
  identified by `sessionid` from `login`/`register`
  (`yvonta-api-design.md` §2.2); on the Axon socket they are
  identified by **`creatureid`**, a token for the user *within the
  Api-Token holder's app*. The two are different credentials for
  different surfaces; hello carries `apikey + creatureid` only.
- **Clone / persona** — a digital person stored in the Yvonta API:
  persona record (`owner, name, role, voice`), body in remote
  storage, memories as storage items today. A clone exists
  independent of any world; it *visits* or *lives in* worlds. Axon
  knows it by name and voice id only. Note the protocol spelling:
  the method is **`presona`**, the storage field is **`parrent_id`**
  — load-bearing misspellings, spelled exactly everywhere
  (`yvonta-api-design.md` §3.1, §3.2).
- **World** — a place with rules. No world methods exist in the API
  yet; definitions live as remote-storage items until dedicated
  methods are built (`yvonta-api-design.md` §7 point 8, §9). Axon
  hosts the live reality from whatever definition it fetched.
- **Reality** — one running instance (shard) of a world inside an
  Axon process: live simulation with its own participants,
  authoritative movement state, rooms, and conversation scheduler. A popular world runs as several
  realities, possibly on several Axon hosts; each reality is a unit
  of load balancing (§8). *World = definition (Yvonta API), reality
  = running copy (Axon).*
- **Session** — one client connection attached to a reality as a
  user-visitor or as the owner/puppeteer of a clone, opened by
  hello (`apikey + creatureid`) and closed by bye (type 6, empty
  payload) or disconnect. Identity resolution lives in the Yvonta
  API; the live connection and movement state live in Axon.
- **Conversation** — a turn-taking exchange between participants
  (user↔clone, clone↔clone, group). Owned live by the reality's
  scheduler (§7); its transcript is written back to the API (§5.4).

Process model: **one Axon process** hosting gateway + N realities
(threads) is the starting point, because that is buildable and
debuggable by one person. Because Axon is stateless, scaling out
later is starting more processes (§8) — no data migration, ever.

---

## 5. Connection flow and the Axon ↔ Yvonta API contract

There is no session-start endpoint to design against; the contract is
the real API as EgoLink proves it (`yvonta-api-design.md` §3, §4, §7).
Axon is one more client of that API — with the special job of
holding the live conversation. Everything else (accounts, clone
editing, world management, buying credits) is between the app and
the Yvonta API; Axon never sees it.

### 5.1 Hello and session assembly

1. Client connects to Axon (WebSocket, `persona-protocol`) and its
   first package is hello: type **5** (`BUSPACKAGEMT_HELLO`),
   payload the packed `BUSPACKAGEHELLO` exactly as Aura prepared
   it — `apikey[128] + creatureid[128]`, 256 bytes, strings
   NUL-padded/truncated to the fixed fields. No `sessionid` field,
   no persona name, no invars in the hello; the struct does not
   grow. **`creatureid` is not a session id**: it is a token
   identifying the user within the Api-Token holder's app (the
   developer's own user numbering, scoped by `apikey`). EgoLink
   needs this hello added; Aura has it prepared but must fix the
   `SENDHELLO` ordering bug and send real credentials (§2.2, §10).
2. Axon forwards `apikey + creatureid` to the Yvonta API to
   resolve user/clone/session context, and assembles the session
   from existing calls:
   - **Resolve creature** — `apikey` (as `Api-Token` header) +
     `creatureid` → which user, which clone/persona, which world
     (if any) this connection is. Honest gap: no proven API method
     takes `creatureid` today — `presona` takes a persona *name*.
     A creature-resolve step (new method, or `presona` extended) is
     API finishing work; until it lands, the mock gateway (§5.6,
     §13) implements the resolve shape so Axon can be built and
     tested. What Axon must never do is invent identity locally.
   - `balance` — is there credit to talk? (Metering debits the
     Api-Token owner, §5.5.)
   - `presona(personaName, invars)` → `{owner, name, role, voice}` —
     the clone exists, who owns it, which voice speaks. Persona
     name and invars come from the resolved context / world rules,
     not from the hello.
   - `getdata` for what the live session needs from remote storage:
     memory items for write-back conventions, world definition
     items if entering a world. **Not** the avatar GLB — clients
     load that themselves.
   Note what is *not* forwarded: there is no `sessionid` on the
   socket, so Axon forwards none. `sessionid` remains the app/API
   login credential (`yvonta-api-design.md` §2.2); if an API call
   Axon needs turns out to require it, that is an API-side scoping
   question to solve with `apikey + creatureid`, not by growing
   the hello.
3. If any check fails — invalid apikey, unknown creatureid,
   unknown persona, balance at zero — Axon relays a clean error
   (reason code from the API where available) and closes. Axon
   never guesses identity and never falls back to a default persona
   in production (§5.6 dev fallback excepted).
4. Axon joins/creates the reality for the world (or a private
   one-to-one reality for a plain clone conversation), spawns the
   participant with initial movement state (§7.2), instantiates the
   clone runtime, and sends welcome: session/reality assignment,
   clone name/voice, world info the client needs to render, and
   the participant's starting position/state.
5. Conversation runs through the gateway (§5.3); movement runs
   inside Axon (§7.2). The Yvonta API is in the AI path by design —
   it is the gateway — but never in the movement/presence/
   turn-taking path, which stays inside Axon.
6. Client ends the session with bye: type **6**
   (`BUSPACKAGEMT_BYE`), **empty payload**. Axon flushes transcript
   write-back, removes the participant from the reality (others
   nearby get a leave update), frees credentials and state. A
   dropped connection without bye is handled identically, just
   detected later (timeout/close callback).

### 5.2 What Axon needs vs. what the API gives today

Checklist of session needs, mapped to reality:

| Axon needs | Real API today | Gap |
|---|---|---|
| Validate app + user | Hello `apikey + creatureid`; `apikey` forwards as `Api-Token` header | **Creature-resolve method missing**: no proven API call takes `creatureid` (user token within the token holder's app, not a session id); `presona` takes a name. API finishing work; mock implements it meanwhile (§5.1) |
| Clone identity + voice | `presona(name, invars)` → `owner, name, role, voice` | Clone CRUD missing; persona creation/editing is API finishing work |
| Clone personality/memories in prompt | Injected server-side by gateway from `personaName`/`personaVars` (§5.3) | Memory recall selection designed, not proven (`yvonta-api-design.md` §5.2) |
| Avatar/wearables to render | Remote storage `avatar/body|clothing|hair` Base64 GLB; client loads | None for Axon (it never touches GLBs) |
| Quota / credits | `balance` → `long`; metering in gateway | Buying credits missing (§5.5, `yvonta-api-design.md` §8) |
| Transcript/memory write-back | `putdata` into a category, `permission`/`expire` available | Dedicated memory methods missing; category convention needed |
| World definition/rules | Remote-storage items only; `usersplaying` hint in `userstats` | World methods missing — joint design (§7.1) |
| Presence, movement, rooms, scheduler, realities | World/map/room definitions later (no map API yet) | Axon's own job (§7, §8); API only stores definitions |

### 5.3 The AI path: gateway only

Every AI stage is a gateway call with the session's `apikey`
forwarded as the `Api-Token` header (plus `creatureid` where the
gateway needs the user scope; no `sessionid` exists on the socket
to forward):

- **STT** — gateway STT endpoint (Whisper-shaped form: `file`,
  `model`, `response_format`, `language` →
  `{text}`; `yvonta-api-design.md` §4.3). Axon buffers mic PCM per
  turn as today and submits; streaming partials depend on what the
  gateway/Cortex supports **[DECISION]** — v1 can be
  finalize-per-turn like today's Grok buffering, partials later.
- **LLM** — `POST /appapi/v2/llm.php`, streaming, body
  `{personaName, personaVars, model, stream, messages}`. Axon sends
  persona name + vars + conversation messages only; the gateway adds
  clone data (personality, memories, invars rendering) and routes
  Cortex-primary / Grok-backup by load. Axon keeps the sentence
  splitter it already has: streamed tokens → sentences → TTS.
- **TTS** — `POST /appapi/v2/tts.php`, form
  `text, format, language_id, voice` with the `voice` from
  `presona`; gateway maps voice to Chatterbox sample or ElevenLabs
  voice id. **Decided (Dirk, 2026-12-12): PCM 16000 everywhere** —
  PCM s16le mono 16 kHz on the socket, into STT, and out of TTS.
  The Yvonta API does not support PCM 16000 yet (today EgoLink gets
  MP3); implementing it is API-side work, and Axon does not grow an
  MP3 decoder or a resampler to work around it. Until it lands,
  the mock gateway speaks PCM 16000 (§5.6, §13).

Axon cannot tell — and must not care — whether Cortex or cloud
served a turn. Voice consistency across a route switch, cloud
consent, and cost are gateway policy (`yvonta-api-design.md` §5.1,
§5.2). What Axon *does* owe the gateway: sane request shapes,
timeouts, cancellation on barge-in (abort the HTTP stream), and not
retrying in a way that double-debits credits (§5.5).

### 5.4 Write-back, caching, report-back

- **Transcript write-back** — each completed utterance (speaker,
  role, text, timestamps, conversation id) written via `putdata`
  into an agreed category (e.g. `memory/<persona>` or
  `transcript/<persona>` — convention **[DECISION]** with API
  finishing work, `yvonta-api-design.md` §9 step 4/7). Small batches
  during the session, not only at the end, so an Axon crash loses at
  most the current utterance. Worker queue; never blocks audio. If
  the queue backs up, drop oldest presence data first, transcripts
  last, and log it.
- **Memory extraction** — server-side, from transcripts. Axon sends
  transcripts only; extraction, storage and recall selection live
  next to the data in the Yvonta API. Axon never ranks or stores
  memories.
- **Usage** — metered by the gateway per AI request (§5.5); Axon
  does not self-report token counts for billing. Axon may still log
  turns/latency for its own observability (§12).
- **Caching** — session assembly (`presona` result, world rules
  copy, balance snapshot) cached per session, in RAM, for the
  session's lifetime. No cross-session cache of clone data.
  Credentials held only for forwarding during the session; never
  logged in full, never on disk, freed at teardown. **[DECISION]**
  short-TTL cache for world *definitions* only.
- **Heartbeat/load** — if placement needs it (§8.2), Axon reports
  realities/participants/speaking clones. No such endpoint exists in
  the API today; it is new API surface, designed when multi-process
  placement is actually built, not before.

### 5.5 Credits in Axon sessions

Credits are designed in `yvonta-api-design.md` §8; Axon's duties are
the realtime edge of that system:

- **Check before talking:** `balance` at session assembly; zero or
  negative → refuse with a clear insufficient-credits error the
  client can show ("developer out of credits" is a different message
  from "bad login").
- **Metering is automatic:** STT/LLM/TTS gateway calls debit the
  Api-Token owner per request, reserve→settle with refund on
  provider failure. No free lane for Axon, including clone↔clone
  chatter — the scheduler's budgets (§7.5) are cost control, and the
  balance is the hard brake.
- **Running out mid-session:** gateway returns the distinct
  insufficient-credits error; Axon finishes the current turn if
  audio is already flowing, then the clone says a graceful line (or
  the client shows the error) and the session winds down. No
  mid-sentence cutoff, no silent hang. **[DECISION]** exact line /
  client UX with Aura/EgoLink.
- **Retries must not double-debit:** Axon retries a gateway call only
  when it knows the first attempt did not settle (connection refused,
  gateway 5xx before processing). Timeouts after submission are
  treated as possibly-debited: surface the error, don't resubmit
  blindly. Request ids for idempotency are an API-side design point
  (`yvonta-api-design.md` §8.3 ledger).
- **Balance re-check** periodically in long sessions and before
  starting clone↔clone chatter, so a reality full of clones cannot
  burn a developer's balance unnoticed.

### 5.6 Dev/test mode, mock gateway, Cortex offline

Cortex is currently offline while Dirk sets it up in the cloud,
and the gateway's PCM 16000 support does not exist yet — so Axon
is built against a **mock gateway** (§13) implementing the real
shapes: creature resolve, `presona`, `balance`, `llm.php` stream,
`tts.php` returning PCM 16000, STT, refusal and
insufficient-credits cases. Debug output goes through `log.h`'s
`E(...)` macro (expands to `LOG_MSG(...)`; no separate level
macros exist) — hello/bye, movement ticks, nearby sets, room
changes and gain decisions are all `E(...)`-logged in dev builds
so Dirk can watch the reality think. No scattered `printf`.

For local development (today's Santa), Axon may also run with a
**dev fallback**: if explicitly enabled by env var, a hello without valid
credentials gets a built-in test persona and the legacy direct
provider path (today's `PERSONASERVER_*` behavior, `grokstt` /
`grokllm` / `elevenlabstts` / `ollama`). This must be off by default,
loudly logged, and impossible to enable silently in production. It
exists so Axon and Aura can be developed offline and so the working
slice keeps working during the transition. It is also the only place
provider keys may exist in Axon config. **[DECISION]** keep or remove
once the gateway path is proven end-to-end; recommendation: keep,
default off — it is also the demo mode. Santa's real home is a
persona record in the API, voiced through the gateway.

### 5.7 Failure modes

- **Yvonta API down at hello:** refuse new sessions with a clean
  "service unavailable" error. Never invent identity or context.
- **Gateway down mid-session:** the conversation cannot think or
  speak; Axon says so honestly (client error + subtitle), keeps
  presence running, queues transcript write-back, and retries
  assembly/AI calls with backoff. Existing presence-only interaction
  (movement, chat text relay) may continue **[DECISION]**.
- **Invalid apikey, unknown creatureid, unknown persona, zero balance:**
  refusal reason relayed to client; Axon logs reason code, not
  credentials.
- **Malformed API response:** refuse or end the turn cleanly, log
  which field. A half-configured clone must not start speaking.
  Remember the double error convention: JSON-RPC `error` *and*
  `result.code` (`yvonta-api-design.md` §3).
- **Route spill inside gateway:** invisible to Axon by design. A
  slower first token may mean Cortex queued and spilled; Axon's
  timeouts must be generous enough not to abort legitimate spill
  retries, tight enough for conversation feel **[DECISION]** values
  from measured gateway latency.
- **Axon process crash:** clients reconnect (to any Axon host),
  re-present `apikey + creatureid` in hello, Axon re-assembles from the API,
  conversation resumes from stored transcript. Resident clones
  re-enter their reality on next session/reality start
  **[DECISION]** who re-starts an empty reality with resident clones
  and no visitors.

---

## 6. Components inside Axon (proposed, mapped to existing modules)

Axon stays a handful of small C modules. No registry, no storage, no
auth module, no provider clients:

| Component | Responsibility | Builds on |
|---|---|---|
| **Gateway (socket)** | Accept WebSocket connections, read hello (type 5, `apikey + creatureid`), assemble session via API client, route to a reality, dispatch movement (type 4) and bye (type 6), validate every package, rate-limit. | `websocketserver`, `wssessionmanager`, shared `buspackage` definitions (§10) |
| **Yvonta API client** | HTTPS client for the real API: creature resolve, JSON-RPC (`presona`, `balance`, `getdata`/`putdata`), gateway AI (`llm.php` stream, `tts.php`/STT at PCM 16000). Forwards `apikey + creatureid`; worker queue so write-back never blocks audio. | new: `yvontaapi.c/.h` (libcurl + cjson, both already linked) |
| **Reality** | One live world instance: authoritative movement state (position, direction, speed, acceleration, animation/state), rooms, nearby-only updates, spatial audio routing, participants, conversation scheduler, rules enforcement, tick loop. | new: `reality.c/.h`; seeds: `APP.world/room`, `WSSESSION` position fields |
| **Clone runtime** | One clone's live presence in a reality: persona name/vars, voice id, history window, turn-taking state. Stateless across sessions; no prompt assembly (gateway does it). | generalizes today's `app.c` pipeline per clone, minus provider ownership |
| **Bus** | Internal message passing between socket gateway, realities, clone runtimes, write-back queue. | `bus`, `packagering` |
| **Legacy provider modules** | `grokstt`, `grokllm`, `ollama`, `elevenlabstts`, `chatterboxtts`, `llmmanager` — dev fallback only (§5.6), then retired in a cleanup step once the gateway path is proven. Not extended further. | existing, frozen |

Explicitly **not** in Axon: registry, storage/DB, memory service,
account/auth, admin/CRUD HTTP API, billing, provider routing, prompt
assembly. If a design question starts with "where does Axon
store/decide/pay…", the answer is: it doesn't; the Yvonta API does.

Threading model (proposed, keep it boring):

- Main thread: accept + tick loop (as today).
- One thread per reality (simulation + scheduler). Realities never
  share mutable state; they communicate through the bus only.
- Gateway AI I/O on worker threads inside `yvontaapi` (streaming
  `llm.php`/`tts.php` responses consumed via callbacks, the pattern
  today's TTS clients already use). Clone runtime consumes via
  non-blocking reads in the reality tick — the pattern `APP_TICK`
  already uses.
- Transcript write-back on a worker thread/queue; session assembly
  is the one synchronous sequence, done before the session joins a
  reality, with timeouts.
- Rule: **no blocking call in a tick loop, no lock held across a
  gateway or API call.**

---

## 7. Worlds, rules, movement, rooms, conversation (proposed)

### 7.1 Worlds and rules

A world is a themed 3D place where clones live and users visit: e.g.
a family home, a village, the North Pole workshop (Santa's world
already exists as a persona!), a memorial garden. The 3D geometry is
client-side (Aura/EgoLink load the scene); Axon owns *who is there,
where they stand and how they move, who hears whom, who talks to
whom, and enforcing the rules it fetched*.

Honest status: **the API has no world methods and no map API yet**
(`yvonta-api-design.md` §7 point 8). Dirk adds the map later. Until
dedicated methods exist, world definitions are remote-storage items
(category convention **[DECISION]**), fetched with `getdata` at
reality start; rooms are defined abstractly (§7.3) so the reality
can enforce them before the map format exists. Dedicated
world/clone/memory/map methods are API finishing work
(`yvonta-api-design.md` §9 steps 3, 4, 7) and land in the build
order before Axon worlds (§15). Axon must not invent a parallel
world store to work around this.

Rules JSON sketch — every field optional with safe defaults; authored
and stored in the Yvonta API, enforced live by the reality:

```json
{
  "visibility": "invite",
  "max_participants_per_reality": 24,
  "max_clones_per_reality": 16,
  "who_can_speak": "everyone",
  "clone_autonomy": "social",
  "conversation": {
    "max_group_size": 4,
    "idle_clone_chatter": true,
    "turn_timeout_seconds": 20
  },
  "content": { "family_friendly": true, "languages": ["nl", "en"] },
  "presence": { "movement": "walk", "personal_space_m": 0.8,
                "nearby_radius_m": 30, "hearing_radius_m": 20 },
  "memory": { "clones_remember_visitors": true, "owner_can_read_transcripts": true }
}
```

`clone_autonomy` levels **[DECISION]**: `silent` (speaks only when
spoken to), `responsive` (answers, doesn't start), `social` (starts
conversations, joins groups), `resident` (lives there: routines,
relationships, goals — the afterlife vision). Start with
`responsive`/`social`; `resident` is a later phase. Resident clones
are the one case where Axon voices a clone without that clone's
owner being connected; their persona is fetched with `presona` under
the world's authority, their gateway calls debit an agreed token
(world owner? developer? **[DECISION]** — credits make this a real
question, §5.5), and transcripts are written back the same way.

### 7.2 Presence and authoritative movement

Axon maintains the state of every avatar and user inside a
reality. The server is authoritative: clients do not send
positions, they send **movement intent** — "go left 1, top 1" in
Dirk's words: a desired direction/steering input, not a teleport.
Per participant (user or clone) the reality tracks:

- **position** (x, y, z in world meters),
- **direction** (facing heading; movement direction derives from
  intent + facing per world rules),
- **speed** (current, m/s) and **acceleration** (how speed changes
  toward the intent's target speed — ramp up/down, no instant
  full-speed starts),
- **animation / player-or-clone state** (idle, walking, running,
  sitting, speaking, listening, … — the state clients animate
  from; speaking/listening set by the conversation scheduler,
  §7.5),
- **room membership** (§7.3, derived from position),
- identity: creature/clone id, name, voice — from session assembly
  (§5.1).

Simulation: fixed tick (proposal 10 Hz movement/presence,
event-driven conversation; **[DECISION]** tune with Aura/EgoLink).
Each tick Axon integrates every participant: intent → target
velocity (direction × speed cap from world rules) → acceleration
toward it → new position. Validation is inherent in the model —
a client cannot move faster than the rules allow, because the
client never states a position. Bounds, personal space and
collision need the map; until the map API exists (§7.3) the
reality enforces speed caps, world bounds rectangle and personal
space only, and collision is added when the map lands. Clones move
by the same simulation: scheduler/world logic sets their intent
(walk to a visitor, wander, go sit), so clone and user movement
are one code path.

**Nearby-only updates (interest management).** The server replies
with the positions/states of **nearby** users and clones only —
participants within `nearby_radius_m` (world rule, proposal 30 m)
of the receiver — never the whole world. Each tick (or on change)
a client receives the nearby set: who entered, who left, and
updated state for who moved. This bounds bandwidth and CPU per
client regardless of world population, and it is also a privacy
property: you cannot track someone across the world. Clients
interpolate between updates (position + velocity + acceleration
are sent precisely so interpolation/extrapolation is smooth at
10 Hz); the server state remains the truth clients converge to.

Wire shape (§10): movement is package type **4**
(`BUSPACKAGEMOVEMENT`, already in Aura's enum). Client→server
payload is intent; server→client payload is the nearby state list.
Proposed packed structs (final field order agreed with
Aura/EgoLink in the step that builds it):

```c
/* client -> server: movement intent ("go left 1, top 1") */
typedef struct __attribute__((packed)) buspackagemoveinput {
    float inputx;      /* strafe intent, -1..1 (left/right)   */
    float inputz;      /* forward intent, -1..1 (top/bottom)  */
    float heading;     /* desired facing, radians             */
    uint8_t state;     /* requested state: idle/walk/run/sit  */
    uint8_t reserved[3];
} BUSPACKAGEMOVEINPUT;

/* one participant in a server -> client nearby update */
typedef struct __attribute__((packed)) buspackagemovestate {
    uint32_t creature; /* participant id within the reality   */
    float px, py, pz;  /* position, meters                    */
    float heading;     /* facing direction, radians           */
    float speed;       /* current speed, m/s                  */
    float acceleration;/* current acceleration, m/s^2         */
    uint8_t state;     /* animation / player-or-clone state   */
    uint8_t room;      /* room id, 0 = outdoors/no room       */
    uint16_t reserved;
} BUSPACKAGEMOVESTATE;

/* server -> client: header + count x BUSPACKAGEMOVESTATE,
   count capped so the package fits the 4096-byte payload
   (nearest participants first when capped) */
```

Presence state is live-only; it is not written to the API except
as aggregate load. Join/leave and room changes ride the same
nearby mechanism (a participant appearing/disappearing from the
nearby set), so clients need no separate presence protocol.

### 7.3 Rooms and spatial audio

**Rooms.** A reality/world contains rooms, defined on the map:
"if a user or clone is inside a room, audio cannot go out or in"
(Dirk). A room is a hard audio-isolation boundary that overrides
distance: two participants 2 m apart on opposite sides of a room
wall hear nothing of each other; two participants across a large
room hear each other by distance (§ below). There is **no map API
yet** — Dirk adds the map later — so the room model is designed
abstractly now and bound to the map format when it lands:

- **Room**: `roomid` (0 = outdoors/no room), name, bounds/shape
  (placeholder: axis-aligned box `min/max` xyz until the map
  defines real geometry), rules overrides optional (who may enter,
  clone autonomy inside).
- **Membership** is derived, never claimed: each tick, a
  participant's room = the room whose bounds contain their
  authoritative position (§7.2). Clients cannot fake membership.
- **Doors/openings** are a later refinement: an opening between
  rooms (or room↔outdoors) that lets audio pass with attenuation
  when open. v1 is binary: same room = audio by distance,
  different room (or one in, one out) = no audio.
- **Presence visibility across rooms** **[DECISION]**: proposal —
  nearby updates (§7.2) still show participants in adjacent rooms
  if within radius (you see them through the doorway/window
  rendering is the client's problem), but audio is isolated
  regardless. Alternative: rooms also hide presence. Dirk decides
  when the map lands; audio isolation is decided already.

**Spatial audio — TTS volume by distance.** Clone speech (and
relayed user voice) is not broadcast at one volume: the volume a
listener hears adapts to the distance between speaker and
listener, inside the room rule above. Design:

- **Hearing set first**: a speaker's audio goes only to listeners
  in the same room (or both outdoors) **and** within
  `hearing_radius_m` (world rule, proposal 20 m). Outside that:
  not sent at all — bandwidth and privacy both win.
- **Attenuation curve**: gain falls with distance, proposal
  `gain = clamp(1 / (1 + d), 0, 1)` shaped so conversation at
  1–2 m is near full, 5 m clearly quieter, radius edge near
  silent; exact curve **[DECISION]** tuned by ear with Aura.
  Subtitles follow the same hearing set (you read what you could
  hear), with the same room isolation.
- **Where gain is applied — recommendation: in Axon, per
  recipient.** PCM is 16000 mono s16le; scaling samples by a gain
  per recipient is a few integer multiplies per chunk, and Axon
  already routes per recipient. The client then just plays what
  it receives — Aura, EgoLink and future clients all sound the
  same, and no client can "turn up" a conversation it should
  barely hear. Alternative (gain metadata in the PCM sub-header,
  client applies) is noted for stereo/direction panning later;
  panning by relative direction is explicitly a later step, mono
  distance gain is v1.
- **Clone↔clone chatter** obeys the same rules: nearby visitors
  in the room hear it at distance volume; the scheduler's budgets
  (§7.5) still bound how much chatter happens at all.

### 7.4 The voice pipeline (per speaking clone)

```
mic PCM ─▶ gateway STT ─▶ turn detection ─▶ gateway llm.php
(streaming, sentence-split in Axon) ─▶ gateway tts.php per sentence
─▶ PCM to client playback + subtitles + vowel/viseme hints
     personaName/personaVars on every LLM call;
     clone data injected by gateway; route Cortex/cloud invisible
```

This is today's `app.c` pipeline shape — streaming, sentence-level —
with the provider modules replaced by gateway calls (§5.3).
Sentence-level streaming is the key mechanism; keep it.

**Latency (designed 2026-12-12).** Voice conversation dies
above roughly a second of delay. **Target: under ~1 s** from
the user stopping speaking to the clone starting to answer;
over ~2 s feels broken. Every hop — client, Axon, PHP
gateway, Cortex or cloud, back — spends part of that budget.
The gateway's share is designed in `yvonta-api-design.md`
§5.3; Axon's measures:

- **Instrument first, measure before optimizing.** Timestamp
  each boundary and log milliseconds via `E(...)` debug
  logging: audio end received in Axon, request sent to
  gateway, first LLM token back, first audio chunk back,
  first PCM sent to client. One line per stage per turn.
  Then fix the biggest number instead of guessing — expected
  big spenders are LLM time-to-first-token and TTS, network
  hops are small if co-located.
- **Stream everything, never wait for complete results.**
  STT partial transcripts while the user still talks (when
  the gateway/Cortex supports them), LLM token streaming
  (`llm.php` already streams), and **sentence-by-sentence TTS
  pipelining**: start TTS on the first complete sentence
  while the LLM is still generating the rest. The clone
  starts speaking while it is still thinking — the single
  biggest perceived-latency win, roughly halving it. Axon
  sentence-splits the token stream and must not buffer a
  turn into a complete response anywhere.
- **Warm connections.** Persistent keep-alive connections
  Axon → gateway (and gateway → Cortex, API side); no new
  TLS handshake per request — a handshake costs 100–300 ms,
  up to a third of the budget spent on nothing.
- **Co-locate.** Axon, gateway and Cortex in the same
  datacenter or region; another continent adds 80–150 ms
  per round trip and the pipeline has several. (Deployment
  §12; regional Axon later must keep this pairing.)
- **Latency-aware spill.** Gateway load routing also spills
  when Cortex queueing would break the budget, with session
  stickiness so the voice never changes mid-conversation
  (`yvonta-api-design.md` §5.1, §5.3). Axon sees nothing but
  timing.
- **Hide what is left.** A **listening/thinking state** in
  the protocol (clone state, §7.2; packet type from the 7+
  range, §10, **[DECISION]** exact shape with Aura/EgoLink):
  the clone nods, blinks and shows thinking within ~200 ms
  of speech end, which feels responsive even if the voice
  starts at 900 ms. Aura already has the animation side.
- **Order of work:** instrument → sentence pipelining →
  warm connections / co-location (§15 steps 2 and 4).

Barge-in: user speech during clone speech → abort gateway TTS/LLM
streams, truncate turn, mark interruption in the transcript
write-back. **[DECISION]** whether the clone "hears" its own
interrupted sentence as said or unsaid — recommendation: transcript
keeps what was actually played. Aborted gateway calls and credit
settlement: gateway refunds unsettled reservations
(`yvonta-api-design.md` §8.3); Axon must actually abort, not just
stop listening, or it pays for audio nobody hears.

Lip-sync: Aura and EgoLink already estimate vowels client-side from
audio (RMS/peak). Optionally Axon can send viseme timing with PCM if
the gateway ever provides alignment. Phase 1: client-side vowel
detection only (exists). Phase 2: server hints.

### 7.5 Who talks to whom (scheduler)

The reality's conversation scheduler decides turns so clones don't
all speak at once and conversations feel alive, within world rules
and credit reality (§5.5):

- **User ↔ clone:** user speaks (push-to-talk or VAD),
  nearest/addressed clone answers. Addressing: gaze/proximity in 3D,
  name mention, or tap in app. `invars.conversationpartner` updates
  per turn so the gateway injects the right relationship context.
- **Clone ↔ clone:** scheduler pairs/groups idle clones (proximity,
  world rules), runs a bounded exchange (max turns, topic seeded
  from world events), then cools down. Cost control: clone-clone
  chatter is the main credit driver — budget per reality
  (turns/minute) enforced by Axon, hard brake is the token balance.
  Only nearby visitors in the same room hear audio, at distance
  volume (§7.3); transcript still written back if rules allow.
- **Group:** one floor-holder at a time per group; others listen
  (their history window receives the transcript; the gateway still
  injects each clone's own data per call). Interruption rules by
  autonomy level.
- **Fairness/anti-loop:** no clone monopolizes; repeated-topic
  detection; scheduler can inject world events ("it starts to snow")
  as conversation seeds via `personaVars`.

### 7.6 Personality and memory — not Axon's job anymore

Earlier drafts had Axon assembling the prompt from session context.
That is **removed**: clone data is added to the API request
server-side (`yvonta-api-design.md` §5.2). Per turn Axon sends
`personaName`, `personaVars`/`invars` (location, clothing, datetime,
conversationpartner) and the live message history; the gateway
renders personality + selected memories + relationship notes into
the provider request, identically for EgoLink, Aura/Axon and future
clients. Axon's quality duties shrink to: correct vars, clean
history window, good turn-taking, faithful transcript write-back.
Memory extraction, storage and recall live in the Yvonta API. This
keeps the most trust-sensitive logic in one place, next to the data,
and keeps personality/memory out of Axon RAM and logs.

---

## 8. Realities, load balancing, scaling (proposed)

### 8.1 Reality as the scaling unit

A reality holds bounded live state: ≤ N participants, ≤ M speaking
clones, one scheduler. Load is therefore predictable per reality. A
world with more visitors than one reality holds simply runs more
realities (parallel copies), on the same or different Axon hosts;
friends are routed to the same reality by invite/party code (issued
via the API). A resident clone exists in exactly one reality at a
time (consistency rule — no clone in two places); which reality
holds it is tracked via API storage today, dedicated methods later;
Axon enforces locally.

Note the two different load problems, solved in two different
places: **AI load** (GPU/provider capacity) is balanced by the
gateway's Cortex/cloud routing (`yvonta-api-design.md` §5.1);
**presence/movement/conversation load** (participants, simulation
tick, nearby sets, scheduler, sockets) is
balanced by realities across Axon processes. Axon never balances AI
load and the gateway never balances presence.

### 8.2 Placement

Because Axon is stateless, placement is simple: any Axon host can
run any session it can assemble from the API. Two workable models
**[DECISION]**:

- **Client directed:** client asks the Yvonta API first, gets told
  which Axon host/reality to connect to, then presents credentials
  there. Best control; needs new API surface (placement/heartbeat
  endpoints do not exist yet, §5.4).
- **Any-Axon accepts:** client connects to any Axon (load balancer);
  that Axon assembles the session and either runs it (new reality or
  local reality with capacity) or redirects to the host holding the
  reality. Simpler client; Axon needs a redirect message (§10) and
  hosts need to find each other.

Start with one process (§8.3 Phase A/B) and design placement only
when a second host is real. Load inputs when needed: participants,
speaking clones, gateway call latency/queueing as seen by Axon, CPU.

### 8.3 Growth path

1. **Phase A (now):** one Axon process, one persona, direct providers
   / dev fallback. Working slice.
2. **Phase B:** hello auth + session assembly from the real API;
   gateway AI path; transcript write-back; credits respected. Still
   one process, many sessions, then many realities (threads).
3. **Phase C:** multiple Axon processes/machines; placement (§8.2);
   Cortex capacity grows behind the gateway independently. No data
   migration — Axon has no data.
4. **Phase D:** regional placement, clone migration between
   realities.

Design rule for all phases: Axon hosts communicate with the rest of
the system only through the Yvonta API and buspackage, so Phase C is
deployment, not redesign.

### 8.4 Failure behavior

Covered in §5.7. Summary: API down at hello → no new sessions.
Gateway down mid-session → honest error, movement/presence continues,
write-back queues. Credits out → graceful wind-down (§5.5). Axon
crash → reconnect anywhere, re-assemble, resume from stored
transcript. Bye (type 6) or disconnect → transcript flushed, participant removed
from nearby sets; clone stays in
world (resident) or leaves (visitor), per world rules.

---

## 9. The AI interface: gateway client, not provider layer

There is no provider layer in Axon anymore. What replaces it is one
module, `yvontaapi.c/.h`, speaking to the real API exactly as
EgoLink does (`yvonta-api-design.md` §3, §4):

| Stage | Axon calls | Gateway routes to | Axon sends |
|---|---|---|---|
| STT | gateway STT endpoint (form, Whisper-shaped) | Whisper (Cortex) / Grok STT backup | mic audio file/chunks, language hint, `Api-Token` |
| LLM | `POST /appapi/v2/llm.php` (streaming) | Ollama (Cortex) / Grok LLM backup | `personaName`, `personaVars`, messages, stream flag |
| TTS | `POST /appapi/v2/tts.php` | Chatterbox (Cortex) / ElevenLabs backup | sentence text, `voice` from `presona`, format, language |

Interface contract inside Axon (formalize the callback shape the
code already uses, now against the gateway):

- **STT:** begin turn → buffer PCM → submit → final text (partials
  if/when gateway supports them). Language hint in, text out.
- **LLM:** chat stream with token/sentence/complete callbacks →
  cancel (abort HTTP). History window owned by clone runtime (live
  RAM); long-term memory is gateway-injected, never Axon's.
- **TTS:** submit sentence → read PCM 16000 audio blocks with
  sentence pointer (subtitles) → abort on barge-in. Format decided:
  PCM 16000 from the gateway (§5.3); no MP3 decoder in Axon.

Audio format contract, decided by Dirk (2026-12-12): **PCM 16000
everywhere** — PCM s16le mono 16 kHz on the socket, into gateway
STT, out of gateway TTS, no resampling inside Axon. The Yvonta API
does not support PCM 16000 yet; implementing it is API-side work
(§5.3). Per-recipient distance gain (§7.3) is applied to these
samples in Axon before sending.

What happens to the existing provider modules: frozen as dev
fallback (§5.6), not extended, retired in a cleanup step once the
gateway path is proven. `llmmanager`'s function-pointer pattern
remains a style reference (§14), not a living abstraction. The
empty `yvontallm/stt/tts` placeholders are deleted or repurposed in
that cleanup — Cortex behind the gateway is the self-hosted stack,
and Axon does not need clients for it.

Voice identity: one clone = one `voice` id from `presona`; gateway
maps it to Chatterbox sample / ElevenLabs voice id
(`yvonta-api-design.md` §5.2). Voice cloning is an API endpoint
(§4.4 there), never an Axon concern. Consent for cloning a voice is
recorded in the API (§11).

Cost/quality routing: gateway policy, invisible to Axon
(`yvonta-api-design.md` §5.1). Axon's only routing-adjacent duties:
timeouts that tolerate spill, aborts that actually abort, retries
that don't double-debit (§5.5), and scheduler budgets (§7.5).

---

## 10. Protocol (buspackage, evolved)

Keep buspackage: shared with Aura and EgoLink, simple, adequate.
The type enum already exists in Aura; Axon adopts the shared
definitions instead of raw numbers. Decided types (Dirk,
2026-12-12):

| Type | Name | Direction | Payload |
|---|---|---|---|
| 0 | `BUSPACKAGEMT_NONE` | — | — |
| 1 | `BUSPACKAGEMT_CHAT` | both | text |
| 2 | `BUSPACKAGEMT_PCM` | both | PCM 16000 s16le mono chunk + speaker sub-header |
| 3 | `BUSPACKAGEMT_ENDSTREAM` | client→server | end of speech turn |
| 4 | `BUSPACKAGEMT_MOVEMENT` | both | client→server: `BUSPACKAGEMOVEINPUT` intent; server→client: nearby `BUSPACKAGEMOVESTATE` list (§7.2) |
| 5 | `BUSPACKAGEMT_HELLO` | client→server | `BUSPACKAGEHELLO`: `apikey[128] + creatureid[128]` |
| 6 | `BUSPACKAGEMT_BYE` | client→server | **empty** |
| 7+ | welcome, subtitle, clone state, world event, error, ping/pong, join/leave, conversation control, redirect | mostly server→client | JSON control payloads; exact numbers agreed with Aura/EgoLink in the step that adds them |

Rules:

- **Hello first:** first package from a client must be hello
  (type 5). `creatureid` is a token identifying the user within
  the Api-Token holder's app — **not a session id**; no
  `sessionid` field is added to the struct, ever. Axon forwards
  `apikey + creatureid` to the Yvonta API and assembles the
  session (§5.1) before any audio or movement is accepted. No
  hello, no session (dev fallback excepted, §5.6). Aura's hello
  exists but is never sent today (ordering bug + empty
  credentials, §2.2 — Aura-side fix); EgoLink needs hello added.
- **Bye ends it:** type 6, empty payload, flush + leave + free
  (§5.1 step 6). Disconnect without bye is equivalent.
- **Axon adopts the shared definitions:** `BUSPACKAGEMT` enum,
  `BUSPACKAGEHELLO`, movement structs (§7.2) added to Axon's
  `buspackage.h` matching Aura byte-for-byte; dispatch by enum,
  no raw `1`/`2`/`3` in `app.c`.
- **Validate everything:** magic, version, `payloadlen ≤ 4096`,
  type known, hello payload exactly 256, bye payload exactly 0,
  movement input finite and clamped to -1..1. Reject and count
  violations; disconnect repeat offenders.
- **Versioning:** `version` field actually set (today often 0);
  server accepts current and previous; hello negotiates.
- **Serial:** per-connection sequence for ordering/loss detection;
  movement updates are latest-wins (a dropped tick is replaced by
  the next, never retransmitted).
- **Addressing:** PCM packages carry speaker participant id in a
  small fixed sub-header; gain is already applied per recipient
  by Axon (§7.3), so clients play as received. Today PCM is
  anonymous broadcast — that ends with rooms/distance routing.
- **Backpressure:** per-session send ring (`packagering` exists);
  slow client drops movement updates first, audio second, never
  blocks the reality tick.
- **No CRUD over this protocol:** clone/world/account/credit
  management is app ↔ Yvonta API. Axon's protocol is live
  conversation, movement and presence only.
- **Spelling is protocol:** `presona` and `parrent_id` on the API
  side, `creatureid`/`apikey` field names on the socket side —
  spelled exactly, renamed only in coordinated migrations (§14).

## 11. Security, privacy, safety (proposed)

Axon basic means most of this lives in the Yvonta API
(`yvonta-api-design.md` §10); Axon's duties are narrow and strict:

**In Axon**

- **Forward, don't judge:** `apikey + creatureid` are validated by
  the API during session assembly (§5.1). Axon accepts no session
  without successful resolve/`presona`/`balance` answers (dev
  fallback excepted, §5.6). Axon→API over HTTPS.
- **Credentials in RAM only:** `apikey` and `creatureid` held for
  forwarding during the session; never on disk, never in logs (log
  ids and reason codes, not credentials — `E(...)` debug output
  included), freed at teardown/bye. Note EgoLink currently logs
  the session cookie client-side — must be off in release builds
  (`yvonta-api-design.md` §2.5); Axon must never start.
- **Movement cannot be faked:** clients send intent, Axon
  integrates position (§7.2); room membership derives from
  authoritative position, so audio isolation (§7.3) cannot be
  bypassed by a modified client. Nearby-only updates also mean a
  client never receives positions outside its radius.
- **TLS (wss)** in production — libwebsockets supports it; plain ws
  only on localhost/dev. Credentials in hello make this mandatory,
  not optional. (EgoLink already uses `wss://`.)
- **Package validation + rate limits** at the socket gateway;
  per-session budgets (turns, audio seconds, chatter) enforced live;
  balance is the hard brake (§5.5).
- **Hello brute-force protection:** `creatureid` is a bearer
  credential (`yvonta-api-design.md` §2.4), so failed hello
  attempts are **rate-limited with lockout, per connection
  and per Api-Token**, making guessing slow and visible.
  Axon forwards `apikey + creatureid` for validation and
  never logs either (above); if the API adopts the
  **short-lived session-token exchange**, Axon holds that
  per-connection token instead of re-presenting the
  long-lived creatureid, and it dies with the connection.
- **Enforce what assembly gave you:** clone identity, world rules,
  autonomy level. Axon adds no permissions of its own and grants
  none the API didn't.

**In the Yvonta API (Axon depends on it)**

- **Auth:** accounts, Api-Token issue/revoke, `sessionid` lifetime
  and invalidation, password hashing, and resolving `creatureid`
  within the token holder's app. Axon never sees passwords.
  Api-Token in a shipped client is extractable — app identification
  + metering key, not a user secret; `creatureid` scopes the user
  inside that app and is a bearer credential with a full
  security design (`yvonta-api-design.md` §2.4, §10): at
  least 128-bit random generated by the API at creature
  creation (never developer-chosen or derived from user
  id/email/counter), only a SHA-256 hash stored server-side,
  shown once, scoped strictly to the issuing Api-Token pair,
  revocable/rotatable without losing the clone, expiry/
  last-used, never logged anywhere (grep all codebases for
  credential logging; EgoLink session logging off in
  release), TLS `wss`, constant-time hash compare, optional
  short-lived session-token exchange. **Must be in before
  outside developers** — issued creatureids cannot be taken
  back afterwards.
- **Authorization:** owner controls clone; stewards (family) with
  scoped rights; world owners moderate. Decided API-side; Axon
  enforces the assembled result.
- **Clone data sensitivity:** face GLB, voice, persona, memories in
  remote storage = biometric + intimate data. `permission`/
  `group_id` defaults private, `getdata` enforces ownership
  server-side, export/full delete for owners. Axon receives only
  identity + voice + live conversation, which limits exposure by
  design. Cloud spill of clone prompts is governed by gateway
  consent (`yvonta-api-design.md` §5.2).
- **Consent:** cloning yourself = your consent. Cloning another
  person (including deceased loved ones) needs a clear policy
  **[DECISION]** — who may create, who may steward, how
  disputes/removal work. The API must support takedown and
  stewardship; Axon must honor mid-session revocation if the API
  signals it **[DECISION]** channel (gateway error on next AI call
  is the simple v1: a revoked clone simply stops being voiced).
- **Children:** family-friendly worlds exist (Santa!); age-appropriate
  defaults and memory-retention rules are decided in the API and
  delivered as world rules **[DECISION]** policy.
- **Provider keys:** exist only in the gateway/Cortex. Axon config
  holds none (dev fallback excepted, §5.6), Axon logs contain none,
  clients never receive any.

---

## 12. Deployment & operations (proposed)

- **Docker:** one small image for Axon (like Womb). Full private
  stack compose: Yvonta API (PHP) + Cortex + Axon + Womb, so
  `docker compose up` gives a private clone server. Axon container
  needs no volume — stateless is a deployment feature. GPU belongs
  to Cortex, not Axon.
- **Config:** Axon env config shrinks to process concerns: listen
  port, TLS certs, Yvonta API base URL, limits, log level, dev
  fallback on/off. Provider/persona env vars remain only for dev
  fallback. Keep `PERSONASERVER_*` prefix or migrate to `AXON_*`
  with backwards compatibility **[DECISION]**. Validate at startup,
  fail loudly with the missing variable named (today's behavior —
  keep).
- **Build:** CMake as today; ASan as `-DAXON_ASAN=ON` option, off in
  release; `-Wall -Wextra` clean; version string in binary and
  welcome package. Dependencies stay: pthread, libwebsockets,
  libcurl, cjson. No database, no provider SDKs.
- **Observability:** structured logs via existing `log` module
  (levels, module tag, session/clone/reality ids — never
  credentials), metrics counters (sessions, realities, turns,
  gateway call latency/errors per stage, write-back queue depth,
  insufficient-credits refusals), health endpoint. Latency per
  pipeline stage — conversation feel is the product, and gateway
  latency is now part of it (§7.4).
- **Backups:** none for Axon (nothing stored). Backups, export and
  restore are Yvonta API concerns. Axon hosts are cattle: replace,
  don't repair.

---

## 13. Testing (proposed)

- **Unit:** parsers (`commons`), buspackage validation (hello
  exactly 256, bye exactly 0, movement clamping), hello parsing,
  movement integration (intent → acceleration → position, speed
  caps), nearby-set selection, room membership, distance gain,
  JSON-RPC/gateway response parsing (including the double
  `code/message/data` convention), scheduler turn logic.
- **Contract:** mock Yvonta API/gateway implementing the real
  shapes — creature resolve, `presona`, `balance`,
  `getdata`/`putdata`, `llm.php` stream, `tts.php` returning
  **PCM 16000**, STT, refusal and insufficient-credits cases,
  downtime → Axon behavior for every §5.7 failure mode, without
  real credentials or credits. This mock is the test partner
  while Cortex is offline (§5.6). Build it from EgoLink's proven
  shapes, not from imagination; debug via `E(...)` logs.
- **Integration:** mock gateway (scripted STT/LLM/TTS responses) →
  full conversation without cloud keys, GPU or credit spend;
  Aura/EgoLink protocol simulator (headless client) for hello/bye,
  movement intent → nearby updates, room audio isolation,
  distance gain and conversation tests.
- **Load:** simulated realities with N clones chattering; measure
  scheduler budgets, write-back queue behavior, gateway latency
  under load, and credit burn rate per reality before real users do.
- **Golden conversations:** fixed persona + scripted inputs →
  expected behavior checks (not exact text): stays in character,
  respects world rules and budgets, winds down gracefully at zero
  balance.

---
## 14. Coding style contract (from Dirk's code)

New code must look like Dirk wrote it. Observed conventions in Axon (and Aura):

**Dirk's style rules (stated by Dirk, 2026-12-12 — the contract):**

- **Function names are CAPITALS:** `FILENAME_FUNCTIONNAME` — the
  only underscore is the one after the filename; the function part
  has no underscores. Example: `YVONTAAPI_CREATE`,
  `YVONTAAPI_SENDHELLO`, `REALITY_TICK`.
- **Each `.h`/`.c` file group simulates a class** (C has no
  classes): it has **one typedef struct** holding the properties
  of all functions in that file group, and the struct name is the
  filename in CAPITALS. Example: `yvontaapi.h/.c` → `YVONTAAPI`,
  `reality.h/.c` → `REALITY`. Protocol data structs in
  `buspackage.h` (`BUSPACKAGE`, `BUSPACKAGEHELLO`, movement
  structs) are the existing exception: wire format, not a class.
- **Headers use `#pragma once`**, not `#ifndef` include guards.
- **The properties variable is always lowercase `v`** (short for
  variables): member functions take `MODULE *v` as first parameter
  and use `v->...` throughout. Not `client`, not `config`, not
  `session` — `v`.
- Pure C11, one module per `.c/.h` pair, `MODULE_CREATE` /
  `MODULE_DESTROY` lifecycle.
- `BOOL` / `TRUE` / `FALSE` from `commons.h`; early returns on
  NULL/invalid.
- Constructor pattern: `malloc` → NULL check → `memset` 0 → init →
  return `v`; on failure free what was allocated and return NULL.
  Destructor NULL-safe.
- Callback-driven streaming (token/sentence/complete; audio block
  handler).
- Function-pointer tables where a switch is needed (`llmmanager`
  pattern) — a style reference now; provider switching itself
  lives in the gateway, not Axon (§9).
- Configuration via `COMMONS_GETENVIROMENTOR(name, default)`; fail
  loudly.
- Logging/debug via the `E(...)` macro from `log.h` (`LOG_MSG`),
  not scattered `printf` (except `main`'s log callback itself).
- Includes grouped: system, then project. Blank line between
  statements is common in Dirk's hand-written files; braces on
  their own line in older files (`main.c`, `app.c` style), compact
  K&R in some newer provider files. **[DECISION]** pick one brace
  style for new code — recommendation: match the file you are
  editing; new files use the brace-on-own-line style of
  `main.c`/`clonemanager.c`.
- Comments: short, explaining *why*; Dutch comments exist and are
  fine.
- Small modules, no framework, dependencies only: pthread,
  libwebsockets, libcurl, cjson. No database, no provider SDKs.

**Defects, not style — do not copy**

- Unchecked `payloadlen`/magic/version; `payload[payloadlen] = '\0'` without
  bounds check.
- Empty hardcoded credentials; broadcast-to-all where addressing is needed.
- Provider keys/persona in Axon config as the production path (dev fallback
  only, §5.6). Direct provider calls bypassing the gateway, its
  clone-data injection, routing and credit metering.
- Typos that become API (`RECIEVE`, `GETENVIROMENTOR`, `verlocity`,
  `APPEARENCE` in Aura; `presona`, `parrent_id` in the Yvonta API):
  keep existing names for compatibility, spell new names correctly,
  rename old ones only in a dedicated step with all clients updated
  in the same step.
- ASan always on; old copies in tree (`ollama-old1.c`) — archive or delete in
  a cleanup step.
- Mixed `bool`/`BOOL` — new code uses `BOOL` at module boundaries.

Rule for AI-assisted code (learned the hard way): before writing a module,
read two existing modules end-to-end and mirror their layout, blank lines,
comment density, and function build-up. Style mismatch is a defect.

---

## 15. Roadmap — steps Dirk approves one by one

Build order per Dirk: **Yvonta API first, then Axon, then Womb, then
Aura.** The API finishing order lives in `yvonta-api-design.md` §9
(confirm real surface → secrets out of code → clone management →
memory methods → credits → routing policy → Axon-facing pieces →
consistency → versioning). Axon steps below assume the API pieces
they name; no step starts before Dirk approves it, existing code
untouched except where the step says so, server working after every
step.

**Axon steps (after the API pieces they depend on):**

1. **Buspackage definitions + hello/bye + movement state**
   (proposed first Axon step). Axon adopts the shared definitions
   from Aura: `BUSPACKAGEMT` enum (hello 5, movement 4), adds
   `BUSPACKAGEHELLO` (`apikey[128] + creatureid[128]`) and **bye
   type 6, empty payload**; dispatch by enum instead of raw
   numbers; validate every package server-side (hello exactly
   256, bye exactly 0, `payloadlen ≤ 4096`); set version/serial.
   Movement state per participant (position, direction, speed,
   acceleration, animation/state) with authoritative integration
   of client intent and nearby-only state replies (§7.2), debug
   via `E(...)`. No AI behavior change for Santa; hello is parsed
   and logged, session assembly lands in step 3. Aura `SENDHELLO`
   ordering fix + real credentials, EgoLink hello, in the same
   step where shapes change.
2. **Yvonta API client + mock gateway.** `yvontaapi.c/.h` (Dirk's
   style, §14): creature resolve, JSON-RPC (`presona`, `balance`,
   `getdata`/`putdata`) and gateway AI (`llm.php` stream,
   `tts.php` PCM 16000, STT), `apikey` forwarding, double error
   convention. **Warm keep-alive connections** to the gateway
   from the start (§7.4 latency). Mock gateway from EgoLink
   shapes for tests (§13) — the test partner while Cortex is
   offline. Not yet wired into the live path.
3. **Hello auth + session assembly.** Hello `apikey + creatureid`
   forwarded to the API; Axon assembles via creature resolve +
   `presona`/`balance` (§5.1), refuses cleanly on bad apikey/
   unknown creature/unknown persona/zero balance; **failed-hello
   rate limiting + lockout** per connection and per Api-Token
   (§11, creatureid security); bye flushes and leaves. Dev
   fallback (§5.6) keeps offline Santa working.
4. **Gateway voice path.** Clone runtime talks through `llm.php` /
   `tts.php` / STT instead of direct providers; sentence streaming
   and barge-in abort preserved; **latency instrumentation**
   (`E(...)` timestamps per boundary, §7.4) lands with this
   step, then **sentence-by-sentence TTS pipelining** tuned
   from those numbers toward the under-~1 s target; credits
   debited by gateway, insufficient-credits wind-down (§5.5).
   Santa becomes a persona record. Legacy provider modules
   frozen to dev fallback.
5. **Transcript write-back.** `putdata` category convention,
   worker queue, §5.7 failure behavior (API down mid-session, queue
   bounds). Test against mock with injected downtime.
6. **Per-clone runtime.** `app.c` pipeline generalized: N clones,
   each with own persona/vars/history window; user talks to *a*
   clone, not *the* server. No provider keys, no prompts in Axon.
7. **One world, one reality, rooms + spatial audio.** World
   definition + rules fetched from API storage (or world methods
   if API step landed); movement state from step 1 becomes
   multi-participant with nearby sets; rooms (abstract model
   §7.3 until Dirk's map API lands) as hard audio isolation;
   TTS/voice volume by distance, gain applied per recipient in
   Axon; join/leave via nearby set. Clients render multiple
   clones.
8. **Conversation scheduler.** Clone↔clone chatter with budgets,
   group floor control, barge-in polish, world events. Resident
   clones voiced under world authority; credit ownership decided
   before this step (§7.1).
9. **Multiple realities + placement.** Capacity, party routing,
   load reporting (new API surface if needed, §8.2), metrics. Still
   one process; then multi-process is deployment (§8.3).
10. **Cleanup.** Retire legacy provider modules and empty `yvonta*`
    placeholders, ASan build option, README with build/run docs,
    protocol spelling migration only if coordinated with clients.
11. **Scale-out (when needed).** Multi-process/regional Axon,
    Docker compose production profile, observability hardening.

Then **Womb** (wearables/API shape alignment with EgoLink's POST
forms, `yvonta-api-design.md` §4.5) and **Aura** (hello auth,
clonewomb in Dirk's style, idle/camera work) — each with its own
design/step approval. Removed from earlier roadmaps: provider
managers and Whisper-in-Axon (Cortex + gateway own AI), session-start
contract and mock of an invented API (real API instead), storage/
auth/billing in Axon (API owns them).

---

## 16. Open decisions for Dirk

Answered since the previous revision — removed: API key vs user key
semantics (`Api-Token` = app/developer, `sessionid` = user on
app/API calls, `yvonta-api-design.md` §2); session-start contract
(doesn't exist, assemble from creature resolve +
`presona`/`balance`, §5.1); provider keys handed to Axon (never —
gateway proxy, §9); provider defaults/fallback in Axon (gateway
routing policy, `yvonta-api-design.md` §5.1); prompt/memory
assembly location (gateway server-side, §7.6); Whisper service
shape in Axon (Cortex, behind gateway).

Answered 2026-12-12 evening (Dirk) — removed: hello payload shape
(stays `apikey[128] + creatureid[128]`, no `sessionid` field;
`creatureid` = user token within the Api-Token holder's app, §5.1,
§10); bye (type 6, empty payload); TTS/sample rate (**PCM 16000
everywhere**, API implements support, §5.3, §9); protocol type
numbers 0–6 (Aura enum + bye, §10); coding style rules (§14);
movement authority (Axon integrates intent, nearby-only replies,
§7.2); room audio isolation (hard boundary, §7.3).

Still open, Axon-specific:

1. Creature resolve: what API method takes `apikey + creatureid`
   and returns user/clone/world context? (API finishing work,
   §5.1; mock implements the shape meanwhile.) Creatureid
   security is designed (§11, `yvonta-api-design.md` §2.4) —
   remaining: expiry length, who may revoke, short-lived
   session-token exchange in v1 or later?
2. Movement numbers: tick rate (proposal 10 Hz), nearby radius
   (proposal 30 m), hearing radius (proposal 20 m), speed caps per
   state, attenuation curve (§7.2, §7.3) — tune with Aura/EgoLink.
   Presence visibility across rooms: see-but-not-hear (proposal)
   or rooms hide presence too (§7.3)? Map/room geometry format
   when Dirk adds the map API.
3. STT partials: finalize-per-turn in v1, streaming partials when
   gateway/Cortex supports them? (Latency §7.4 wants partials;
   v1 can still hit the budget with sentence pipelining.)
4. Insufficient-credits UX: clone speaks a line, client shows error,
   or both? Exact wind-down behavior (§5.5)?
5. Dev fallback (§5.6): keep after gateway path is proven (demo/
   offline mode), default off?
6. Placement model (§8.2): client directed by API, or any-Axon
   accepts and may redirect? Only when a second host is real.
7. Clone autonomy default in worlds: responsive or social? When is
   `resident` in scope, who starts a reality with resident clones
   but no visitors, and whose credits pay for resident chatter?
8. Transcript/memory category convention on `putdata`, or wait for
   dedicated memory methods (API finishing order)?
9. Mid-session revocation channel: gateway error on next AI call
   (simple v1) or explicit push to Axon?
10. Consent/stewardship policy (API side): who may create/steward/
    delete a clone of another person, including after death?
11. Children in worlds: memory retention and content defaults
    (decided in API, delivered as rules)?
12. Env prefix: keep `PERSONASERVER_*` or migrate to `AXON_*`? Brace
    style for new files (recommendation in §14)?
13. JSON control payloads for types 7+ (welcome, subtitle, error,
    listening/thinking state for latency hiding §7.4, …) —
    agree together with Aura and EgoLink (§10).
14. First world to build after Santa: family home, village, memorial
    garden?

Credits pricing/payment, routing thresholds, cloud-consent default,
canonical API host and other API-side decisions live in
`yvonta-api-design.md` §12 — not duplicated here.

---

## 17. Summary

Axon today proves the hardest-feeling part: a real-time voice
conversation with a persona, streaming STT→LLM→TTS over buspackage.
This revision keeps Axon to that essence and nothing more, now
against the real Yvonta API instead of a guessed one, with Dirk's
2026-12-12 evening decisions in. The client opens with hello
(type 5): `apikey + creatureid` — creatureid a user token within
the Api-Token holder's app, not a session id, no sessionid field
added — and closes with bye (type 6, empty). Axon forwards the
pair to the Yvonta API, resolves user/clone/session context, and
assembles from `presona` and `balance`; there is no session-start
endpoint. Every AI turn goes through the PHP gateway at **PCM
16000** (API support to be implemented; mock gateway + `E(...)`
debug logging while Cortex is offline), which adds clone data to
the request server-side, routes Cortex-primary with
Grok/ElevenLabs load-based backup invisibly, and debits the
developer's credits; Axon holds no provider keys, assembles no
prompts, stores nothing. Inside a reality Axon is authoritative
for movement: clients send intent ("go left 1, top 1"), Axon
integrates position, direction, speed, acceleration and
animation/state, and replies with nearby participants only. Rooms
are hard audio-isolation boundaries (map API later, abstract room
model now), and TTS volume adapts to distance, gain applied per
recipient in Axon. `creatureid` is secured as a bearer
credential (128-bit random, hashed, scoped, revocable, never
logged, hello rate-limited — in before outside developers),
and the voice path is latency-designed: under ~1 s from
speech end to clone answer, instrumented first, streamed
sentence-by-sentence. Transcripts are written back via `putdata`;
worlds and realities, presence and conversation scheduling are
Axon's live work, with definitions and data owned by the API.
Build order: Yvonta API first, then Axon — proposed first Axon
step: buspackage definitions + hello/bye + movement state — then
Womb, then Aura. Pure C, small modules, Dirk's style (§14),
approved steps.
