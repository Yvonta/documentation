# Axon — Design Document

**Project:** Yvonta Axon server (https://github.com/Yvonta/axon)
**Status:** Design for review — read, fine-tune, approve step by step before building
**Author of project:** Dirk Jan Buter (Yvonta)
**License:** CC0 1.0

> **Revision 2026-12-12 — Axon as basic as possible.**
> Dirk's correction: API keys, sessions and such are managed by the **Yvonta API**,
> a separate service. A client connecting to Axon delivers an API key and a user
> key; Axon forwards that API key to the Yvonta API, where all clones and other
> session data are stored. Axon itself holds no accounts, no clone database, no
> session database and no memory storage. This revision rewrites the architecture,
> data model, security, roadmap and open decisions around that split. Sections
> that described a registry, SQLite storage and auth inside Axon are removed or
> moved to the Yvonta API side.

> How to read this document: every section separates **what exists in the code today**
> from **what is designed/proposed**. Nothing proposed here is built yet. Open decisions
> for Dirk are collected in §15 and marked **[DECISION]** inline.

---

## 1. Vision

Axon is the realtime runtime of the Yvonta ecosystem — deliberately the thinnest
part of it:

- **Yvonta API** is the system of record: accounts, API keys, user keys, sessions,
  clones (personality, memory, voice, avatar references), world definitions and
  rules, permissions/consent, quotas/billing. Everything that must be stored,
  owned or authorized lives there.
- **Womb** creates the body: a rigged 3D avatar (GLB, visemes, blink morphs) plus
  wearables (hair, clothing, shoes, glasses) from a photo.
- **Aura** is the client: a C/raylib application (Linux + Android) that renders the
  clone, captures microphone audio, detects vowels for lip-sync, and talks to Axon
  over WebSockets.
- **Axon** is the live moment: it accepts a client connection, asks the Yvonta API
  who this is and what session to run, then runs that session — audio pipeline,
  presence in a world, conversation routing, lip-sync data — and reports back.
  When the session ends, Axon forgets. Nothing of value is stored in Axon.

Two products run on the same Axon runtime:

1. **Clone app** — people clone themselves: their face/body (Womb), their voice,
   their personality and memories (stored in the Yvonta API). They talk with their
   own clone, and later let the clone talk with others.
2. **Afterlife worlds** — clones live in 3D worlds. Clones talk to other clones
   and to visiting users. There are multiple different worlds, each with its own
   rules. Each world has its own *reality* (its own running instance in Axon) so
   the server load can be balanced and scaled. The world *definition* comes from
   the Yvonta API; Axon only hosts the live reality.

Design goals, in order:

1. **Axon as basic as possible** — a thin, near-stateless realtime runtime. If a
   feature needs storage, identity or permission logic, it belongs in the Yvonta
   API, not in Axon. Axon can be restarted, replaced or multiplied without data
   loss, because it owns no data.
2. **Real-time conversation feel** — low latency from speech to spoken reply,
   streaming at every stage, barge-in (interrupt the clone by speaking).
3. **Provider independence** — cloud providers (Grok, ElevenLabs) for testing and
   quality; a fully self-hosted stack (Whisper STT, Chatterbox TTS, Ollama LLM)
   for independence, privacy, and cost control. Which providers a session uses —
   and the keys for them — comes from the Yvonta API per session.
4. **Many clones, many worlds** — realities are the scaling unit; add Axon
   processes/machines to add capacity, without a rewrite and without migrating
   data (there is none in Axon).
5. **Privacy by design** — a clone is the most personal data there is: face, voice,
   memories, personality. It is stored once, in the Yvonta API, under the owner's
   control. Axon sees only what a live session needs, only while it runs.
   Self-hosting the whole stack must always remain possible.
6. **Dirk's code, Dirk's style** — pure C11, small modules, no heavy frameworks,
   built in approved steps (see §13 for the coding style contract).

Non-goals for Axon: accounts, clone/world CRUD, memory storage, billing,
photorealistic rendering (Aura renders), a general game engine, public social
network features. Those belong to the Yvonta API or the clients.

---

## 2. What exists today (code as-is)

Axon today is a working single-persona voice server in C11. Facts from the repo
(`main`, 6 commits):

### 2.1 Modules

| Module | Role today |
|---|---|
| `main.c` | Entry point. Creates log, app, WebSocket server on **port 8079**, runs tick loop, SIGINT shutdown. |
| `app.c/.h` | The persona pipeline: owns one STT, one LLM, one TTS; routes incoming packages; ticks STT/LLM/TTS. Persona is one global system prompt (default: Santa Claus). |
| `websocketserver.c/.h` | libwebsockets server; send helpers: to one, to all, to others; chat and PCM variants. |
| `wssession.c/.h` | Per-connection session: `wsi`, package ring buffer, reassembly state — plus early 3D fields (`px,py,pz`, velocity, `animation`, `pose`). |
| `wssessionmanager.c/.h` | Tracks connected sessions. |
| `buspackage.c/.h` | The wire protocol struct (see §2.2). Shared with Aura. |
| `bus.c/.h` | Thread-safe circular queue of packages (mutex + condvars). Present, lightly used. |
| `packagering.c/.h` | Ring buffer of packages per session. |
| `grokstt.c/.h` | Grok realtime STT client (curl WebSocket): buffers audio chunks per turn, accumulates transcript, finalize turn. |
| `grokllm.c/.h` | Grok LLM client, streaming tokens/sentences. |
| `ollama.c/.h` | Ollama LLM client, same interface as Grok. (`ollama-old1.c` is an old copy.) |
| `llmmanager.c/.h` | Provider switch for LLM: function-pointer table (`LLM_CREATE`, `LLM_CHATSTREAM`, …), selected by env var. **This is the seed of the provider abstraction.** |
| `elevenlabstts.c/.h` | ElevenLabs streaming TTS: sentence queue, PCM blocks, barge-in reset. |
| `chatterboxtts.c/.h` | Chatterbox streaming TTS client with the **same shape** as ElevenLabs (sentence queue, 4096-byte PCM blocks, subtitle pointer, reset/cancel). **Exists in the repo but is not yet in `CMakeLists.txt` and not wired into `app.c`.** |
| `yvontallm.*`, `yvontastt.*`, `yvontatts.*` | Empty placeholder files — the intended home of the self-hosted provider clients. Note: a future `yvontaapi` client module (Axon → Yvonta API) is a different thing from these provider clients; do not confuse the names (§4). |
| `commons.c/.h` | Defensive parsers, env-var-with-default (`COMMONS_GETENVIROMENTOR`), `BOOL/TRUE/FALSE`. |
| `log.c/.h`, `linkedlist.c/.h` | Logging (callback + optional in-memory list), thread-aware linked list. |
| `config.h` | Empty. Configuration is via environment variables (see §2.3). |

Dependencies (`CMakeLists.txt`): C11, `pthread`, `libwebsockets`, `libcurl`, `cjson`.
AddressSanitizer is compiled in by default (`-fsanitize=address`) — good for
development, must become a build option for production. Note what is **not** a
dependency and, per this revision, must not become one: no database library, no
password-hashing library, no storage engine. Axon stays basic.

### 2.2 Wire protocol today (buspackage)

Packed binary struct, 16-byte header + up to 4096-byte payload:

```
offset 0   uint32  fixed       magic (0xDEADBEEF on the Aura side)
offset 4   uint16  version
offset 6   uint16  type
offset 8   uint32  serial
offset 12  uint32  payloadlen
offset 16  uint8   payload[4096]
```

Package types in use today (`app.c`): `1` = text/chat, `2` = PCM audio chunk,
`3` = audio stream finished (finalize STT turn). Server sends chat text and PCM
audio back — currently **broadcast to all connected clients**
(`WEBSOCKETSERVER_SENDCHATALL`, `SENDPCMALL`), and user audio is relayed to
*others* (`SENDPCMOTHERS`), which already hints at multi-user rooms. The Aura
hello packet carries empty credentials today; per this design it will carry the
API key + user key (§5).

### 2.3 Configuration today

Environment variables with `PERSONASERVER_` prefix, example in
`config/axon-example.conf`: ElevenLabs key/voice/model, STT key/model, LLM select
(`grok`|`ollama`), LLM base URL/key/model/max-history/system-prompt. The example
already shows Ollama at `http://localhost:11434` with `gemma2:2b` as the
self-hosted alternative to Grok.

Per this revision, most of that configuration leaves Axon: provider keys, voice,
model and system prompt become per-session data delivered by the Yvonta API (§5).
What remains in Axon's own config is only how to reach the Yvonta API and how to
run the process itself (port, TLS, limits, log level) — plus, for local testing
without a Yvonta API, an optional dev fallback (§5.5).

### 2.4 Honest limits of today

- **One persona for everybody.** One global STT/LLM/TTS and one system prompt.
  Every connected client talks to the same Santa, and hears every reply.
- **No identity.** No accounts, no authentication, no clone ownership. The Aura
  hello packet carries empty credentials. (Fix: keys forwarded to Yvonta API, §5 —
  Axon still does not grow its own auth system.)
- **No persistence.** Conversation history lives in RAM (LLM history, max 32).
  Restart = amnesia. Per this revision that is no longer a defect to fix in Axon:
  persistence is the Yvonta API's job. Axon must only learn to *report* transcripts
  and memory updates back before it forgets (§5.3).
- **No worlds yet.** `APP` has `world`, `room`, `goal` fields and `WSSESSION`
  has position/velocity/animation/pose — the seeds are there, unused.
- **STT is Grok-only; TTS is ElevenLabs-only in the build.** Chatterbox code
  exists but is not compiled in; Whisper does not exist yet; `yvonta*` are empty.
- **Protocol validation is thin** (payload length / magic / version must be
  checked server-side too; the same class of bug was found in Aura).
- **README is one line.** No build/run documentation yet.

None of this is a criticism: it is a working vertical slice — microphone in,
Santa speaks back — which is exactly the right foundation. The design below
grows it into the full runtime without throwing the slice away, and without
growing Axon into a second backend.

---

## 3. The split: Yvonta API owns data, Axon runs the moment

### 3.1 Responsibilities

| Concern | Yvonta API (system of record) | Axon (realtime runtime) |
|---|---|---|
| Accounts, API keys, user keys | **Owns**: issue, revoke, scope | Receives keys from client, forwards for validation, never stores them beyond the session |
| Sessions | **Owns** session records: who, which clone/world, started/ended, usage | Holds the live connection + runtime state for the session's duration only |
| Clones | **Owns**: personality, memory, voice config, Womb avatar/wearable refs, owner, stewards | Receives a session-scoped clone context; runs its pipeline; reports transcripts/memory updates back |
| Worlds & rules | **Owns** definitions: rules JSON, visibility, members, capacity | Hosts live realities from those definitions; enforces rules during the session |
| Permissions/consent | **Owns**: who may talk to/embody/steward a clone, world membership | Enforces the answer it was given for this session; decides nothing itself |
| Provider config & keys | **Owns**: per-clone/world provider selection, Grok/ElevenLabs keys, quotas | Uses the provider routing/keys handed to it for this session; holds them in RAM only |
| Billing/quotas | **Owns** | Reports usage (turns, audio seconds, provider calls) |
| Audio pipeline STT→LLM→TTS | — | **Owns** the live pipeline, streaming, barge-in, lip-sync data |
| Presence & conversation routing | — | **Owns** live positions/poses, who talks to whom, scheduler, turn-taking |
| Load balancing | Knows capacity policy; may direct clients to an Axon host | Hosts realities; reports load; accepts or refuses new realities/sessions |

Rule of thumb: **if it must survive an Axon restart, it is not Axon's.** If Axon
crashes, clients reconnect, re-present their keys, and the Yvonta API hands a
fresh session context to any Axon process. The worst loss is the current
unreported utterance — which is why reporting back is frequent (§5.3), not only
at session end.

### 3.2 What Axon keeps in memory (and only in memory)

Per live session: connection state, the validated identity (user/clone/world ids),
the clone context (personality prompt material, recalled memories for this
session, voice config), provider clients with their session keys, conversation
history window, presence state. Per reality: participants, scheduler state,
world rules copy. All of it is a cache of Yvonta API data with a lifetime of one
session/reality (§5.4). Axon writes nothing to disk except logs.

### 3.3 What got simpler because of this split

- No database, no schema, no migrations, no backups in Axon.
- No password hashing, token issuing, account recovery, email flows in Axon.
- No clone/world CRUD API in Axon; the app talks to the Yvonta API for everything
  except the live conversation.
- Scaling Axon = starting more identical processes; no data to shard or replicate.
- Security surface shrinks: Axon holds no long-term secrets and no user data at
  rest. A compromised Axon host leaks at most the sessions running on it.
- The Yvonta API can be built in whatever stack suits CRUD (it does not have to
  be C); Axon stays small C11 realtime code.

The price, honestly: Axon now depends on the Yvonta API at session start and for
reporting back. §5.6 defines failure behavior so that dependency degrades
gracefully instead of breaking conversations mid-sentence.

---

## 4. Architecture overview (proposed)

```
   Aura / app client
        │  1. connect WS, hello = API key + user key (+ requested clone/world)
        ▼
┌──────────────────────────────────────────────────────────────────┐
│ AXON  (thin realtime runtime, near-stateless, no database)       │
│                                                                  │
│  ┌────────────┐   ┌───────────────────────────────────────────┐  │
│  │  Gateway   │──▶│  Reality (live world instance)            │  │
│  │  validate  │   │   presence, conversation scheduler,       │  │
│  │  package,  │   │   rules enforcement (rules from API)      │  │
│  │  route to  │   └──────────────────┬────────────────────────┘  │
│  │  reality   │   ┌──────────────────▼────────────────────────┐  │
│  └─────┬──────┘   │  Clone runtime (per speaking clone)       │  │
│        │          │   prompt from session context, history    │  │
│        │          │   window, STT → LLM → TTS pipeline        │  │
│        │          └──────────────────┬────────────────────────┘  │
│  ┌─────▼───────────────┐  ┌──────────▼────────────────────────┐  │
│  │  Yvonta API client  │  │  Provider layer                   │  │
│  │  (yvontaapi.c/.h)   │  │  Grok / ElevenLabs (cloud)        │  │
│  │  session-start,     │  │  Whisper / Chatterbox / Ollama    │  │
│  │  report-back, usage │  │  (self-hosted) — keys per session │  │
│  └─────┬───────────────┘  └───────────────────────────────────┘  │
└────────┼─────────────────────────────────────────────────────────┘
         │  2. forward API key + user key (HTTPS, server-to-server)
         ▼
┌──────────────────────────────────────────────────────────────────┐
│ YVONTA API  (system of record)                                   │
│  accounts · API keys · user keys · sessions · clones            │
│  (personality, memory, voice, Womb avatar refs) · worlds/rules  │
│  permissions/consent · provider config + provider keys          │
│  quotas/billing · transcripts & memory store                     │
└──────────────────────────────────────────────────────────────────┘
   Womb (avatar creator): app/Yvonta API orchestrate body creation;
   Axon only receives avatar/wearable references in session context
   and passes them to clients that need to render the clone.
```

Core concepts:

- **User** — a person with an account in the Yvonta API. Owns clones. Identified
  to Axon by a **user key** presented by the client.
- **API key** — the credential the client presents to Axon, forwarded by Axon to
  the Yvonta API for validation. **[DECISION]** exact semantics: is the API key
  per app/developer (identifying the client application) with the user key
  identifying the person, or is the API key itself per user? The design works
  either way; the Yvonta API decides what the pair means. Axon treats both as
  opaque strings and forwards them.
- **Clone** — a digital person stored in the Yvonta API: identity, body (Womb
  avatar + wearables), voice, personality, memories, owner, permissions. A clone
  exists independent of any world; it *visits* or *lives in* worlds. Axon only
  ever sees a session-scoped copy of what it needs to voice the clone.
- **World** — a place with rules, defined in the Yvonta API: theme, who may enter,
  what clones may do, conversation rules, presence rules, moderation.
- **Reality** — one running instance (shard) of a world inside an Axon process:
  live simulation with its own participants, presence state, and conversation
  scheduler. A popular world runs as several realities, possibly on several Axon
  hosts; each reality is a unit of load balancing (§8). *World = definition
  (Yvonta API), reality = running copy (Axon).*
- **Session** — one client connection attached to a reality as a user-visitor or
  as the owner/puppeteer of a clone. The session *record* lives in the Yvonta
  API; the live connection lives in Axon.
- **Conversation** — a turn-taking exchange between participants (user↔clone,
  clone↔clone, group). Owned live by the reality's scheduler (§7); its
  transcript is reported to the Yvonta API.

Process model: **one Axon process** hosting gateway + N realities (threads) is
the starting point, because that is buildable and debuggable by one person.
Because Axon is stateless, scaling out later is starting more processes behind a
load balancer / Yvonta-API-directed placement (§8) — no data migration, ever.

---

## 5. Connection flow and the Axon ↔ Yvonta API contract

This contract is the heart of the revision. Axon needs a small, explicit set of
endpoints from the Yvonta API. Everything else (accounts, clone editing, world
management, billing) is between the app and the Yvonta API; Axon never sees it.

### 5.1 Session start

1. Client connects to Axon (WebSocket) and sends hello: **API key + user key**,
   plus what it wants: talk to clone X, and/or enter world Y (ids or join code),
   client info/version.
2. Axon forwards the keys and the request to the Yvonta API
   (`POST /axon/session-start`, server-to-server HTTPS; Axon authenticates itself
   to the Yvonta API with its own service credential **[DECISION]** mechanism).
3. Yvonta API validates keys, permissions, quota; creates the session record;
   returns the **session context** (see §5.2) or a refusal with a reason code.
4. Axon builds the runtime from the context: joins/creates the reality for the
   world, instantiates clone runtime(s), configures providers. Sends welcome to
   the client (session id, reality assignment, clone/world info needed to render,
   e.g. Womb avatar + wearable references).
5. Conversation runs entirely inside Axon + providers. The Yvonta API is not in
   the audio path.

If validation fails (bad key, no permission, quota exhausted, clone/world not
found), Axon relays a clean error to the client and closes. Axon never guesses
identity and never falls back to a default persona in production (§5.5 for dev).

### 5.2 Session context (what Yvonta API hands Axon)

One response, everything Axon needs for the session, nothing more:

- Session id, user id, role in world (visitor/owner/moderator), expiry/renewal.
- Clone context (for each clone Axon must voice in this session/reality):
  clone id, name, personality/system-prompt material, recalled memories selected
  by the Yvonta API for this session, relationship notes about the interlocutor,
  language, voice config, Womb avatar + wearable references.
- World context: world id, rules JSON (§6.2), reality assignment hint
  (join reality R / start new / party code), capacity.
- Provider routing: per stage (STT/LLM/TTS) provider name, base URL, model,
  voice id — and the **provider API keys** for cloud providers, scoped to this
  session where the provider allows it. Provider keys (Grok/ElevenLabs) come
  from the Yvonta API per session and are **never stored in Axon config
  long-term**; Axon holds them in RAM for the session and wipes them at teardown.
  For self-hosted providers the context carries base URLs (Whisper/Chatterbox/
  Ollama endpoints) and no key, or a local service key.
- Limits: max session duration, turn/audio budgets, clone-clone chatter budget,
  content rules. Axon enforces; Yvonta API decides.

**[DECISION]** exact JSON shapes, agreed with the Yvonta API implementation.
Axon parses defensively (cjson is already linked); unknown fields ignored,
missing required fields = refuse session with a logged reason.

### 5.3 During and after the session (report-back)

Axon reports to the Yvonta API; it does not store:

- **Transcript events** — each completed utterance (speaker id, role, text,
  timestamps, conversation id), sent in small batches during the session, not
  only at the end, so an Axon crash loses at most the current utterance.
  **[DECISION]** batch interval/size vs. simplicity: start with per-utterance
  POST from a worker queue, never blocking the audio path; if the queue backs
  up, drop oldest *presence* data first, transcripts last, and log it.
- **Memory updates** — either Axon sends raw transcripts and the Yvonta API does
  memory extraction (recommended: keeps Axon basic, extraction can use any model
  and be improved centrally), or Axon sends extracted facts. Recommendation:
  transcripts only; memory extraction, storage and recall selection all live in
  the Yvonta API. Axon receives recalled memories in the session context and
  may request a refresh for long sessions (`POST /axon/memory-recall`)
  **[DECISION]** whether v1 needs mid-session recall refresh.
- **Usage report** — turns, STT/TTS audio seconds, LLM tokens if known, provider
  names, session duration: for quota/billing in the Yvonta API. Sent periodically
  and at session end; Yvonta API can answer "stop" when quota runs out
  **[DECISION]** enforcement point (next turn vs. immediate).
- **Session end** — `POST /axon/session-end` with final usage and end reason
  (client disconnect, timeout, quota, error, reality shutdown).
- **Reality/load report** — periodic heartbeat from each Axon process: realities
  hosted, participants, speaking clones, provider queue depth. Lets the Yvonta
  API (or a load balancer) place new sessions. **[DECISION]** who places:
  Yvonta API directs client to an Axon host, or clients connect to any Axon and
  Axon asks where the reality lives (§8.2).

Endpoints Axon needs from the Yvonta API, complete list for v1:

| Endpoint | When | Purpose |
|---|---|---|
| `POST /axon/session-start` | client hello | Validate API key + user key, authorize clone/world, create session record, return session context |
| `POST /axon/transcript` | during session | Append utterance(s) to the session/conversation record |
| `POST /axon/usage` | periodic + end | Quota/billing counters; may return stop instruction |
| `POST /axon/session-end` | teardown | Close session record with end reason + final usage |
| `POST /axon/heartbeat` | periodic | Axon load/reality directory for placement |
| `POST /axon/memory-recall` | optional, long sessions | Refresh recalled memories for a clone |
| `GET /axon/world/{id}` / `GET /axon/clone/{id}` | optional | Fetch definition/context when a reality needs a resident clone not in the starting session's context (clone-clone worlds). Always authorized by the same forwarded keys/service credential; response is session-scoped, same shape as §5.2 parts |

That is the whole surface. If a future feature seems to need Axon to store or
decide something, first ask whether it is a new field in session context or a
new report-back event. It almost always is.

### 5.4 Caching rules in Axon

- Session context is cached **per session, in RAM, for the session's lifetime**.
  No cross-session cache of clone personality/memory (stale memories and privacy
  risk outweigh the saved request). **[DECISION]** short-TTL cache for world
  *definitions* only (rules change rarely; a reality already holds its copy).
- Provider keys: RAM only, per session, wiped on teardown, never logged, never
  written to disk, never sent to clients.
- API key + user key from the client: held only long enough to forward and, if
  needed for mid-session authorized fetches, for the session; never logged in
  full (log a hash/prefix for debugging **[DECISION]**), never stored.
- On session end or reality teardown, all of the above is freed. An Axon restart
  is a clean slate by design.

### 5.5 Dev/test mode without Yvonta API

For local development (today's Santa), Axon may run with a **dev fallback**:
if explicitly enabled by env var, a hello without valid keys gets a built-in
test session context from env config (the current `PERSONASERVER_*` behavior).
This must be off by default, loudly logged, and impossible to enable silently in
production. It exists so Axon and Aura can be developed before the Yvonta API
endpoint is ready — and so Grok/ElevenLabs testing keeps working exactly as
today. **[DECISION]** keep or remove once the Yvonta API is live; recommendation:
keep, default off, it is also the demo mode.

### 5.6 Failure modes

- **Yvonta API down at session start:** refuse new sessions with a clean
  "service unavailable" error; existing sessions keep running (their context is
  already in RAM) and queue report-backs. Never invent identity or context.
- **Yvonta API down mid-session:** conversation continues; transcript/usage
  reports queue with bounded memory; on reconnect, flush in order. If the queue
  overflows, drop with a logged counter — audio never blocks on reporting.
- **Invalid/expired key, clone/world not found, no permission, quota exhausted:**
  refusal reason from Yvonta API relayed to client; Axon logs reason code, not keys.
- **Session context malformed/incomplete:** refuse session, log which field.
  A half-configured clone must not start speaking.
- **Provider down:** fall back per context routing (cloud↔self-hosted if the
  Yvonta API provided a fallback) or speak a graceful in-character line; never
  silence without signal. Report provider errors in usage/heartbeat.
- **Axon process crash:** clients reconnect (to any Axon host), re-present keys,
  Yvonta API issues fresh context; conversation resumes from stored transcript.
  Resident clones re-enter their reality on next session/reality start
  **[DECISION]** who re-starts an empty reality with resident clones and no
  visitors — Yvonta API scheduling vs. Axon heartbeat-driven.

---

## 6. Components inside Axon (proposed, mapped to existing modules)

Axon stays a handful of small C modules. No registry, no storage, no auth module:

| Component | Responsibility | Builds on |
|---|---|---|
| **Gateway** | Accept WebSocket connections, read hello (API key + user key), forward to Yvonta API, route session to a reality, validate every package, rate-limit. | `websocketserver`, `wssessionmanager` |
| **Yvonta API client** | Server-to-server HTTPS client for the §5.3 contract: session-start, transcript, usage, session-end, heartbeat. Worker queue so reporting never blocks audio. | new: `yvontaapi.c/.h` (libcurl + cjson, both already linked) |
| **Reality** | One live world instance: presence (positions, poses), participants, conversation scheduler, enforcement of rules received in context, tick loop. | new: `reality.c/.h`; seeds: `APP.world/room`, `WSSESSION` position fields |
| **Clone runtime** | One clone's live mind in a reality: prompt assembly from session context, history window, voice pipeline instance. Stateless across sessions. | generalizes today's `app.c` pipeline per clone |
| **Provider layer** | STT / LLM / TTS behind one interface each; cloud and self-hosted interchangeable; configured per session from context. | `llmmanager` pattern extended to `sttmanager`, `ttsmanager` |
| **Bus** | Internal message passing between gateway, realities, clone runtimes, report queue. | `bus`, `packagering` |

Explicitly **not** in Axon anymore (moved to Yvonta API): registry, storage/DB,
memory service, account/auth, admin/CRUD HTTP API, billing. If a design question
starts with "where does Axon store…", the answer is: it doesn't; the Yvonta API does.

Threading model (proposed, keep it boring):

- Main thread: accept + tick loop (as today).
- One thread per reality (simulation + scheduler). Realities never share mutable
  state; they communicate through the bus only.
- Provider I/O on worker threads inside each provider client (as ElevenLabs/
  Chatterbox TTS already do). Clone runtime consumes via non-blocking reads in
  the reality tick — the pattern `APP_TICK` already uses.
- Yvonta API reporting on a worker thread/queue; session-start is the one
  synchronous call, done before the session joins a reality, with a timeout.
- Rule: **no blocking call in a tick loop, no lock held across a provider or
  Yvonta API call.**

---

## 7. Worlds, rules, presence, conversation (proposed)

### 7.1 Worlds and rules

A world is a themed 3D place where clones live and users visit: e.g. a family
home, a village, the North Pole workshop (Santa's world already exists as a
prompt!), a memorial garden. The definition — theme, rules, members, capacity —
is stored in the Yvonta API and delivered to Axon in session context (§5.2).
The 3D geometry itself is client-side (Aura loads the scene); Axon owns *who is
there, where they stand, who talks to whom, and enforcing the rules it was given*.

Rules JSON sketch — every field optional with safe defaults; authored and stored
in the Yvonta API, enforced live by the reality:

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
  "presence": { "movement": "walk", "personal_space_m": 0.8 },
  "memory": { "clones_remember_visitors": true, "owner_can_read_transcripts": true }
}
```

`clone_autonomy` levels **[DECISION]**: `silent` (speaks only when spoken to),
`responsive` (answers, doesn't start), `social` (starts conversations, joins
groups), `resident` (lives there: routines, relationships, goals — the afterlife
vision). Start with `responsive`/`social`; `resident` is a later phase. Resident
clones are the one case where Axon voices a clone without that clone's owner
being connected; their context is fetched from the Yvonta API under the world's
authority (§5.3), and their transcripts/usage are reported the same way.

### 7.2 Presence

The reality tracks each participant: position, facing, velocity, animation,
pose — exactly the fields already seeded in `WSSESSION`. Clients send movement
updates; the reality validates (speed limits, world bounds, personal space,
from the rules) and broadcasts deltas to nearby participants only (interest
management: you receive updates for participants within radius R, not the whole
world). Presence state is live-only; it is not reported to the Yvonta API except
as aggregate load. Tick rate proposal: 10 Hz presence, event-driven
conversation. **[DECISION]** numbers to tune with Aura.

### 7.3 The voice pipeline (per speaking clone)

```
mic PCM ─▶ STT (streaming partials) ─▶ turn detection ─▶ LLM (streaming,
sentence-split) ─▶ TTS per sentence (streaming PCM) ─▶ client playback
                                                              + subtitles
                                                              + vowel/viseme hints
```

This is today's `app.c` pipeline, generalized from one global persona to one
pipeline instance per active conversation, configured from session context.
Latency budget (target): end of user speech → first clone audio < 1.5 s cloud,
< 2.5 s self-hosted. Sentence-level streaming (already implemented: LLM sentence
callback → TTS submit) is the key mechanism; keep it. The Yvonta API is never in
this path.

Barge-in: user speech during clone speech → cancel TTS (reset exists in both
TTS clients), truncate LLM turn, mark interruption in the transcript report.
**[DECISION]** whether the clone "hears" its own interrupted sentence as said or
unsaid — recommendation: transcript keeps what was actually played.

Lip-sync: Aura already detects vowels client-side from audio. Optionally Axon
can send viseme timing with PCM (from TTS alignment if provider gives it).
Phase 1: client-side vowel detection only (exists). Phase 2: server hints.

### 7.4 Who talks to whom (scheduler)

The reality's conversation scheduler decides turns so clones don't all speak at
once and conversations feel alive, within the budgets the Yvonta API set in
session/world context:

- **User ↔ clone:** user speaks (push-to-talk or VAD), nearest/addressed clone
  answers. Addressing: gaze/proximity in 3D, name mention, or tap in app.
- **Clone ↔ clone:** scheduler pairs/groups idle clones (proximity, relationship
  notes from context, world rules), runs a bounded exchange (max turns, topic
  seeded from memories/world events), then cools down. Cost control: clone-clone
  chatter is the main LLM/TTS cost driver — budget per reality (turns/minute,
  provider tier) comes from the Yvonta API; Axon enforces and reports usage.
  Only nearby visitors hear audio; transcript still reported if rules allow.
- **Group:** one floor-holder at a time per group; others listen (their LLM
  context receives the transcript). Interruption rules by autonomy level.
- **Fairness/anti-loop:** no clone monopolizes; repeated-topic detection;
  scheduler can inject world events ("it starts to snow") as conversation seeds.

### 7.5 Personality and memory in the prompt

Per turn, the clone runtime assembles: system prompt (identity + personality +
world rules + safety, all from session context) + recalled memories supplied by
the Yvonta API (capped) + relationship notes about the interlocutor + recent
conversation history window (live, in RAM). Owner-editable personality and
memory selection happen in the Yvonta API; world rules override clone
preferences; safety rules override both. Prompt assembly is one module
(`prompt.c/.h` proposed) with unit tests — it defines clone quality more than
model choice. Axon does not extract, store or rank memories; it reports
transcripts and consumes recall (§5.3). That keeps the most trust-sensitive
logic in one place, next to the data.

---

## 8. Realities, load balancing, scaling (proposed)

### 8.1 Reality as the scaling unit

A reality holds bounded live state: ≤ N participants, ≤ M speaking clones, one
scheduler. Load is therefore predictable per reality. A world with more visitors
than one reality holds simply runs more realities (parallel copies), on the same
or different Axon hosts; friends are routed to the same reality by invite/party
code (issued by the Yvonta API). A resident clone exists in exactly one reality
at a time (consistency rule — no clone in two places); the Yvonta API tracks
which reality holds it, Axon enforces locally and reports changes.

### 8.2 Placement

Because Axon is stateless, placement is simple: any Axon host can run any
session whose context the Yvonta API issues. Two workable models **[DECISION]**:

- **Yvonta API directs:** client asks Yvonta API first (or Axon heartbeat data
  feeds it), gets told which Axon host/reality to connect to, then presents
  keys there. Best control; client needs one extra step.
- **Any-Axon accepts:** client connects to any Axon (load balancer); that Axon
  forwards keys to Yvonta API and is told either "run it here" (new reality or
  local reality with capacity) or "redirect to host H reality R". Simpler client;
  Axon needs a redirect message in the protocol.

Either way, load inputs are the heartbeat metrics (§5.3): participants, speaking
clones, provider queue depth, CPU. Provider capacity is part of load:
self-hosted Whisper/Chatterbox/Ollama have hard concurrency limits; the
scheduler respects a per-reality "voice budget" (simultaneous STT/TTS/LLM
streams) from context.

### 8.3 Growth path

1. **Phase A (now):** one Axon process, one reality, one persona → many sessions,
   dev fallback context (§5.5).
2. **Phase B:** Yvonta API session-start live; per-session clone context and
   providers; report-back. Still one process, many realities (threads).
3. **Phase C:** multiple Axon processes/machines; placement via heartbeat;
   provider workers scale independently (GPU box for Whisper/Chatterbox/Ollama).
   No data migration — Axon has no data.
4. **Phase D:** regional placement, clone migration between realities.

Design rule for all phases: realities and Axon hosts communicate only through
the Yvonta API contract and bus-shaped messages, so Phase C is deployment, not
redesign.

### 8.4 Failure behavior

Covered in §5.6. Summary: Yvonta API down → no new sessions, live sessions
continue and queue reports. Provider down → fallback or graceful line. Axon
crash → reconnect anywhere, fresh context, resume from stored transcript.
Client disconnect → session-end report; clone stays in world (resident) or
leaves (visitor), per world rules.

---

## 9. Provider layer (proposed)

Extend the existing `llmmanager` function-pointer pattern to all three stages.
Selection and keys arrive per session from the Yvonta API (§5.2); env-var
selection remains only for dev fallback mode (§5.5):

| Stage | Cloud (test/quality) | Self-hosted (own API) | Status today |
|---|---|---|---|
| STT | Grok realtime (`grokstt`) | **Whisper** (`yvontastt`) | Grok works; Whisper to build |
| LLM | Grok (`grokllm`) | **Ollama** (`ollama`) | Both work, switch exists |
| TTS | ElevenLabs (`elevenlabstts`) | **Chatterbox** (`chatterboxtts`) | ElevenLabs works; Chatterbox code exists, not wired in |

Interface contracts (formalize what the code already implies):

- **STT:** create/config → begin turn → send PCM chunks → partial transcripts →
  finalize → final text. Language hint in, confidence out.
- **LLM:** create/config → add history → chat stream with token/sentence/
  complete callbacks → cancel. History window owned by clone runtime (live RAM),
  not provider, so providers can switch mid-conversation. Long-term history and
  memory live in the Yvonta API.
- **TTS:** create/config (voice) → submit sentence → read PCM blocks with
  sentence pointer (subtitles) → reset (barge-in) / cancel / close input.
  ElevenLabs and Chatterbox already share this shape — formalize it in
  `ttsmanager.h` exactly as `llmmanager.h` does for LLM.

Audio format contract: PCM s16le mono. Sample rate **[DECISION]**: Chatterbox
client is 16 kHz; Aura mic/playback rate must match end-to-end or resample at
the edge. Recommendation: 16 kHz everywhere inside Axon; resample only at
provider boundaries that demand otherwise.

Self-hosted API shape: Whisper/Chatterbox/Ollama run as local HTTP services
(Ollama already is; Chatterbox client already speaks HTTP to `base_url`;
Whisper service to define — whisper.cpp server or faster-whisper behind a small
HTTP API, streaming partials via chunked upload or WebSocket **[DECISION]**).
Axon treats them exactly like cloud APIs: base URL + optional key, both from
session context. That keeps "my own API" and "Grok/ElevenLabs" truly
interchangeable, including mixing (e.g. Whisper + Grok LLM + Chatterbox).

Voice cloning: ElevenLabs voice id today; Chatterbox `voice_file` for cloning
from a sample. The clone record in the Yvonta API stores the voice sample
reference + per-provider voice ids; session context carries what Axon needs.
Consent: only clone a voice with the owner's documented permission, recorded in
the Yvonta API (§10).

Cost/quality routing: default provider set per deployment/clone/world is decided
in the Yvonta API and delivered in context, with optional fallback chain.
**[DECISION]** is automatic fallback allowed, and is the user told? Axon reports
which provider actually served each turn in usage, so billing stays honest.

---

## 10. Protocol (proposed evolution of buspackage)

Keep buspackage: it is shared with Aura, simple, and adequate. Evolve it
carefully:

- **Hello carries keys:** first package from client = hello with API key + user
  key + requested clone/world. Axon forwards to Yvonta API (§5.1) before any
  audio is accepted. No keys, no session (except explicit dev fallback, §5.5).
- **Validate everything:** magic, version, `payloadlen ≤ 4096`, type known.
  Reject and count violations; disconnect repeat offenders.
- **Versioning:** `version` field actually set (today often 0); server accepts
  current and previous; hello negotiates.
- **Serial:** per-connection sequence for ordering/loss detection.
- **Types:** keep 1=text, 2=PCM, 3=end-of-speech. Add (proposal):
  `4` hello/auth (keys), `5` welcome (session+reality assignment, render refs),
  `6` presence update, `7` presence delta (others), `8` subtitle,
  `9` clone state (speaking/listening/animation/pose), `10` world event,
  `11` error (incl. Yvonta API refusal reason), `12` ping/pong,
  `13` join/leave world, `14` conversation control (address clone, barge-in),
  `15` redirect (placement, if §8.2 any-Axon model is chosen).
  Control payloads as JSON (cjson already linked); audio stays binary PCM.
  **[DECISION]** exact type numbers together with Aura.
- **Addressing:** packages gain sender/recipient identity inside payload JSON
  for control, and PCM packages carry speaker clone id in a small fixed
  sub-header, so clients can spatialize audio per clone in 3D. Today PCM is
  anonymous broadcast — that must end before multi-clone worlds.
- **Backpressure:** per-session send ring (`packagering` exists); slow client
  drops presence deltas first, audio second, never blocks the reality.
- **No CRUD over this protocol:** clone/world/account management is app ↔
  Yvonta API. Axon's protocol is live conversation and presence only.

---

## 11. Security, privacy, safety (proposed)

Axon basic means most of this now lives in the Yvonta API; Axon's duties are
narrow and strict:

**In Axon**

- **Forward, don't judge:** keys are validated by the Yvonta API. Axon accepts
  no session without a positive session-start response (dev fallback excepted,
  §5.5). Axon↔Yvonta API over HTTPS with Axon's own service credential.
- **Secrets in RAM only:** client keys, provider keys, session context. Never
  on disk, never in logs (log ids and reason codes, not keys), wiped at teardown.
- **TLS (wss)** in production — libwebsockets supports it; plain ws only on
  localhost/dev. Keys in hello make this mandatory, not optional.
- **Package validation + rate limits** at the gateway; per-session budgets from
  context enforced live (turns, audio seconds, chatter).
- **Enforce the context:** role, world rules, content rules, autonomy level as
  delivered. Axon adds no permissions of its own and grants none the context
  didn't.

**In the Yvonta API (Axon depends on it, design must state it)**

- **Auth:** accounts, API key/user key issuing and revocation, password hashing
  (argon2id/bcrypt), expiring tokens. Axon never sees passwords.
- **Authorization:** owner controls clone; stewards (family) with scoped rights;
  world owners moderate their worlds; visitors see only what rules allow.
  Session-start is where all of this is decided.
- **Clone data sensitivity:** face, voice, memories = biometric + intimate data.
  Encryption at rest, export and full delete for owners, no training use without
  explicit consent. Cloud providers receive only what a conversation needs (and
  the self-hosted stack exists precisely so this can be zero). Axon receives a
  session-scoped subset, which limits exposure by design.
- **Consent:** cloning yourself = your consent. Cloning another person
  (including deceased loved ones) needs a clear policy **[DECISION]** — who may
  create, who may steward, how disputes/removal work. The Yvonta API must
  support takedown and stewardship from day one; Axon must honor a mid-session
  revocation if the Yvonta API sends one **[DECISION]** channel (usage response
  "stop" is the simple v1).
- **Children:** family-friendly worlds exist (Santa!); age-appropriate defaults
  and memory-retention rules are decided in the Yvonta API and delivered as
  context/rules **[DECISION]** policy.
- **Provider keys:** stored only in the Yvonta API (secret store), delivered
  per session, scoped/short-lived where providers allow. Axon config holds none.

---

## 12. Deployment & operations (proposed)

- **Docker:** one small image for Axon (like Womb). Compose file for a full
  private stack: Yvonta API + Axon + optional self-hosted providers (Ollama,
  Whisper service, Chatterbox service), so `docker compose up` gives a fully
  private clone server. GPU optional, CPU fallback documented. Axon container
  needs no volume — stateless is a deployment feature.
- **Config:** Axon env config shrinks to process concerns: listen port, TLS
  certs, Yvonta API base URL + service credential, limits, log level, dev
  fallback on/off. Provider/persona env vars remain only for dev fallback.
  Keep `PERSONASERVER_*` prefix or migrate to `AXON_*` with backwards
  compatibility **[DECISION]**. Validate at startup, fail loudly with the missing
  variable named (today's behavior — keep).
- **Build:** CMake as today; ASan as `-DAXON_ASAN=ON` option, off in release;
  `-Wall -Wextra` clean; version string in binary and welcome package.
  Dependencies stay: pthread, libwebsockets, libcurl, cjson. No database.
- **Observability:** structured logs via existing `log` module (levels, module
  tag, session/clone/reality ids — never keys), metrics counters (sessions,
  realities, turns, provider latency/errors, report-queue depth, Yvonta API
  call latency/errors), health endpoint. Latency histograms per pipeline stage —
  conversation feel is the product. Heartbeat (§5.3) doubles as load reporting.
- **Backups:** none for Axon (nothing stored). Backups, export and restore are
  Yvonta API concerns; a clone must survive a disk failure *there*. Axon hosts
  are cattle: replace, don't repair.

---

## 13. Testing (proposed)

- **Unit:** parsers (`commons`), buspackage validation, session-context parsing,
  prompt assembly, scheduler turn logic, provider interface mocks.
- **Contract:** mock Yvonta API (scripted session-start contexts, refusals,
  downtime) → Axon behavior for every §5.6 failure mode, without real keys.
  This mock is also what lets Axon development proceed before the real Yvonta
  API endpoint exists.
- **Integration:** mock providers (scripted STT/LLM/TTS) → full conversation
  without cloud keys or GPU; Aura protocol simulator (headless client) for
  presence/conversation tests.
- **Load:** simulated realities with N clones chattering; measure voice-budget
  behavior, report-queue behavior and latency under load before real users do.
- **Golden conversations:** fixed clone context + scripted inputs → expected
  behavior checks (not exact text): stays in character, uses supplied memories,
  respects world rules and budgets.

---

## 14. Coding style contract (from Dirk's code)

New code must look like Dirk wrote it. Observed conventions in Axon (and Aura):

**Conventions to follow**

- Pure C11, one module per `.c/.h` pair, module prefix in every public name:
  `MODULE_FUNCTION`, `MODULE` struct, `MODULE_CREATE` / `MODULE_DESTROY`.
- Function names and types in `UPPERCASE_WITH_UNDERSCORES`; local variables
  lowercase; the object pointer is `v` in member functions.
- `BOOL` / `TRUE` / `FALSE` from `commons.h`; early returns on NULL/invalid.
- Constructor pattern: `malloc` → NULL check → `memset` 0 → init → return `v`;
  on failure free what was allocated and return NULL. Destructor NULL-safe.
- Callback-driven streaming (token/sentence/complete; audio block handler).
- Provider switching via function-pointer tables (`llmmanager` pattern).
- Configuration via `COMMONS_GETENVIROMENTOR(name, default)`; fail loudly.
- Logging via `E(...)` macro / `log` module, not scattered `printf`
  (except `main`'s log callback itself).
- `#pragma once` headers; includes grouped: system, then project.
- Blank line between statements is common in Dirk's hand-written files; braces
  on their own line in older files (`main.c`, `app.c` style), compact K&R in
  some newer provider files. **[DECISION]** pick one brace style for new code —
  recommendation: match the file you are editing; new files use the
  brace-on-own-line style of `main.c`/`clonemanager.c`.
- Comments: short, explaining *why*; Dutch comments exist and are fine.
- Small modules, no framework, dependencies only: pthread, libwebsockets,
  libcurl, cjson. (This revision removes the previously proposed SQLite addition:
  Axon has no database.)

**Defects, not style — do not copy**

- Unchecked `payloadlen`/magic/version; `payload[payloadlen] = '\0'` without
  bounds check.
- Empty hardcoded credentials; broadcast-to-all where addressing is needed.
- Provider keys/persona in Axon config as the production path (dev fallback
  only, §5.5).
- Typos that become API (`RECIEVE`, `GETENVIROMENTOR`, `verlocity`,
  `APPEARENCE` in Aura): keep existing names for compatibility, spell new
  names correctly, rename old ones only in a dedicated step with Aura updated
  in the same step.
- ASan always on; old copies in tree (`ollama-old1.c`) — archive or delete in
  a cleanup step.
- Mixed `bool`/`BOOL` — new code uses `BOOL` at module boundaries.

Rule for AI-assisted code (learned the hard way): before writing a module,
read two existing modules end-to-end and mirror their layout, blank lines,
comment density, and function build-up. Style mismatch is a defect.

---

## 15. Roadmap — steps Dirk approves one by one

Each step: small, testable, leaves the server working. No step starts before
Dirk approves it; existing code untouched except where the step says so.
Note the shape change from the previous revision: no storage/auth steps in Axon;
instead, the Yvonta API contract comes early, because everything else hangs off
session context.

1. **Protocol hardening + addressing.** Validate buspackage server-side; set
   version/serial; PCM/chat carry speaker id; send to session/others instead
   of broadcast-all where a recipient is known. (Aura update in same step.)
2. **Provider managers.** `ttsmanager` (ElevenLabs + Chatterbox wired in,
   Chatterbox added to CMake), `sttmanager` interface with Grok; provider
   selection still by env in this step. Test: Santa speaks via Chatterbox locally.
3. **Whisper STT (`yvontastt`).** Self-hosted Whisper service + client behind
   `sttmanager`. Test: full conversation with zero cloud keys
   (Whisper + Ollama + Chatterbox).
4. **Yvonta API contract + mock.** Agree §5 shapes; build `yvontaapi.c/.h`
   client and a mock Yvonta API for tests; hello carries API key + user key;
   session context configures persona/providers (Santa becomes a clone record
   served by the mock); dev fallback (§5.5) keeps today's behavior available.
   Test: connect with keys → mock context → conversation; bad key → clean refusal.
5. **Report-back.** Transcript + usage + session-end reporting with worker queue;
   §5.6 failure behavior (API down mid-session, queue bounds). Test against mock
   with injected downtime.
6. **Per-clone runtime.** `app.c` pipeline generalized: N clones, each with own
   context/history window; user talks to *a* clone, not *the* server. Provider
   keys per session from context; none in Axon config outside dev fallback.
7. **One world, one reality.** World definition + rules from context, presence
   (position/pose/animation deltas), join/leave, proximity audio addressing.
   Aura renders multiple clones.
8. **Conversation scheduler.** Clone↔clone chatter with budgets from context,
   group floor control, barge-in polish, world events. Resident-clone context
   fetch (§5.3) if autonomy requires it.
9. **Multiple realities + placement.** Heartbeat/load reporting, capacity,
   party routing, voice budgets, metrics. Still one process; then multi-process
   is deployment (§8.3).
10. **App integration.** Clone creation flow end-to-end (app ↔ Yvonta API ↔
    Womb; Axon only receives resulting refs in context), steward roles enforced
    via session-start, export/delete in Yvonta API.
11. **Scale-out (when needed).** Multi-process/regional Axon, provider worker
    scaling, Docker compose production profile, observability hardening.

Removed from the previous roadmap (now Yvonta API work, not Axon): SQLite clone
records, registry/storage modules, accounts/auth in Axon, memory extraction and
storage in Axon, admin CRUD API in Axon.

---

## 16. Open decisions for Dirk

1. API key vs. user key semantics: API key per app/developer + user key per
   person, or both per user? What exactly does the client present, and what may
   each key do?
2. Axon → Yvonta API authentication: service credential type (static key, mTLS,
   signed requests)? One per Axon host or shared?
3. Placement model (§8.2): Yvonta API directs client to an Axon host, or any
   Axon accepts and may redirect?
4. Session context JSON shapes (§5.2) and report-back batching (§5.3) — agree
   with Yvonta API implementation; mid-session memory-recall refresh in v1 or not?
5. Quota enforcement: usage response "stop" at next turn or immediate? Mid-session
   revocation (consent withdrawn, clone deleted) via the same channel?
6. Dev fallback (§5.5): keep after Yvonta API is live (demo mode), default off?
7. Audio sample rate inside Axon: 16 kHz everywhere (recommended)?
8. Whisper service shape: whisper.cpp server, faster-whisper, or own small API?
9. Clone autonomy default in worlds: responsive or social? When is `resident`
   (afterlife routines) in scope, and who starts a reality with resident clones
   but no visitors?
10. Consent/stewardship policy (Yvonta API side): who may create/steward/delete
    a clone of another person, including after death?
11. Children in worlds: memory retention and content defaults (decided in
    Yvonta API, delivered as rules)?
12. Env prefix: keep `PERSONASERVER_*` or migrate to `AXON_*`? Brace style for
    new files (recommendation in §14)?
13. Provider defaults and fallback: cloud for demo / self-hosted for production,
    automatic fallback allowed, user informed?
14. Protocol type numbers and JSON control payloads — agree together with Aura.
15. First world to build after Santa: family home, village, memorial garden?

Removed decisions (settled by this revision): storage engine in Axon (none),
clone/world CRUD location (Yvonta API), auth implementation in Axon (none —
forward keys), memory extraction location (Yvonta API, recommended §5.3),
Womb orchestration by Axon (no — app/Yvonta API; Axon receives refs).

---

## 17. Summary

Axon today proves the hardest-feeling part: a real-time voice conversation with
a persona, streaming STT→LLM→TTS, provider switch for the LLM, and a Chatterbox
client already written. This revision keeps Axon to that essence and nothing
more: a thin, near-stateless realtime runtime. The client presents an API key
and a user key; Axon forwards them to the Yvonta API, where accounts, sessions,
clones, memories, worlds, rules, permissions and provider keys live; Axon
receives a session context, runs the conversation and the world reality, reports
transcripts and usage back, and forgets. Worlds with rules, realities as
load-balancing units, cloud and self-hosted providers interchangeable at every
stage — all of it without Axon growing a database, an auth system or a second
backend. Pure C, small modules, Dirk's style, built in approved steps.
