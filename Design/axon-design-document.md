# Axon — Design Document

**Project:** Yvonta Axon server (https://github.com/Yvonta/axon)
**Status:** Design for review — read, fine-tune, approve step by step before building
**Author of project:** Dirk Jan Buter (Yvonta)
**License:** CC0 1.0
**Companion document:** `yvonta-api-design.md` — the Yvonta API as it really
exists, reverse-engineered from EgoLink. Where this document needs API
details, it cross-references that document instead of duplicating it.

> **Revision 2026-12-13 (userid terminology — Dirk).** The hello
> packet is `apikey + userid`: `userid` here is the login token
> (`char[128]`) identifying the end user within the maintainer's
> api key. It is **not** the numeric `users.id`, and not the
> numeric `userid` foreign-key columns elsewhere (e.g.
> `apitokens.userid`, `worldmembers.userid`). A clone row also
> has a `userid` token, to log in to Axon as a participant; a
> maintainer has none. Login identity lives on the `users` row
> as `userhash`/`userexpiresat`/`userrevokedat` (unique
> (`apitokenid`, `userhash`)); resolving it is user resolve.
> Historical note: the hello field was formerly called
> `creatureid` in Aura's hello packet; Aura code currently still
> names the field `creatureid[128]`, and renaming it to
> `userid[128]` is a client change still to make.
>
> **Revision 2026-12-13 (one `users` table — Dirk).** Maintainer,
> clone and user rows are combined into **one** MariaDB table
> `users` in the Yvonta API, with `type` enum
> `maintainer`/`clone`/`user`. A **maintainer** is the
> developer/app holding the api key (`apitokens.userid` points
> to the maintainer row) and the paying customer: credits are
> debited from the maintainer, based on usage. A **clone** row
> holds `ownerid`/persona/voice/avatar/consent, has no
> password, and logs in to Axon via `userid` like anyone
> else. A **user** is an app user. Login identity lives on
> the `users` row: `userhash`, `apitokenid` scope,
> `userexpiresat`, `lastseenat`, unique
> (`apitokenid`, `userhash`); one login identity per
> row in v1 (multiple app identities per row later is a
> decision, §16). User resolve returns `id`/`type`/`name`/
> `world`. `memories`/`transcripts.cloneid` is a `users.id` of
> type `clone`; `worldmembers.userid` may be any type. The
> Axon protocol is unchanged: hello `apikey + userid`.
> Where older text below implies separate tables for users,
> clones or participants, or a developer account/role, this
> wins: read maintainer/clone/user as `users.type` values.
>
> **Revision 2026-12-13 (data model simplified — Dirk).** The
> Yvonta API data model is now simple: 12 tables, all names
> lowercase, no underscores; map geometry is one JSON
> document per version in `mapversions`, no extracted rows
> (`yvonta-api-datamodel.md`). Axon compiles the JSON itself.
>
> **Revision 2026-12-13 (maps designed — Dirk).** The map API
> now exists as design: a map is a world's presence/audio
> geometry (bounds, floors, rooms, walls/obstacles, doors,
> zones, spawns; meters, 2.5D), stored in the Yvonta API's
> MariaDB as versioned canonical JSON geometry
> (`yvonta-api-datamodel.md` §3.6). Axon loads
> and pins a map version per reality, compiles it in `map.c/.h`
> to arrays + spatial grid, and uses it for room membership,
> collision, spawns and hearing sets (§7.6). Publishing a new
> version does not mutate a running reality. Where older text
> below says "map API later / abstract room model", §7.6 wins.
>
> **Revision 2026-12-13 (remote storage removed — Dirk).** The
> Yvonta API's generic remote storage (`getcats`/`putdata`/
> `getdata`, Base64 GLBs) is out of the design: clone/world/
> memory data are proper API records, avatar GLBs are served
> by Womb or a separate file-storage service with only the
> avatar reference in the API, and Brains uses dedicated
> memory/transcript endpoints (`yvonta-api-design.md` §3.2).
> Axon is unaffected except that world definitions come from
> API world records; it never touched storage anyway.
>
> **Revision 2026-12-13 — Axon is a voice-communication server only;
> all AI moves to Brains (Dirk).**
> Major design change, rewritten throughout, not patched. **There is
> no AI in Axon.** Axon is the realtime voice-communication server:
> users and clones log in to Axon to communicate with each other.
> Everything that thinks moves to a separate project, **Brains**
> (§8): STT, LLM, TTS, persona/memory handling, turn-taking and
> speaking arbitration, clone-to-clone scheduling, autonomy,
> barge-in, and the under-~1 s answer-latency design. A clone brain
> connects to Axon **as a participant**, exactly like a user — hello
> type 5 with its own `apikey + userid` — and separately to
> Cortex/Grok/ElevenLabs directly for its AI.
> **The Yvonta API also has no AI** (Dirk, same day): it is only
> user stuff and sessions — one `users` table
> (maintainer/clone/user rows), Api-Tokens,
> userid issuance/resolve, sessions,
> worlds/rules, credits buying/balance, permissions/consent. It
> is **not** an AI proxy: no Cortex/Grok/ElevenLabs proxying, no
> clone-data injection, no STT/LLM/TTS endpoints going forward.
> All of that is Brains: provider routing (Cortex primary,
> Grok/ElevenLabs backup), clone-data/prompt assembly (Brains
> fetches clone data from the API and assembles in Brains),
> provider keys held by Brains only (not Axon, not the API), and
> AI usage metering reported by Brains to the API (credits
> buying/balance stays in the API). The existing PHP
> `llm.php`/`tts.php`/STT endpoints are legacy, moving to Brains.
> Clone data leaves to the cloud from Brains, so the consent
> flag is enforced in Brains' routing (§8.2, §11).
> **Brains placement (Dirk, same day):** Brains runs **on top of
> Cortex on a local machine**, co-located with Cortex
> (Whisper/Chatterbox/Ollama) for low AI latency. It **logs in
> to Axon** — outbound WebSocket as clone participant(s), no
> inbound ports needed — and makes outbound HTTPS calls to the
> Yvonta API for clone data and credits metering. Grok/
> ElevenLabs are the backup from Brains when local GPU/CPU load
> requires it. **Multiple Brains machines** can each host clones
> and log into the same Axon reality; that is how clone capacity
> scales. Which clones go on which Brains machine is an open
> placement decision (§8.6, §16). Axon relays voice between participants in the same
> reality/room/hearing set at PCM 16000, maintains authoritative
> presence/movement, enforces rooms as hard audio isolation, and
> applies spatial volume by distance. Axon makes **no** STT/LLM/TTS
> calls, holds no provider keys, assembles no prompts, handles no
> clone data, stores no memory or transcripts, and meters no
> credits. Chat type 1 becomes plain text relay between
> participants (subtitles produced by brains/clients are relayed,
> never generated by Axon). Consequences, honestly good ones: Axon
> gets smaller and simpler, its security surface shrinks again, and
> human voice never leaves Axon toward any AI unless a clone brain
> in the hearing set receives and processes it (§11). Build order
> becomes **Yvonta API, Axon (voice), Brains, Womb, Aura** — Brains
> inserted into Dirk's earlier API/Axon/Womb/Aura order (§15).
>
> Earlier revisions (2026-12-12) still stand where they do not
> concern AI-in-Axon: Axon as basic as possible with the Yvonta API
> as system of record; the real API (PHP under `appapi/v2/`,
> JSON-RPC 2.0, `Api-Token` header + `sessionid` cookie on app/API
> calls, no session-start endpoint); hello type **5** as Aura
> prepared it, field renamed per the top revision
> (`apikey[128] + userid[128]`, `userid` the login token
> identifying the end user/clone *within the maintainer's app*
> (`apitokenid` scope; a maintainer has none),
> **not** a session id, no `sessionid` field added); bye type
> **6**, empty payload; movement type **4** with authoritative
> state in Axon (position, direction, speed, acceleration,
> animation/player-or-clone state), nearby-only updates, rooms as
> hard audio boundaries (maps designed 2026-12-13, §7.6),
> volume by distance;
> **PCM 16000** everywhere; `userid` security (128-bit random,
> hashed at rest, scoped, revocable, never logged, hello
> rate-limiting — in before outside maintainers); Dirk's C style
> contract (§14); debug logging via `log.h`'s `E(...)` macro and a
> mock API while Cortex is set up in the cloud. What the
> 2026-12-12 revisions designed as an AI path in Axon or proxied
> through the Yvonta API — STT/LLM/TTS calls from Axon/API, sentence pipelining in Axon,
> transcript write-back from Axon, credits handling in Axon, the
> conversation scheduler in Axon, the dev-fallback Santa AI in
> Axon — is **superseded**: all of it now belongs to Brains (§8),
> and the existing AI modules move there or retire (§2.1, §6).
>
> How to read this document: every section separates **what exists
> in the code today** from **what is designed/proposed**. Nothing
> proposed here is built yet. Open decisions for Dirk are collected
> in §16 and marked **[DECISION]** inline. API facts are stated
> once in `yvonta-api-design.md` and cross-referenced here.

---

## 1. Vision

Axon is the realtime **voice-communication** server of the Yvonta
ecosystem — deliberately the thinnest part of it, and now with no
intelligence in it at all:

- **Yvonta API** is the system of record — user stuff and
  sessions only, **no AI**: one `users` table
  (`type` maintainer/clone/user; clone rows hold
  owner/persona/voice/avatar/consent), Api-Tokens,
  userid issuance/resolve, sessions,
  worlds/rules,
  credits buying/balance, permissions/consent. It is not an AI
  proxy: no Cortex/Grok/ElevenLabs proxying, no clone-data
  injection, no STT/LLM/TTS endpoints going forward (existing PHP
  `llm.php`/`tts.php`/STT are legacy, moving to Brains).
  Everything that must be stored, owned, authorized or paid for
  lives there (`yvonta-api-design.md` §1, §8).
- **Cortex** is Dirk's self-hosted AI stack (Whisper STT,
  Chatterbox TTS, Ollama LLM). Only Brains calls it — directly,
  as it calls Grok/ElevenLabs directly. Axon and the Yvonta API
  never call Cortex, Grok or ElevenLabs.
- **Brains** (new, separate project, §8) is where all AI lives.
  Each clone has a brain: a runtime that logs in to Axon as a
  participant, listens to the room audio Axon routes to it,
  decides when its clone speaks, and streams generated speech
  (PCM 16000) back into Axon for relay. Brains talks to the
  Cortex/Grok/ElevenLabs directly for STT/LLM/TTS, fetches clone
  data from the Yvonta API and assembles prompts itself, holds
  the provider keys, and reports AI usage metering to the API.
  Brains runs on top of Cortex on a local machine (co-located
  for low AI latency), logs in to Axon over an outbound
  WebSocket — no inbound ports — and calls the API over outbound
  HTTPS (§8.6).
- **Womb** creates the body: a rigged 3D avatar (GLB, visemes,
  blink morphs) plus wearables (hair, clothing, shoes, glasses)
  from a photo. Generated bodies are served by Womb (or a
  separate file-storage service); the Yvonta API stores only
  the avatar reference on the clone/user row in `users`. Clients load
  the GLB themselves. Axon never needs it.
- **Aura** is the C/raylib client (Linux + Android); **EgoLink**
  is the Unity C# client. Both render the world, capture
  microphone audio, and talk to Axon over WebSockets. EgoLink
  already speaks to Axon today — without auth (§2.4, §10).
- **Axon** is the live meeting place: it accepts a connection
  from a user *or a clone brain*, takes `apikey + userid`
  from the hello, forwards them to the Yvonta API for
  authentication and context, then runs the communication —
  authoritative presence/movement in a reality, voice relay
  between participants who can hear each other, rooms, spatial
  volume, text relay. When the session ends, Axon forgets.
  Nothing of value is stored in Axon, and nothing in Axon thinks.

The mental model in one line: **Axon is the room and the air in
it; Brains are the minds in the room; the Yvonta API is the
registry behind the minds.** A clone in a
world is, to Axon, indistinguishable in kind from a human user:
a participant with a position, a voice stream, and movement
intent. That symmetry is the point of the split — Axon needs no
clone logic at all.

Two products run on the same Axon:

1. **Clone app** — people clone themselves: their face/body
   (Womb), their voice, their personality and memories (stored in
   the Yvonta API, run by Brains). They talk with their own
   clone, and later let the clone talk with others. To Axon this
   is two participants in a private reality, one of them a brain.
2. **Afterlife worlds** — clones live in 3D worlds. Clones talk
   to other clones and to visiting users. There are multiple
   different worlds, each with its own rules. Each world has its
   own *reality* (its own running instance in Axon) so the server
   load can be balanced and scaled. World and clone data live in
   the Yvonta API; clone minds live in Brains; Axon only hosts
   the live reality and relays the voices in it (§7).

Design goals, in order:

1. **Axon as basic as possible — voice communication only.** A
   thin, near-stateless realtime relay. If a feature needs
   storage, identity, permission, payment *or intelligence*, it
   belongs in the Yvonta API or in Brains, not in Axon. Axon can
   be restarted, replaced or multiplied without data loss,
   because it owns no data and no minds.
2. **Low voice-relay latency** — Axon's latency budget is now a
   relay budget: **tens of milliseconds** added between speaker
   and listener, not the under-~1 s think-and-answer budget.
   That budget moved to Brains (§8.5); Axon's job is to not
   spend it (§7.4).
3. **No AI in Axon** — no STT, no LLM, no TTS, no provider or
   AI calls, no prompt assembly, no clone-data or memory
   handling, no transcripts, no speaking scheduler. Axon's only
   outbound calls are auth/context forwarding to the Yvonta API
   at hello (and rare re-validation).
4. **Many participants, many worlds** — realities are the scaling
   unit; add Axon processes/machines to add capacity, without a
   rewrite and without migrating data (there is none in Axon).
   Brains scales separately, per clone/world (§8.6) — the two
   load problems never mix.
5. **Privacy by design** — a clone is the most personal data
   there is: face, voice, memories, personality. It is stored
   once, in the Yvonta API, under the owner's control, and
   processed by Brains. Axon sees identity, position and live
   voice only — not the memory store, not the assembled prompt,
   not a transcript. Human voice stays inside Axon's relay
   unless a clone brain in the hearing set receives it (§11).
6. **Dirk's code, Dirk's style** — pure C11, small modules, no
   heavy frameworks, built in approved steps (see §14 for the
   coding style contract).

Non-goals for Axon: accounts, clone/world CRUD, memory storage,
billing, **any AI**, provider clients, prompt/transcript
handling, speaking arbitration, photorealistic rendering
(clients render), a general game engine, public social network
features. Those belong to the Yvonta API, to Brains, or to the
clients.

---

## 2. What exists today (code as-is)

Axon today is a working single-persona voice server in C11 — the
persona pipeline that this revision moves out to Brains. Facts
from the repo (`main`, 6 commits):

### 2.1 Modules

| Module | Role today | Under this design |
|---|---|---|
| `main.c` | Entry point. Creates log, app, WebSocket server on **port 8079**, runs tick loop, SIGINT shutdown. EgoLink connects to `wss://yvonta.net:8079/` subprotocol `persona-protocol` (`yvonta-api-design.md` §4.6). | Stays; starts session/reality/relay instead of a persona pipeline. |
| `app.c/.h` | The persona pipeline: owns one STT, one LLM, one TTS; routes incoming packages; ticks STT/LLM/TTS. Persona is one global system prompt (default: Santa Claus). | **AI pipeline removed from Axon.** Becomes session/reality/relay orchestration: participants, movement, voice routing (§6). The pipeline shape itself is Brains' starting point (§8.2). |
| `websocketserver.c/.h` | libwebsockets server; send helpers: to one, to all, to others; chat and PCM variants. | Stays; broadcast-to-all ends — sends become hearing-set addressed (§7.3, §7.4). |
| `wssession.c/.h` | Per-connection session: `wsi`, package ring buffer, reassembly state — plus early 3D fields (`px,py,pz`, velocity, `animation`, `pose`). | Stays; grows the authoritative movement state (§7.2) and participant kind (user/brain — informational only). |
| `wssessionmanager.c/.h` | Tracks connected sessions. | Stays. |
| `buspackage.c/.h` | The wire protocol struct (see §2.2). Shared with Aura; EgoLink speaks the same frames. | Stays; adopts shared type definitions (§10). |
| `bus.c/.h` | Thread-safe circular queue of packages (mutex + condvars). Present, lightly used. | Stays as internal plumbing. |
| `packagering.c/.h` | Ring buffer of packages per session. | Stays; per-session send buffering/backpressure (§10). |
| `grokstt.c/.h` | Grok realtime STT client (curl WebSocket). | **Moves to Brains or retires.** Brains talks to Grok directly (backup route, §8.2); this client is a Brains starting point. Not in Axon. |
| `grokllm.c/.h` | Grok LLM client, streaming. | Moves to Brains or retires, same note. |
| `ollama.c/.h` | Ollama LLM client, same interface as Grok. (`ollama-old1.c` is an old copy.) | Moves to Brains or retires; Ollama sits in Cortex, which Brains calls directly. Old copy archived/deleted in cleanup. |
| `llmmanager.c/.h` | Provider switch for LLM: function-pointer table, selected by env var. | Moves to Brains or retires. Provider routing (Cortex primary, Grok/ElevenLabs backup) is Brains' job now (§8.2); its function-pointer *pattern* remains a style reference (§14). |
| `elevenlabstts.c/.h` | ElevenLabs streaming TTS. | Moves to Brains or retires, same note as Grok. |
| `chatterboxtts.c/.h` | Chatterbox streaming TTS client, same shape as ElevenLabs. Exists but **not in `CMakeLists.txt`, not wired into `app.c`**. | Moves to Brains or retires; Chatterbox lives in Cortex, which Brains calls directly. |
| `yvontallm.*`, `yvontastt.*`, `yvontatts.*` | Empty placeholder files for self-hosted provider clients. | Retire. The only Yvonta client Axon needs is auth/context forwarding (`yvontaapi.c/.h`, §6); the AI/provider clients belong in Brains. |
| `commons.c/.h` | Defensive parsers, env-var-with-default (`COMMONS_GETENVIROMENTOR`), `BOOL/TRUE/FALSE`. | Stays. |
| `log.c/.h`, `linkedlist.c/.h` | Logging (callback + optional in-memory list), thread-aware linked list. | Stays; `E(...)` debug logging (§5.5). |
| `config.h` | Empty. Configuration is via environment variables (see §2.3). | Stays empty/process config only. |

Dependencies (`CMakeLists.txt`): C11, `pthread`, `libwebsockets`,
`libcurl`, `cjson`. AddressSanitizer is compiled in by default
(`-fsanitize=address`) — good for development, must become a
build option for production. Note what is **not** a dependency
and must not become one: no database library, no
password-hashing library, no storage engine, no provider SDKs,
no AI/ML library. Axon stays basic. `libcurl` + `cjson` remain
linked, but their job shrinks to one thing: **auth/context
forwarding to the Yvonta API** at hello (§5.1). No streaming AI
responses are consumed in Axon anymore.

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
shared type enum lives in **Aura** today (`BUSPACKAGEMT` in
Aura's `buspackage.h`): `0` none, `1` chat, `2` PCM, `3`
end-of-stream (finalize STT turn — under this design just an
end-of-speech marker relayed to the hearing set, §10), `4`
movement, `5` hello. Aura also defines `BUSPACKAGEHELLO` —
packed `apikey[128] + userid[128]`, 256 bytes (field rename
still to make in Aura, top revision) — and
`WEBSOCKETCLIENT_SENDHELLO`, called on connect, currently with
empty credentials and with an ordering bug (called before
`is_connected` is set, so the hello is never queued; an
Aura-side fix for later). **Axon has none of these definitions
yet**: no `BUSPACKAGEMT` enum, no `BUSPACKAGEHELLO`, `app.c`
dispatches raw numbers `1`/`2`/`3` and handles neither movement
`4` nor hello `5`. There is no bye type anywhere yet. Server
sends chat text and PCM audio back — currently **broadcast to
all connected clients** (`WEBSOCKETSERVER_SENDCHATALL`,
`SENDPCMALL`), and user audio is relayed to *others*
(`SENDPCMOTHERS`) — that relay-to-others is, in embryo, exactly
Axon's new job; it just needs a hearing set instead of
"everybody". **There is no auth in the socket today** in either
EgoLink or Aura. The framing matches exactly between Axon and
Aura; Axon's protocol definitions and dispatch are behind
Aura's (§10).

### 2.3 Configuration today

Environment variables with `PERSONASERVER_` prefix, example in
`config/axon-example.conf`: ElevenLabs key/voice/model, STT
key/model, LLM select (`grok`|`ollama`), LLM base
URL/key/model/max-history/system-prompt.

Under this design **all** of that leaves Axon — provider keys,
voice, model, system prompt and routing are Brains
concerns (§8). What remains in Axon's own config is only process
concerns: listen port, TLS, the Yvonta API base URL (for auth
forwarding), limits, log level. There is no dev-fallback persona
in Axon anymore either: a test clone is a brain connecting like
any participant (§5.5), so Axon config holds no provider keys in
any mode. The canonical API host (`yvonta.net` vs `yvonta.com`)
is an open item on the API side (`yvonta-api-design.md` §1,
§12) — Axon config takes the base URL, so the answer lands in
one place.

### 2.4 Honest limits of today

- **One persona for everybody.** One global STT/LLM/TTS and one
  system prompt. Every connected client talks to the same Santa,
  and hears every reply. Under this design Santa is a clone
  whose brain connects as a participant; Axon hosts the room,
  not Santa.
- **No identity.** No auth in the socket at all. Anyone who can
  reach port 8079 can talk, unmetered. (Fix: hello type 5 with
  `apikey + userid`, forwarded to the Yvonta API, §5 —
  Axon still grows no auth system of its own. Aura's prepared
  hello and its ordering bug are noted in §2.2.)
- **Direct provider calls with keys in Axon config.** Grok and
  ElevenLabs are called from Axon with env-var keys. That whole
  path leaves Axon (§8): Brains calls Cortex/Grok/ElevenLabs
  directly, holds the provider keys, assembles clone prompts
  itself, and reports usage metering to the API. Neither Axon
  nor the Yvonta API proxies AI.
- **No persistence.** Conversation history lives in RAM (LLM
  history, max 32). Restart = amnesia. Correct for Axon, and now
  trivially so: Axon holds no conversation at all. History,
  memory and transcripts are Brains/Yvonta API concerns (§8.4).
- **No worlds yet.** `APP` has `world`, `room`, `goal` fields
  and `WSSESSION` has position/velocity/animation/pose — the
  seeds are there, unused. The API has no world/map methods in
  code yet; worlds, rooms and maps are designed
  (`yvonta-api-datamodel.md` §3.6, §7.1–§7.3, §7.6 here) and are
  joint finishing work. Movement type `4` exists in Aura's enum; Axon
  does not handle it yet.
- **Protocol validation is thin** (payload length / magic /
  version must be checked server-side; the same class of bug was
  found in Aura).
- **README is one line.** No build/run documentation yet.

None of this is a criticism: it is a working vertical slice —
microphone in, Santa speaks back. This design splits that slice
at its natural seam: the relay/presence half grows into Axon,
the think-and-speak half becomes Brains, and neither half is
thrown away.

---

## 3. The split: API owns data, Brains owns AI, Axon runs the room

### 3.1 Responsibilities

| Concern | Yvonta API (record only, no AI) | Brains (all AI) | Axon (voice communication) |
|---|---|---|---|
| `users` (maintainer/clone/user), Api-Tokens, sessionid, userid | **Owns**: one `users` table, `type` enum maintainer/clone/user; `register`/`login`/`logout`, token issue/revoke (`apitokens.userid` → maintainer), resolving `userid` (login token for a user/clone `users` row, scoped by `apitokenid` — **not** a session id or a numeric `userid` foreign key; a maintainer has none) | Presents its clone's `apikey + userid` in hello, like a user | Receives hello, forwards `apikey + userid` to the API for auth/context, never stores them beyond the session |
| Sessions | **Owns** user sessions (`sessionid` for app/API calls) and resolving hello credentials to user/clone/world context | Holds provider credentials (Cortex/Grok/ElevenLabs keys) and API credentials for fetching clone data / reporting usage | Holds the live connection + runtime state for the session's duration only; the socket hello carries no `sessionid` |
| Clones | **Owns**: clone rows in `users` (`type=clone`, behind `presona`: `ownerid`, persona, voice, avatar reference, consent; no password), memory records (GLB served by Womb/file service) | **Runs** the clone: per-clone runtime; fetches clone data from API, assembles persona/memory into prompts itself | Knows only that a participant is present, its display identity and position; no clone logic |
| Worlds & rules | **Owns** world/rules records and `worldmembers` (`userid` may be any `users.type`) — dedicated records/methods are finishing work (`yvonta-api-design.md` §3.2, §9) | Reads autonomy/conversation rules that govern its clones' behaviour | Hosts live realities from those definitions; enforces presence/room/audio rules during the session |
| Permissions/consent | **Owns**: who may talk to/embody/steward a clone, world membership, cloud-routing consent, recording/transcription consent | Honours consent for listening/transcribing; signals when it is recording/transcribing (§11) | Enforces the access answer it was given at hello; decides nothing itself |
| AI providers | **No AI, no proxying**: no Cortex/Grok/ElevenLabs calls, no clone-data injection, no STT/LLM/TTS endpoints going forward (PHP `llm.php`/`tts.php`/STT legacy, moving to Brains) | **Owns all AI**: calls Cortex (primary) / Grok / ElevenLabs (backup) **directly**, load-based routing in Brains, provider keys held by Brains only | **No AI calls at all.** No provider keys, no routing |
| Credits/billing | **Owns**: credits buying, `balance`, ledger (`yvonta-api-design.md` §8) | **Reports AI usage metering to the API** to debit the maintainer (`apitokens.userid`); checks balance, handles insufficient-credits, budgets its chatter | **Not involved.** No balance check needed to relay voice; credits never gate Axon |
| Listening & speaking | — (no AI) | **Owns** the clone's ears and mouth: STT of room audio, turn-taking, speaking arbitration/floor control, barge-in, sentence pipelining, subtitles, movement intent | **Owns the air**: relays PCM 16000 voice + chat text between participants in the same reality/room/hearing set, spatial volume, jitter handling |
| Presence & movement | Owns world/map/room definitions (JSON map geometry, §7.6; datamodel §3.6) | Sends movement **intent** for its clones, like a client | **Owns** authoritative live state: position, direction, speed, acceleration, animation/player-or-clone state; nearby-only updates; room membership |
| Memory/transcripts | **Owns** memory/transcript records (`cloneid` = `users.id` of type `clone`); policy next to the data | Writes transcripts/memory back via API endpoints; fetches memory/persona from API, assembles prompts in Brains | **Never sees them.** No transcript handling in Axon |
| Load balancing | Knows users/worlds; capacity policy as designed | Scales per clone/world (§8.6) | Hosts realities; reports load; accepts or refuses new realities/sessions |

Rule of thumb, extended: **if it must survive an Axon restart,
or if it thinks, it is not Axon's.** If Axon crashes,
participants (users and brains) reconnect, re-present
`apikey + userid` in hello, and Axon re-assembles presence
from the API (§5). The worst loss is the audio in flight and
current positions — brains keep the conversation, the API keeps
the data.

### 3.2 What Axon keeps in memory (and only in memory)

Per live session: connection state, participant identity as
resolved by the API (display name, user-or-clone kind —
informational), authoritative movement state (position,
direction, speed, acceleration, animation/state, room
membership), hearing set, per-recipient gain, send ring/jitter
state. Credentials are held only as long as needed for auth
forwarding/re-validation, never logged, never on disk (§11).
Per reality: participants and their movement state, rooms,
world rules copy (presence/audio subset). All of it is live
state with a lifetime of one session/reality. Axon writes
nothing to disk except logs. Notably absent, by design: system
prompts, persona/memory data, conversation history, transcripts,
provider keys, voice ids for synthesis, avatar GLBs (clients
load those from Womb/file service themselves).

### 3.3 What got simpler because of this split

- No database, no schema, no migrations, no backups in Axon.
- No password hashing, token issuing, account recovery in Axon
  (clone rows have no password at all; they log in via
  `userid`).
- No clone/world CRUD in Axon; apps talk to the Yvonta API for
  everything except the live communication.
- **No AI in Axon**: no STT/LLM/TTS clients, no provider keys,
  no AI calls, no prompt assembly, no clone-data
  handling, no history window, no sentence splitter, no
  scheduler, no transcript write-back, no credit handling. The
  largest, most failure-prone part of the old design is simply
  gone from this codebase.
- **Smaller security surface**: Axon holds no long-term secrets,
  no user data at rest, no prompts, no memories, no transcripts.
  A compromised Axon host leaks at most the live sessions on it
  (credentials in RAM included — hence §11). There is nothing
  in Axon worth stealing except the live voices themselves.
- Scaling Axon = starting more identical relay processes; no
  data to shard or replicate. Scaling AI = starting more Brains
  (§8.6). The two scale independently, on different hardware if
  wanted (relay wants network, brains want Cortex/provider
  proximity).
- The Yvonta API stays PHP, Cortex stays Python, Axon stays
  small C11 realtime code, Brains is free to be whatever suits
  AI work. Each in the stack that fits it.
- Human-to-human voice works with **zero AI anywhere**: two
  users in a reality need no brain, no AI, no credits.
  AI cost exists only where a clone actually thinks (§8.4).

The price, honestly: a clone's voice now makes two network hops
(brain → Axon → listener) and its ears likewise (speaker →
Axon → brain), where the old design had the pipeline inside
Axon. That is exactly what the relay latency budget (§7.4) and
Brains running locally on top of Cortex (§8.6) exist to keep cheap — tens of
milliseconds, small against the under-~1 s answer budget.
Axon also still depends on the Yvonta API at hello time for
auth; §5.6 defines failure behavior so that dependency refuses
cleanly instead of breaking live conversations.

---

## 4. Architecture overview (proposed)

```
   Aura / EgoLink client (human)          Brains (clone minds, §8)
        │  hello type 5: apikey+userid          │  hello type 5: apikey+userid
        │  movement intent type 4, bye type 6   │  (one per clone, like a user)
        │  mic PCM 16000, chat type 1           │  clone voice PCM 16000, chat type 1
        ▼                                       ▼
┌──────────────────────────────────────────────────────────────────┐
│ AXON  (voice communication only — no AI, near-stateless)        │
│                                                                  │
│  ┌────────────┐   ┌───────────────────────────────────────────┐  │
│  │  Gateway   │──▶│  Reality (live world instance)            │  │
│  │  validate  │   │   authoritative movement, rooms,          │  │
│  │  package,  │   │   nearby sets, hearing sets               │  │
│  │  route to  │   └──────────────────┬────────────────────────┘  │
│  │  reality   │   ┌──────────────────▼────────────────────────┐  │
│  └─────┬──────┘   │  Voice relay                              │  │
│        │          │   PCM 16000 + chat text between           │  │
│        │          │   participants in same reality/room/      │  │
│        │          │   hearing set; spatial gain per           │  │
│        │          │   recipient; jitter buffer; tens-of-ms    │  │
│        │          │   budget (§7.4)                           │  │
│  ┌─────▼──────────────────────────────┴───────────────────────┐  │
│  │  Yvonta API auth client  (yvontaapi.c/.h)                  │  │
│  │  ONLY: forward apikey+userid at hello, resolve             │  │
│  │  user/clone/world context, fetch presence/audio rules.     │  │
│  │  libcurl + cjson. No AI calls, no transcripts, no credits. │  │
│  └─────┬──────────────────────────────────────────────────────┘  │
└────────┼─────────────────────────────────────────────────────────┘
         │  HTTPS, appapi/v2/ (auth/context only)
         ▼
┌──────────────────────────────────────────────────────────────────┐
│ YVONTA API  (PHP, system of record — NO AI, not a proxy)         │
│  users (maintainer/clone/user) · Api-Tokens · userid ·           │
│  sessions · world/memory records · avatar references ·        │
│  worlds/rules · credits buying/balance · permissions/consent     │
└────────▲─────────────────────────────────────────────────────────┘
         │  fetch clone data, check balance, report usage metering
┌────────┴─────────────────────────────────────────────────────────┐
│ BRAINS  (separate project, §8 — all AI; local machine on Cortex) │
│  per-clone runtime: listen, decide, speak; arbitration,          │
│  autonomy, barge-in, sentence pipelining, prompt assembly,       │
│  transcripts, movement intent — logs in to Axon outbound,        │
│  no inbound ports; multiple Brains machines per reality (§8.6)   │
│        │ direct, provider keys in Brains only                    │
│        ├──▶ CORTEX (primary): Whisper · Chatterbox · Ollama      │
│        └──▶ GROK / ELEVENLABS (backup by load, consent permitting)│
└──────────────────────────────────────────────────────────────────┘
   Axon and the Yvonta API never call Cortex/Grok/ElevenLabs.
   Womb (avatar creator): app/Yvonta API orchestrate body creation;
   bodies served by Womb/file service, API holds the reference;
   clients load GLBs themselves.
   Axon never needs the GLB. Brains never renders.
```

Core concepts:

- **Maintainer / app** — a `users` row with
  `type=maintainer`: the developer/app holding the api key
  (`apitokens.userid` points to this row). The maintainer is
  the paying customer: AI usage debits the maintainer's
  credits based on usage, whoever the end user is
  (`yvonta-api-design.md` §8.1) — metered from Brains' usage
  reports to the API, never in Axon. In Dirk's own apps, Dirk
  is the maintainer. There is no separate developer
  account/role, and a maintainer has no `userid` login
  token (only user/clone rows do).
- **User** — a `users` row with `type=user`: an app user. On
  app/API calls they are identified by `sessionid` from
  `login`/`register` (`yvonta-api-design.md` §2.2); on the
  Axon socket they are identified by **`userid`**, the login
  token (`char[128]`) for their `users` row scoped by
  `apitokenid` (the maintainer's app) — not the numeric
  `users.id` or the numeric `userid` foreign-key columns
  elsewhere. The two are different credentials for
  different surfaces; hello carries `apikey + userid`
  only.
- **Clone / persona** — a `users` row with `type=clone`: a
  digital person holding `ownerid`, persona, voice, avatar
  reference (body served by Womb/file service) and consent,
  with **no password** — it also has a `userid` login token
  and logs in to Axon as a participant.
  Memory/transcript rows point at it via `cloneid`
  (= `users.id`, type `clone`). A clone
  exists independent of any world; it *visits* or *lives in*
  worlds. In Axon a clone is simply a participant whose
  connection happens to come from Brains. Note the protocol
  spelling: the method is **`presona`** — a load-bearing
  misspelling, spelled exactly everywhere
  (`yvonta-api-design.md` §3.1).
- **Brain** — one clone's live mind in the Brains project (§8):
  connects to Axon as that clone (own `Api-Token + userid`
  per clone), listens, decides, speaks, moves the clone by
  intent. Axon does not need to know a participant is a brain
  beyond display/state purposes; the protocol is identical.
- **World** — a place with rules. No world records/methods
  exist in the API yet; definitions will be API world records
  (`yvonta-api-design.md` §3.2, §7 point 9, §9). Axon hosts the live reality from whatever definition
  it fetched; Brains reads the behaviour subset of the rules.
- **Reality** — one running instance (shard) of a world inside
  an Axon process: live simulation with its own participants
  (users and brains), authoritative movement state, rooms, and
  hearing sets. A popular world runs as several realities,
  possibly on several Axon hosts; each reality is a unit of
  load balancing (§9). *World = definition (Yvonta API),
  reality = running copy (Axon), minds = Brains.*
- **Session** — one connection attached to a reality, as a
  user-visitor or as a clone (brain), opened by hello
  (`apikey + userid`) and closed by bye (type 6, empty
  payload) or disconnect. Identity resolution lives in the
  Yvonta API; the live connection and movement state live in
  Axon; the mind, if any, lives in Brains.
- **Conversation** — an exchange between participants
  (user↔user, user↔clone, clone↔clone, group). Axon carries
  the voices; who speaks when is decided by the participants
  themselves — humans socially, brains by arbitration (§8.3).
  There is no conversation object and no scheduler in Axon.

Process model: **one Axon process** hosting gateway + N
realities (threads) is the starting point, because that is
buildable and debuggable by one person. Because Axon is
stateless, scaling out later is starting more processes (§9) —
no data migration, ever. Brains is a separate project from day
one, running on a local machine on top of Cortex and logging in
to Axon like any participant (§8.6); it is never linked into
Axon.

---

## 5. Connection flow and the Axon ↔ Yvonta API contract

There is no session-start endpoint to design against; the
contract is the real API as EgoLink proves it
(`yvonta-api-design.md` §3, §4, §7). Axon's use of that API is
now minimal: **auth/context forwarding at hello, and fetching
the presence/audio subset of world rules.** Everything else —
`users` rows, clone editing, world management, buying credits, and
all AI — is between the app/Brains and the Yvonta API; Axon
never sees it.

### 5.1 Hello and session assembly

1. Participant connects to Axon (WebSocket, `persona-protocol`)
   and its first package is hello: type **5**
   (`BUSPACKAGEMT_HELLO`), payload the packed `BUSPACKAGEHELLO`
   as Aura prepared it (field renamed per the top revision) —
   `apikey[128] + userid[128]`, 256 bytes, strings
   NUL-padded/truncated to the fixed fields. No `sessionid`
   field, no persona name, no invars in the hello; the struct
   does not grow. **`userid` is not a session id**: it is the
   login token (`char[128]`) identifying the end user — or
   the clone, when a brain connects — within the maintainer's
   app (scoped by `apitokenid`, presented as `apikey`); a
   maintainer has none. It is also not the numeric
   `users.id`, and not the numeric `userid` foreign-key
   columns elsewhere.
   EgoLink needs this hello added; Aura has it prepared but must
   fix the `SENDHELLO` ordering bug, rename the field to
   `userid[128]`, and send real credentials
   (§2.2, §10). Brains implements the same hello per clone (§8.1).
2. Axon forwards `apikey + userid` to the Yvonta API for
   authentication and context, and assembles the session from
   existing calls:
   - **Resolve user** — `apikey` (as `Api-Token` header) +
     `userid` → the `users` row's `id`, `type` (clone/user;
     a maintainer has no `userid` token), `name` and `world`,
     plus what access rights this connection has. The login-
     identity fields (`userhash`, `apitokenid` scope,
     `userexpiresat`/`userrevokedat`, `lastseenat`; unique
     (`apitokenid`, `userhash`)) live
     on that row; one login identity per row in v1. Honest gap: no proven API method takes `userid`
     today — `presona` takes a persona *name*. A
     user-resolve step (new method, or `presona` extended)
     is API finishing work; until it lands, the mock API (§5.5,
     §13) implements the resolve shape so Axon can be built and
     tested. What Axon must never do is invent identity locally.
   - **World/rules fetch** — if entering a world, the world
     record (`yvonta-api-design.md` §3.2) for the definition
     Axon needs: bounds, rooms
     (map version + geometry hash, §7.6), nearby/
     hearing radii, max participants. **Not** the avatar GLB —
     clients load that themselves. **Not** persona/memory data —
     Axon has no use for it; Brains fetches what it needs
     itself.
   - Note what is *not* checked anymore: **no `balance` check,
     no `presona` voice lookup, no memory items.** Credits and
     voice synthesis belong to Brains (§8.4); relaying
     voice costs no credits, so a zero balance must not keep
     two humans — or a human and an already-running brain —
     from talking through Axon.
   - Note what is *not* forwarded: there is no `sessionid` on
     the socket, so Axon forwards none. `sessionid` remains the
     app/API login credential (`yvonta-api-design.md` §2.2); if
     an API call Axon needs turns out to require it, that is an
     API-side scoping question to solve with
     `apikey + userid`, not by growing the hello.
3. If auth/context fails — invalid apikey, unknown userid,
   no access to the world — Axon relays a clean error (reason
   code from the API where available) and closes. Axon never
   guesses identity and never falls back to a default persona;
   there is no persona in Axon to fall back to.
4. Axon joins/creates the reality for the world (or a private
   reality for a plain one-to-one conversation), spawns the
   participant with initial movement state (§7.2), and sends
   welcome: session/reality assignment, participant id, display
   identity, world info the client needs to render, and the
   participant's starting position/state. Brains receives the
   same welcome; it needs participant id and position to reason
   about who is near its clone.
5. Communication runs inside Axon: voice relay, chat relay,
   movement (§7). The Yvonta API is **not** in the live path at
   all — no per-turn calls. A brain's thinking
   happens on its own connections (§8), invisible to Axon except
   as voice arriving like any participant's.
6. Participant ends the session with bye: type **6**
   (`BUSPACKAGEMT_BYE`), **empty payload**. Axon removes the
   participant from the reality (others nearby get a leave
   update), frees credentials and state. A dropped connection
   without bye is handled identically, just detected later
   (timeout/close callback). There is nothing to flush — no
   transcript, no write-back queue in Axon.

### 5.2 What Axon needs vs. what the API gives today

| Axon needs | Real API today | Gap |
|---|---|---|
| Validate maintainer app + `users` row | Hello `apikey + userid`; `apikey` forwards as `Api-Token` header | **User-resolve method missing**: no proven API call takes `userid`; `presona` takes a name. API finishing work; mock implements it meanwhile (§5.1) |
| Display identity + participant kind | `presona(name, invars)` → `owner, name, role, voice` (voice no longer needed by Axon) | User resolve returns `id`/`type`/`name`/`world` directly, so Axon needs no persona call |
| World definition/rules + map (presence/audio subset) | No world/map records in code yet; `usersplaying` hint in `userstats` | World records + map storage/endpoints designed (datamodel §3.6, §7.6); API finishing work |
| Avatar/wearables to render | Avatar reference in API record; GLB served by Womb/file service, client loads | None for Axon (it never touches GLBs) |
| Presence, movement, rooms, hearing sets, realities | Definitions designed, not in code | Axon's own job (§7, §9); API stores world/map definitions, Axon loads + compiles (§7.6) |
| AI, credits, memory, transcripts | Records/balance in API, AI in Brains | **Not Axon's needs anymore** (§8) |

### 5.3 The live path: relay only

Everything after hello stays inside Axon:

- **Voice** — PCM 16000 chunks (type 2) from a participant are
  relayed to its hearing set: same reality, same room (or both
  outdoors), within hearing radius, gain by distance (§7.3,
  §7.4). Speaker id rides in the PCM sub-header so receivers
  know who is talking; clients (and brains) do their own
  playback, lip-sync estimation, or STT.
- **Chat text** — type 1 relayed to the same hearing set.
  Subtitles are produced by whoever speaks: a brain sends its
  clone's subtitle text alongside its voice; a client may send
  typed chat or its own local STT subtitles. Axon generates no
  text and transcribes nothing.
- **End-of-speech marker** — type 3 relayed to the hearing set
  as "this participant stopped speaking" (push-to-talk release
  / VAD end). Brains use it for turn detection (§8.3); Axon
  attaches no STT semantics to it anymore.
- **Movement** — intent type 4 in, nearby state out (§7.2).
- **State** — speaking/listening/animation state is participant
  state in the movement updates (§7.2). A brain sets its
  clone's listening/thinking/speaking state; Axon relays it
  like any state. Axon does not decide it.

Audio format contract, decided by Dirk (2026-12-12): **PCM
16000 everywhere** — PCM s16le mono 16 kHz on the socket, from
microphones, from Brains' TTS, to speakers, to Brains' STT. No
resampling, no MP3 decoder in Axon. Legacy PHP TTS returns MP3
(today EgoLink gets MP3); PCM 16000 out of TTS / into STT is
Brains/provider-side work (§8.2) as `llm.php`/`tts.php`/STT move
to Brains — Axon relays PCM 16000 from day one and never grows
a codec to work around anyone.

### 5.4 Caching and report-back

- **Caching** — session assembly (resolved identity, world
  rules copy) cached per session/reality, in RAM, for its
  lifetime. No cross-session cache of clone data — Axon holds
  none. Credentials held only for forwarding/re-validation;
  never logged in full, never on disk, freed at teardown.
  **[DECISION]** short-TTL cache for world *definitions* only.
- **No write-back.** No transcripts, no memory, no usage
  reporting for billing. Axon may log relay/presence metrics
  for its own observability (§12) — counts and latencies, never
  voice content, never text content.
- **Heartbeat/load** — if placement needs it (§9.2), Axon
  reports realities/participants. No such endpoint exists in
  the API today; it is new API surface, designed when
  multi-process placement is actually built, not before.

### 5.5 Dev/test mode and mock API

Cortex is currently offline while Dirk sets it up in the cloud,
and provider PCM 16000 paths are not proven yet — but
**neither blocks Axon anymore**: Axon needs no AI to develop or
test. Axon is built against a **mock Yvonta API** (§13)
implementing the auth/context shapes: user resolve, world
rules fetch, refusal cases. Debug output goes through `log.h`'s
`E(...)` macro (expands to `LOG_MSG(...)`; no separate level
macros exist) — hello/bye, movement ticks, nearby sets, hearing
sets, room changes and gain decisions are all `E(...)`-logged
in dev builds so Dirk can watch the reality work. No scattered
`printf`.

There is **no dev-fallback persona in Axon** (that design is
removed): to hear a clone while developing, run a brain — even
a trivial scripted one that connects, listens, and plays canned
PCM — against Axon exactly like production (§13). Santa's home
is a persona record in the API plus a brain in Brains; Axon
hosts the room he stands in. This also means Axon development
needs no provider keys, no credits and no GPU, ever.

### 5.6 Failure modes

- **Yvonta API down at hello:** refuse new sessions with a
  clean "service unavailable" error. Never invent identity or
  context. **Existing sessions are unaffected** — the API is
  not in the live path, so conversations already running
  continue through an API outage. (An API outage can only stop new hellos; a provider/Cortex
  outage can only stop Brains' thinking, §8.)
- **Invalid apikey, unknown userid, no world access:**
  refusal reason relayed to client; Axon logs reason code, not
  credentials.
- **Malformed API response:** refuse the session cleanly, log
  which field. A half-identified participant must not enter a
  reality. Remember the double error convention: JSON-RPC
  `error` *and* `result.code` (`yvonta-api-design.md` §3).
- **Brain disconnects / crashes:** its clone leaves the reality
  like any participant (leave update to nearby). Other
  participants keep talking. Whether/when the brain reconnects
  is Brains' business (§8.6); Axon just accepts a fresh hello.
- **Axon process crash:** participants reconnect (to any Axon
  host), re-present `apikey + userid` in hello, Axon
  re-assembles presence from the API. Conversation context
  survives in Brains/API, not in Axon, so a clone can pick up
  where it left off; positions reset to spawn unless the API
  stores them **[DECISION]** (§16).
- **Slow/dead participant connection:** backpressure drops
  movement first, then voice for that recipient (§10); one bad
  connection never stalls a reality.

---

## 6. Components inside Axon (proposed, mapped to existing modules)

Axon stays a handful of small C modules. No registry, no
storage, no auth module, no AI, no provider clients:

| Component | Responsibility | Builds on |
|---|---|---|
| **Gateway (socket)** | Accept WebSocket connections, read hello (type 5, `apikey + userid`), assemble session via API client, route to a reality, dispatch movement (type 4), voice (type 2), chat (type 1), end-of-speech (type 3) and bye (type 6), validate every package, rate-limit. | `websocketserver`, `wssessionmanager`, shared `buspackage` definitions (§10) |
| **Yvonta API auth client** | HTTPS client for **auth/context only**: user resolve, world rules + map geometry fetch (§7.6). Forwards `apikey + userid`. `libcurl` + `cjson` — their only job in Axon. No AI calls, no write-back queue. | new: `yvontaapi.c/.h` |
| **Map** | One compiled map version: bounds, floors, rooms, walls/obstacles, doors, zones, spawns as flat arrays + uniform spatial grid; point-in-room, collision, spawn lookup, zone lookup. Loaded from API geometry JSON, pinned per reality, hot-swappable between ticks (§7.6). Dirk's style: `map.c/.h`, `MAP` struct, `MAP_LOADJSON`, `MAP_ROOMAT`, `MAP_COLLIDE`, `MAP_DESTROY`, variable `v`, `#pragma once`. | new: `map.c/.h` |
| **Reality** | One live world instance: authoritative movement state (position, direction, speed, acceleration, animation/state), rooms, nearby-only updates, hearing sets, participants, rules enforcement (presence/audio subset), tick loop. | new: `reality.c/.h`; seeds: `APP.world/room`, `WSSESSION` position fields |
| **Voice relay** | PCM 16000 + chat relay to hearing sets: per-recipient spatial gain, jitter buffer, packet-loss handling, backpressure (§7.4). | generalizes `SENDPCMOTHERS`; new: e.g. `voicerelay.c/.h` **[DECISION]** module name with Dirk |
| **Session/participant** | One connected user or brain: connection, identity, movement state, hearing set, send ring. | `wssession`, `packagering` |
| **Bus** | Internal message passing between socket gateway and realities. | `bus`, `packagering` |
| **Removed AI modules** | `grokstt`, `grokllm`, `ollama` (+`ollama-old1.c`), `elevenlabstts`, `chatterboxtts`, `llmmanager`, empty `yvontallm/stt/tts` placeholders, and the AI pipeline inside `app.c` — **move to Brains or retire** (§8.2, §15 cleanup). Not extended in Axon; not linked into the Axon binary once the relay path stands. | existing, leaving |

`app.c` after the split: session/reality/relay orchestration —
accept participants, own realities, tick them. It owns no STT,
no LLM, no TTS, no system prompt. If the name `app` no longer
fits, renaming is a cleanup-step decision with Dirk, not a
drive-by.

Explicitly **not** in Axon: registry, storage/DB, memory
service, account/auth, admin/CRUD HTTP API, billing, AI of any
kind, provider routing, prompt assembly, transcript handling,
speaking scheduler. If a design question starts with "where
does Axon store/decide/pay/think…", the answer is: it doesn't;
the Yvonta API or Brains does.

Threading model (proposed, keep it boring):

- Main thread: accept + tick loop (as today).
- One thread per reality (simulation + relay routing).
  Realities never share mutable state; they communicate through
  the bus only.
- Auth forwarding on a worker thread inside `yvontaapi`, or
  synchronous with timeouts before the session joins a reality
  — hello is rare compared to voice packets, so keep it simple
  **[DECISION]** in the step that builds it. No streaming
  worker pool is needed anymore; there are no long-lived
  outbound AI streams in Axon.
- Rule: **no blocking call in a tick loop, no lock held across
  an API call, voice relay never waits on anything but the
  socket.**

---

## 7. Worlds, rules, movement, rooms, voice relay (proposed)

### 7.1 Worlds and rules

A world is a themed 3D place where clones live and users visit:
e.g. a family home, a village, the North Pole workshop (Santa's
world), a memorial garden. The 3D geometry is client-side
(Aura/EgoLink load the scene); Axon owns *who is there, where
they stand and how they move, and who hears whom*. Who talks to
whom, and what they say, is the participants' business — humans
socially, brains by their own arbitration (§8.3).

Honest status: **the API has no world/map records or methods in
code yet**, but they are now designed: world records plus simple
map storage (versioned canonical JSON geometry in `mapversions`)
in `yvonta-api-datamodel.md` §3.6, endpoints in
`yvonta-api-design.md` §3.2, Axon loading/compiling in §7.6
below. World + map definitions are fetched at reality start.
Dedicated world/clone/memory/map methods are API finishing work
(`yvonta-api-design.md` §9) and land in the build order before
Axon worlds (§15). Axon must not invent a parallel world/map
store to work around this; until the API side lands, a reality
runs bounds-only from world rules (§7.6 fallback).

Rules JSON sketch — every field optional with safe defaults;
authored and stored in the Yvonta API. Axon enforces the
presence/audio subset live; Brains reads the behaviour subset
(autonomy, conversation) for its clones (§8.3). One definition,
two readers, no rule logic duplicated:

```json
{
  "visibility": "invite",
  "maxparticipantsperreality": 24,
  "whocanspeak": "everyone",
  "cloneautonomy": "social",
  "conversation": {
    "maxgroupsize": 4,
    "idleclonechatter": true,
    "turntimeoutseconds": 20
  },
  "content": { "familyfriendly": true, "languages": ["nl", "en"] },
  "presence": { "movement": "walk", "personalspacem": 0.8,
                "nearbyradiusm": 30, "hearingradiusm": 20 },
  "memory": { "clonesremembervisitors": true, "ownercanreadtranscripts": true }
}
```

`cloneautonomy` levels **[DECISION]** — a Brains concern now,
listed here because the rule lives in the world definition:
`silent` (speaks only when spoken to), `responsive` (answers,
doesn't start), `social` (starts conversations, joins groups),
`resident` (lives there: routines, relationships, goals — the
afterlife vision). Start with `responsive`/`social`; `resident`
is a later phase (§8.3, §8.6). Resident clones are the case
where a brain stays connected with no owner present; to Axon
that is just a participant who never says bye.

### 7.2 Presence and authoritative movement

Axon maintains the state of every avatar and user inside a
reality. The server is authoritative: clients do not send
positions, they send **movement intent** — "go left 1, top 1"
in Dirk's words: a desired direction/steering input, not a
teleport. Brains send the same intent for clones (§8.3), so
clone and user movement are one code path. Per participant
(user or clone) the reality tracks:

- **position** (x, y, z in world meters),
- **direction** (facing heading; movement direction derives
  from intent + facing per world rules),
- **speed** (current, m/s) and **acceleration** (how speed
  changes toward the intent's target speed — ramp up/down, no
  instant full-speed starts),
- **animation / player-or-clone state** (idle, walking,
  running, sitting, speaking, listening, thinking, … — the
  state clients animate from; speaking/listening/thinking set
  by the participant itself — a brain for its clone, a client
  for its user — and relayed by Axon, never decided by Axon),
- **room membership** (§7.3, derived from position),
- identity: participant id, display name, user-or-clone kind —
  from session assembly (§5.1).

Simulation: fixed tick (proposal 10 Hz movement/presence,
voice relay event-driven; **[DECISION]** tune with
Aura/EgoLink). Each tick Axon integrates every participant:
intent → target velocity (direction × speed cap from world
rules) → acceleration toward it → new position. Validation is
inherent in the model — a client cannot move faster than the
rules allow, because the client never states a position.
Bounds, personal space and collision come from the compiled
map (§7.6): each tick the integrated position is tested against
bounds, walkable area and walls/obstacles (circle-vs-segment/
polygon via the spatial grid, slide along the wall rather than
stick), and room/zone membership is recomputed from the final
position. Until a world has a published map, the reality
enforces speed caps, world bounds rectangle and personal space
only (§7.6 fallback).

**Nearby-only updates (interest management).** The server
replies with the positions/states of **nearby** users and
clones only — participants within `nearbyradiusm` (world
rule, proposal 30 m) of the receiver — never the whole world.
Each tick (or on change) a participant receives the nearby set:
who entered, who left, and updated state for who moved. Brains
receive the same nearby set — it is how a brain knows who is
around its clone, who just walked up, and who left mid-
conversation (§8.3). This bounds bandwidth and CPU per
participant regardless of world population, and it is also a
privacy property: you cannot track someone across the world.
Clients interpolate between updates (position + velocity +
acceleration are sent precisely so interpolation/extrapolation
is smooth at 10 Hz); the server state remains the truth clients
converge to.

Wire shape (§10): movement is package type **4**
(`BUSPACKAGEMOVEMENT`, already in Aura's enum). Client→server
payload is intent; server→client payload is the nearby state
list. Proposed packed structs (final field order agreed with
Aura/EgoLink/Brains in the step that builds it):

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
    uint32_t participant; /* participant id in the reality */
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

Presence state is live-only; it is not written to the API
except as aggregate load. Join/leave and room changes ride the
same nearby mechanism (a participant appearing/disappearing
from the nearby set), so participants need no separate presence
protocol.

### 7.3 Rooms and spatial audio

**Rooms.** A reality/world contains rooms, defined on the map:
"if a user or clone is inside a room, audio cannot go out or
in" (Dirk). A room is a hard audio-isolation boundary that
overrides distance: two participants 2 m apart on opposite
sides of a room wall hear nothing of each other; two
participants across a large room hear each other by distance
(§ below). Rooms are defined on the map (§7.6;
`yvonta-api-datamodel.md` §3.6):

- **Room**: stable string `key` in the map (the wire `room`
  byte in movement state is the room's index in the compiled
  map, 0 = outdoors/no room; keys are for records/transcripts),
  name, shape (`box` | `circle` | `polygon` footprint + Y range
  + floor), `priority` for overlaps (highest wins, then
  smallest area), `audio` (`hard` isolation default, `soft`
  attenuation, `none` label only), rules overrides optional
  (who may enter, hearing radius inside).
- **Membership** is derived, never claimed: each tick, a
  participant's room = the room whose bounds contain their
  authoritative position (§7.2). Clients and brains cannot fake
  membership — a brain hears exactly what its clone's position
  entitles it to hear, no more. This is also a privacy
  property: a clone cannot eavesdrop on the next room (§11).
- **Doors/openings** are stored on the map from day one
  (position, width, `audioleak` 0–1, passable, default open,
  floor change for stairs). Axon v1 may treat them binary
  (open = audio passes attenuated from the door point, closed =
  sealed); leak interpolation is a refinement, not a format
  change. Same room = audio by distance, different room with
  no open door between = no audio.
- **Presence visibility across rooms** **[DECISION]**:
  proposal — nearby updates (§7.2) still show participants in
  adjacent rooms if within radius (you see them through the
  doorway/window; rendering is the client's problem), but audio
  is isolated regardless. Alternative: rooms also hide presence.
  Audio isolation is decided already; visibility is the open
  half (§16).

**Spatial audio — volume by distance.** Relayed voice (human or
clone) is not broadcast at one volume: the volume a listener
hears adapts to the distance between speaker and listener,
inside the room rule above. Design:

- **Hearing set first**: a speaker's audio goes only to
  listeners in the same room (or both outdoors) **and** within
  `hearingradiusm` (world rule, proposal 20 m). Outside that:
  not sent at all — bandwidth and privacy both win. The hearing
  set is recomputed as participants move; entering/leaving it
  mid-sentence simply starts/stops the relay for that listener.
- **Attenuation curve**: gain falls with distance, proposal
  `gain = clamp(1 / (1 + d), 0, 1)` shaped so conversation at
  1–2 m is near full, 5 m clearly quieter, radius edge near
  silent; exact curve **[DECISION]** tuned by ear with Aura.
  Chat text/subtitles follow the same hearing set (you read
  what you could hear), with the same room isolation. Note for
  Brains: a brain receives its clone's hearing-set audio at
  distance gain like everyone else; whether Brains wants
  pre-gain audio for STT quality is a **[DECISION]** (§16) —
  proposal: brains get the same gained audio (what the clone
  "hears"), with speaker id + distance in the sub-header so
  Brains can normalize.
- **Where gain is applied — recommendation: in Axon, per
  recipient.** PCM is 16000 mono s16le; scaling samples by a
  gain per recipient is a few integer multiplies per chunk, and
  Axon already routes per recipient. The client then just plays
  what it receives — Aura, EgoLink and future clients all sound
  the same, and no client can "turn up" a conversation it
  should barely hear. Alternative (gain metadata in the PCM
  sub-header, client applies) is noted for stereo/direction
  panning later; panning by relative direction is explicitly a
  later step, mono distance gain is v1.
- **Clone↔clone chatter** obeys the same rules: nearby visitors
  in the room hear it at distance volume; how much chatter
  happens at all is Brains' budgeting (§8.3), not Axon's.

### 7.4 Voice relay and relay latency

The relay path, per voice chunk:

```
speaker PCM 16000 (type 2) ─▶ Axon: validate, look up hearing set,
per-recipient gain ─▶ each listener (user client or brain)
chat type 1 and end-of-speech type 3 follow the same hearing set
```

**Relay latency budget: tens of milliseconds.** Axon's added
delay between a speaker's chunk arriving and the same chunk
leaving toward listeners should stay in the **10–40 ms** range
under load — an order of magnitude below the under-~1 s
think-and-answer budget that now lives in Brains (§8.5). Every
millisecond Axon spends is a millisecond Brains and the network
cannot. Measures:

- **Relay immediately, never batch a turn.** Voice chunks are
  forwarded on arrival; Axon never buffers an utterance, never
  waits for end-of-speech, never transcribes. Chunk size is the
  sender's choice (proposal 20–60 ms of PCM per package:
  640–1920 bytes at PCM 16000 s16le, well inside the 4096-byte
  payload **[DECISION]** with Aura/Brains).
- **Instrument first.** Timestamp chunk arrival and relay-out
  per reality and log aggregate relay delay via `E(...)` in dev
  builds; fix the biggest number instead of guessing. Expected
  spenders are socket buffering and tick alignment — voice must
  **not** wait for the 10 Hz movement tick; relay is
  event-driven on package arrival.
- **Jitter buffer — small, and mostly at the edges.** Network
  jitter is real; a jitter buffer trades delay for smoothness.
  Proposal: Axon keeps at most a **small (20–60 ms) per-speaker
  jitter buffer** **[DECISION]** size, or none in v1 with
  buffering left to receivers (clients already buffer for
  playback; Brains buffers for STT anyway). What Axon must not
  grow is a large adaptive buffer that quietly eats the budget.
  Decision recorded in §16; measure on real networks first.
- **Packet loss concealment (PLC).** On WebSocket/TCP (v1,
  below) there is no packet loss, only delay — loss shows up as
  late chunks. Axon's rule: a chunk that arrives too late to be
  useful is dropped, not queued behind newer audio; receivers
  conceal the gap (clients: short silence/repeat; Brains: STT
  tolerates gaps). If/when UDP lands, PLC (repeat/attenuate
  last chunk, or silence) becomes a receiver-side design point
  and sequence numbers in the PCM sub-header become load-bearing
  (§10). Axon itself does no audio repair beyond gain.
- **Transport: WebSocket/TCP in v1, UDP later? [DECISION]**
  buspackage over WebSocket is what Aura/EgoLink already speak,
  and TCP gives ordering/reliability for hello/movement/chat
  for free. The cost: head-of-line blocking — one lost TCP
  segment stalls voice behind retransmission, audible as a
  freeze-then-burst. For v1 (LAN/good networks, small
  realities) that is acceptable and keeps one transport.
  **UDP for voice** (buspackage framing over datagrams, voice
  only; control/movement stay on WebSocket) is the known
  upgrade if real-network tests show TCP stalls hurting —
  designed as an addition, not a rewrite: same package format,
  sequence numbers already in the header, loss tolerated by
  PLC. Decision in §16, taken with measurements, not upfront.
- **Mixing vs separate streams [DECISION].** Two ways to
  deliver several simultaneous speakers to one listener:
  (a) **relay separate streams** — one PCM stream per speaker,
  speaker id in sub-header, receiver mixes; (b) **mix in Axon**
  — Axon sums the hearing set into one stream per listener.
  Proposal: **separate streams in v1.** Receivers need speaker
  identity anyway (brains for STT diarization/turn-taking,
  clients for lip-sync/highlighting who talks), mixing in Axon
  destroys that, costs CPU per listener, and makes per-speaker
  gain/panning at the receiver impossible later. Mixing remains
  an option for very weak clients or huge hearing sets; cap
  simultaneous relayed speakers per listener (nearest/loudest
  first) instead **[DECISION]** cap value.
- **Backpressure:** per-session send ring (`packagering`
  exists); a slow listener drops movement updates first, then
  voice chunks (oldest first), never blocks the reality or
  other listeners (§10).

Lip-sync: Aura and EgoLink already estimate vowels client-side
from audio (RMS/peak). A brain may optionally send viseme/
subtitle timing as chat/control packages alongside its voice;
Axon relays them like any text. Phase 1: client-side vowel
detection only (exists).

### 7.5 Who talks to whom — not Axon's job anymore

Earlier revisions had a conversation scheduler inside Axon
deciding turns so clones don't all speak at once. That is
**removed from Axon**: speaking arbitration/floor control,
clone↔clone pairing, group turn-taking, autonomy levels and
chatter budgets all live in Brains (§8.3), where the minds that
need coordinating actually are. Humans coordinate socially, as
humans do. Axon's only contribution is the physics: hearing
sets, rooms, distance gain, and relaying state
(speaking/listening/thinking) so participants can see who holds
the floor. If two clones talk over each other, that is a Brains
bug, not an Axon bug — and it can be fixed in Brains without
touching the relay everyone depends on.

---


### 7.6 Maps — storage, loading, compiling, updating (designed 2026-12-13)

The map is a world's presence/audio geometry: bounds, floors,
rooms, walls/obstacles, doors, zones, spawns — meters, 2.5D
(XZ footprint + Y range), coordinate system and full model in
`yvonta-api-datamodel.md` §3.6. Render assets are not the map;
clients load the scene from `renderassetref`, Axon never sees
it. Storage is simple in the Yvonta API's MariaDB: one map per
world, versioned canonical JSON geometry in `mapversions`
(hashed, immutable once published), no extracted rows. Axon
reads and compiles the JSON document.

**Loading (read flow).** User resolve returns `id`/
`type`/`name`/`world`; for a world entry also `worldid`,
map `version`, `geometryhash`.
Axon caches compiled maps by hash (RAM; optional on-disk cache
so a restart doesn't refetch every world). Cache miss:
`GET /v1/worlds/{worldid}/map/geometry?version={n}` with
Axon's service Api-Token (**[DECISION]**,
datamodel §3.6) and `If-None-Match` when revalidating; verify
SHA-256 equals the resolve hash before compiling — a mismatch
is refused and logged, never silently used. JSON in v1; Axon
compiles at load, a packed binary format is a later option only
if profiling demands it **[DECISION]**.

**Compiling (`map.c/.h`, Dirk's style).** One class: `MAP`
struct holding flat arrays (rooms, walls, doors, zones, spawns,
floors, bounds), counts, version + hash, and a uniform spatial
grid over the XZ bounds (proposal 2 m cells **[DECISION]**)
indexing rooms/walls/zones by the cells their AABB touches.
Functions `MAP_CREATE`, `MAP_LOADJSON` (parse + validate
defensively: counts within datamodel limits, finite numbers,
known format version), `MAP_ROOMAT(v, x, y, z)` → room index
(0 = outdoors; priority/smallest-area overlap rule),
`MAP_ZONEAT`, `MAP_COLLIDE(v, from, to, radius)` → corrected
position with wall sliding, `MAP_SPAWN(v, kind)` → spawn
point/heading, `MAP_DESTROY`. Properties variable is `v`;
`#pragma once`; no underscores in function names beyond the
`MAP_` prefix. A reality owns one `MAP *` (`v->map` in
`reality.c`); participants never hold map pointers.

**Per-tick use (performance).** Movement integration (§7.2)
queries only grid-cell candidates: point-in-room/zone tests
against the handful of shapes in the participant's cell,
collision against nearby wall segments. Nearby-participant
queries use a separate participant spatial hash — map grid and
participant grid are different structures with different
lifetimes. Map size limits (≤512 rooms, ≤4096 walls, ≤2 MB
geometry, datamodel §3.6) bound compile time and per-tick cost
by construction; a 10 Hz tick with dozens of participants is
nowhere near the limit, and `E(...)` timing in dev builds
proves it rather than assuming it.

**Pinning and updates.** A reality pins its map version at
start. Publishing a new version (editor draft → publish in the
API, optimistic locking, server-side validation — datamodel
§3.6 write flow) does not mutate running realities; new
realities load the new version, and Axon notices via resolve
hashes or a periodic version check (proposal 60 s). Forced hot
reload is a maintainer/owner action: compile the new map off-tick,
swap `v->map` between ticks, recompute room/zone membership
and hearing sets, clamp anyone now inside a wall or outside
walkable to the nearest spawn of their kind, notify
participants (packet shape **[DECISION]** §16). The old `MAP`
is freed after the swap; no participant state references it.
Two realities of one world may briefly run different versions —
stated, acceptable, visible in logs.

**Fallbacks.** World without a published map, API unreachable
at reality start with no cached map, or a map that fails
validation/hash: the reality runs **bounds-only** (world-rules
bounds rectangle, no rooms, no collision, hearing by distance)
and logs `E(...)` loudly. A bad map degrades a world; it never
crashes Axon and never blocks voice between participants who
are already in.

**Brains/clients** fetch the same geometry from the API under
world membership (Brains for movement intent and room
awareness, clients for room names/spawns/render asset ref).
Axon does not serve map geometry to participants in v1; the
welcome message carries map id/version/hash so a client can
fetch and verify it is rendering the same world Axon simulates
**[DECISION]** welcome shape §16.

## 8. Brains — the separate AI project (new)

Brains is where all AI lives. It is a **separate project** from
Axon — own codebase, own process/service, own scaling — designed
here only as far as Axon and the ecosystem need its contract.
Its internal design gets its own document when Dirk approves
that step (§15); this section fixes responsibilities and the
interfaces so Axon can be built without guessing.

### 8.1 How a brain connects

A clone brain is a participant. Per clone it holds an
**`Api-Token + userid`** pair (the clone row's userid within
the maintainer's app) and connects to Axon exactly like a user
client:

1. WebSocket connect, hello type **5** with the clone's
   `apikey + userid`; Axon forwards them to the Yvonta API
   and admits the clone to its reality (§5.1). No special brain
   protocol, no privileged channel into Axon.
2. It receives the same welcome, nearby updates (§7.2), hearing-
   set voice/chat (§7.3) as any participant, and sends movement
   intent (type 4), voice PCM 16000 (type 2), subtitles/chat
   (type 1), end-of-speech (type 3), state changes, and bye
   (type 6, empty) the same way.
3. Separately, Brains connects **directly to Cortex / Grok /
   ElevenLabs** for AI (STT/LLM/TTS) — no proxy in between.
   Provider routing is Brains' own policy: **Cortex primary,
   Grok/ElevenLabs backup depending on load**, with session
   stickiness so a clone's voice/brain does not change
   mid-conversation. Provider keys are held by Brains only —
   not Axon, not the Yvonta API. To the Yvonta API Brains talks
   only for user/session stuff: fetching the clone row/memory
   (persona, memory, voice), checking `balance`, reporting AI
   usage metering, writing transcripts back. The existing PHP
   `llm.php`/`tts.php`/STT endpoints are legacy and move to
   Brains; going forward the API has no AI endpoints.
4. **All connections are outbound from Brains.** Brains runs on
   a local machine on top of Cortex (§8.6): outbound WebSocket
   to Axon (one connection per clone participant), outbound
   HTTPS to the Yvonta API (clone data, balance, metering),
   local calls to Cortex, outbound HTTPS to Grok/ElevenLabs
   when spilling. **No inbound ports** need to be opened on the
   Brains/Cortex machine — it can sit behind NAT/a home
   firewall, which is exactly where a local GPU machine usually
   is. Nothing connects *into* Brains; Axon and the API only
   ever see connections Brains started.

Authentication of Brains itself: a brain proves it may embody
its clone by presenting that clone's userid — the same
bearer-credential security design applies (§11,
`yvonta-api-design.md` §2.4): 128-bit random, hashed at rest,
scoped to the Api-Token, revocable, never logged. Who may start
a brain for a clone (owner, steward, world authority for
residents), and how Brains obtains/rotates clone credentials
without a human pasting them, is **[DECISION]** (§16) — the
likely shape is Brains running under the maintainer/world
operator's authority with credentials provisioned via the API,
never hardcoded. Revoking a clone's userid must stop its
brain at next hello and ideally mid-session (§11).

### 8.2 Per-clone runtime: listen, decide, speak

One runtime per live clone:

- **Listen:** consume hearing-set audio from Axon, per speaker
  (speaker id + distance in the sub-header, §7.4). Buffer per
  speaker, run turn detection (end-of-speech marker type 3,
  VAD, silence timeout), submit to STT in Cortex (Whisper) or
  Grok, per Brains' routing. PCM 16000 into STT, as decided.
  Streaming STT partials when the provider/Cortex supports them
  — a Brains/provider question, not an Axon or API one.
- **Decide:** whether to respond at all, to whom, and when —
  addressing (name mention, proximity, gaze/state), autonomy
  level (§7.1), arbitration with other brains (§8.3), world
  rules. Set clone state (listening/thinking) via Axon so
  humans see responsiveness before the voice starts (§8.5).
- **Think:** Brains fetches clone data from the Yvonta API
  (clone row in `users`: persona, selected memories, voice —
  `presona` + clone/memory endpoints) and **assembles
  the prompt in Brains**:
  personality + memories + relationship notes + `invars`
  (location, room, conversation partner, nearby participants,
  datetime) + live history window. It then streams the LLM
  directly from Cortex (Ollama) or Grok, per routing. No
  clone-data injection happens in the API; prompt assembly is
  Brains code, identical for every clone it runs.
- **Speak:** sentence-split the LLM token stream, TTS per
  sentence directly from Cortex (Chatterbox) or ElevenLabs with
  the clone's `voice` mapping held in Brains, stream PCM 16000
  back into Axon as the clone's voice, subtitles as chat type 1
  alongside. Axon relays and applies distance gain; Brains
  sends at full volume.
- **Route + consent:** Cortex primary — it is local, on the
  same machine as Brains (§8.6) — Grok/ElevenLabs backup when
  **local GPU/CPU load requires it** (Cortex queueing would
  break the latency budget, §8.5) — Brains' routing table,
  Brains' keys. Clone
  data (prompt, voice sample, conversation) leaves to the cloud
  **from Brains**, so the cloud-consent flag stored in the API
  is fetched and **enforced in Brains' routing**: no consent =
  Cortex only, however loaded; consent = spill allowed. Voice
  consistency across a route switch is likewise Brains policy.
- **Move:** movement intent for the clone (walk to a visitor,
  wander, go sit, follow) by the same type-4 intent a client
  sends; Axon integrates authoritatively (§7.2). Brains plans
  *where*, Axon decides *how fast it gets there*.
- **Remember:** transcript/memory write-back via the API's
  dedicated memory/transcript endpoints (API finishing work,
  `yvonta-api-design.md` §3.2), small batches during the
  session, from Brains — the only place that knows what was
  said. Memory records stay in the Yvonta API next to the
  data; extraction/recall selection is Brains work (it has the
  AI), writing results back to the API memory endpoints.

The existing Axon AI modules are Brains' inheritance, to move
or retire (§2.1): `app.c`'s pipeline shape (streaming,
sentence-level) becomes the per-clone runtime skeleton;
`grokstt`/`grokllm`/`ollama`/`elevenlabstts`/`chatterboxtts`/
`llmmanager` and the empty `yvontallm/stt/tts` placeholders move
to Brains — they are now its production starting point, since
Brains calls Cortex/Grok/ElevenLabs directly and holds the
provider keys — or retire where Cortex clients replace them.
The legacy PHP `llm.php`/`tts.php`/STT logic likewise moves to
Brains (its shapes are reference, not a service to keep). Whether Brains
is C (reusing those modules and Dirk's style contract, §14) or
another stack is **[DECISION]** for the Brains design step; the
Axon-facing protocol is identical either way.

### 8.3 Speaking arbitration, autonomy, clone-to-clone

The scheduler that used to be designed into Axon (§7.5) lives
here, split in two:

- **Per-brain floor discipline:** a brain does not start
  speaking over a human mid-sentence (except barge-in rules
  below), yields when interrupted, and respects turn timeouts
  from world rules. Much of this is local: hearing-set audio +
  speaker state from Axon tells a brain who holds the floor.
- **Between brains:** clone↔clone conversation needs explicit
  coordination so clones don't all speak at once, loop forever,
  or burn credits chattering to an empty room. Options
  **[DECISION]**: brains coordinate peer-to-peer through a
  Brains-internal channel (clones on the same Brains machine
  share state directly; clones on different Brains machines in
  the same reality, §8.6, need that channel across machines),
  or a
  per-reality coordinator inside Brains assigns turns/groups.
  Either way it is **inside Brains**, never in Axon: Axon must
  not grow a scheduler back. Clone-to-clone scheduling includes
  pairing/grouping idle clones (proximity, world rules),
  bounded exchanges (max turns, topic seeded from world
  events), cooldowns, fairness/anti-loop, and chatter budgets
  (turns/minute per reality) as cost control — the hard brake
  is the credit balance (§8.4).
- **Autonomy levels** (§7.1: `silent`/`responsive`/`social`/
  `resident`) are enforced by Brains reading world rules:
  whether a clone answers only when addressed, starts
  conversations, joins groups, follows routines. Axon enforces
  none of it.
- **Barge-in:** human (or clone) speech during the clone's
  speech → Brains aborts provider TTS/LLM streams, truncates
  the turn, marks interruption in the transcript, and meters
  only what was actually used (§8.4). Brains must actually
  abort, not just stop listening, or it pays providers for
  audio nobody hears. Whether the clone "hears" its
  interrupted sentence as said or unsaid: recommendation,
  transcript keeps what was actually played.
- **Group:** one floor-holder at a time per group by
  arbitration; other brains listen (their history window
  receives the transcript). Interruption rules by autonomy.

### 8.4 Memory, persona, credits — Brains assembles, API stores

- **Persona/memory:** Brains fetches clone data from the API
  and assembles the prompt itself (§8.2) — personality +
  selected memories + relationship notes + invars + live
  history. The API stores clone rows (`users.type=clone`)/memory and serves them
  to authorized Brains; it injects nothing and calls no AI.
  Brains' quality duties: correct vars, clean history window,
  good turn-taking, faithful transcript write-back, and
  enforcing the cloud-consent flag in routing (§8.2, §11).
  Prompt assembly is trust-sensitive logic; it lives in Brains
  now, out of Axon and out of the API entirely.
- **Credits: buying/balance in the API, metering reported by
  Brains.** Maintainers buy credits and hold `balance` in the
  Yvonta API (`yvonta-api-design.md` §8). Brains **reports AI
  usage metering to the API** (per clone/Api-Token: STT seconds,
  LLM tokens, TTS characters/seconds, provider used) so the
  API can debit the maintainer's balance/ledger
  (`apitokens.userid` → maintainer row); the API never sees
  the AI calls themselves. Plain balance check before spend,
  report after (datamodel §3.7, no reservations); reporting
  shape and failure/refund handling are **[DECISION]**
  with the API finishing work (§16) — Brains must not
  double-report on retry, and usage during an API outage queues
  in Brains. Brains checks `balance` before
  starting a clone, re-checks in long sessions and before
  clone↔clone chatter, handles the distinct
  insufficient-credits error gracefully (clone says a graceful
  line and/or winds down — UX **[DECISION]** with Aura/
  EgoLink), and retries provider calls only when safe (no double provider
  spend, no double metering report). **Resident clones**
  (§8.6): the maintainer pays — credits debit the maintainer
  based on usage, never silently a visitor; which maintainer
  a resident clone's usage attaches to is settled with its
  provisioning (§16). Axon is never in this path: voice relay
  is unmetered, and a clone already speaking is not cut off by
  Axon for money reasons.

### 8.5 Answer latency (moved from Axon)

Voice conversation dies above roughly a second of delay.
**Target: under ~1 s** from the user stopping speaking to the
clone starting to answer; over ~2 s feels broken. This design
moved from Axon to Brains unchanged in substance; the budget
now spans speaker → Axon relay (tens of ms, §7.4) → Brains →
Cortex/cloud directly → Brains → Axon relay → listener. There
is no gateway hop anymore — one less queue in the budget.
Brains' measures:

- **Instrument first, measure before optimizing.** Timestamp
  each boundary and log milliseconds: speech end heard,
  STT final, request sent to provider/Cortex, first LLM token, first
  TTS audio, first PCM sent into Axon. Fix the biggest number
  instead of guessing — expected big spenders are LLM
  time-to-first-token and TTS; Axon relay should be a rounding
  error if §7.4 holds.
- **Stream everything, never wait for complete results.** STT
  partials while the user still talks (when provider/Cortex
  supports them), LLM token streaming, and
  **sentence-by-sentence TTS pipelining**: start
  TTS on the first complete sentence while the LLM generates
  the rest. The clone starts speaking while it is still
  thinking — the single biggest perceived-latency win. Brains
  sentence-splits and must not buffer a turn anywhere.
- **Warm connections.** Persistent keep-alive Brains → Cortex/
  providers; no new TLS handshake per request. Brains → Axon
  is a persistent socket by design.
- **Co-locate Brains with Cortex — locally.** Brains runs on
  top of Cortex on a local machine (§8.6), so STT/LLM/TTS hops
  are localhost/LAN, not internet round trips; that is the
  biggest structural latency win and the reason for the local
  placement. The remaining internet hops are Brains → Axon
  (voice, persistent socket) and, only when spilling, Brains →
  Grok/ElevenLabs. Axon should still be network-close to its
  participants and to Brains machines; another continent adds
  80–150 ms per round trip (§12).
- **Latency-aware spill.** Brains' own routing spills to
  Grok/ElevenLabs when local GPU/CPU load makes Cortex queueing
  break the budget
  (consent permitting, §8.2), with session stickiness so the
  voice never changes mid-conversation.
- **Hide what is left.** Listening/thinking state set by the
  brain and relayed by Axon (§7.2): the clone nods, blinks and
  shows thinking within ~200 ms of speech end, which feels
  responsive even if the voice starts at 900 ms. Aura already
  has the animation side.

### 8.6 Where Brains runs, scaling, resident clones

- **On top of Cortex, on a local machine.** Brains runs
  co-located with Cortex (Whisper/Chatterbox/Ollama) on a local
  machine — Dirk's GPU machine, not a datacenter service — for
  low AI latency (§8.5). It is deployed, restarted and scaled
  independently of Axon and the API. A Brains restart drops its
  clones from their realities (leave updates via Axon) and
  reconnects them with fresh hellos; Axon and human
  participants are unaffected. An Axon restart drops everyone;
  brains reconnect like clients (§5.6).
- **Outbound only.** Brains logs in to Axon over outbound
  WebSocket(s) as clone participant(s) and calls the Yvonta API
  over outbound HTTPS for clone data/credits metering; Cortex
  is local; Grok/ElevenLabs backup is outbound HTTPS when local
  GPU/CPU load requires it. **No inbound ports** on the
  Brains/Cortex machine (§8.1 point 4) — NAT/home firewall is
  fine, and the local machine exposes nothing to the internet.
- **Scaling: multiple Brains machines.** Load is per live clone
  (audio buffering, provider streams, history, local GPU/CPU)
  plus per-reality arbitration. **Multiple Brains machines can
  each host clones and log into the same Axon reality** — clone
  capacity scales by adding local machines (each with its own
  Cortex), with no change to Axon or the API: Axon just sees
  more participants, the API just sees more metering reports.
  Arbitration between clones on different Brains machines in
  one reality needs a Brains-internal channel across machines
  (§8.3); clones on the same machine arbitrate via shared
  state.
- **Clone placement across Brains machines [DECISION]:** which
  clones run on which machine — manual assignment, API-recorded
  home machine per clone/world, least-loaded machine claims a
  clone, shard by world/reality so clones that talk to each
  other share a machine/arbitration domain where possible?
  Includes: what happens when a machine is off (its clones are
  simply absent / spill to cloud from another machine / another
  machine adopts them), and preventing two machines embodying
  the same clone at once (§8.1, duplicate-hello refusal).
  Recorded in §16; not needed for the first single-machine
  build.
- **Clones per process [DECISION]:** one process hosting many
  clone runtimes (threads/coroutines) is the starting point —
  buildable, debuggable, arbitration is shared state. One
  process per clone isolates crashes and simplifies resource
  limits but multiplies connections and complicates
  arbitration. Proposal: many clones per process, bounded
  (proposal: tens), with per-clone isolation of state and
  failure — one clone's stuck provider stream must not stall
  its neighbours. Numbers from load tests (§13), not upfront.
- **Co-location:** Brains *with* Cortex, locally — that is
  decided, not a tuning knob (§8.5). Axon placement should be
  network-close to participants and Brains machines; regional
  worlds later pair regional Axon with nearby Brains machines.
- **Resident clones:** brains that stay connected in a world
  with no owner/visitor present — the afterlife vision.
  Questions Brains owns: who starts/stops a resident (world
  authority via API), who pays its credits (§8.4), what it does
  when the reality is empty (sleep/wander/chatter budgets),
  restart/reconnect policy, and the consistency rule that a
  clone exists in exactly one reality at a time (tracked via
  API; Brains enforces by not double-connecting, Axon by
  refusing a second hello for a participant already present
  **[DECISION]**). Axon's part is only: a resident is a
  participant who stays.
- **Failure behaviour:** Cortex/provider down → clone cannot
  think or speak (or spills to backup, consent permitting);
  brain sets an honest state, optionally says so via
  chat/subtitle, keeps listening/moving, retries with backoff.
  API down → brains cannot fetch clone data/report metering/
  check balance; live clones continue on cached clone data and
  queued metering **[DECISION]** limits (§16). Cortex offline
  (current state) → Brains is built/tested against mock
  providers (§13); Axon development waits on neither.

---

## 9. Realities, load balancing, scaling (proposed)

### 9.1 Reality as the scaling unit

A reality holds bounded live state: ≤ N participants (users +
brains), one movement simulation, hearing-set routing. Load is
therefore predictable per reality: sockets, tick, relay
bandwidth (PCM 16000 s16le = 256 kbit/s per speaking
participant before per-listener fan-out — hearing sets and the
simultaneous-speaker cap, §7.4, bound the fan-out). A world
with more visitors than one reality holds simply runs more
realities (parallel copies), on the same or different Axon
hosts; friends are routed to the same reality by invite/party
code (issued via the API). A resident clone exists in exactly
one reality at a time (consistency rule — no clone in two
places); which reality holds it is tracked via API records
today, dedicated methods later; Brains and Axon enforce their
halves (§8.6).

Note the three different load problems, solved in three
different places: **AI load** (GPU/provider capacity) is
balanced by Brains' Cortex/cloud routing (§8.2); **clone-mind load** (per-clone
runtimes, arbitration) is balanced by Brains machines (§8.6);
**presence/movement/relay load** (participants, simulation
tick, nearby/hearing sets, sockets, voice fan-out) is balanced
by realities across Axon processes. No layer balances another's
load, and Axon — the layer every voice passes through — is the
cheapest to scale because it does the least per participant.

### 9.2 Placement

Because Axon is stateless, placement is simple: any Axon host
can run any session it can authenticate via the API. Two
workable models **[DECISION]**:

- **Client directed:** client asks the Yvonta API first, gets
  told which Axon host/reality to connect to, then presents
  credentials there. Best control; needs new API surface
  (placement/heartbeat endpoints do not exist yet, §5.4).
  Brains follows the same direction for its clones.
- **Any-Axon accepts:** client connects to any Axon (load
  balancer); that Axon authenticates and either runs it (new
  reality or local reality with capacity) or redirects to the
  host holding the reality. Simpler client; Axon needs a
  redirect message (§10) and hosts need to find each other.

Start with one process (§9.3 Phase A/B) and design placement
only when a second host is real. Load inputs when needed:
participants, speaking participants, relay bandwidth, CPU.
(Provider/Cortex latency is not an Axon load input — Axon
makes no AI calls.)

### 9.3 Growth path

1. **Phase A (now):** one Axon process, one persona, direct
   providers. Working slice — to be split (§15).
2. **Phase B:** Axon as voice relay: hello auth forwarding,
   realities, movement, rooms, spatial relay. Still one
   process, many sessions, then many realities (threads).
   Brains arrives on a local machine on top of Cortex, logging
   its clones in outbound.
3. **Phase C:** multiple Axon processes/machines; placement
   (§9.2); **multiple Brains machines** hosting clones in the
   same realities (§8.6). Capacity grows independently per
   layer. No data migration — Axon has no data.
4. **Phase D:** regional Axon placement near participants/
   Brains machines, clone migration between realities and
   between Brains machines, UDP voice if measurements demand
   it (§7.4).

Design rule for all phases: Axon hosts communicate with the
rest of the system only through the Yvonta API (auth/context)
and buspackage, so Phase C is deployment, not redesign.

### 9.4 Failure behavior

Covered in §5.6 and §8.6. Summary: API down at hello → no new
sessions, live sessions continue. Cortex/provider down →
brains' clones go quiet honestly, human voice relay
unaffected. Credits out → Brains winds its clone down (§8.4),
Axon uninvolved. Axon crash → everyone reconnects anywhere,
re-authenticates, presence re-assembles; conversation context
survives in Brains/API. Bye (type 6) or disconnect →
participant removed from nearby/hearing sets; a clone stays in
world only if its brain stays connected (resident, §8.6).

---

## 10. Protocol (buspackage, evolved)

Keep buspackage: shared with Aura, EgoLink and Brains, simple,
adequate. The type enum already exists in Aura; Axon adopts
the shared definitions instead of raw numbers. Decided types
(Dirk, 2026-12-12), semantics updated 2026-12-13 for the
voice-only Axon:

| Type | Name | Direction | Payload |
|---|---|---|---|
| 0 | `BUSPACKAGEMT_NONE` | — | — |
| 1 | `BUSPACKAGEMT_CHAT` | both | text — relayed to hearing set; subtitles/typed chat produced by brains/clients, never generated by Axon |
| 2 | `BUSPACKAGEMT_PCM` | both | PCM 16000 s16le mono chunk + speaker sub-header (speaker participant id, sequence, distance/gain info); relayed to hearing set with per-recipient gain |
| 3 | `BUSPACKAGEMT_ENDSTREAM` | both | end-of-speech marker — relayed to hearing set; turn-detection signal for brains/clients, no STT semantics in Axon |
| 4 | `BUSPACKAGEMT_MOVEMENT` | both | client/brain→server: `BUSPACKAGEMOVEINPUT` intent; server→participant: nearby `BUSPACKAGEMOVESTATE` list (§7.2) |
| 5 | `BUSPACKAGEMT_HELLO` | client/brain→server | `BUSPACKAGEHELLO`: `apikey[128] + userid[128]` |
| 6 | `BUSPACKAGEMT_BYE` | client/brain→server | **empty** |
| 7+ | welcome, participant state, world event, error, ping/pong, join/leave, redirect, recording indicator (§11) | mostly server→participant | JSON control payloads; exact numbers agreed with Aura/EgoLink/Brains in the step that adds them |

Rules:

- **Hello first:** first package from a participant must be
  hello (type 5) — user client or brain, same rule.
  `userid` is the login token (`char[128]`) identifying the
  end user — or the clone, when a brain connects — within
  the maintainer's app, scoped by `apitokenid`; a maintainer
  has no `userid` token. It is **not a session id**, not the
  numeric `users.id`, and not the numeric `userid`
  foreign-key columns elsewhere; no `sessionid`
  field is added to the struct, ever. Axon forwards
  `apikey + userid` to the Yvonta API for auth/context
  (§5.1) before any voice or movement is accepted. No hello,
  no session — and no dev-fallback exception anymore (§5.5).
  Aura's hello exists but is never sent today (ordering bug +
  empty credentials + `userid[128]` field rename, §2.2 —
  Aura-side fixes); EgoLink needs hello
  added; Brains implements hello from its first step.
- **Bye ends it:** type 6, empty payload, leave + free (§5.1
  step 6). Disconnect without bye is equivalent.
- **Axon adopts the shared definitions:** `BUSPACKAGEMT` enum,
  `BUSPACKAGEHELLO`, movement structs (§7.2) added to Axon's
  `buspackage.h` matching Aura byte-for-byte; dispatch by enum,
  no raw `1`/`2`/`3` in `app.c`.
- **Validate everything:** magic, version, `payloadlen ≤ 4096`,
  type known, hello payload exactly 256, bye payload exactly
  0, movement input finite and clamped to -1..1, PCM payload
  even length (s16 samples), chat text bounded/valid UTF-8.
  Reject and count violations; disconnect repeat offenders.
  Rate-limit voice/chat per participant (a participant cannot
  flood a hearing set).
- **Versioning:** `version` field actually set (today often 0);
  server accepts current and previous; hello negotiates.
- **Serial:** per-connection sequence for ordering/loss
  detection; movement updates are latest-wins (a dropped tick
  is replaced by the next, never retransmitted); voice chunks
  carry sequence in the sub-header so receivers can jitter-
  buffer/conceal (§7.4) and a future UDP transport needs no
  format change.
- **Addressing:** PCM/chat packages carry speaker participant
  id in a small fixed sub-header; gain is already applied per
  recipient by Axon (§7.3), so clients play as received and
  brains know who spoke and from how far. Today PCM is
  anonymous broadcast — that ends with hearing-set routing.
- **Backpressure:** per-session send ring (`packagering`
  exists); slow participant drops movement updates first, voice
  second (oldest first), never blocks the reality tick or the
  relay to others.
- **No CRUD, no AI over this protocol:** clone/world/`users`/
  credit management is app/Brains ↔ Yvonta API. Axon's
  protocol is live voice, text relay, movement and presence
  only. There is no package type that asks Axon to think.
- **Spelling is protocol:** `presona` on the API side,
  `userid`/`apikey` field names on the socket
  side — spelled exactly, renamed only in coordinated
  migrations (§14).

## 11. Security, privacy, safety (proposed)

Axon basic — and now AI-free — means most of this lives in the
Yvonta API (`yvonta-api-design.md` §10) and in Brains; Axon's
duties are narrow and strict:

**In Axon**

- **Forward, don't judge:** `apikey + userid` are validated
  by the API at hello (§5.1). Axon accepts no session without a
  successful resolve answer. Axon→API over HTTPS.
- **Credentials in RAM only:** `apikey` and `userid` held
  only for forwarding/re-validation; never on disk, never in
  logs (log ids and reason codes, not credentials — `E(...)`
  debug output included), freed at teardown/bye. Note EgoLink
  currently logs the session cookie client-side — must be off
  in release builds (`yvonta-api-design.md` §2.5); Axon must
  never start.
- **Movement cannot be faked:** participants send intent, Axon
  integrates position (§7.2); room membership derives from
  authoritative position, so audio isolation (§7.3) cannot be
  bypassed by a modified client *or a modified brain* — a
  clone hears only its hearing set. Nearby-only updates also
  mean a participant never receives positions outside its
  radius.
- **No content retention:** Axon relays voice/text and forgets.
  No recording, no transcription, no transcript, no content in
  logs or metrics — counts, latencies, reason codes only. This
  is now true by construction: there is no AI in Axon that
  could retain or process content.
- **TLS (wss)** in production — libwebsockets supports it;
  plain ws only on localhost/dev. Credentials in hello and
  human voice in relay make this mandatory, not optional.
  (EgoLink already uses `wss://`.) Brains→Axon likewise wss
  outside a private network.
- **Package validation + rate limits** at the socket gateway;
  per-participant voice/chat budgets enforced live (flood
  protection, §10). No credit/balance enforcement in Axon.
- **Hello brute-force protection:** `userid` is a bearer
  credential (`yvonta-api-design.md` §2.4) — for clones as for
  users — so failed hello attempts are **rate-limited with
  lockout, per connection and per Api-Token**, making guessing
  slow and visible. Axon forwards `apikey + userid` for
  validation and never logs either (above); if the API adopts
  the **short-lived session-token exchange**, Axon holds that
  per-connection token instead of re-presenting the long-lived
  userid, and it dies with the connection.
- **Enforce what hello gave you:** participant identity, world
  access, presence/audio rules. Axon adds no permissions of its
  own and grants none the API didn't.

**Privacy consequence of the split — who hears human voice**

Human voice relayed by Axon goes to the speaker's hearing set
and nowhere else. It reaches an AI **only if a clone brain is
in that hearing set** and processes what it receives (STT,
transcript write-back, memory). Two humans talking in a room
with no clone present: no AI hears them, nothing is
transcribed, no credits burn — by architecture, not by policy
toggle. That makes consent concrete and visible:

- **Recording/transcription by brains:** a brain that
  transcribes or remembers a conversation must be governed by
  consent recorded in the Yvonta API (world rules, clone owner
  settings, visitor consent) **[DECISION]** policy (§16).
  Brains enforces it; Axon cannot — it does not know what a
  brain does with audio it legitimately received.
- **Room indicator:** participants should be able to see when a
  clone in the room is listening/transcribing/remembering —
  e.g. clone state (listening, §7.2) plus a recording-indicator
  control package (type 7+, §10) set by the brain and relayed
  by Axon, rendered by clients. Proposal; exact shape
  **[DECISION]** with Aura/EgoLink. The honest limit: the
  indicator is only as truthful as the brain; the architecture
  guarantee is the hearing set itself (no brain in the room =
  no AI processing, full stop).

**In the Yvonta API / Brains (Axon depends on it)**

- **Auth:** the one `users` table (`type`
  maintainer/clone/user), Api-Token issue/revoke
  (`apitokens.userid` → maintainer), `sessionid` lifetime and
  invalidation, password hashing (clone rows have no
  password), and resolving `userid` within the
  maintainer's app. Axon never sees passwords. Api-Token in a shipped client is extractable — app
  identification + metering key, not a user secret;
  `userid` scopes the `users` row inside that app and is a
  bearer credential with a full security design
  (`yvonta-api-design.md` §2.4, §10): at least 128-bit random
  generated by the API at participant creation (never
  maintainer-chosen or derived from `users.id`/email/counter),
  only its hash stored server-side on the row as
  `userhash`, shown once, scoped strictly by
  `apitokenid` (unique (`apitokenid`, `userhash`); one
  login identity per row in v1),
  revocable/rotatable without losing the clone,
  `userexpiresat`/`userrevokedat`/`lastseenat` on the row, never logged anywhere (grep all codebases —
  Axon, Aura, EgoLink, Brains — for credential logging;
  EgoLink session logging off in release), TLS `wss`,
  constant-time hash compare, optional short-lived
  session-token exchange. **Must be in before outside
  maintainers** — issued userids cannot be taken back
  afterwards.
- **Authorization:** the clone row's `ownerid` controls the clone; stewards (family)
  with scoped rights; world owners moderate; who may start a
  brain for a clone (§8.1). Decided API-side; Axon enforces the
  hello result, Brains enforces embodiment rights.
- **Clone data sensitivity:** face GLB, voice, persona,
  memory records = biometric + intimate data. Record
  permissions default private, the API enforces ownership
  server-side on every clone/memory fetch, export/full delete
  for owners. Axon
  receives only identity + position + live voice, which limits
  exposure by design; Brains receives persona/memory only via
  Brains as clone rows (`users.type=clone`)/memory. Clone data leaves to the
  cloud from Brains; the consent flag stored in the API is
  enforced in Brains' routing (§8.2) — no consent, Cortex only.
- **Consent:** cloning yourself = your consent. Cloning another
  person (including deceased loved ones) needs a clear policy
  **[DECISION]** — who may create, who may steward, how
  disputes/removal work. The API must support takedown and
  stewardship; Brains must stop embodying a revoked clone, and
  Axon must honour mid-session revocation if the API signals it
  **[DECISION]** channel (refusal at next hello + brain
  shutdown is the simple v1; explicit push to Axon to drop the
  participant is the stronger form).
- **Children:** family-friendly worlds exist (Santa!);
  age-appropriate defaults and memory-retention rules are
  decided in the API, delivered as world rules, enforced by
  Brains (content) and Axon (access/presence) **[DECISION]**
  policy.
- **Provider keys:** held by **Brains only** — not Axon (none
  in any mode, no dev fallback, §5.5), not the Yvonta API.
  Brains config/secret store holds them, logs contain none,
  clients never receive any. A compromised Brains host is
  therefore the sensitive one; a compromised Axon/API host
  yields no provider keys.

---

## 12. Deployment & operations (proposed)

- **Docker / where things run:** Axon is one small image (like
  Womb) on a server reachable by participants. **Brains runs
  on a local machine on top of Cortex** (GPU machine, §8.6) —
  image or native install, **[DECISION]** with Brains — and
  needs **no inbound ports**: outbound WebSocket to Axon,
  outbound HTTPS to the Yvonta API and to Grok/ElevenLabs when
  spilling, localhost to Cortex. Multiple Brains machines each
  do the same into the same Axon reality. Full private stack
  compose (Yvonta API + Cortex + Axon + Brains + Womb) remains
  the all-on-one-machine dev/private option, so
  `docker compose up` gives a private clone server. Axon
  container needs no volume — stateless is a deployment
  feature. GPU belongs to Cortex on the Brains machine, not to
  Axon.
- **Config:** Axon env config is process concerns only: listen
  port, TLS certs, Yvonta API base URL, limits, log level.
  Provider/persona env vars are gone from Axon entirely (they
  were Brains concerns all along). Keep
  `PERSONASERVER_*` prefix or migrate to `AXON_*` with
  backwards compatibility **[DECISION]**. Validate at startup,
  fail loudly with the missing variable named (today's
  behavior — keep). Brains config (Axon address, API base URL,
  local Cortex endpoints, provider keys, clone provisioning,
  local GPU/CPU spill thresholds, limits) lives on the local
  Brains machine and is designed with Brains.
- **Build:** CMake as today; ASan as `-DAXON_ASAN=ON` option,
  off in release; `-Wall -Wextra` clean; version string in
  binary and welcome package. Dependencies stay: pthread,
  libwebsockets, libcurl, cjson — libcurl/cjson for auth
  forwarding only. No database, no provider SDKs, no AI
  libraries.
- **Observability:** structured logs via existing `log` module
  (levels, module tag, session/participant/reality ids — never
  credentials, never voice/text content), metrics counters
  (sessions, realities, participants, speaking participants,
  relay bandwidth, relay delay (§7.4), hello refusals by reason
  code), health endpoint. Relay latency is the product metric
  for Axon; answer latency is Brains' (§8.5).
- **Backups:** none for Axon (nothing stored). Backups, export
  and restore are Yvonta API concerns. Axon hosts are cattle:
  replace, don't repair. A Brains machine is a local GPU box:
  if it is off, its clones are absent (or adopted/spilled per
  placement decision, §8.6) and everything else keeps running;
  clone credentials provisioned from the API, not only stored
  locally (§8.1), so a replacement machine can take over.

---

## 13. Testing (proposed)

- **Unit (Axon):** parsers (`commons`), buspackage validation
  (hello exactly 256, bye exactly 0, movement clamping, PCM
  even length), hello parsing, movement integration (intent →
  acceleration → position, speed caps), nearby-set selection,
  hearing-set selection, room membership, distance gain,
  jitter/drop-late logic, auth-response parsing (including the
  double `code/message/data` convention).
- **Contract (Axon):** mock Yvonta API implementing the
  auth/context shapes — user resolve, world rules fetch,
  refusal cases, downtime → Axon behavior for every §5.6
  failure mode, without real credentials. Small mock, because
  Axon's API surface is now small. Debug via `E(...)` logs.
- **Integration (Axon):** headless participant simulator
  (Aura/EgoLink/Brains protocol) for hello/bye, movement intent
  → nearby updates, voice relay hearing sets, room audio
  isolation, distance gain, chat relay, end-of-speech relay,
  backpressure with a slow listener. Two simulators talking
  proves the relay with **no AI, no providers, no credits** —
  the core Axon test. A scripted fake brain (connects, listens,
  plays canned PCM, sends subtitles) proves the clone-as-
  participant path before real Brains exists.
- **Load (Axon):** simulated realities with N participants, M
  speaking; measure relay delay (§7.4 budget: tens of ms),
  fan-out bandwidth, tick cost, hello rate. TCP head-of-line
  behaviour on a lossy link measured here — that measurement
  decides the UDP question (§16), not opinion.
- **Brains testing (sketched, own document later):** mock
  providers (Cortex/Grok/ElevenLabs shapes, TTS returning
  **PCM 16000**) + mock API for clone-data fetch/`balance`/
  usage-metering report, refusal and insufficient-credits
  cases, cloud-consent routing tests (no consent = never
  spills) — while Cortex is offline; scripted conversations against a real Axon (fake
  human participant + real brain); arbitration tests (two
  brains, one floor); barge-in abort tests; answer-latency
  instrumentation (§8.5) checked against the under-~1 s
  target; golden conversations (fixed persona + scripted
  inputs → behaviour checks, not exact text: stays in
  character, respects world rules and budgets, winds down
  gracefully at zero balance).

---

## 14. Coding style contract (from Dirk's code)

New code must look like Dirk wrote it. Observed conventions in
Axon (and Aura). This contract governs Axon; if Brains is built
in C it inherits the same contract (§8.2, **[DECISION]** stack).

**Dirk's style rules (stated by Dirk, 2026-12-12 — the contract):**

- **Function names are CAPITALS:** `FILENAME_FUNCTIONNAME` — the
  only underscore is the one after the filename; the function
  part has no underscores. Example: `YVONTAAPI_CREATE`,
  `YVONTAAPI_SENDHELLO`, `REALITY_TICK`.
- **Each `.h`/`.c` file group simulates a class** (C has no
  classes): it has **one typedef struct** holding the properties
  of all functions in that file group, and the struct name is
  the filename in CAPITALS. Example: `yvontaapi.h/.c` →
  `YVONTAAPI`, `reality.h/.c` → `REALITY`. Protocol data structs
  in `buspackage.h` (`BUSPACKAGE`, `BUSPACKAGEHELLO`, movement
  structs) are the existing exception: wire format, not a class.
- **Headers use `#pragma once`**, not `#ifndef` include guards.
- **The properties variable is always lowercase `v`** (short for
  variables): member functions take `MODULE *v` as first
  parameter and use `v->...` throughout. Not `client`, not
  `config`, not `session` — `v`.
- Pure C11, one module per `.c/.h` pair, `MODULE_CREATE` /
  `MODULE_DESTROY` lifecycle.
- `BOOL` / `TRUE` / `FALSE` from `commons.h`; early returns on
  NULL/invalid.
- Constructor pattern: `malloc` → NULL check → `memset` 0 →
  init → return `v`; on failure free what was allocated and
  return NULL. Destructor NULL-safe.
- Callback-driven streaming where streams exist (in Axon: socket
  package callbacks; the token/sentence/audio-block callback
  shapes move with the AI modules to Brains).
- Function-pointer tables where a switch is needed (`llmmanager`
  pattern) — a style reference; provider switching itself lives
  in Brains now (§8.2).
- Configuration via `COMMONS_GETENVIROMENTOR(name, default)`;
  fail loudly.
- Logging/debug via the `E(...)` macro from `log.h` (`LOG_MSG`),
  not scattered `printf` (except `main`'s log callback itself).
- Includes grouped: system, then project. Blank line between
  statements is common in Dirk's hand-written files; braces on
  their own line in older files (`main.c`, `app.c` style),
  compact K&R in some newer provider files. **[DECISION]** pick
  one brace style for new code — recommendation: match the file
  you are editing; new files use the brace-on-own-line style of
  `main.c`/`clonemanager.c`.
- Comments: short, explaining *why*; Dutch comments exist and
  are fine.
- Small modules, no framework, dependencies only: pthread,
  libwebsockets, libcurl, cjson (libcurl/cjson for auth
  forwarding only, §6). No database, no provider SDKs, no AI
  libraries in Axon.

**Defects, not style — do not copy**

- Unchecked `payloadlen`/magic/version;
  `payload[payloadlen] = '\0'` without bounds check.
- Empty hardcoded credentials; broadcast-to-all where hearing-set
  addressing is needed.
- Provider keys/persona/AI pipeline in Axon in any mode; AI
  proxying or clone-data injection in the Yvonta API. AI lives
  in Brains, keys in Brains (§8).
- Typos that become API (`RECIEVE`, `GETENVIROMENTOR`,
  `verlocity`, `APPEARENCE` in Aura; `presona` in the Yvonta
  API): keep existing names for compatibility, spell
  new names correctly, rename old ones only in a dedicated step
  with all clients updated in the same step.
- ASan always on; old copies in tree (`ollama-old1.c`) — archive
  or delete in a cleanup step.
- Mixed `bool`/`BOOL` — new code uses `BOOL` at module
  boundaries.

Rule for AI-assisted code (learned the hard way): before writing
a module, read two existing modules end-to-end and mirror their
layout, blank lines, comment density, and function build-up.
Style mismatch is a defect.

---

## 15. Roadmap — steps Dirk approves one by one

Build order per Dirk: **Yvonta API first, then Axon (voice),
then Brains, then Womb, then Aura.** (Brains is inserted into
Dirk's earlier API/Axon/Womb/Aura order by the 2026-12-13
decision; the API likewise loses its AI/proxy role, so its
finishing work is user/session stuff only.) The API finishing
order lives in `yvonta-api-design.md` §9, to be read with the
2026-12-13 correction: `users` (maintainer/clone/user)/
sessions/userid → clone rows → worlds/rules
(`worldmembers.userid` any type) → credits buying/balance
(debit maintainer) +
usage-metering report endpoint for Brains → permissions/consent
(including cloud-consent flag) → Axon/Brains-facing resolve →
consistency → versioning; legacy `llm.php`/`tts.php`/STT are
retired as Brains takes over, not extended. No step starts
before Dirk approves it, existing code untouched except where
the step says so, server working after every step.

**Axon steps (voice only; after the API pieces they depend on):**

1. **Buspackage definitions + hello/bye + movement state**
   (proposed first Axon step). Axon adopts the shared
   definitions from Aura: `BUSPACKAGEMT` enum (hello 5,
   movement 4), adds `BUSPACKAGEHELLO`
   (`apikey[128] + userid[128]`) and **bye type 6, empty
   payload**; dispatch by enum instead of raw numbers; validate
   every package server-side (hello exactly 256, bye exactly 0,
   `payloadlen ≤ 4096`); set version/serial. Movement state per
   participant (position, direction, speed, acceleration,
   animation/state) with authoritative integration of client
   intent and nearby-only state replies (§7.2), debug via
   `E(...)`. Hello is parsed and logged; auth forwarding lands
   in step 2. Aura `SENDHELLO` ordering fix, `userid[128]`
   field rename + real credentials,
   EgoLink hello, in the same step where shapes change. Santa
   still works as today during this step — the AI pipeline is
   removed in step 5, when Brains can take over, not before.
2. **Auth forwarding + mock API.** `yvontaapi.c/.h` (Dirk's
   style, §14) for auth/context only: user resolve, world
   rules fetch, `apikey + userid` forwarding, double error
   convention, libcurl + cjson. Mock Yvonta API from EgoLink
   shapes for tests (§13). Hello auth wired in: refuse cleanly
   on bad apikey/unknown userid/no world access;
   **failed-hello rate limiting + lockout** per connection and
   per Api-Token (§11, userid security); bye leaves and
   frees. No balance check, no persona fetch — not Axon's job.
3. **Voice relay + rooms + spatial.** Hearing-set relay of PCM
   16000 (type 2), chat text (type 1) and end-of-speech
   (type 3); speaker sub-header; rooms from the compiled map (§7.3, §7.6;
   bounds-only fallback until a world publishes one) as hard
   audio isolation; volume
   by distance, gain per recipient in Axon; relay-latency
   instrumentation (`E(...)`, §7.4 tens-of-ms budget);
   backpressure. Two human clients talking in a room, inaudible
   next door, is the acceptance test — no AI involved.
4. **Realities + placement + maps.** One world, one reality
   first (world definition + rules + map geometry fetched from
   the API, compiled in `map.c`, pinned per reality — §7.6),
   then multiple realities,
   capacity, party routing, load reporting (new API surface if
   needed, §9.2), metrics. Still one process; then
   multi-process is deployment (§9.3).
5. **Cleanup: remove the AI modules.** `app.c` pipeline becomes
   session/reality/relay; `grokstt`/`grokllm`/`ollama`
   (+`ollama-old1.c`)/`elevenlabstts`/`chatterboxtts`/
   `llmmanager` and empty `yvontallm/stt/tts` placeholders move
   to Brains or retire; provider/persona env vars leave Axon
   config; ASan build option; README with build/run docs;
   protocol spelling migration only if coordinated with
   clients. Done when the Axon binary contains no AI, no
   provider keys, and no prompt — and Santa still speaks,
   because his brain connects from Brains.
6. **Scale-out (when needed).** Multi-process/regional Axon,
   Docker compose production profile, observability hardening,
   UDP voice transport if §13 measurements demand it (§7.4).

**Brains steps (sketched; own design document before building):**

1. **Brains design + skeleton.** Own document (stack **[DECISION]**,
   clones-per-process, credential provisioning, arbitration
   shape); one clone runtime connecting to Axon as a participant
   (hello/bye, movement intent, hearing-set audio in, canned
   PCM + subtitles out) — proves clone-as-participant against
   real Axon with no AI yet.
2. **Direct provider pipeline.** Cortex clients (Whisper/
   Chatterbox/Ollama) + Grok/ElevenLabs clients, provider keys
   in Brains only, routing Cortex-primary/backup-by-load with
   consent-flag enforcement and session stickiness; PCM 16000
   end to end; sentence-by-sentence TTS pipelining; barge-in
   abort; answer-latency instrumentation toward under ~1 s
   (§8.5). Legacy PHP `llm.php`/`tts.php`/STT retired as this
   lands. Mock providers while Cortex is offline (§13).
3. **Clone data + memory + metering.** Fetch persona/memory/
   voice from the API, prompt assembly in Brains, transcript
   write-back, memory extraction/recall selection, `balance`
   checks, usage-metering reports to the API, insufficient-
   credits wind-down (§8.4).
4. **Arbitration + autonomy + clone-to-clone.** Floor control
   between brains, autonomy levels from world rules,
   clone↔clone scheduling/budgets, group conversation,
   recording indicator (§11).
5. **Resident clones + scaling.** Multiple Brains machines
   hosting clones in the same reality, clone placement across
   machines (§8.6, §16), resident lifecycle (maintainer pays, §8.4),
   reconnect/restart behaviour, local-load spill thresholds,
   load tests.

Then **Womb** (wearables/API shape alignment with EgoLink's
POST forms, `yvonta-api-design.md` §4.5) and **Aura** (hello
auth, clonewomb in Dirk's style, idle/camera work) — each with
its own design/step approval. Removed from earlier roadmaps:
AI in Axon in any form (gateway calls, scheduler, transcript
write-back, credits handling, dev-fallback Santa), AI proxying
and clone-data injection in the Yvonta API, provider keys
anywhere except Brains, session-start contract and mock of an
invented API (real API instead), storage/auth/billing in Axon.

---

## 16. Open decisions for Dirk

Answered 2026-12-13 (Dirk) — removed: AI in Axon (none; Axon is
voice communication only, Brains is a separate project, §8);
AI in the Yvonta API (none; user stuff and sessions only, not a
proxy, no clone-data injection, no STT/LLM/TTS endpoints going
forward — legacy PHP endpoints move to Brains); provider routing
and keys (Brains, direct to Cortex/Grok/ElevenLabs, keys in
Brains only); prompt/clone-data assembly (Brains fetches from
API, assembles in Brains); credits (buying/balance in API,
usage metering reported by Brains); STT partials in Axon,
credits UX in Axon, dev-fallback Santa AI in Axon, transcript
convention in Axon, conversation scheduler in Axon — all gone
from Axon, rehomed in Brains where still relevant (§8).
Answered 2026-12-12 — removed: hello payload shape
(`apikey[128] + userid[128]`, no `sessionid` field;
`userid` = login token for a user/clone `users` row within
the maintainer's app, not the numeric `users.id` or a
numeric `userid` foreign key, §5.1, §10); one `users` table with `type`
maintainer/clone/user, credits debit the maintainer
(top revision); bye (type 6, empty payload); **PCM 16000
everywhere** (§5.3); protocol type numbers 0–6 (Aura enum +
bye, §10); coding style rules (§14); movement authority (Axon
integrates intent, nearby-only replies, §7.2); room audio
isolation (hard boundary, §7.3); session-start contract
(doesn't exist, resolve from API, §5.1).

Still open:

1. User resolve: what API method takes `apikey + userid`
   and returns `id`/`type`/`name`/`world`? (API finishing
   work, §5.1; mock implements the shape meanwhile.)
   `userid` security is designed (§11,
   `yvonta-api-design.md` §2.4) — remaining: expiry length
   (`userexpiresat`), who may revoke, short-lived
   session-token exchange in v1 or later, and multiple app
   identities per `users` row later (v1: one login
   identity per row)? Same questions for clone userids
   held by Brains (§8.1).
2. Movement numbers: tick rate (proposal 10 Hz), nearby radius
   (proposal 30 m), hearing radius (proposal 20 m), speed caps
   per state, attenuation curve (§7.2, §7.3) — tune with
   Aura/EgoLink. Presence visibility across rooms:
   see-but-not-hear (proposal) or rooms hide presence too
   (§7.3)? Map decisions are listed in datamodel §8 item 8
   (one map per world, walkable polygons, editor role, service
   token, binary format, hot-reload notify packet).
   Do brains receive gained audio or pre-gain audio for STT
   (§7.3)? Position persistence across Axon restart (§5.6)?
3. **Voice transport: UDP vs WebSocket/TCP** (§7.4) — v1
   WebSocket for everything (proposal); UDP for voice only if
   lossy-network measurements (§13) show TCP head-of-line
   stalls hurting. Decide with numbers.
4. **Jitter buffer size** (§7.4): none in Axon (receivers
   buffer), or small per-speaker 20–60 ms? Voice chunk size
   (proposal 20–60 ms PCM per package)?
5. **Mixing vs separate streams** (§7.4): separate per-speaker
   streams (proposal) vs mixing in Axon; simultaneous-speaker
   cap per listener?
6. **Clone placement across Brains machines /
   clones-per-process** (§8.6): Brains on a local machine on
   top of Cortex is decided; open is which clones run on which
   machine (manual / API-recorded home / least-loaded claims /
   shard by world/reality), machine-off behaviour (absent /
   adopt / cloud spill), many clones per Brains process
   (proposal, bounded) vs process per clone, local GPU/CPU
   spill thresholds to Grok/ElevenLabs. Brains stack: C reusing
   moved modules + §14 style, or other?
7. **Speaking arbitration** (§8.3): Brains-internal shared state
   vs per-reality coordinator inside Brains; floor rules,
   clone↔clone budgets, autonomy default (`responsive` or
   `social`)?
8. **Brain auth / resident clones** (§8.1, §8.4, §8.6):
   who may start a brain for a clone, how credentials are
   provisioned/rotated, which maintainer a resident clone's
   usage debits (the maintainer pays, §8.4), who starts a reality with
   residents but no visitors, duplicate-hello refusal?
9. Usage-metering report shape Brains → API (§8.4):
   plain check + report-after (datamodel §3.7), units per
   provider, queueing
   during API outage, insufficient-credits UX (clone line,
   client error, or both)?
10. Placement model (§9.2): client directed by API, or any-Axon
    accepts and may redirect? Only when a second host is real.
11. Consent/stewardship policy (API records it, Brains enforces
    routing/recording): who may create/steward/delete a clone
    of another person, including after death? Cloud-consent
    default? Recording/transcription consent + room indicator
    shape (§11)? Mid-session revocation channel (§11)?
12. Children in worlds: memory retention and content defaults
    (decided in API, delivered as rules, enforced by Brains)?
13. Env prefix: keep `PERSONASERVER_*` or migrate to `AXON_*`?
    Brace style for new files (recommendation in §14)? Voice
    relay module name (§6)?
14. JSON control payloads for types 7+ (welcome, participant/
    clone state, recording indicator, error, …) — agree
    together with Aura, EgoLink and Brains (§10).
15. First world to build after Santa: family home, village,
    memorial garden?

Credits pricing/payment, canonical API host and other API-side
decisions live in `yvonta-api-design.md` §12 — not duplicated
here. Brains-internal decisions get their own list in the
Brains design document (§15).

---

## 17. Summary

Axon today proves a real-time voice conversation with a persona
over buspackage. The 2026-12-13 design splits that slice at its
natural seams into three honest parts. **Axon is a server for
voice communication only — no AI in Axon.** Users and clones
log in to Axon to communicate: hello (type 5)
`apikey + userid` — `userid` the login token for a
user/clone `users` row within the maintainer's app (a
maintainer has none), not a session id or the numeric
`users.id`, no `sessionid` field added — forwarded to the Yvonta API for auth/context, bye
(type 6, empty) to leave, movement intent (type 4) integrated
authoritatively (position, direction, speed, acceleration,
animation/state) with nearby-only replies, rooms as hard audio
isolation (maps designed §7.6, JSON geometry in the API),
and PCM 16000
voice + chat text relayed between participants in the same
reality/room/hearing set at spatial volume by distance, gain
per recipient, within a tens-of-milliseconds relay budget
(jitter buffer, packet-loss and UDP-vs-WebSocket, mixing-vs-
streams decisions in §7.4/§16). Chat type 1 is text relay —
subtitles from brains/clients, never generated by Axon. Axon
makes no STT/LLM/TTS calls, holds no provider keys, assembles
no prompts, handles no clone data/memory/transcripts, meters
no credits; `libcurl`/`cjson` serve auth forwarding only, and
the existing AI modules (`grokstt`, `grokllm`, `ollama`,
`elevenlabstts`, `chatterboxtts`, `llmmanager`, `yvonta*`
placeholders, `app.c`'s pipeline) move to Brains or retire,
`app.c` becoming session/reality/relay. **The Yvonta API also
has no AI** — only user stuff and sessions: one `users`
table (`type` maintainer/clone/user; clone rows hold
`ownerid`/persona/voice/avatar/consent, no password),
Api-Tokens (`apitokens.userid` → maintainer, who pays),
userid issuance/resolve (returns `id`/`type`/`name`/
`world`), sessions, worlds/rules, credits buying/balance,
permissions/consent; it is not an AI proxy, injects no clone
data, and its PHP `llm.php`/`tts.php`/STT endpoints are legacy,
moving to Brains. **Brains, a separate project, is where all AI
lives:** clone brains connect to Axon as participants (own
Api-Token + userid per clone) and directly to
Cortex (primary) / Grok / ElevenLabs (backup) with provider
keys held by Brains only; Brains fetches clone data from the
API and assembles prompts itself, enforces the cloud-consent
flag in its routing (clone data leaves to the cloud from
Brains), reports usage metering to the API, and owns listening,
speaking arbitration/floor control, clone-to-clone scheduling,
autonomy, barge-in, movement intent for clones, transcript
write-back, and the under-~1 s answer-latency design with
sentence-by-sentence TTS pipelining. Brains runs on top of
Cortex on a local machine (co-located for low AI latency),
logs in to Axon over outbound WebSocket as clone
participant(s) with no inbound ports, calls the Yvonta API
over outbound HTTPS for clone data/credits metering, spills
to Grok/ElevenLabs when local GPU/CPU load requires, and
scales by multiple Brains machines each hosting clones in the
same Axon reality (clone placement across machines is an open
decision, §16). Consequences: Axon is
smaller and simpler with a smaller security surface — no
provider keys, clone data, prompts or transcripts in Axon (or
provider keys in the API) — credits are not in Axon, and human
voice never leaves Axon toward any AI unless a clone brain in
the hearing set processes it, with recording/transcription
consent and a room indicator to make that visible (§11).
`userid` security, movement/rooms/spatial design, PCM
16000, hello/bye and Dirk's style contract (§14) stand as
designed. Build order: **Yvonta API, Axon (voice), Brains,
Womb, Aura** — Brains inserted into the earlier
API/Axon/Womb/Aura order; Axon steps: buspackage +
hello/bye + movement, auth forwarding + mock API, voice relay
+ rooms + spatial, realities/placement, cleanup removing the
AI modules; Brains steps sketched in §15. Pure C, small
modules, Dirk's style, approved steps.
