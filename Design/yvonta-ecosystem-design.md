# Yvonta Ecosystem — Design Document

**Status:** Design for review — Dirk reads, fine-tunes, and approves
step by step before building. Nothing in this document authorizes a
build step by itself.
**Date:** 2026-12-13; revised 2026-12-14

> **Revision note — 2026-12-14 (Dirk's speech amendment, supersedes
> the 2026-12-13 text where they differ).** Only human users need
> audio; clones communicate by text. Axon therefore gains **shared
> speech conversion** — STT and TTS — on top of presence, rooms and
> spatial relay. That is not general AI: LLM, persona, memory and
> autonomy stay in Brains. Human speech is transcribed once, per
> speaker, before any mixing, only when a clone, subtitles or a
> transcript require it — never once per clone. Clone replies stay
> text inside the system and Axon synthesises each clone utterance
> once, per voice, only when a human is in the hearing set; with no
> human listening, clone-to-clone talk is text only and no TTS runs.
> Brains no longer runs Whisper/Chatterbox for normal conversations
> and does not send PCM normally; it sits near Cortex mainly for
> Ollama LLM latency. Axon owns the speech responsibility, whether
> implemented as a module in the Axon process or by Axon calling a
> shared Cortex speech service — that choice is open (§16).
**Scope:** How all Yvonta projects fit together: Yvonta API, Axon,
Brains, Cortex, Womb, Birth, Aura, EgoLink, Afterlife, and the
persona-cloning product, plus the external AI and payment providers
they use.

**Companion documents** (this document is the map; they are the
territory):

- `yvonta-api-design.md` — the Yvonta API as it really exists,
  reverse-engineered from the EgoLink client, and its finishing work.
- `yvonta-api-datamodel.md` — the MariaDB data model for the planned
  standalone C rebuild of the Yvonta API (12 tables).
- `axon-design.md` — Axon as a voice-communication server, and
  Brains as the separate AI project (§8 there).
- `axon-decisions.md` — open Axon/Brains decisions sorted by when
  they block.

Where this document and a companion document disagree on detail,
the companion document wins for its own project. Where older text
anywhere disagrees with the fixed architecture in §2 below, §2 wins.

**How to read the labels:**

- **Fixed** — decided by Dirk, most recently on 2026-12-14. Not
  reopened here.
- **Proven** — seen in code, a client, or a public repository.
  Appendix A separates proven from inferred, repository by
  repository.
- **Design** — proposed here or in a companion document; not built
  yet.
- **[DECISION]** — Dirk still has to choose. Collected in §16.

---

## 1. Purpose

Yvonta lets a person be cloned — face and body, voice, personality,
memories — and lets that clone talk: with its owner, with other
people, and with other clones, including in shared 3D worlds where
clones live and users visit. The same stack is also a platform:
outside developers build apps (Unity first, via EgoLink) on the
Yvonta API, Axon, and Brains, and pay for AI usage in credits.

Two products run on one stack:

1. **Clone app (persona cloning).** A user creates a clone of
   themselves or, with consent, of a loved one: a photo becomes a
   body (Womb), a voice sample becomes a voice, persona text and
   memories become a personality. The user then talks with the
   clone, one to one, by voice, seeing the clone's avatar move and
   lip-sync in a client (Aura or EgoLink/Unity).
2. **Afterlife worlds.** Clones live in 3D worlds with their own
   rules — a family home, a village, a memorial garden. Clones
   talk to other clones and to visiting users. Each world runs as
   one or more live *realities* so server load can be balanced.
   Afterlife is the worlds product on top of the same stack; it is
   not a separate stack.

The ecosystem exists because no single program should do all of
this. Identity, money, and stored personal data want a careful
registry. Live voice and presence want a thin, fast relay that
stores nothing. Thinking wants GPUs and provider connections that
can fail, spill to the cloud, and be restarted without touching
the room. Making a body from a photo wants Blender. Rendering
wants a game client. The design therefore splits the system at
those seams and keeps each part as basic as its job allows:

> **The Yvonta API is the registry. Axon is the room and the air
> in it — and the shared ears and voice box of the room: it alone
> converts speech to text and text to speech, once per utterance.
> Brains are the minds in the room, working in text. Womb makes
> the body. Clients (Aura, EgoLink) are the eyes and ears of the
> humans.**

A clone in a world is, to Axon, almost indistinguishable in kind
from a human user: a participant with a position and movement
intent. The one difference is the medium: a human participant
carries a voice stream (PCM), a clone participant carries text.
That symmetry is the point of the split. Axon needs no clone
*thinking* logic at all, and a clone needs no privileged
channel — its brain logs in like anyone else.

---

## 2. Fixed architecture (Dirk, 2026-12-13; speech amendment 2026-12-14)

These decisions are settled and shape everything below.

### 2.1 Axon is voice communication plus shared speech conversion

Axon is the realtime voice-communication server. Users and clones
log in to Axon to communicate with each other. Axon also owns the
room's **shared speech conversion (STT/TTS)** — a communication
service, not general AI. **There is no thinking in Axon**: no LLM,
no prompt assembly, no persona, no memory, no autonomy, no clone
data beyond the participant context needed to speak (see below),
and no speaking decisions — Brains decides what a clone says;
Axon only converts it, once, if a human needs to hear it.

Axon does exactly this:

- accepts a participant connection and its hello (buspackage
  type **5**, `apikey + userid`), forwards the pair to the Yvonta
  API for user resolve, and admits or refuses the participant.
  For a clone participant the resolve result also carries
  `voiceid` / `voicesampleref` from the API participant context,
  so Axon can synthesise that clone's voice — voice context goes
  to Axon, persona and memories do not;
- ends a session on bye (type **6**, empty payload) or disconnect;
- maintains **authoritative presence and movement** per reality:
  position, direction, speed, acceleration, and
  animation/player-or-clone state, integrated from movement
  intent (type **4**) — clients and brains send intent
  ("go left 1, top 1"), never positions;
- replies with **nearby-only** participant state, never the whole
  world;
- relays voice (**PCM 16000**, type 2) between human participants
  directly, chat text (type 1), and end-of-speech markers
  (type 3) to each speaker's hearing set. Human-to-human PCM is
  relayed as audio with **no STT** unless a clone in the hearing
  set, subtitles, or a transcript requires the text;
- **shared STT:** when text is required, transcribes each human
  speaker **separately, before any mixing, once per utterance and
  hearing context — never once per clone**. Partial text streams
  where useful; the final text is what triggers Brains. The text
  is delivered as type 1 to the clones (and as subtitles /
  transcript text where required);
- **shared TTS:** clone replies arrive from Brains as text,
  sentence by sentence. Axon synthesises **once per clone
  utterance and voice**, then applies room/distance volume **per
  human listener** on relay. If **no human is in the hearing set,
  no TTS runs at all**: clone-to-clone communication stays text;
- enforces **rooms as hard audio isolation** — no audio in or out
  of a room except through designed door leakage — and
  **spatial volume**: gain by distance, applied per recipient;
- hosts each world as one or more **realities** (live instances),
  which are the load-balancing unit;
- reports speech metering to the API: **STT once per utterance,
  TTS once per utterance and voice — never per listener**. The
  maintainer pays (§8.5).

Axon owns the speech API/responsibility; the implementation is
open **[DECISION, §16]**: a speech module inside the Axon process,
or Axon calling a shared Cortex speech service (Whisper /
Chatterbox or equivalents). Either way no other component runs
speech conversion for normal Axon conversations.

Axon stores nothing of value. If it crashes, participants
reconnect, re-present `apikey + userid`, and presence is
re-assembled from the Yvonta API. The worst loss is audio in
flight and current positions.

 The Yvonta API is user stuff and sessions only

**There is no AI in the Yvonta API either.** It is not an AI
proxy: no Cortex/Grok/ElevenLabs calls, no clone-data injection
into AI requests, no STT/LLM/TTS endpoints going forward. The
existing PHP `llm.php` / `tts.php` / STT / voice-cloning
endpoints are legacy (Appendix B): LLM work moves to Brains,
and speech conversion for Axon conversations moves to Axon's
shared speech responsibility (§2.1).

The Yvonta API owns everything that must be stored, owned,
authorized, or paid for:

- **one `users` table** with `type` = `maintainer` / `clone` /
  `user` (see §5): the maintainer is the developer/app holding
  the api key and the paying customer; a clone row holds owner,
  persona, voice, avatar reference, and consent, and has no
  password; a user row is an app end user;
- Api-Tokens, `userid` login-token issuance and resolve, login
  sessions (`sessionid`);
- clone records, world/rules records, world membership, and map
  geometry (`mapversions`, one JSON document per version);
- memory and transcript records (stored here, produced by
  Brains);
- credits: buying, balance, ledger, and debiting AI usage that
  Brains reports;
- permissions and consent flags (stored here, enforced by
  Brains where routing is concerned).

**No remote storage.** The generic category/data-item store
(`getcats` / `putdata` / `getdata`, GLBs as Base64 blobs) that
today's EgoLink client still calls is removed from the design.
Clone, world, memory, and transcript data are proper API
records. Avatar GLB files are served by Womb or a separate
file-storage service; the API stores only the reference.

The API is planned as a **standalone app in C on MariaDB**,
replacing PHP, with the 12-table model in
`yvonta-api-datamodel.md`. **Field and table names are all
lowercase, no underscores, no camelCase** (`apitokens`,
`userid`, `balancecredits`, `mapversions`), including JSON keys
inside geometry and rules documents.

### 2.3 Brains is where the thinking lives — in text

Brains is a separate project. Each clone has a brain: a runtime
that **logs in to Axon as a participant**, exactly like a user,
with the clone's own `apikey + userid`. It receives what Axon
delivers to it **as text** — transcribed human speech (type 1)
and other clones' text — decides when its clone speaks, and
returns the clone's reply **as text (type 1), sentence by
sentence**. Brains does not run Whisper/Chatterbox for normal
conversations and does not send PCM normally; speech conversion
is Axon's shared job (§2.1).

Brains owns all thinking:

- LLM calls, made **directly** to **Cortex** (Dirk's self-hosted
  Ollama stack) as primary, with **Grok as backup depending on
  local load**. For Axon conversations, Brains' providers are
  **LLM only**; Axon's speech providers are separate (§9.3);
- provider routing and the **LLM provider keys, held by Brains
  only** — not Axon (except Axon's own speech-provider keys, held
  by the speech implementation), not the Yvonta API, not clients;
- fetching clone data and memories from the Yvonta API and
  **assembling the prompt in Brains** (persona + memories +
  relationship notes + context variables + live text history);
- turn-taking, speaking arbitration/floor control,
  clone-to-clone scheduling, autonomy, barge-in handling (Axon
  stops the clone's TTS and notifies Brains when a human speaks
  over it), movement intent for clones, and the under-~1-second
  answer-latency design (streaming LLM, sentence-by-sentence text
  to Axon so TTS pipelining can start on the first sentence);
- transcript and memory write-back to the Yvonta API (the
  transcript text it works from is the text Axon delivered);
- checking the maintainer's credit balance before spending and
  **reporting its LLM usage metering to the API** afterwards, so
  the API can debit the maintainer. Axon likewise reports speech
  usage (§8.5).

**Brains runs on top of Cortex on a local machine**, co-located
with Cortex now mainly for **Ollama LLM latency**. All its
connections are outbound: WebSocket to Axon as clone
participant(s), HTTPS to the Yvonta API, local calls to Cortex,
HTTPS to Grok when spilling. **No inbound ports** — it can sit
behind NAT on a home GPU machine. Multiple Brains machines can
each host clones and log into the same Axon reality; that is how
clone capacity scales.

Clone data leaves to cloud providers **from Brains** (LLM) or
**from Axon's speech implementation** (speech), so the
`consentcloud` / `ownhardwareonly` flags stored in the Yvonta API
apply to cloud LLM **and to any cloud speech processing**, and are
enforced in both routings: no consent means local only, however
loaded. The local default stays simple.

 Bodies, clients, and products

- **Womb** creates the body: from a face photo plus
  gender/age/weight macros, a rigged GLB avatar with viseme and
  blink morph targets, plus wearables (hair, clothing, shoes,
  glasses) as separate fitted GLBs. FastAPI + headless Blender +
  MPFB2. Womb (or a file-storage service) serves the files; the
  Yvonta API stores the reference on the `users` row. Axon never
  needs the GLB. Brains never renders.
- **Birth** is a JavaScript web character creator: a concept and
  test client for Womb (upload photo, generate avatar, swap
  wearables). It proves the Womb API from a browser; it is not
  the product client.
- **Aura** is the pure-C raylib client for Linux and Android:
  renders the world and avatars, captures microphone audio,
  estimates vowels for lip-sync, and talks to Axon over
  WebSockets (buspackage).
- **EgoLink** is the C# Unity client/SDK: accounts, persona
  lookup, avatar generation, and the Axon socket for Unity apps.
  Its protocol spelling **`presona`** is load-bearing and stays
  exact everywhere until a coordinated migration renames it.
- **Afterlife** is the worlds product (Unity project today):
  worlds where clones live and talk to clones and visiting
  users, built on worlds/realities (Axon), resident brains
  (Brains), and world/map records (Yvonta API).

### 2.5 Consequences worth stating once

- **Human-to-human voice needs zero AI and zero conversion.**
  Two users in a reality need no brain, no provider, and no
  credits; their PCM is relayed directly, with no STT unless a
  clone, subtitles, or a transcript requires the text.
- **Human voice reaches a clone only as Axon's shared text.**
  If no brain can hear you — no clone present, different room,
  out of range — no STT, transcript, or memory write-back
  happens. That is architecture, not a policy toggle.
- **Shared conversion is the efficiency gain.** Under the old
  split every clone's brain would have transcribed the same human
  utterance and synthesised its own audio: with N clones in a
  hearing set, the same speech work ran N times. Now STT runs
  once per human utterance and TTS once per clone utterance,
  however many clones listen or humans hear it — qualitatively,
  conversation cost no longer multiplies by the number of clones
  present.
- **Each layer scales and fails separately.** Relay and speech
  load scale with Axon (and its speech implementation); clone-mind
  load scales with Brains machines; LLM load scales with
  Cortex/cloud routing; stored data scales with MariaDB. An
  outage in one layer degrades only its own concern (§13).
- **Security surface shrinks per part.** Axon holds no long-term
  secrets beyond its speech-provider keys and no user data at
  rest — only the `voiceid` / `voicesampleref` it needs to speak
  for a clone. The API holds no provider keys. Brains holds LLM
  provider keys and assembled prompts, on a machine with no
  inbound ports.

---

## 3. Components

| Component | What it is | Where it runs | Owns | Never does |
|---|---|---|---|---|
| **Yvonta API** | Registry: user stuff and sessions, no AI | Server; PHP today, planned standalone C app + MariaDB | `users` (maintainer/clone/user), Api-Tokens, `userid` issuance/resolve, sessions, clone/world/map records, memories, transcripts, credits buying/balance/ledger, consent flags | AI calls or proxying, prompt assembly, audio handling, provider keys, generic remote storage, GLB blobs |
| **Axon** | Realtime voice-communication server + shared speech conversion | Server process(es); one process hosting many realities first | Live realities, authoritative movement/presence, rooms, hearing sets, PCM 16000 + text relay, spatial gain, hello auth forwarding, shared STT/TTS (once per utterance, §2.1) and speech metering reports | LLM/thinking of any kind, storage, accounts, persona/memory data, LLM provider keys |
| **Brains** | All thinking (LLM); one brain runtime per live clone, working in text | Local machine on top of Cortex; outbound-only; several machines possible | LLM calls, LLM provider routing + keys, prompt assembly, arbitration/autonomy, clone movement intent, memory extraction, LLM usage metering reports | Speech conversion for normal conversations, sending PCM normally, rendering, storing the record of truth, inbound serving, deciding identity or balance (it asks the API) |
| **Cortex** | Self-hosted AI stack: Whisper STT, Chatterbox TTS, Ollama LLM | GPU machine; Ollama co-located with Brains, speech services callable by Axon | Local inference: LLM for Brains; Whisper/Chatterbox speech for Axon if the shared-service implementation is chosen (§16) | Identity, credits, presence, prompt policy (Brains decides what to ask; Axon decides what to convert) |
| **Grok / ElevenLabs** | Cloud backup: Grok for LLM (via Brains), ElevenLabs / equivalents for speech (via Axon) | Provider cloud | Overflow inference when local load requires it and `consentcloud` allows | Receiving data of no-cloud clones (`ownhardwareonly`); holding Yvonta identity or credits |
| **Womb** | Photo-to-avatar generator | Server/container; FastAPI + headless Blender + MPFB2 | Avatar generation, wearable fitting, GLB files and their cache, avatar ids | Identity, persona, voice, presence, credits (it may be metered by report) |
| **Birth** | JS web character creator | Browser, talking to Womb | Concept/test UX for avatar creation and wearable swapping | Being the product client; owning avatar records (reference goes to the API) |
| **Aura** | Pure-C raylib client, Linux/Android | User's device | Rendering, microphone/speaker, vowel lip-sync from received PCM, movement intent, hello/bye | AI and speech conversion (no local transcription/subtitle generation), provider keys, authoritative position, storing other people's data |
| **EgoLink** | C# Unity client/SDK | Inside Unity apps (maintainer's app) | Unity-side accounts/persona/avatar calls, Axon socket, SDK surface for developers | AI going forward (legacy direct AI calls retire), provider keys in shipped builds |
| **Afterlife** | Worlds product | Unity client + world content, on the shared stack | World scenes/content, resident-clone product rules as data | Its own identity/AI/voice stack — it uses API + Axon + Brains |
| **Persona cloning** | Clone product app | Unity app, on the shared stack | Clone creation/talk UX for end users | Its own backend — it uses EgoLink/API/Axon/Brains/Womb |
| **Documentation vault** | Obsidian vision/design notes | GitHub repository | Historical intent | Being API truth — where it conflicts with EgoLink or §2, it loses |
| **Payment provider** | Credit purchases (Mollie or Stripe) **[DECISION]** | Provider cloud, hosted checkout + webhook | Taking money, invoices/VAT tooling | Crediting balance on client say-so — only the verified webhook credits |
| **MariaDB** | API database | With the Yvonta API | The 12 tables; ledger truth for credits | Seeing raw credentials (hashes only), holding GLB blobs or provider keys |

Two naming notes. First, **maintainer** is not a role flag: it is
a `users.type` value, the developer/app itself. A person who both
develops and plays has a maintainer row and a separate user row.
Second, **participant** means whoever is present in a reality —
a user through a client, or a clone through its brain. Axon
treats them the same.

---

## 4. Diagram

```text
  HUMAN SIDE                              CLONE SIDE
  ----------------                        ----------------
  Aura (C/raylib)                         Brains (thinking, text only)
  EgoLink (Unity C#)                      local machine, on Cortex
  Afterlife / persona-cloning apps        outbound only, no inbound
        |                                       |          |
        | hello type 5: apikey + userid         | hello    | LLM calls only
        | movement intent type 4                | type 5   | (LLM keys in Brains)
        | mic PCM 16000 type 2                  | text     v
        | subtitles/clone text type 1           | type 1  Ollama (Cortex)
        | bye type 6                            |          Grok (cloud LLM backup)
        v                                       v
  +------------------------------------------------------------------+
  | AXON  voice communication + shared speech conversion             |
  |  realities: authoritative movement, presence, rooms = hard       |
  |  audio isolation, hearing sets, spatial gain, nearby updates     |
  |  human PCM -> human: direct relay, no STT unless text required   |
  |  human PCM -> clone: STT once per speaker/utterance -> text      |
  |  clone text -> human: TTS once per utterance/voice -> PCM,       |
  |    gain per listener; no human in hearing set -> no TTS          |
  |  clone text -> clone: text only                                  |
  |  speech implementation [DECISION]: module in Axon, or Axon       |
  |    calling shared Cortex speech service (Whisper/Chatterbox)     |
  |  only other outbound call: forward apikey + userid at hello      |
  +----------------------------+-------------------------------------+
                               | HTTPS: user resolve (incl. voiceid /
                               | voicesampleref for clones), world/map
                               v
  +------------------------------------------------------------------+
  | YVONTA API  user stuff and sessions -- no AI, no remote storage  |
  |  users (maintainer/clone/user) - Api-Tokens - userid - sessions  |
  |  clone/world/map records - memories - transcripts - consent      |
  |  credits: buy / balance / ledger / debit on reported usage       |
  |    (LLM reported by Brains, speech reported by Axon)             |
  |  planned: standalone C app + MariaDB, 12 tables                  |
  +------^---------------------^----------------------^--------------+
         |                     |                      |
         | clone data,         | avatar reference     | buy credits
         | balance check,      | (GLB itself at Womb) | (webhook credits)
         | usage reports,      |                      |
         | memory/transcript   |                Payment provider
         | write-back          |                Mollie/Stripe [DECISION]
      Brains + Axon (speech)   |
         |                     |
         +----> cloud backup, only with cloud consent: Grok LLM via
         |      Brains; cloud speech via Axon's speech routing
         |
  WOMB (photo -> GLB avatar + wearables) <--- Birth (JS test client)
         ^  generate / fit; clients load GLBs themselves
         |
  Aura / EgoLink render the body; Axon and Brains never need it
```

Reading the diagram: human voice flows human → Axon → hearing
set (directly, as PCM, between humans), and nowhere else.
Human speech reaches clones only as Axon's once-per-utterance
STT text; clone replies flow brain → Axon as text and become
voice only in Axon's once-per-utterance TTS, only for human
listeners. Thinking flows brain → Ollama/Grok and back into Axon
as text. Records flow between Brains / Axon (speech metering) /
apps and the Yvonta API. Bodies flow from Womb to clients. Money
flows maintainer → payment provider → API balance → debit on
reported usage (LLM from Brains, speech from Axon). No arrow runs
from the API to an AI provider, and no arrow runs into a Brains
machine.

---

## 5. Core concepts

- **Maintainer** — a `users` row, `type=maintainer`: the
  developer or app holding the api key (`apitokens.userid`
  points at this row; that `userid` is a numeric foreign key,
  see §6). The maintainer is the paying customer: AI usage
  debits the maintainer's `balancecredits`, whoever the end
  user is. A maintainer has no `userid` login token; it is the
  app, not a participant.
- **User** — a `users` row, `type=user`: an app end user. Logs
  in to the API with email/password (`sessionid`), and logs in
  to Axon with a `userid` login token.
- **Clone** — a `users` row, `type=clone`: a digital person.
  Holds `ownerid`, persona/role text, voice reference, avatar
  reference, consent flags, resident/home-world fields; no
  email, no password. It also has a `userid` login token, so
  its brain logs in to Axon as the clone itself. A clone exists
  independent of any world; it visits or lives in worlds.
- **Brain** — one clone's live mind in Brains. Connects to Axon
  as that clone, receives speech as text, decides, replies in
  text, moves the clone by intent. Axon does not need to know a
  participant is a brain beyond display/state purposes and the
  text (not PCM) medium; the protocol is identical.
- **World** — a place with rules, defined as records in the
  Yvonta API: owner, members, rules JSON (hearing/nearby radii,
  autonomy, conversation, memory policy), render asset
  reference, and one map. *World = definition (API).*
- **Map** — a world's presence/audio geometry: bounds, floors,
  rooms, walls/obstacles, doors, zones, spawns; meters, 2.5D.
  Stored as versioned canonical JSON in `mapversions`; Axon
  loads and compiles it. The map is not the render asset.
- **Reality** — one running instance of a world inside an Axon
  process: live participants (users and brains), authoritative
  movement, rooms, hearing sets. A popular world runs several
  realities, possibly on several Axon hosts. A private
  one-to-one conversation is a small private reality.
  *Reality = running copy (Axon), minds = Brains.*
- **Session (Axon)** — one participant connection attached to a
  reality, opened by hello and closed by bye or disconnect.
  Not to confuse with the API login session (`sessionid`).
- **Resident clone** — a clone whose brain stays connected in a
  world with no owner or visitor present: the afterlife vision.
  To Axon it is just a participant who never says bye. Who
  starts it, who pays, and what it does when alone are Brains /
  product policy (§16).
- **Credits** — prepaid AI usage, bought by the maintainer,
  held as `balancecredits` on the maintainer row with an
  append-only `creditledger` as the truth. Presence and human
  voice relay cost no credits; only reported work debits — LLM
  work reported by Brains, and speech conversion reported by
  Axon (STT once per utterance, TTS once per utterance and
  voice, never per listener or per clone).

---

## 6. Identity and authentication

There are three Yvonta credentials, used on different surfaces.
Do not conflate them. Provider keys and avatar ids are separate
again.

| Credential | What it identifies | Presented where | Stored as |
|---|---|---|---|
| **Api-Token** (`apikey` in the hello) | The maintainer/app | `Api-Token` header on API calls; `apikey[128]` in the Axon hello; held by apps and by Brains | SHA-256 hash in `apitokens.tokenhash`; shown once |
| **`sessionid`** | A logged-in maintainer/user | Cookie/header on app/API calls after `login`/`register` | SHA-256 hash in `sessions.sessionhash` |
| **`userid` login token** | One participant (user or clone row) **within one maintainer's app** | `userid[128]` in the Axon hello; Brains-facing API auth with the Api-Token | SHA-256 hash in `users.userhash`, scoped by `users.apitokenid` |
| Provider keys | Brains to its LLM providers; Axon's speech implementation to its speech providers | Brains → LLM provider; Axon speech → speech provider | Each side's own config/secret store only |
| Womb avatar id (`X-Avatar-Id`) | A generated body at Womb | Womb wearable/file requests; reference on the `users` row | `users.wombavatarid` / `avatarurl` |

### 6.1 The `userid` token versus numeric ids

This is the easiest place in the whole design to confuse
yourself, so it is stated plainly:

- The **`userid` login token** is a bearer credential
  (`char[128]` in the hello packet) identifying the end user —
  or the clone, when a brain connects — within the maintainer's
  app. It is issued per `user` row and per `clone` row. A
  maintainer has none.
- It is **not** the numeric `users.id`.
- It is **not** the numeric `userid` foreign-key columns
  elsewhere (`apitokens.userid`, `worldmembers.userid`,
  `creditledger.userid`, …), which hold a `users.id`.
- It is **not** a session id. The hello struct carries
  `apikey[128] + userid[128]` and nothing else; no `sessionid`
  field is added, ever. Aura's hello field is still named
  `creatureid[128]` in code today; renaming it to `userid[128]`
  is a client change still to make.

User resolve is the lookup Axon triggers at hello: the API
hashes the presented `apikey` to find the Api-Token, then finds
the `users` row by (`apitokenid`, hash of presented `userid`),
checks type is `user` or `clone`, status, expiry, and
revocation, and returns `id` / `type` / `name` / `world` (plus
map version/hash for a world entry). For a clone it also returns
`voiceid` / `voicesampleref` — the voice context Axon needs for
TTS. Persona text and memories are **not** in the resolve result;
Brains fetches those itself. The same token value under
two Api-Tokens means two different rows; resolve always scopes
by token first. One login identity per row in v1
**[DECISION: multiple app identities per row later]**.

### 6.2 Credential rules

- `userid` tokens are at least 128 bits of randomness, generated
  by the API, never maintainer-chosen, never derived from id,
  email, or counter; hashed at rest; shown once; revocable and
  rotatable without losing the user or clone (revoking a
  clone's token disconnects its brain, not its record); expiry
  and `lastseenat` on the row; **never logged anywhere** — log
  the numeric `users.id` instead. Failed hellos are
  rate-limited with lockout, per connection and per Api-Token.
  This must be in place **before outside maintainers**, because
  issued tokens cannot be taken back afterwards.
- An Api-Token in a shipped client is extractable: it is app
  identification and a metering key, not a user secret. The
  `sessionid` and the `userid` token are the real per-person
  credentials. EgoLink currently logs session data client-side;
  that must be off in release builds, and a codebase-wide grep
  for credential logging is a finishing step.
- Axon forwards credentials and never judges them: no session
  without a successful resolve, credentials in RAM only for
  forwarding/re-validation, never on disk, never in logs, freed
  at bye/teardown. TLS everywhere (`wss`/`https`).
- Brains proves it may embody a clone by presenting that
  clone's `userid` token — no shared Brains service key that
  can impersonate every clone. Who may start a brain for a
  clone, and how Brains obtains/rotates clone credentials
  without a human pasting them, is **[DECISION]**.
- Speech-provider keys live with Axon's speech implementation
  (in-process module config, or the shared Cortex speech
  service), never in Brains, clients, or the API. LLM provider
  keys live in Brains only.
- Optional hardening: exchange `apikey + userid` once at hello
  for a short-lived per-connection session token, so the
  long-lived token never travels again during the session
  **[DECISION: in v1 or later]**.
- Clone data is biometric and intimate (face, voice, persona,
  memory). Record permissions default private; the API enforces
  ownership server-side on every clone/memory fetch; owners get
  export and full delete. Avatar file URLs must not be
  guessable public links to someone's face
  **[DECISION: signed/authorized vs public-but-unguessable]**.

---

## 7. Who stores what

| Data | Stored where | Written by | Read by | Notes |
|---|---|---|---|---|
| Maintainers, users, clones (`users`) | Yvonta API / MariaDB | Apps/dashboard via API; clone rows by owner/maintainer | API itself; Brains (clone row); Axon only via resolve result | One table, `type` says which; login-identity and clone fields on the row |
| Api-Tokens, sessions | Yvonta API / MariaDB (`apitokens`, `sessions`) | API at issue/login | API at auth | Hashes only, shown once |
| Persona/role text, personavars, voice/avatar references, consent, stewards | Clone row in `users` | Owner/maintainer via API | Brains (fetch + assemble); `presona` compatibility fetch | API returns raw; Brains renders/assembles |
| Memories | Yvonta API (`memories`, `cloneid` = clone `users.id`) | Brains (extraction + append) | Brains (recall for prompt) | Retention/expiry enforced API-side |
| Transcripts | Yvonta API (`transcripts`) | Brains, batched + at bye | Owner/steward per policy; Brains for history | Axon writes none |
| Worlds, members, rules | Yvonta API (`worlds`, `worldmembers`) | World owner/editors via API | Axon (presence/audio subset), Brains (behaviour subset), clients | One definition, two readers |
| Map geometry | Yvonta API (`mapversions`, JSON per version) | Owner/editor draft → publish | Axon (load + compile, pinned per reality), Brains/clients under membership | Immutable once published; hash = ETag/cache key |
| Credits balance + ledger | Yvonta API (`users.balancecredits` cache, `creditledger` truth) | Payment webhook (credit), usage report (debit) | Maintainer dashboard, Brains balance check | Append-only ledger; integer credits |
| Purchases, usage reports | Yvonta API (`purchases`, `usagereports`) | Webhook; Brains reports | Maintainer, Dirk (cost insight) | Usage report idempotent per request id |
| Audit / failed logins | Yvonta API (`log`) | API | Dirk/maintainer | Never credential values |
| Avatar GLBs + wearables | Womb (or file-storage service) | Womb generation/fitting | Clients (Aura/EgoLink/Birth) | API holds only `wombavatarid`, `avatarurl`, selected wearable names |
| Voice samples / cloned voices | Cortex / speech-service side, referenced from clone row | Voice-cloning flow (speech side) | Axon, via `voiceid` + `voicesampleref` in the participant context at resolve, for TTS | Samples not in MariaDB; voice context goes to Axon, persona/memories do not |
| Provider keys | LLM keys on the Brains machine; speech keys with Axon's speech implementation | Dirk/operator config | Brains (LLM); Axon speech implementation (speech) | Never the API, clients, or logs |
| Clone credentials (`apikey + userid` per clone) | Brains machine, with brain config | Provisioned via API **[DECISION: how]** | Brains at hello + API calls | Revocable per clone |
| Live presence, movement, rooms, hearing sets | Axon RAM only, per reality | Axon integration of intent | Participants as nearby updates | Gone on restart; positions reset to spawn **[DECISION: persistence]** |
| Live conversation history window | Brains RAM per clone (text) | Brains, from text Axon delivered | Brains prompt assembly | Durable form is transcripts/memories in API |
| Compiled map | Axon RAM (cache by geometry hash) | Axon `map` module at reality start | Axon tick | Optional on-disk cache; source is API JSON |
| Render scenes/assets | Clients / world content (`renderassetref`) | World authors | Aura/EgoLink/Afterlife | Axon never sees render geometry |
| Photos uploaded for avatar creation | Womb processing; retention **[DECISION]** | User via Birth/app | Womb pipeline | Personal data; consent and deletion policy apply |

---

## 8. Data flows

Each flow names the actors in order. "API" is the Yvonta API.
Steps marked design are not built yet; Appendix A and the
companion documents say what exists today.

### 8.1 Create a maintainer, a user, and a clone

1. A developer registers: the app calls the API (`register`
   with email, password, name, gender, birthdate — proven shape
   from EgoLink). The API creates a `users` row and a session,
   and returns the numeric id, email, `sessionid`, `role`
   (the wire name for `type`), and name. Design: whether
   registration creates a `maintainer` or a `user` row, and how
   a maintainer is approved, is API finishing work
   **[DECISION: self-service maintainer signup or manual]**.
2. The maintainer creates an Api-Token per app in the dashboard
   (design). The API stores only its hash in `apitokens`
   (`apitokens.userid` = the maintainer row), shows the token
   once, and the maintainer puts it in the app (EgoLink) and,
   for resident clones, in Brains' configuration.
3. An end user registers/logs in the same way (`type=user`,
   `sessionid` for app calls). When the user first needs to
   enter Axon, the API issues the user's `userid` login token
   under the maintainer's Api-Token: random value shown once,
   hash + `apitokenid` scope stored on the user row. The app
   stores the token on the user's device.
4. The user (or maintainer) creates a clone (design: clone
   create/edit/list; today only the `presona` fetch is proven):
   the API inserts a `users` row with `type=clone`, `ownerid`
   set, name, persona/role text, personavars, consent flags,
   and no password. Voice and avatar references are bound in
   flows 8.2 and the voice-cloning step on the speech side (Axon/Cortex speech, §9.3).
5. The API issues the clone's own `userid` login token under
   the same Api-Token, so a brain can log in to Axon as the
   clone. The token is provisioned to the Brains machine that
   will host the clone **[DECISION: provisioning/rotation
   mechanism]** and stored there with the brain configuration —
   never shipped in a client build.
6. Optionally the clone is made a member of a world
   (`worldmembers`, any `users.type`), given a home world
   (`worldid` on the clone row), and marked resident.

Result: one maintainer who pays, one user who plays, one clone
who can be embodied — three rows in one table, two login
tokens, one api key. Revoking either token, or disabling a
row, cuts that participant off without deleting anyone.

### 8.2 Create an avatar (Womb, via Birth or an app)

1. The user opens Birth (browser test client) or the product
   app's character creator and uploads a face photo, choosing
   gender/age/weight macros and, later, wearables.
2. The client calls Womb: generate avatar from photo + macros
   (proven endpoint shape: `POST /v1/avatar/generate`). Womb
   runs headless Blender/MPFB2: the photo shapes the face and
   provides its texture (except hair), and Womb returns the
   body GLB plus an avatar id in the `X-Avatar-Id` header. The
   body is rigged, with viseme morph targets for talking and
   blink morphs.
3. The client requests wearables for that avatar id — hair,
   clothing, shoes, glasses as separate fitted GLBs on the same
   skeleton (clothing fitting is proven in the public Womb
   README; the full wearable set is the local design). Womb
   fits on first request and caches; swapping a wearable later
   loads only that GLB.
4. Birth shows the result in the browser so the user can judge
   likeness and outfit. In the product flow, the app then
   stores the reference — `wombavatarid`, `avatarurl`, selected
   wearable names — on the clone (or user) row via the API.
   The GLB itself stays at Womb/file service; the API never
   stores the blob, and nothing travels Base64 through records
   anymore.
5. From then on, any client that must show this clone fetches
   the body + wearables from Womb/file service and renders
   them. Axon and Brains never load the GLB. Avatar generation
   may be metered as a credit stage reported to the API
   **[DECISION: price or free under quota]**.

Consent note: the photo is personal data, and cloning another
person needs that person's consent or a steward (§14). Photo
retention at Womb after generation is **[DECISION]**.

### 8.3 Talk to a clone, one to one

Actors: user in Aura/EgoLink, one clone brain in Brains, Axon
(with its speech implementation), the API, Cortex (Ollama for
Brains; Whisper/Chatterbox if Axon uses the shared speech
service) or cloud backup.

1. **Brain joins.** Brains starts the clone's runtime: it
   fetches the clone row and selected memories from the API
   (Api-Token + clone `userid`; `presona` today, dedicated
   clone/memory endpoints by design), reads the consent flags,
   checks the maintainer's balance, and assembles the persona
   context in Brains. It connects to Axon and sends hello
   type 5 with the clone's `apikey + userid`. Axon forwards the
   pair to the API for user resolve, gets `id`/`type=clone`/
   `name`/`world` plus the clone's `voiceid`/`voicesampleref`
   for TTS, places the clone in a private reality, and sends
   welcome (participant id, spawn, world info).
2. **User joins.** The client connects and sends hello type 5
   with the user's `apikey + userid`. Axon resolves via the API
   (`type=user`), joins the same private reality, and both
   participants receive nearby state: each sees the other.
   The client loads the clone's GLB + wearables from Womb and
   renders it; the brain needs no body.
3. **User speaks.** The client streams microphone PCM 16000
   (type 2) to Axon. Axon validates, finds the hearing set —
   here just the clone — and, because a clone is in it, runs
   shared STT on this speaker's stream, separately and before
   any mixing, once for this utterance. Partial text may stream
   where useful; the end-of-speech marker (type 3) and the
   final text close the utterance. Movement intent (type 4)
   from either side is integrated authoritatively and answered
   with nearby state. (Were the hearing set humans only, the
   same PCM would simply be relayed, with no STT at all.)
4. **Brain listens and decides.** Brains receives the final
   text (type 1) — it never receives the user's PCM in a normal
   conversation. It decides whether and how to respond, and sets
   the clone's listening/thinking state through Axon so the user
   sees responsiveness before the voice starts.
5. **Brain thinks.** Brains assembles the prompt itself:
   persona + selected memories + relationship notes + context
   variables (location, room, conversation partner, nearby
   participants, datetime) + live text history window. It streams
   the LLM from Ollama in Cortex, or Grok on spill. No prompt
   or clone data passes through the API or Axon; if it goes to
   the cloud, it leaves from Brains under the consent flag.
6. **Clone speaks — as text, then Axon voices it.** Brains
   streams its reply text sentence by sentence (type 1). Axon
   synthesises **once for this utterance and voice**
   (Chatterbox locally, or a cloud speech provider on spill and
   with consent), streaming PCM 16000 to the user's client with
   distance gain applied per listener; the same type 1 text is
   the subtitle the client shows. The client plays the PCM and
   lip-syncs the avatar from the audio (vowel estimation). The
   clone starts speaking while it is still thinking; the target
   is under ~1 second from the user stopping to the clone
   starting.
7. **Barge-in.** If the user speaks over the clone, Aura keeps
   sending PCM and its end-of-speech marker; **Axon stops the
   clone's TTS** for that utterance and **notifies Brains**,
   which truncates the turn. Only work actually done is metered.
8. **Metering and memory.** Speech usage is reported by Axon
   (STT once for the utterance, TTS once for the utterance and
   voice — §8.5); LLM usage is reported by Brains. Brains
   appends transcript batches and extracted memories to the API
   during the session and at the end (§8.7) — from the text it
   received and sent, not from audio.
9. **Leave.** User and/or brain send bye type 6 (empty
   payload) or disconnect. Axon removes the participant,
   nearby gets a leave update, credentials and live state are
   freed. Nothing is flushed from Axon; the conversation
   survives in Brains/API records, so the clone can pick up
   where it left off next time.

If the balance check fails before spending, no new AI work
starts: the clone goes quiet, says a short pre-rendered line,
or leaves, per policy **[DECISION]**. Human conversation through
Axon is unaffected. A zero balance never refuses a hello.

 A clone in a world, with users and other clones

Actors: several users (clients), several clone brains (possibly
on several Brains machines), one Axon reality, the API.

1. **World exists as records.** The world owner has created the
   world in the API: rules, members (users and clones alike),
   render asset reference, and a published map (§8.6).
   Resident clones have this world as home; visiting clones
   and users are members or guests per rules.
2. **Reality starts.** When the first participant for the world
   hellos, Axon resolves them via the API, receives world id +
   map version + geometry hash, loads/compiles the map (or
   reuses the cached compile by hash), pins that version for
   the reality, and spawns the participant. A world with more
   visitors than one reality holds runs more realities in
   parallel; friends are routed together by invite/party code
   issued via the API **[DECISION: placement model, §12]**.
3. **Brains join as residents or on demand.** Each clone's
   brain hellos with its own `apikey + userid` and is placed
   like any participant. A resident clone exists in exactly one
   reality at a time; a duplicate hello for a participant
   already present is refused **[DECISION: exact rule]**.
   Brains on different machines host clones in the same
   reality without Axon or the API caring which machine.
4. **Presence and movement.** Everyone sends movement intent
   (type 4); Axon integrates position/direction/speed/
   acceleration against the compiled map (bounds, walls,
   personal space), recomputes room membership from the
   authoritative position, and sends each participant only
   their nearby set. Brains use the same nearby set to know
   who walked up, who left, and who is around their clone;
   brains plan where a clone goes (walk to a visitor, wander,
   sit), Axon decides how fast it gets there.
5. **Hearing is physical.** A human speaker's PCM 16000 goes
   only to listeners in the same room (or both outdoors) within
   the hearing radius, gain by distance. Across a hard room
   wall: silence, however close. Through an open door: attenuated
   leak from the door point. Entering or leaving a hearing set
   mid-sentence simply starts or stops the relay for that
   listener. Where the hearing set is humans only, that is the
   whole story: direct PCM relay, no STT.
6. **Clones converse in text.** Where a hearing set contains
   clones, Axon runs its shared STT once per human speaker and
   utterance and delivers the final text to every clone in the
   set — the conversion is not repeated per clone. A brain
   "hears" exactly the text a participant at its clone's
   position is entitled to — no eavesdropping on the next room.
   Brains arbitrate the floor between clones (one speaker per
   group, cooldowns, chatter budgets, autonomy level from world
   rules: `silent`, `responsive`, `social`, `resident`), so
   clones do not all speak at once, loop forever, or burn
   credits chattering to an empty room. Humans coordinate
   socially. Axon contributes the physics, the conversion, and
   relayed speaking/listening/thinking state; if two clones
   talk over each other, that is a Brains bug, fixable without
   touching the relay.
7. **Clone speech becomes voice only for humans.** A clone's
   reply text reaches other clones as text. Axon synthesises it
   **once per utterance and voice** only if at least one human
   is in the hearing set, then relays the PCM at each human
   listener's distance volume. Visitors therefore hear
   clone-to-clone talk at distance volume like any conversation,
   and can walk up and join it — at which point the brains'
   arbitration and addressing (name mention, proximity) include
   the visitor. With no human in the set, no TTS runs and the
   exchange costs text/LLM work only. What a brain remembers is
   governed by consent (§14); a visible listening/recording
   indicator is relayed by Axon and rendered by clients
   **[DECISION: shape]**.
8. **Leaving and staying.** Visitors bye and are gone.
   Resident brains stay connected, sleep/wander/chatter within
   budget when the reality is empty, and reconnect with fresh
   hellos after a Brains or Axon restart. Idle presence costs
   no AI credits; spending happens only when speech is actually
   converted (Axon) or a clone actually thinks (Brains), debited
   to its maintainer (§8.5) — never silently to a visitor.

### 8.5 Credits: buy → balance → Brains usage → debit

1. **Buy.** The maintainer, logged in to the dashboard, chooses
   a credit pack and pays through hosted checkout (Mollie or
   Stripe **[DECISION]**). The API records a `purchases` row as
   pending and credits **nothing** on the client's say-so.
2. **Webhook credits.** The provider's verified webhook marks
   the purchase paid; in one transaction the API appends a
   `creditledger` purchase row and raises the maintainer's
   `balancecredits`. A replayed webhook finds the same
   purchase row and credits nothing twice. Invoice/VAT data
   stays with the purchase.
3. **Check before spending.** Before provider spend, the
   spender checks the maintainer's balance via the API (plain
   balance read; no reservations in the simplified model):
   Brains before LLM work, Axon before speech conversion for a
   clone conversation. The token presented determines whose
   balance it is — normally the maintainer/world owner who
   deployed the clone.
4. **Spend where the work lives.** LLM work runs in Brains
   against Cortex or cloud; STT/TTS run in Axon's speech
   implementation against local Whisper/Chatterbox or cloud
   speech. The API sees none of this traffic; Axon presence and
   human-to-human relay are never metered.
5. **Report after.** Each spender reports its own actual usage
   per billable operation: Brains for LLM, Axon for speech —
   idempotency request id, clone id, stage, route
   (local/cloud), raw units (audio seconds, tokens, characters),
   timestamps — no prompt, transcript, or audio content. Speech
   units are counted **once per utterance (STT) and once per
   utterance and voice (TTS), never per listener and never per
   clone in the hearing set**. The API prices it, inserts a
   `usagereports` row, debits `balancecredits`, and appends the
   ledger debit, in one transaction. A retry after an outage hits the unique
   request id and debits nothing; late reports debit on
   arrival and may take the balance negative, which the next
   balance check then stops. A failed provider request is not
   reported and never debits.
6. **Low balance.** Warning thresholds in the dashboard, then
   the pre-spend check fails and Brains winds the clone down
   gracefully (in-flight turn finishes; no mid-sentence
   cutoff). The maintainer sees usage split per app, stage,
   clone, and day from the ledger — also Dirk's cost insight
   per provider route.

Trust boundary, stated honestly: the API cannot see provider
traffic, so it debits what Brains and Axon report. That is
acceptable while those machines are trusted; the report endpoint
is still a billing surface (strict auth, unit sanity caps, anomaly
logging). If outside developers ever run their own Brains
machines, under-reporting becomes a **[DECISION]** (signed
reports, spot checks, or Brains only on trusted machines).
Credit unit, pack pricing, expiry, and free test credits are
**[DECISION]**; pricing must cover worst-case cloud-backup
cost, not just Cortex cost.

### 8.6 Map publish → Axon reality

1. **Edit draft.** The world owner or an `editor` member edits
   the world's map (bounds, floors, rooms, walls, doors,
   zones, spawns) in an editor client. Saving writes the draft
   geometry JSON to the API with optimistic locking
   (`draftrevision`; a stale editor gets a conflict and
   reloads). The API validates structure, canonicalizes the
   JSON (sorted keys, fixed number formatting), and hashes it.
   Every map write goes to `log`.
2. **Publish.** Publishing runs full validation — closed
   polygons, rooms/spawns inside bounds, spawns walkable, door
   references exist, size/count limits — with errors returned
   as a path/code/message list the editor can point at. The
   draft becomes a new immutable published version in
   `mapversions`; a fresh draft opens from it. Rollback makes
   an older published version active again. REST versus
   JSON-RPC for map editing is **[DECISION]** (recommendation:
   REST; geometry documents are resources with ETags).
3. **Running realities are not mutated.** Publishing never
   changes a reality already running; it keeps its pinned
   version. New realities load the new version. Two realities
   of one world may briefly run different versions — stated,
   acceptable, visible in logs. Forced hot reload is an
   audited owner action: compile off-tick, swap between ticks,
   recompute membership/hearing sets, clamp anyone now inside
   a wall to the nearest spawn, notify participants
   **[DECISION: packet shape]**.
4. **Reality loads the map.** User resolve returns world id,
   map version, and geometry hash. Axon checks its compiled-map
   cache by hash; on a miss it fetches the geometry JSON from
   the API (service Api-Token **[DECISION]**, ETag revalidation),
   verifies the hash, and compiles it in its `map` module to
   flat arrays plus a spatial grid. Per tick, movement queries
   only nearby grid candidates for room/zone/collision.
5. **Brains and clients fetch the same geometry** from the API
   under world membership — Brains for movement intent and
   room awareness, clients for room names, spawns, and the
   render asset reference. The welcome message carries map
   version/hash so a client can verify it renders the same
   world Axon simulates **[DECISION: welcome shape]**. Axon
   does not serve map geometry to participants in v1.
6. **Fallback.** A world without a published map, the API
   unreachable at reality start with no cached map, or a map
   that fails validation/hash: the reality runs bounds-only
   (world-rules bounds, no rooms, no collision, hearing by
   distance) and logs loudly. A bad map degrades a world; it
   never crashes Axon and never blocks voice between
   participants already in.

### 8.7 Memory write and recall

1. **During conversation**, the brain knows what was said: it
   received the hearing-set speech as Axon's STT text and sent
   its replies as text. It appends transcript batches to the API
   (clone, speaker, world, room key, text, time) under the
   consent/retention policy — only what policy allows, only for
   conversations the brain could actually hear.
2. **Extraction is Brains work.** After a conversation (or
   periodically), Brains uses its AI to extract what is worth
   remembering — facts, events, preferences, relationship
   notes, summaries, with importance and provenance (which
   conversation, about which user) — and appends memory records
   to the API. The API stores records; it extracts nothing.
3. **Recall is Brains work too.** When a clone next talks,
   Brains fetches selected memories for the clone from the API
   (importance/recency ordered, bounded) and assembles them
   into the prompt with persona and context variables.
   Selection intelligence — what this conversation partner,
   place, and moment call for — lives in Brains; the API
   enforces who may read them and returns records.
4. **Retention and rights.** Memories and transcripts carry
   expiry; a nightly job deletes expired rows. Who can read a
   clone's memories of a user, export/delete rights, and
   retention defaults (stricter for children) are API policy
   **[DECISION]**, enforced server-side on the records.
   Deleting a clone deletes or anonymizes its memories and
   transcripts per that policy; revoking its token stops its
   brain immediately without touching the records.

---

## 9. Interface contracts (summary)

Detail lives in the companion documents; this is the contract
surface between components, so each can be built against mocks
of the others.

### 9.1 Participant ↔ Axon (buspackage)

Packed binary frames, 16-byte header + up to 4096-byte payload,
shared by Aura, EgoLink, Axon, and Brains. Decided types:

| Type | Name | Direction | Payload |
|---|---|---|---|
| 0 | none | — | — |
| 1 | chat | both | Text, relayed to hearing set: clone reply text from Brains, typed chat from clients, and Axon's STT text (to clones; as subtitles where required) |
| 2 | PCM | both | PCM 16000 s16le mono chunk + speaker sub-header; human speech and Axon TTS output only — clones/Brains do not send PCM normally; relayed with per-recipient gain |
| 3 | end-of-stream | both | End-of-speech marker, relayed to hearing set; turn signal for brains |
| 4 | movement | both | Intent in; nearby state list out |
| 5 | hello | participant → Axon | `apikey[128] + userid[128]`; first package, always |
| 6 | bye | participant → Axon | Empty |
| 7+ | welcome, state, error, join/leave, recording indicator, redirect | mostly Axon → participant | JSON control payloads **[DECISION: exact set/numbers]** |

Rules: hello first, no session without successful resolve;
validate everything (magic, version, payload length, exact
hello/bye sizes, clamped movement intent, even PCM length,
bounded UTF-8 chat); rate-limit per participant; movement
updates latest-wins; slow listeners drop movement first, then
voice, never blocking the reality. No CRUD and no thinking over
this protocol: there is no package type that asks Axon to think,
and no new package type is invented for speech conversion — STT
text rides type 1 and TTS audio rides type 2, inside the flows
above.

### 9.2 Apps / Brains / Axon ↔ Yvonta API

- **JSON-RPC 2.0 over HTTPS**, `Api-Token` header, is the API
  going forward (proven envelope from EgoLink, including the
  double `code/message/data` convention — new methods follow
  it or shipped clients break). Proven methods: `register`,
  `login`, `logout`, `isloggedin`, `balance`, `userstats`,
  `presona`. Legacy remote-storage methods retire.
- **Axon-facing surface is minimal**: user resolve
  (`apikey + userid` → `id`/`type`/`name`/`world` + map
  version/hash, plus `voiceid`/`voicesampleref` for a clone) and
  world/map fetch, a balance check before metered speech work,
  and Axon's idempotent speech usage report. Nothing else. No
  persona, no memories, no transcripts cross this boundary.
- **Brains-facing surface**: clone-row fetch, memory
  recall/append, transcript append, balance check, idempotent
  usage report, consent read. Authenticated by Api-Token +
  clone `userid`, outbound from local Brains machines; the API
  never calls into Brains and never depends on its source IP.
- **Maintainer surface**: dashboard for tokens, credits,
  usage, invoices; clone/world/map management for owners and
  editors. Map geometry read/write as in §8.6.
- **Legacy form endpoints** (`llm.php`, `tts.php`, STT, voice
  cloning) exist today and retire as Brains (LLM) and Axon's
  shared speech conversion take over; avatar
  form endpoints align with Womb's own API or retire in favour
  of it **[DECISION: PHP proxy in front of Womb, or Womb
  directly]**.

### 9.3 Brains ↔ LLM providers, and Axon ↔ speech providers

Two separate provider contracts — do not merge them:

- **Brains ↔ LLM providers (LLM only, for Axon conversations).**
  Direct calls only. Cortex primary (Ollama LLM), Grok backup by
  local load, consent permitting, with session stickiness.
  Streaming LLM tokens in, reply text out sentence by sentence.
  LLM provider keys in Brains only; a maintainer's Api-Token and
  a clone's `userid` token are never forwarded to a provider.
- **Axon ↔ speech providers (STT/TTS only).** Axon owns this
  contract. Implementation open **[DECISION]**: a speech module
  in the Axon process, or Axon calling a shared Cortex speech
  service (Whisper STT, Chatterbox TTS/voice cloning, or
  equivalents), with cloud speech as backup by load and only
  where `consentcloud` allows (`ownhardwareonly` stays local).
  PCM 16000 at both edges; partial STT results stream where
  useful and the final text triggers Brains; TTS streams per
  sentence so the first sentence can sound while later ones
  synthesise. Speech provider keys live with the speech
  implementation only. Voice cloning itself remains a speech-side
  flow; the resulting `voiceid` / `voicesampleref` reaches Axon
  through the API participant context (§6.1).

 Clients ↔ Womb

Generate (photo + macros → GLB + avatar id), then wearable
GLBs by avatar id + wearable name, catalogue of available
wearables, fitted on first request and cached. Clients load
body + wearables together on one skeleton and swap wearables
without reloading the body. Birth is the browser proof of this
contract; Aura's wearable loading follows the same shapes.
Authorization for Womb calls (who may generate/fetch whose
avatar) is **[DECISION]** with the avatar-URL question in §6.2.

---

## 10. Build order and dependencies

Dirk's order is **Yvonta API, Axon, Womb, Aura**. The
2026-12-13 split inserts **Brains between Axon and Womb**:
Axon must be able to carry a conversation (including its shared
speech conversion) before a brain joins one in text, and
Womb/Aura then build on a working voice + brain path.
**Birth** and **Afterlife** are placed where they logically
belong and marked as insertions. No step starts before Dirk
approves it, existing code stays untouched except where the
step says so, and the system works after every step.

| # | Step | Depends on | Unblocks | Notes |
|---|---|---|---|---|
| 1 | **Yvonta API** finishing: `users`/sessions/tokens, clone rows, userid issuance/resolve + security, worlds/maps, credits buying + usage-report debit (LLM from Brains, speech from Axon), consent; then C + MariaDB rebuild beside PHP | Decisions in `yvonta-api-design.md` §12; secrets out of server code before any repo sharing | Everything: Axon hello, Brains clone data/metering, maintainer credits | Dirk's order, first. Legacy AI/storage endpoints retire as replacements land, not before |
| 2 | **Axon** (voice + shared speech conversion): buspackage definitions + hello/bye + movement state; auth forwarding + mock API; voice relay + rooms + spatial; shared STT/TTS in the chosen implementation (§16); realities + maps; cleanup removing the old in-Axon *thinking* (LLM/persona) modules | API user resolve (incl. clone voice context) + world/map fetch (mock implements the shape meanwhile) | Brains joining as a text participant; two humans talking with no conversion | Dirk's order, second. Santa keeps working until Brains + Axon speech can take over, then the thinking modules move out |
| 3 | **Brains** *(inserted)*: design + skeleton (one clone joins, replies in canned text); direct Cortex/cloud **LLM** pipeline; clone data + memory + LLM metering; arbitration/autonomy/clone-to-clone (text); resident clones + multi-machine scaling | Axon hello/text relay + speech conversion; API clone/memory/balance/usage surface; Cortex Ollama running (mock LLM while it is offline) | Talking clones; retiring legacy PHP LLM endpoints | Inserted between Axon and Womb by the 2026-12-13 decision; speech duties removed by the 2026-12-14 amendment |
| 4 | **Womb**: wearable/API shape alignment with clients, avatar reference flow into the API, authorization | API clone row + avatar reference; client needs (Birth/Aura/EgoLink) | Product-quality bodies in every client | Dirk's order, third (fourth with Brains inserted). Womb already generates; this is alignment, not a rewrite |
| 5 | **Aura**: hello auth fixes (send hello, rename field to `userid`, real credentials), wearable loading, idle/camera work | Axon protocol; Womb wearables; API-issued user token | Dirk's own client as a full participant | Dirk's order, fourth (fifth with Brains inserted). Small hello fixes may need to land with Axon step 1 where shapes change |
| — | **Birth** *(inserted, parallel)*: JS character-creator test client for Womb | Womb API only | Proving Womb from a browser; avatar UX experiments | Already built as a concept/test client; it blocks nothing and nothing blocks it. Productizing it (accounts, saving reference to API) is **[DECISION]** |
| — | **EgoLink** alignment *(parallel)*: hello added, legacy AI/storage calls retired, SDK credit/balance surface | API + Axon shapes as they land | Outside Unity developers | Moves with the API/Axon steps that change shapes; `presona` spelling kept |
| 6 | **Afterlife** *(inserted, last)*: first world end to end — world/map records, resident clones, visitor flow, consent disclosure | API worlds/maps/credits, Axon realities/rooms, Brains residents/arbitration, a client (Aura or Unity) | The worlds product | Last because it is the composition of everything else. First world choice is **[DECISION]** (proposal: small family home) |

Dependency rules that keep the order honest:

- Axon is built against a **mock Yvonta API** implementing
  user resolve and world/map fetch, so API finishing work does
  not block Axon protocol work — but real hello auth needs the
  real resolve.
- Brains is built against a **mock LLM provider** while Cortex
  is offline, and against real Axon with a scripted fake human;
  Axon's relay work needs no providers or GPU, and its speech
  work is built against mock/local Whisper/Chatterbox first.
- A **scripted fake brain** (connects, receives text, replies
  with canned text sentences) proves the clone-as-participant
  path before real Brains exists; a **headless participant
  simulator** proves Axon relay with no conversion at all.
- Legacy paths (PHP AI endpoints, remote storage, Santa inside
  Axon) are removed only when their replacement demonstrably
  carries the same conversation.

---

## 11. Vertical slice MVP, end to end

The smallest slice that proves the whole ecosystem, not one
part of it. Everything not listed is explicitly out.

**Cast:** one maintainer (Dirk), one user, one clone with a
Womb body and a voice, one client (Aura *or* EgoLink, not
both), one Axon process, one Brains machine with Cortex (cloud
backup allowed but not required), the Yvonta API with MariaDB
model (PHP beside it acceptable during transition), credits
granted manually but debited through the real usage-report
path.

**The slice, as a walkthrough:**

1. Maintainer registers, creates an Api-Token, receives test
   credits (manual grant through the ledger).
2. User registers; API issues the user's `userid` token.
3. Clone row is created with persona text and consent flags;
   API issues the clone's `userid` token; Brains is provisioned
   with it.
4. Photo → Womb (via Birth or curl-shaped call) → body GLB +
   one clothing wearable; reference stored on the clone row.
5. Brains fetches clone row + (empty) memories, checks balance,
   hellos to Axon as the clone, joins a private reality.
6. User client hellos, joins the same reality, renders the
   clone's GLB, sees it nearby; movement intent moves both
   avatars authoritatively.
7. User speaks; Axon runs shared STT once on the utterance and
   delivers the final text to Brains; Brains prompt assembly →
   LLM → reply text sentence by sentence → Axon TTS once for
   the utterance/voice → PCM to the client; client plays it
   with lip-sync and subtitles (the same text). Answer starts
   in under ~1 second, measured at the boundaries.
8. Axon reports speech usage and Brains reports LLM usage; API
   debits the maintainer; ledger and balance agree. Balance
   check demonstrably stops spend at zero with a graceful clone
   line.
9. Brains appends transcript + at least one extracted memory;
   on the next session, recall puts it in the prompt and the
   clone demonstrably remembers.
10. Both bye cleanly. Restart Axon mid-test: participants
    reconnect and the conversation context survives in
    Brains/API. Restart Brains: clone leaves and rejoins;
    humans are unaffected.

**Acceptance checks:** hello refused on bad `apikey`/`userid`
and rate-limited; no credential in any log; two human clients
talk with Brains stopped, zero credits spent and no STT run;
a second clone joining the hearing set does not cause a second
STT of the same utterance, and clone-to-clone text with no human
present runs no TTS; room test
with a one-room map (inaudible outside) if the map step has
landed, otherwise bounds-only stated as such; usage report
retry debits once; cloud spill never happens for a
no-cloud-consent clone.

**Out of the MVP:** outside maintainers, real payment checkout
(manual grant instead), multiple realities/hosts, multiple
Brains machines, clone-to-clone chatter, resident autonomy,
Afterlife content, UDP voice, position persistence, avatar
marketplace anything. Each enters through the build order in
§10, in approved steps.

---

## 12. Scaling

Three different load problems, solved in three different
places; no layer balances another's load.

- **Presence/relay load (Axon).** A reality holds bounded live
  state: at most N participants, one movement simulation,
  hearing-set routing. PCM 16000 is 256 kbit/s per speaking
  participant before fan-out; hearing sets, rooms, and a
  simultaneous-speaker cap bound the fan-out. A world with
  more visitors runs more realities on the same or different
  Axon hosts. Axon is stateless, so scaling out is starting
  more identical processes — no data migration, ever. Growth
  path: one process/many realities → multiple processes with
  placement → regional placement near participants and Brains
  machines → UDP voice only if measurements demand it.
  Placement model **[DECISION]**: client directed by the API
  (best control, needs placement/heartbeat API surface) versus
  any-Axon accepts and may redirect (simpler client, needs a
  redirect message). Design it when a second host is real.
- **Clone-mind load (Brains).** Per live clone: text history,
  LLM provider streams, arbitration. Scale by adding Brains
  machines, each with its own Cortex, hosting clones into the
  same realities. Open: clone placement across machines (manual,
  API-recorded home, least-loaded claims, shard by world),
  machine-off behaviour (absent, adopted, cloud spill), clones
  per process, and the Brains-internal arbitration channel
  across machines **[DECISION]**.
- **Speech-conversion load (Axon).** Shared by design: one STT
  per human utterance and one TTS per clone utterance/voice,
  shared by the whole hearing set. This is the 2026-12-14
  efficiency gain, stated qualitatively: under per-brain
  conversion, N clones in a set duplicated the same STT (and
  each clone synthesised privately); now conversion cost is
  independent of how many clones listen. Load scales with
  utterances, not participants; it lives in Axon or the shared
  Cortex speech service behind it **[DECISION: placement]**.
- **LLM load (Cortex/cloud).** Brains routing: Cortex (Ollama)
  primary, spill to Grok when local GPU/CPU queueing would break
  the latency budget, consent permitting, with session
  stickiness. Chatter budgets and the credit balance are the
  cost brakes; autonomy levels decide how much thinking a world
  asks for.
- **Record load (API/MariaDB).** Hot paths are small and
  indexed: hello resolve by (`apitokenid`, `userhash`),
  balance read, idempotent usage insert + debit, memory recall
  by clone, map fetch by version/hash with ETag caching.
  Credits are integers, the ledger append-only; nightly jobs
  expire memories/transcripts, purge old auth failures, and
  verify balance equals ledger sum. Backups and a tested
  restore before outside developers; binary logs for
  point-in-time recovery once credits are real money.
- **Body load (Womb).** Generation is Blender-expensive and
  cacheable: fit wearables on first request, serve GLBs as
  files thereafter. Clients cache bodies; Axon/Brains never
  touch them, so avatar popularity never loads the voice path.

Latency budgets keep the layers honest: Axon relay adds tens
of milliseconds; the clone answer target is under ~1 second
end to end, owned by Brains (streaming, sentence pipelining,
warm connections, co-location with Cortex, latency-aware
spill, listening/thinking state to hide what remains).
Instrument first, fix the biggest number.

---

## 13. Failure modes

| Failure | Behaviour | Who notices |
|---|---|---|
| Yvonta API down at hello | Axon refuses new sessions cleanly ("service unavailable"); never invents identity. Live sessions continue — the API is not in the live path | New joiners only |
| Invalid `apikey` / unknown `userid` / no world access | Refusal with reason code; reason logged, credentials never; failed hellos rate-limited | That participant |
| Malformed API response at resolve | Session refused cleanly; a half-identified participant never enters a reality | That participant; logs name the field |
| Axon process crash | Participants reconnect to any Axon host, re-hello, presence re-assembles; positions reset to spawn **[DECISION: persistence]**. Conversation context survives in Brains/API | Everyone in its realities, briefly |
| Brain disconnects/crashes | Clone leaves like any participant; others keep talking. Reconnect is Brains' business; Axon accepts a fresh hello | That clone's conversation partners |
| Cortex LLM down / overloaded | Brains spills to Grok if consent allows; otherwise clone goes honestly quiet, keeps moving, retries with backoff. Human relay and Axon speech unaffected | That clone's partners |
| Speech service down / overloaded | Axon spills to cloud speech if consent allows; otherwise human↔clone conversation degrades honestly (typed chat type 1 still works, clones still talk to clones in text). Human-to-human PCM relay unaffected | Humans talking with clones |
| Cloud provider down | The affected side falls back local (Brains LLM / Axon speech) or winds the turn down; failed requests are not metered | That clone's partners |
| API down while brains run | Live clones continue on cached clone data; usage reports and memory write-back queue in Brains and retry idempotently **[DECISION: queue limits]**; new clone starts may wait | Maintainer accounting, delayed not lost |
| Credits exhausted | Pre-spend check fails; Brains winds the clone down gracefully, in-flight turn finishes. Axon and humans unaffected; hello never refused for money | Clone's partners; maintainer notified |
| Slow/dead participant connection | Backpressure drops movement first, then voice for that recipient; one bad connection never stalls a reality | That participant |
| Bad map / hash mismatch / no map | Reality runs bounds-only and logs loudly; voice between present participants never blocked | World owner; degraded rooms/collision |
| Duplicate clone hosting | Second hello for a participant already present refused; placement rules prevent double embodiment **[DECISION]** | The second brain |
| Revoked token mid-session | Refusal at next hello and brain shutdown in v1; explicit push to Axon to drop the participant is the stronger form **[DECISION]** | That participant |
| Payment webhook replayed/forged | Unique provider payment id credits once; unverified webhooks credit nothing | Nobody; ledger stays true |
| Usage report retried/late | Unique request id debits once; late reports debit on arrival, balance may go negative and then stops new spend | Maintainer sees it in ledger |
| Womb down / generation fails | Existing avatars keep rendering from cache/file service; new creation waits or retries; talking clones unaffected | User creating an avatar |
| Brains machine off (resident clones) | Its clones are simply absent, adopted by another machine, or spilled — per placement decision; world and humans continue | World visitors see clones missing |

Design rule behind the table: **every failure degrades one
concern and is honest about it.** No layer silently invents
identity, money, memory, or speech to cover for another.

---

## 14. Security, privacy, consent (summary)

Detail: `axon-design.md` §11, `yvonta-api-design.md` §2.4/§7.2/§10.

- **Who hears human voice** is decided by the hearing set, not
  by policy toggles: Axon transcribes a human only when a clone
  (or subtitles/transcript) in that hearing set requires it, and
  a brain receives only the text its clone's position entitles
  it to hear. Worlds with resident clones must disclose that
  speech in clone earshot is transcribed and may be remembered;
  entering is the consent moment **[DECISION: exact model —
  world notice, per-user opt-in, brain-free rooms]**.
- **Cloud consent** (`consentcloud` / `ownhardwareonly`) is
  stored on the clone row and applies to cloud LLM **and any
  cloud speech processing**: enforced in Brains' LLM routing and
  in Axon's speech routing alike. The local path is the simple
  default. Default opt-in or opt-out, and how fresh the flag
  must be before a revocation stops cloud routing, are
  **[DECISION]**.
- **Cloning another person**, including deceased loved ones,
  needs a clear policy: who may create, steward, pause,
  restrict, delete; how disputes and takedown work. The API
  supports stewardship and takedown; Brains stops embodying a
  revoked clone **[DECISION: policy]**.
- **Children** in family-friendly worlds get stricter defaults
  for content, memory retention, and autonomy, recorded as
  world rules/consent in the API and enforced by Brains
  (content) and Axon (access/presence) **[DECISION: policy]**.
- **Secrets hygiene:** LLM provider keys in Brains only, speech provider keys only with Axon's speech implementation; API server
  secrets in environment, never in Git (server code stays off
  GitHub until then, then private); DB password from
  environment; credentials hashed at rest and never logged;
  client-side session logging off in release.
- **Abuse brakes:** balance check before AI spend, per-token
  rate limits, hello lockout, package validation and
  per-participant voice/chat budgets in Axon, unit sanity caps
  and anomaly logging on usage reports.

---

## 15. Naming and coding style

- **Dirk's C style** (Axon, Aura, the planned API C app, and
  Brains if built in C): function names in capitals as
  `FILENAME_FUNCTIONNAME`, with no underscore except the first
  one after the filename (for example `YVONTAAPI_SENDHELLO`,
  `REALITY_TICK`, `MAP_ROOMAT`); each `.h`/`.c` file group
  simulates a class with **one typedef struct** holding the
  properties of all its functions, named the same as the
  filename in capitals (`yvontaapi.c/.h` → `YVONTAAPI`,
  `map.c/.h` → `MAP`); headers use `#pragma once`, not
  `#ifndef` guards; the properties variable is always
  lowercase `v`. Pure C11, small modules, `MODULE_CREATE` /
  `MODULE_DESTROY` lifecycle, debug logging through the
  `E(...)` macro, no scattered `printf`. Wire-format structs
  in `buspackage.h` are the existing exception: protocol data,
  not a class.
- **Database and JSON names:** all lowercase, no underscores,
  no camelCase — tables, fields, indexes, enum values, and
  geometry/rules keys alike.
- **Spelling is protocol:** `presona` (API method), `userid` /
  `apikey` (hello fields), and existing load-bearing
  misspellings in clients are spelled exactly, renamed only in
  coordinated migrations with all clients updated in the same
  step. New names are spelled correctly.
- **EgoLink C#** matches its own house style (namespace
  `Yvonta`, one class per file, DTO field names matching JSON
  exactly); match the file you are editing, do not reformat
  untouched files.
- Before writing a module in Dirk's projects, read two existing
  modules end to end and mirror layout, blank lines, comment
  density, and function build-up. Style mismatch is a defect.

---

## 16. Decisions for Dirk

Ecosystem-level choices only; project-level detail stays in
`axon-decisions.md`, `yvonta-api-design.md` §12, and
`yvonta-api-datamodel.md` §8. Each is marked **[DECISION]**
inline above as well.

**Identity and API**

1. **[DECISION]** Canonical API host (`yvonta.net` vs
   `yvonta.com`) and the injected endpoint URLs EgoLink does
   not reveal.
2. **[DECISION]** User-resolve shape: new method or `presona`
   extended; exactly what it returns for user vs clone.
3. **[DECISION]** `userid` token expiry length, who may
   revoke, short-lived session-token exchange in v1 or later,
   multiple app identities per `users` row later.
4. **[DECISION]** Maintainer signup self-service or manual;
   Api-Token per app (recommended) or per maintainer;
   session lifetime.
5. **[DECISION]** How the server knows the user on JSON-RPC
   calls after login today (cookie, token binding, or not yet
   user-scoped).

**Credits and money**

6. **[DECISION]** Payment provider (Mollie vs Stripe), credit
   unit and price table, pack sizes, credit expiry, free test
   credits, cloud-route pricing same or higher.
7. **[DECISION]** Usage-report schema details (LLM reports from
   Brains, speech reports from Axon), how late a report may
   arrive, negative-balance handling, and the under-reporting
   trust model if outsiders run Brains.
8. **[DECISION]** Insufficient-credits behaviour (quiet,
   spoken line, leave) and who chooses it; resident-clone
   payer rules and any idle-presence/hosting charge.

**Speech conversion (Axon, 2026-12-14)**

9a. **[DECISION]** Speech implementation placement: module inside
    the Axon process vs Axon calling a shared Cortex speech
    service (Whisper/Chatterbox or equivalents).
9b. **[DECISION]** Mixed-audience TTS start: when a clone reply's
    hearing set gains its first human mid-utterance, start TTS
    from the current sentence, from the start, or stay text-only
    for that utterance.
9c. **[DECISION]** Partial STT delivery: stream partial text to
    Brains/clients (for responsiveness/subtitles) or deliver
    final text only.
9d. **[DECISION]** Voice cache retention: how long Axon / the
    speech service may cache a clone's `voiceid` /
    `voicesampleref` and any derived voice data after the clone
    leaves.

**Brains and clones**

9. **[DECISION]** Brains stack (C reusing the moved Axon AI
   modules in Dirk's style, or other), clones per process,
   clone placement across machines, machine-off behaviour,
   duplicate-hello rule.
10. **[DECISION]** Who may start a brain for a clone and how
    clone credentials are provisioned/rotated to Brains
    machines.
11. **[DECISION]** Speaking arbitration shape (shared state vs
    per-reality coordinator in Brains), autonomy default
    (`responsive` vs `social`), clone-to-clone budgets.
12. **[DECISION]** Memory recall shape/limit, transcript and
    memory retention, who may read a clone's memories of a
    user, deletion rights.

**Consent and policy**

13. **[DECISION]** Cloud-consent default (opt-in/opt-out) and
    flag freshness in Brains; recording/transcription consent
    model and room indicator shape.
14. **[DECISION]** Cloning another person: creation, steward,
    dispute, takedown policy, including after death.
15. **[DECISION]** Children in worlds: content, retention,
    autonomy defaults.

**Worlds, maps, transport**

16. **[DECISION]** First world to build (proposal: small
    family home; memorial garden after consent policy).
17. **[DECISION]** Movement numbers (tick rate, nearby/hearing
    radii, speed caps, attenuation curve), presence visibility
    across rooms (see-but-not-hear proposed), position
    persistence. (Settled 2026-12-14 and removed from this list:
    what brains receive — text, not gained or pre-gain audio.)
18. **[DECISION]** Voice transport: WebSocket/TCP v1 (proposed)
    vs UDP later on measurements; jitter buffer size; chunk
    size; separate streams (proposed) vs mixing; speaker cap.
19. **[DECISION]** Map editing REST vs JSON-RPC, Axon service
    token for map reads, editor role vs owner-only, one map
    per world v1, publish warn-vs-reject, hot-reload notify.
20. **[DECISION]** Axon placement model when a second host is
    real; JSON control payloads for buspackage types 7+.

**Bodies and clients**

21. **[DECISION]** Avatar file authorization (signed URLs vs
    public-but-unguessable), Womb behind a PHP proxy or direct,
    photo retention at Womb, avatar generation pricing.
22. **[DECISION]** Birth scope: stays a Womb test client, or
    grows accounts + saving the avatar reference to the API as
    the web character creator.
23. **[DECISION]** Product client emphasis: Aura (C) versus
    Unity (EgoLink + persona-cloning + Afterlife) for the
    first public slice, and what persona-cloning and Afterlife
    each own as products versus shared SDK/world content.
24. **[DECISION]** Legacy deprecation schedule: PHP AI
    endpoints and remote-storage methods — SDK update, hard
    cutoff, or compatibility shim (and if a shim, where it
    lives — not in the API).

---

## Appendix A. Proven versus inferred

Checked 2026-12-13, read-only, via the public repository pages
(landing page, README, root file list). No repository was
cloned into the workspace and no cloned code was run. "Proven"
below therefore means proven at that surface; deeper code facts
cited from the companion documents were established when those
documents were written (EgoLink and Axon read in full then) and
are marked as such.

### A.1 Repository by repository

| Repository | Proven (public page, 2026-12-13) | Inferred / not proven |
|---|---|---|
| `Yvonta/afterlife` | Public Unity project (`Assets`, `Packages`, `ProjectSettings`), tagline "Your next life begins with an upload", CC0, 25 commits. No README content beyond the license text | That it is the worlds product client/content; its scenes, scripts, and any API/Axon wiring were not read. Product role in §3 is from Dirk's architecture, not from this page |
| `Yvonta/aura` | Public C client, 12 commits; README: real-time AI persona client, FFT + vowel lip-sync, raylib 3D, Linux x86_64 + Android arm64, WebSockets to Axon, `.deb` packaging, CC0 | README still describes Axon as handling "AI persona logic" — that is the pre-2026-12-13 split and is superseded by §2. Hello ordering bug, `creatureid` field name, clone modules: from companion documents/memory, not re-read here |
| `Yvonta/persona-cloning` | Public Unity application, 18 commits; description: create, personalize, and interact with lifelike 3D AI digital clones of themselves or loved ones; CC0 | Which backend calls it makes (presumably EgoLink/API/Axon/Womb) was not read. Its exact product boundary vs Afterlife is **[DECISION]** (§16.23) |
| `Yvonta/documentation` | Public Obsidian vault, 13 commits, `Design` folder; "documentation of the Persona Cloning project" | Contents not re-read here. Per `yvonta-api-design.md` §6: vision/intent (persona cloning, Womb, memory RAG, metering, a proposed PostgreSQL model, roadmap), not live API truth; where it conflicts with EgoLink or §2, it loses |
| `Yvonta/egolink` | Public Unity API client package (`Runtime`, `package.json`), 11 commits; description: avatar creation, TTS/STT, LLM responses, voice- and persona cloning; CC0 | Method-level facts (`register`/`login`/`balance`/`presona`, `Api-Token`, `sessionid`, legacy storage and AI endpoints, Axon socket without auth) are client-proven per `yvonta-api-design.md`, read 2026-12-12 — not re-verified file by file here |
| `Yvonta/brains` | Public but essentially empty: README (tagline only), LICENSE, `.gitignore`; 1 commit; CC0 | Everything about Brains in this document is design (§2.3, `axon-design.md` §8). No Brains code, stack, or interface is proven by this repository |
| `Yvonta/womb` | Public Python avatar-generator REST API, 13 commits; README: headless Blender + MPFB2 in Docker, `POST /v1/avatar/generate` (photo + gender/age/weight → GLB + `X-Avatar-Id`), clothing fit endpoint, port 8090, CC0 | Hair/shoes/glasses wearables, viseme/blink quality, and current likeness limits are from local work/design, not the public README (which lists generate + clothing only, and still names a `body-factory` clone URL). FastAPI is from Dirk's architecture; README says Python web API |
| `Yvonta/cortex` | Public combined REST API, 9 commits; README: Chatterbox TTS (zero-shot voice cloning), Whisper STT, Ollama LLM, Docker + NVIDIA GPU; CC0 | Endpoint shapes, PCM 16000 edges, auth, and current online/offline state are not proven by the README. Cortex was offline while being set up in the cloud per companion documents; Brains builds against mocks meanwhile |

Not checked as repositories here: `Yvonta/axon` (code-as-is is
documented in `axon-design.md` §2 from the repo: C11,
libwebsockets, port 8079, buspackage, one global persona,
provider clients, no socket auth) and the Yvonta API server
(online, not on GitHub, contains passwords; everything known
about it is client-proven, inferred, or missing per
`yvonta-api-design.md`). Birth has no public repository in
this check; it is the locally built JS test client for Womb.

### A.2 Proven, inferred, missing — the short version

**Proven:** a working voice-persona slice exists today
(client → Axon → providers → voice back); EgoLink's API calls
and shapes; Womb photo→GLB + clothing fit; Cortex bundles
Whisper/Chatterbox/Ollama; Aura is a C/raylib Linux/Android
client speaking buspackage to Axon; Afterlife and
persona-cloning are Unity projects; Brains is an empty
repository awaiting its design.

**Inferred:** `presona`'s `role` is persona/system-prompt text
and `voice` a TTS voice id; `balance` is credits; both
`yvonta.net` and `yvonta.com` reach the same backend; the
documentation vault's "Brains" memory concept and Dirk's
Brains project point the same way without proving an
interface.

**Missing / design only:** user resolve, clone CRUD, world/map
records and endpoints, memory/transcript endpoints, credits
buying, usage-report debiting, hello auth in Axon/EgoLink,
bye/movement handling in Axon, rooms/spatial relay, realities,
all of Brains, resident clones, placement, and every
**[DECISION]** in §16. The MVP in §11 is the path that turns
the load-bearing subset of these from design into proven.

---

## Appendix B. Legacy and migration

What exists today that this design retires, and in what order
(detail: `yvonta-api-design.md` §4/§9, `axon-design.md` §2/§15):

- **Thinking inside Axon** (one global persona, LLM/provider
  clients and keys in Axon config, broadcast voice): historical.
  The persona/LLM parts move to Brains or retire once a brain
  carries the same conversation; `app.c` becomes
  session/reality/relay plus the 2026-12-14 shared speech
  conversion. Santa becomes a clone record plus a brain, not a
  server mode. (Speech conversion in Axon is not this legacy
  item: the legacy code decided what to say; the new speech
  service only converts what Brains' text says.)
- **PHP AI endpoints** (`llm.php`, `tts.php`, STT, voice
  cloning): legacy, bugfix only, no new capability; retire on
  a schedule shipped EgoLink builds can survive as Brains
  (LLM) and Axon speech conversion take over.
- **Generic remote storage** (`getcats`/`putdata`/`getdata`,
  Base64 GLBs, `parrent_id` spelling): removed from the
  design; EgoLink migrates to clone rows + avatar references;
  server keeps methods alive only for compatibility until the
  deprecation date.
- **PHP API itself**: the C + MariaDB app stands up beside PHP
  against the 12-table model, imports maintainers/users/
  clones/balances into the one `users` table (password
  migration **[DECISION]**: forced reset vs verify-and-rehash),
  keeps the JSON-RPC envelope identical so shipped clients do
  not break, and PHP switches off when only legacy AI remains
  on it.
- **Protocol spellings** (`presona`, Aura's hello field name,
  client misspellings): kept exact while they live; renamed
  only in coordinated steps with all clients updated together.

---

## Appendix C. Where to read next

- Building the registry first: `yvonta-api-design.md`, then
  `yvonta-api-datamodel.md` for tables, hot-path queries, and
  the C app notes.
- Building the room: `axon-design.md` §5–§7 and §10; decisions
  in `axon-decisions.md`.
- Building the minds: `axon-design.md` §8 is the contract
  (note: its speech parts predate the 2026-12-14 amendment in
  §2.1/§8.3 here until it is revised); Brains gets its own
  design document before its first build step.
- Checking what is real today: Appendix A above, then the
  proven/inferred/missing labels in the companion documents.

**Summary.** One registry that stores and charges but never
thinks (Yvonta API), one room that relays voice and presence,
stores nothing, thinks nothing, and converts speech once for
everyone in it (Axon), minds that think in text as ordinary
participants (Brains on Cortex, cloud LLM backup by load and
consent), bodies made from photos (Womb, tested by Birth), and
clients that render and listen (Aura, EgoLink) for two products
(persona cloning, Afterlife — the literal afterlife goal: a clone
that is a real copy of a person, indistinguishable, living on in
these worlds) — built in Dirk's order: API, Axon, Brains, Womb,
Aura, with Birth in parallel and Afterlife as the composition
on top.
