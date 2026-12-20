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
> Ollama LLM latency. Axon owns the speech responsibility and
> **calls Cortex as the shared speech service** for the heavy
> Whisper/Chatterbox work (placement decided 2026-12-14).

> **Revision 2026-12-14 — decisions round (Dirk).** Dirk answered
> the consolidated decisions (items 1–33 and 45–48 in
> `yvonta-decisions-all.md`); this document is rewritten to match
> and superseded text is removed, not left standing. Headlines:
> canonical API host **`https://yvonta.net`**; user resolve is a
> separate API method returning a `sessionid` valid for one Axon
> connection; **Brains is C** and runs **one clone per process**
> (a clone may have copies in different worlds/realities);
> arbitration runs between processes via Axon's speaking-state
> packages; Grok/ElevenLabs are **only for testing or a GPU-less
> machine — never a load-based backup or spill**; partial
> transcripts **do** stream to Brains; **the clone keeps its own
> history locally in Brains and cannot be made to forget** — no
> memory/transcript records or endpoints in the API, whose data
> model drops to **10 tables**; **Birth is incorporated into Aura
> as a UI made in C**; credits are Mollie first (iDEAL),
> 1 credit = €0.01. Items 34–44 remain open (§16).
**Scope:** How all Yvonta projects fit together: Yvonta API, Axon,
Brains, Cortex, Womb, Birth, Aura, EgoLink, Afterlife, and the
persona-cloning product, plus the external AI and payment providers
they use.

**Companion documents** (this document is the map; they are the
territory):

- `yvonta-api-design.md` — the Yvonta API as it really exists,
  reverse-engineered from the EgoLink client, and its finishing work.
- `yvonta-api-datamodel.md` — the MariaDB data model for the planned
  standalone C rebuild of the Yvonta API (10 tables).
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
can fail and be restarted without touching the room (and, in a
test or GPU-less deployment, can run against cloud providers —
never as a load-based spill, §2.3). Making a body from a photo wants Blender. Rendering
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
  hearing context — never once per clone**. **Partial transcripts
  DO stream to Brains while the human is still speaking** (decided
  2026-12-14), so a clone can start thinking sooner; the final
  transcript confirms the turn. The text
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
**decided (2026-12-14)**: Axon owns and directs STT/TTS but calls
**Cortex as the shared speech service** (Whisper / Chatterbox)
for the heavy work. No other component runs speech conversion
for normal Axon conversations.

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
- credits: buying, balance, ledger, and debiting AI usage that
  Brains and Axon report;
- **not** memory or transcript records: since 2026-12-14 a clone's
  history and memories live **locally in Brains** (§2.3); the API
  has no memory/transcript records or endpoints;
- permissions and consent flags (stored here, enforced by
  Brains where routing is concerned).

**No remote storage.** The generic category/data-item store
(`getcats` / `putdata` / `getdata`, GLBs as Base64 blobs) that
today's EgoLink client still calls is removed from the design.
Clone and world data are proper API
records; memory and transcript data are **not** API records at
all — they live locally in Brains (§2.3). Avatar GLB files are served by Womb or a separate
file-storage service; the API stores only the reference.

The API is planned as a **standalone app in C on MariaDB**,
replacing PHP, with the 10-table model in
`yvonta-api-datamodel.md` (12 before the 2026-12-14 removal of
the memory/transcript tables). **Field and table names are all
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
  Ollama stack) — Cortex is the route. **Grok is only for testing,
  or for a machine deployed without a GPU; it is never a
  load-based backup or spill** (decided/corrected 2026-12-14).
  For Axon conversations, Brains' providers are
  **LLM only**; Axon's speech providers are separate (§9.3);
- provider routing and the **LLM provider keys, held by Brains
  only** — not Axon (except Axon's own speech-provider keys, held
  by the speech implementation), not the Yvonta API, not clients;
- fetching clone data (persona/voice/avatar/consent records) from
  the Yvonta API and **assembling the prompt in Brains**
  (persona + Brains' **own local** memories and history +
  relationship notes + context variables + live text history).
  Brains receives no memories from the API — they are its own;
- turn-taking, speaking arbitration/floor control,
  clone-to-clone scheduling, autonomy, barge-in handling (Axon
  stops the clone's TTS and notifies Brains when a human speaks
  over it), movement intent for clones, and the under-~1-second
  answer-latency design (streaming LLM, sentence-by-sentence text
  to Axon so TTS pipelining can start on the first sentence);
- keeping the clone's history and memories **locally in Brains**:
  the clone remembers who it talked to and when and learns from
  previous conversations, and **that cannot be turned off**, like
  people (decided 2026-12-14). There is no write-back to the API;
- checking the maintainer's credit balance before spending and
  **reporting its LLM usage metering to the API** afterwards, so
  the API can debit the maintainer. Axon likewise reports speech
  usage (§8.5).

**Brains runs on top of Cortex on a local machine**, co-located
with Cortex now mainly for **Ollama LLM latency**. Brains is
written in **C** (decided 2026-12-14) and runs **one clone per
process** — scaling is many processes; a clone can have multiple
copies, one in each of different worlds or realities. All its
connections are outbound: WebSocket to Axon as clone
participant(s), HTTPS to the Yvonta API, local calls to Cortex,
HTTPS to Grok only on a test or GPU-less deployment. **No inbound ports** — it can sit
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
- **Birth** — **decided 2026-12-14: Birth is incorporated into
  Aura as a UI made in C.** The standalone JavaScript web app
  (a concept/test client for Womb: upload photo, generate avatar,
  swap wearables) does not grow and is not the product path; its
  character-creator function becomes part of Aura.
- **Aura** is the pure-C raylib client for Linux and Android:
  renders the world and avatars, captures microphone audio,
  estimates vowels for lip-sync, and talks to Axon over
  WebSockets (buspackage). Aura facts decided 2026-12-14: a
  participant with **no body appears as a ghost ("spook")**; an
  absent clone is **simply not there** (no stand-in); **credits
  are NOT displayed in Aura**; and **AEC (echo cancellation) is
  necessary** in Aura, not an optional extra. Birth's
  character-creator UI lives in Aura (above).
- **EgoLink** is the C# Unity client/SDK: accounts, persona
  lookup, avatar generation, and the Axon socket for Unity apps.
  Its protocol spelling was **`presona`** until Dirk's rename
  of 2026-12-20: the method is `persona` now, with no
  compatibility alias (EgoLink was never really in use).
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
  out of range — no STT runs and no clone memory of it is formed.
  That is architecture, not a policy toggle.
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
| **Yvonta API** | Registry: user stuff and sessions, no AI | Server (VPS, `https://yvonta.net`); PHP today, planned standalone C app + MariaDB | `users` (maintainer/clone/user), Api-Tokens, `userid` issuance/resolve, sessions, clone/world/map records, credits buying/balance/ledger, consent flags | AI calls or proxying, prompt assembly, audio handling, provider keys, generic remote storage, GLB blobs, **memory/transcript records (Brains-local since 2026-12-14)** |
| **Axon** | Realtime voice-communication server + shared speech conversion | Server process(es); one process hosting many realities first | Live realities, authoritative movement/presence, rooms, hearing sets, PCM 16000 + text relay, spatial gain, hello auth forwarding, shared STT/TTS (once per utterance, §2.1) and speech metering reports | LLM/thinking of any kind, storage, accounts, persona/memory data, LLM provider keys |
| **Brains** | All thinking (LLM); **one clone per process**, working in text; written in C | Local machine on top of Cortex; outbound-only; several machines possible | LLM calls, LLM provider routing + keys, prompt assembly, arbitration/autonomy, clone movement intent, **the clone's own local history/memories**, LLM usage metering reports | Speech conversion for normal conversations, sending PCM normally, rendering, storing the registry record of truth, inbound serving, deciding identity or balance (it asks the API) |
| **Cortex** | Self-hosted AI stack: Whisper STT, Chatterbox TTS, Ollama LLM | GPU machine; Ollama co-located with Brains, speech services called by Axon | Local inference: LLM for Brains; Whisper/Chatterbox speech for Axon as the shared speech service (decided 2026-12-14) | Identity, credits, presence, prompt policy (Brains decides what to ask; Axon decides what to convert) |
| **Grok / ElevenLabs** | Cloud providers: Grok for LLM (via Brains), ElevenLabs / equivalents for speech (via Axon) — **testing or GPU-less deployments only** | Provider cloud | Inference **only** when testing, or when a machine is deployed without a GPU, and `consentcloud` allows — **never overflow/load backup** | Receiving data of no-cloud clones (`ownhardwareonly`); holding Yvonta identity or credits; acting as a load spill (never) |
| **Womb** | Photo-to-avatar generator | Server/container; FastAPI + headless Blender + MPFB2 | Avatar generation, wearable fitting, GLB files and their cache, avatar ids | Identity, persona, voice, presence, credits (it may be metered by report) |
| **Birth** | Character creator — **incorporated into Aura as a UI made in C** (decided 2026-12-14); the standalone JS web app does not grow | Inside Aura (was: browser, talking to Womb) | Avatar-creation and wearable-swapping UX as part of Aura | Being a standalone product client or a separate web app |
| **Aura** | Pure-C raylib client, Linux/Android | User's device | Rendering, microphone/speaker, vowel lip-sync from received PCM, movement intent, hello/bye | AI and speech conversion (no local transcription/subtitle generation), provider keys, authoritative position, storing other people's data |
| **EgoLink** | C# Unity client/SDK | Inside Unity apps (maintainer's app) | Unity-side accounts/persona/avatar calls, Axon socket, SDK surface for developers | AI going forward (legacy direct AI calls retire), provider keys in shipped builds |
| **Afterlife** | Worlds product | Unity client + world content, on the shared stack | World scenes/content, resident-clone product rules as data | Its own identity/AI/voice stack — it uses API + Axon + Brains |
| **Persona cloning** | Clone product app | Unity app, on the shared stack | Clone creation/talk UX for end users | Its own backend — it uses EgoLink/API/Axon/Brains/Womb |
| **Documentation vault** | Obsidian vision/design notes | GitHub repository | Historical intent | Being API truth — where it conflicts with EgoLink or §2, it loses |
| **Payment provider** | Credit purchases: **Mollie first (iDEAL)** — decided 2026-12-14; 1 credit = €0.01, packs, no expiry, free sandbox test credits | Provider cloud, hosted checkout + webhook | Taking money, invoices/VAT tooling | Crediting balance on client say-so — only the verified webhook credits |
| **MariaDB** | API database | With the Yvonta API | The 10 tables; ledger truth for credits | Seeing raw credentials (hashes only), holding GLB blobs or provider keys |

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
        | bye type 6                            |          Grok (test / GPU-less only)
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
  |  speech implementation (decided): Axon calls the shared Cortex   |
  |    speech service (Whisper/Chatterbox)                           |
  |  only other outbound call: forward apikey + userid at hello      |
  +----------------------------+-------------------------------------+
                               | HTTPS: user resolve (incl. voiceid /
                               | voicesampleref for clones), world/map
                               v
  +------------------------------------------------------------------+
  | YVONTA API  user stuff and sessions -- no AI, no remote storage  |
  |  users (maintainer/clone/user) - Api-Tokens - userid - sessions  |
  |  clone/world/map records - consent (NO memories/transcripts:      |
  |    clone history is local to Brains)                             |
  |  credits: buy / balance / ledger / debit on reported usage       |
  |    (LLM reported by Brains, speech reported by Axon)             |
  |  planned: standalone C app + MariaDB, 10 tables                  |
  +------^---------------------^----------------------^--------------+
         |                     |                      |
         | clone data,         | avatar reference     | buy credits
         | balance check,      | (GLB itself at Womb) | (webhook credits)
         | usage reports       |                      |
         |                     |                Payment provider
         |                     |                Mollie (iDEAL)
      Brains + Axon (speech)   |
         |                     |
         +----> cloud only for testing or a GPU-less machine, and
         |      only with cloud consent: Grok LLM via Brains;
         |      cloud speech via Axon's speech routing (never a
         |      load-based backup or spill)
         |
  WOMB (photo -> GLB avatar + wearables) <--- Birth creator UI in Aura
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
revocation, and returns a **`sessionid` valid for that one Axon
connection only** (decided 2026-12-14), together with the
participant context Axon needs (`id` / `type` / `name` / `world`,
plus map version/hash for a world entry). For a clone it also
returns `voiceid` / `voicesampleref` — the voice context Axon
needs for TTS. Persona text, memories and balance are **not** in
the resolve result; Brains fetches the clone record itself via
its own API access, and its memories are its own (§2.3). User
resolve is a **separate API method**, not an extension of
`persona`. The same token value under
two Api-Tokens means two different rows; resolve always scopes
by token first. One login identity per row in v1.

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
  can impersonate every clone. Who may start a brain is
  **decided (2026-12-14)**: maintainer/world-operator authority
  via the API; manual config on Dirk's machine is acceptable
  for the MVP; each clone has its own scoped `userid`.
- Speech-provider keys live with Axon's speech implementation
  (in-process module config, or the shared Cortex speech
  service), never in Brains, clients, or the API. LLM provider
  keys live in Brains only.
- Per-connection session: the `sessionid` the API returns at
  user resolve (above) is valid for that one Axon connection
  only (decided 2026-12-14), so the long-lived `userid` token
  is presented once, at hello.
- Clone data is biometric and intimate (face, voice, persona,
  memory). Record permissions default private; the API enforces
  ownership server-side on every clone fetch; owners get
  export and full delete. Avatar file authorization is **decided
  (2026-12-14)**: signed URLs; Womb serves directly (§8.2).

---

## 7. Who stores what

| Data | Stored where | Written by | Read by | Notes |
|---|---|---|---|---|
| Maintainers, users, clones (`users`) | Yvonta API / MariaDB | Apps/dashboard via API; clone rows by owner/maintainer | API itself; Brains (clone row); Axon only via resolve result | One table, `type` says which; login-identity and clone fields on the row |
| Api-Tokens, sessions | Yvonta API / MariaDB (`apitokens`, `sessions`) | API at issue/login | API at auth | Hashes only, shown once |
| Persona/role text, personavars, voice/avatar references, consent, stewards | Clone row in `users` | Owner/maintainer via API | Brains (fetch + assemble); `persona` compatibility fetch | API returns raw; Brains renders/assembles |
| Memories / history | **Brains-local store** (the clone's own machine) | Brains (extraction, locally) | Brains (recall for prompt) | **Decided 2026-12-14:** the clone keeps its own history locally and cannot be made to forget; no API table, no API endpoint, no write-back |

| Worlds, members, rules | Yvonta API (`worlds`, `worldmembers`) | World owner/editors via API | Axon (presence/audio subset), Brains (behaviour subset), clients | One definition, two readers |
| Map geometry | Yvonta API (`mapversions`, JSON per version) | Owner/editor draft → publish | Axon (load + compile, pinned per reality), Brains/clients under membership | Immutable once published; hash = ETag/cache key |
| Credits balance + ledger | Yvonta API (`users.balancecredits` cache, `creditledger` truth) | Payment webhook (credit), usage report (debit) | Maintainer dashboard, Brains balance check | Append-only ledger; integer credits |
| Purchases, usage reports | Yvonta API (`purchases`, `usagereports`) | Webhook; Brains reports | Maintainer, Dirk (cost insight) | Usage report idempotent per request id |
| Audit / failed logins | Yvonta API (`log`) | API | Dirk/maintainer | Never credential values |
| Avatar GLBs + wearables | Womb (or file-storage service) | Womb generation/fitting | Clients (Aura incl. its Birth creator/EgoLink) | API holds only `wombavatarid`, `avatarurl`, selected wearable names |
| Voice samples / cloned voices | Cortex / speech-service side, referenced from clone row | Voice-cloning flow (speech side) | Axon, via `voiceid` + `voicesampleref` in the participant context at resolve, for TTS | Samples not in MariaDB; voice context goes to Axon, persona/memories do not |
| Provider keys | LLM keys on the Brains machine; speech keys with Axon's speech implementation | Dirk/operator config | Brains (LLM); Axon speech implementation (speech) | Never the API, clients, or logs |
| Clone credentials (`apikey + userid` per clone) | Brains machine, with brain config | Provisioned via API by maintainer/world-operator authority (decided 2026-12-14; manual config on Dirk's machine OK for MVP) | Brains at hello + API calls | Revocable per clone; no shared service key |
| Live presence, movement, rooms, hearing sets | Axon RAM only, per reality | Axon integration of intent | Participants as nearby updates | Gone on restart; positions reset to spawn **[DECISION: persistence]** |
| Live conversation history window | Brains RAM per clone (text) | Brains, from text Axon delivered | Brains prompt assembly | Durable form is Brains' local history store |
| Compiled map | Axon RAM (cache by geometry hash) | Axon `map` module at reality start | Axon tick | Optional on-disk cache; source is API JSON |
| Render scenes/assets | Clients / world content (`renderassetref`) | World authors | Aura/EgoLink/Afterlife | Axon never sees render geometry |
| Photos uploaded for avatar creation | Womb processing; **not retained after generation unless the user chooses to keep it** (decided 2026-12-14) | User via Aura's Birth creator/app | Womb pipeline | Personal data; consent and deletion policy apply |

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
   a maintainer is approved, is API finishing work.
   **Decided 2026-12-14:** manual or approved signup in v1
   (self-service later), one Api-Token per app, account login
   session 30 days; the login `sessionid` travels as a cookie
   alongside the `Api-Token` header.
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
   create/edit/list; today only the `persona` fetch is proven):
   the API inserts a `users` row with `type=clone`, `ownerid`
   set, name, persona/role text, personavars, consent flags,
   and no password. Voice and avatar references are bound in
   flows 8.2 and the voice-cloning step on the speech side (Axon/Cortex speech, §9.3).
5. The API issues the clone's own `userid` login token under
   the same Api-Token, so a brain can log in to Axon as the
   clone. The token is provisioned to the Brains machine that
   will host the clone under maintainer/world-operator authority
   via the API (decided 2026-12-14; manual config on Dirk's
   machine is acceptable for the MVP) and stored there with the
   brain configuration — never shipped in a client build.
6. Optionally the clone is made a member of a world
   (`worldmembers`, any `users.type`), given a home world
   (`worldid` on the clone row), and marked resident.

Result: one maintainer who pays, one user who plays, one clone
who can be embodied — three rows in one table, two login
tokens, one api key. Revoking either token, or disabling a
row, cuts that participant off without deleting anyone.

### 8.2 Create an avatar (Womb, via Aura's Birth creator or an app)

1. The user opens the character creator — **Birth, incorporated
   into Aura as a UI made in C** (decided 2026-12-14) — or
   another app's creator, and uploads a face photo, choosing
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
4. The creator shows the result so the user can judge
   likeness and outfit. In the product flow, the app then
   stores the reference — `wombavatarid`, `avatarurl`, selected
   wearable names — on the clone (or user) row via the API.
   The GLB itself stays at Womb/file service; the API never
   stores the blob, and nothing travels Base64 through records
   anymore.
5. From then on, any client that must show this clone fetches
   the body + wearables from Womb/file service and renders
   them. Axon and Brains never load the GLB. Avatar generation
   generation is included in v1 (decided 2026-12-14, with the
   avatar-authorization decision: signed URLs, Womb serves
   directly).

Consent note: the photo is personal data, and cloning another
person needs that person's consent or a steward (§14). Photo
retention at Womb is **decided (2026-12-14)**: the uploaded photo
is not retained after generation, unless the user chooses to
keep it.

### 8.3 Talk to a clone, one to one

Actors: user in Aura/EgoLink, one clone brain in Brains, Axon
(with its speech implementation), the API, Cortex (Ollama for
Brains; Whisper/Chatterbox as the shared speech service Axon
calls). Cloud providers appear only in a test or GPU-less
deployment, never as load backup.

1. **Brain joins.** Brains starts the clone's runtime (one
   process for this one clone): it
   fetches the clone row from the API
   (Api-Token + clone `userid`; `persona` today, dedicated
   clone-row endpoint by design — there are no memory endpoints),
   loads the clone's own local history/memories, reads the consent flags,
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
   any mixing, once for this utterance. **Partial transcripts
   stream to Brains while the user is still speaking**, so the
   clone can start thinking sooner; the end-of-speech marker
   (type 3) and the final text confirm and close the utterance. Movement intent (type 4)
   from either side is integrated authoritatively and answered
   with nearby state. (Were the hearing set humans only, the
   same PCM would simply be relayed, with no STT at all.)
4. **Brain listens and decides.** Brains receives the partial
   transcripts as they stream and the final
   text (type 1) — it never receives the user's PCM in a normal
   conversation. It decides whether and how to respond, and sets
   the clone's listening/thinking state through Axon so the user
   sees responsiveness before the voice starts.
5. **Brain thinks.** Brains assembles the prompt itself:
   persona + its own selected local memories + relationship notes + context
   variables (location, room, conversation partner, nearby
   participants, datetime) + live text history window. It streams
   the LLM from Ollama in Cortex (Grok only on a test or
   GPU-less deployment, never on spill). No prompt
   or clone data passes through the API or Axon; if it goes to
   the cloud, it leaves from Brains under the consent flag.
6. **Clone speaks — as text, then Axon voices it.** Brains
   streams its reply text sentence by sentence (type 1). Axon
   synthesises **once for this utterance and voice**
   (Chatterbox via the shared Cortex speech service; a cloud
   speech provider only for testing or a GPU-less deployment,
   and only with consent), streaming PCM 16000 to the user's client with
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
   appends the conversation and extracted memories to its **own
   local history** during the session and at the end (§8.7) —
   from the text it received and sent, not from audio. Nothing
   is written back to the API.
9. **Leave.** User and/or brain send bye type 6 (empty
   payload) or disconnect. Axon removes the participant,
   nearby gets a leave update, credentials and live state are
   freed. Nothing is flushed from Axon; the conversation
   survives in Brains' local history, so the clone can pick up
   where it left off next time.

If the balance check fails before spending, no new AI work
starts: the clone finishes its in-flight turn, delivers one
graceful line, then is present-but-quiet or rests, per
maintainer/world policy (decided 2026-12-14). Human conversation through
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
   brain (its own process) hellos with its own `apikey + userid`
   and is placed like any participant. Within one reality a
   clone has exactly one copy: a duplicate hello for a
   participant already present in that reality is refused
   (decided 2026-12-14). **Across different worlds or realities
   the same clone can have multiple copies** — one copy in each.
   Brains on different machines host clones in the same
   reality without Axon or the API caring which machine; the
   resident clones of one reality run on one machine.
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
   set — the conversion is not repeated per clone. Partial
   transcripts stream to the brains as the human speaks; the
   final text confirms each turn. A brain
   "hears" exactly the text a participant at its clone's
   position is entitled to — no eavesdropping on the next room.
   Brains arbitrate the floor between clone **processes** via
   Axon's speaking-state packages (type 7+, JSON) — one speaker per
   group, cooldowns, chatter budgets, autonomy level from world
   rules: `silent`, `responsive`, `social`, `resident` (defaults
   decided 2026-12-14: responsive generally, social in
   family-home shared rooms, silent at night), so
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
   exchange costs text/LLM work only. Clone-to-clone conversation
   is **on**, with a small hourly budget, living room only
   (decided 2026-12-14); human barge-in always wins. A brain
   **always remembers** what it hears (§8.7 — it cannot be
   turned off); a visible listening/recording indicator is
   relayed by Axon and rendered by clients, and Aura shows one
   short notice on entering a world whose clones remember
   conversations, like people do (decided 2026-12-14).
8. **Leaving and staying.** Visitors bye and are gone.
   Resident brains stay connected, sleep/wander/chatter within
   budget when the reality is empty, and reconnect with fresh
   hellos after a Brains or Axon restart. Idle presence costs
   no AI credits; spending happens only when speech is actually
   converted (Axon) or a clone actually thinks (Brains), debited
   to its maintainer (§8.5) — never silently to a visitor.

### 8.5 Credits: buy → balance → Brains usage → debit

1. **Buy.** The maintainer, logged in to the dashboard, chooses
   a credit pack and pays through hosted checkout — **Mollie
   first (iDEAL)**, decided 2026-12-14: **1 credit = €0.01**,
   packs, **no expiry**, free sandbox test credits; family
   subscription first (Yvonta as maintainer), developer credits
   later. The API records a `purchases` row as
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
   deployed the clone. **The maintainer pays** for both LLM and
   speech usage.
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
   ledger debit, in one transaction. **Usage-report rules decided
   2026-12-14:** `requestid` idempotency (a retry after an outage
   hits the unique request id and debits nothing), a **24-hour
   late-report window**, and the **balance never goes negative**.
   A failed provider request is not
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
logging). **Decided 2026-12-14: trusted machines only in v1** —
outside developers do not run their own Brains machines until a
stronger trust model (signed reports, spot checks) exists.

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

### 8.7 Memory: the clone's own, local to Brains

**Decided 2026-12-14 — this section replaces the old API
write-back design.** The clone — Brains — keeps its own history
**itself, locally**. It remembers who it talked to and when, and
learns from previous conversations. **That cannot be turned
off**; it cannot be with people either.

1. **During conversation**, the brain knows what was said: it
   received the hearing-set speech as Axon's STT text (partials
   while the human speaks, final text confirming the turn) and
   sent its replies as text. It appends the conversation to its
   **local history store** — there is no transcript write-back
   to the API, no "don't remember this visit" option, no 90-day
   retention default, and no quiet-room transcript-off memory
   rule.
2. **Extraction is Brains work, locally.** After a conversation
   (or periodically), Brains uses its AI to extract what is
   worth remembering — facts, events, preferences, relationship
   notes, summaries, with importance and provenance (which
   conversation, about which user) — into its local memory.
   The API stores none of this and extracts nothing; the API
   data model has no `memories`/`transcripts` tables (10 tables
   in total).
3. **Recall is Brains work too.** When a clone next talks,
   Brains selects from its **own local** memories (importance/
   recency ordered, bounded) and assembles them into the prompt
   with persona and context variables. Selection intelligence —
   what this conversation partner, place, and moment call for —
   lives in Brains.
4. **Crash protection.** Local history/memory writes carry a
   local `requestid`, so a crash or restart never doubles an
   entry.
5. **Rights, restated for local memory.** Deleting a clone
   deletes its local history with it; revoking its token stops
   its brain without the API holding any of its memories in the
   first place. Who may read a clone's memories of a user, and
   export rights, remain product policy questions in the still
   open policy range (§16, consolidated items 34–44) — but the
   storage fact is settled: the memories are the clone's own,
   on its Brains machine.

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
| 7+ | welcome, state, error, join/leave, recording indicator, redirect | mostly Axon → participant | JSON control payloads (decided 2026-12-14: types 7+ with JSON, shared by Aura, EgoLink and Brains; speaking-state packages carry between-process arbitration) |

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
  `persona`. Legacy remote-storage methods retire.
- **Axon-facing surface is minimal**: user resolve — a separate
  method (not `persona` extended): Axon presents
  `apikey + userid`, the API answers whether the participant has
  permission and returns a `sessionid` valid for that one Axon
  connection, plus the participant context Axon needs
  (`id`/`type`/`name`/`world` + map version/hash, and
  `voiceid`/`voicesampleref` for a clone) — and
  world/map fetch, a balance check before metered speech work,
  and Axon's idempotent speech usage report. Nothing else. No
  persona, no memories, no balance cross this boundary.
- **Brains-facing surface**: clone-row fetch (persona/voice/
  avatar/consent), balance check, idempotent usage report,
  consent read. **No memory or transcript methods** — Brains'
  history is its own, local (§8.7). Authenticated by Api-Token +
  clone `userid`, outbound from local Brains machines; the API
  never calls into Brains and never depends on its source IP.
  Canonical host for all of this: **`https://yvonta.net`**.
- **Maintainer surface**: dashboard for tokens, credits,
  usage, invoices; clone/world/map management for owners and
  editors. Map geometry read/write as in §8.6.
- **Legacy form endpoints** (`llm.php`, `tts.php`, STT, voice
  cloning) exist today and retire as Brains (LLM) and Axon's
  shared speech conversion take over; avatar
  form endpoints align with Womb's own API or retire in favour
  of it (decided 2026-12-14: **Womb serves directly**, no PHP
  proxy in front of it).

### 9.3 Brains ↔ LLM providers, and Axon ↔ speech providers

Two separate provider contracts — do not merge them:

- **Brains ↔ LLM providers (LLM only, for Axon conversations).**
  Direct calls only. Cortex is the route (Ollama LLM); Grok only
  for testing or a machine deployed without a GPU, consent
  permitting, with session stickiness — **never a load backup**.
  Streaming LLM tokens in, reply text out sentence by sentence.
  LLM provider keys in Brains only; a maintainer's Api-Token and
  a clone's `userid` token are never forwarded to a provider.
- **Axon ↔ speech providers (STT/TTS only).** Axon owns this
  contract. Implementation **decided (2026-12-14)**: Axon owns and
  directs STT/TTS but calls **Cortex as the shared speech
  service** (Whisper STT, Chatterbox TTS/voice cloning). Cloud
  speech (ElevenLabs) only for testing or a GPU-less deployment
  and only where `consentcloud` allows (`ownhardwareonly` stays
  local) — **never a load backup or spill**.
  PCM 16000 at both edges; **partial STT results stream to Brains
  while the human is still speaking** and the final text confirms
  the turn; TTS starts at utterance start if a human is in the
  hearing set, sentence-by-sentence (a human entering
  mid-utterance hears from the next sentence; clone-only audience
  = no synthesis — decided 2026-12-14). The clone voice cache is
  **session-only**, dropped when the clone leaves or the reality
  ends. Speech provider keys live with the speech
  implementation only. Voice cloning itself remains a speech-side
  flow; the resulting `voiceid` / `voicesampleref` reaches Axon
  through the API participant context (§6.1).

 Clients ↔ Womb

Generate (photo + macros → GLB + avatar id), then wearable
GLBs by avatar id + wearable name, catalogue of available
wearables, fitted on first request and cached. Clients load
body + wearables together on one skeleton and swap wearables
without reloading the body. Birth was the browser proof of this
contract; the product creator is Birth incorporated into Aura,
and Aura's wearable loading follows the same shapes.
Authorization for Womb calls is **decided (2026-12-14)**: signed
URLs, Womb serves directly, the uploaded photo is not retained
after generation unless the user chooses to keep it, and avatar
generation is included in v1.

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
| 1 | **Yvonta API** finishing: `users`/sessions/tokens, clone rows, userid issuance/resolve + security, worlds/maps, credits buying + usage-report debit (LLM from Brains, speech from Axon), consent; then C + MariaDB rebuild beside PHP (10-table model; no memory/transcript tables) | Decisions in `yvonta-api-design.md` §12; secrets out of server code before any repo sharing | Everything: Axon hello, Brains clone data/metering, maintainer credits | Dirk's order, first. Legacy AI/storage endpoints retire as replacements land, not before |
| 2 | **Axon** (voice + shared speech conversion): buspackage definitions + hello/bye + movement state; auth forwarding + mock API; voice relay + rooms + spatial; shared STT/TTS via the shared Cortex speech service (decided); realities + maps; cleanup removing the old in-Axon *thinking* (LLM/persona) modules | API user resolve (incl. clone voice context) + world/map fetch (mock implements the shape meanwhile) | Brains joining as a text participant; two humans talking with no conversion | Dirk's order, second. Santa keeps working until Brains + Axon speech can take over, then the thinking modules move out |
| 3 | **Brains** *(inserted)*: design + skeleton (one clone joins, replies in canned text); direct Cortex **LLM** pipeline (cloud only for test/GPU-less); clone data + **local** memory + LLM metering; between-process arbitration/autonomy/clone-to-clone (text); resident clones + scaling by many processes | Axon hello/text relay + speech conversion; API clone/balance/usage surface (no memory surface — history is Brains-local); Cortex Ollama running (mock LLM while it is offline) | Talking clones; retiring legacy PHP LLM endpoints | Inserted between Axon and Womb by the 2026-12-13 decision; speech duties removed by the 2026-12-14 amendment; one clone per process (2026-12-14) |
| 4 | **Womb**: wearable/API shape alignment with clients, avatar reference flow into the API, authorization (signed URLs, decided) | API clone row + avatar reference; client needs (Aura incl. its Birth creator/EgoLink) | Product-quality bodies in every client | Dirk's order, third (fourth with Brains inserted). Womb already generates; this is alignment, not a rewrite |
| 5 | **Aura**: hello auth fixes (send hello, rename field to `userid`, real credentials), wearable loading, idle/camera work | Axon protocol; Womb wearables; API-issued user token | Dirk's own client as a full participant | Dirk's order, fourth (fifth with Brains inserted). Small hello fixes may need to land with Axon step 1 where shapes change |
| — | **Birth**: **incorporated into Aura as a UI made in C** (decided 2026-12-14) — not a separate step | Womb API only | The character-creator function inside Aura | The standalone JS web app does not grow and is not the product path; it was a concept/test client for Womb |
| — | **EgoLink** alignment *(parallel)*: hello added, legacy AI/storage calls retired, SDK credit/balance surface | API + Axon shapes as they land | Outside Unity developers | Moves with the API/Axon steps that change shapes; `persona` spelling kept |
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
only if that machine were GPU-less, which it is not), the Yvonta API with MariaDB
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
4. Photo → Womb (via Aura's Birth creator or a curl-shaped call) → body GLB +
   one clothing wearable; reference stored on the clone row.
5. Brains fetches the clone row, starts with its (empty) local
   history, checks balance,
   hellos to Axon as the clone, joins a private reality.
6. User client hellos, joins the same reality, renders the
   clone's GLB, sees it nearby; movement intent moves both
   avatars authoritatively.
7. User speaks; Axon runs shared STT once on the utterance,
   streams partial transcripts to Brains while the user speaks
   (so thinking can start), and the final text confirms the
   turn; Brains prompt assembly →
   LLM → reply text sentence by sentence → Axon TTS once for
   the utterance/voice → PCM to the client; client plays it
   with lip-sync and subtitles (the same text). Answer starts
   in under ~1 second, measured at the boundaries.
8. Axon reports speech usage and Brains reports LLM usage; API
   debits the maintainer; ledger and balance agree. Balance
   check demonstrably stops spend at zero with a graceful clone
   line.
9. Brains appends the conversation + at least one extracted
   memory to its **local** history; on the next session, local
   recall puts it in the prompt and the clone demonstrably
   remembers.
10. Both bye cleanly. Restart Axon mid-test: participants
    reconnect and the conversation context survives in Brains
    (locally). Restart Brains: clone leaves and rejoins;
    humans are unaffected.

**Acceptance checks:** hello refused on bad `apikey`/`userid`
and rate-limited; no credential in any log; two human clients
talk with Brains stopped, zero credits spent and no STT run;
a second clone joining the hearing set does not cause a second
STT of the same utterance, and clone-to-clone text with no human
present runs no TTS; room test
with a one-room map (inaudible outside) if the map step has
landed, otherwise bounds-only stated as such; usage report
retry debits once; cloud use never happens for a
no-cloud-consent clone, and never as a load spill for any clone.

**Out of the MVP:** outside maintainers, real payment checkout
(manual grant instead), multiple realities/hosts, multiple
Brains machines, clone-to-clone chatter, resident autonomy,
Afterlife content, position persistence, avatar
marketplace anything. Each enters through the build order in
§10, in approved steps. (UDP voice is not on this list: it is
excluded entirely — WebSocket only, decided 2026-12-14.)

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
  machines. Voice stays **WebSocket-only at every step — no
  UDP** (decided 2026-12-14: UDP is not compatible with the
  web). Placement model **[DECISION]**: client directed by the API
  (best control, needs placement/heartbeat API surface) versus
  any-Axon accepts and may redirect (simpler client, needs a
  redirect message). Design it when a second host is real.
- **Clone-mind load (Brains).** Per live clone: text history,
  LLM provider streams, arbitration. Scale by adding Brains
  **processes** (decided 2026-12-14: **one clone per process**)
  and Brains machines, each with its own Cortex, hosting clones
  into the same realities. Decided: who may start a brain is
  maintainer/world-operator authority via the API (manual config
  on Dirk's machine OK for the MVP); machine-off = its clones
  are simply away (no adoption in v1, no cloud spill — a clone
  is never "spilled" to the cloud under load); the resident
  clones of one reality run on one machine, and arbitration
  between their processes runs via Axon's speaking-state
  packages. A clone can have copies in different realities at
  once (one copy per reality).
- **Speech-conversion load (Axon).** Shared by design: one STT
  per human utterance and one TTS per clone utterance/voice,
  shared by the whole hearing set. This is the 2026-12-14
  efficiency gain, stated qualitatively: under per-brain
  conversion, N clones in a set duplicated the same STT (and
  each clone synthesised privately); now conversion cost is
  independent of how many clones listen. Load scales with
  utterances, not participants; it lives in Axon's speech
  responsibility, calling the shared Cortex speech service
  (placement decided 2026-12-14).
- **LLM load (Cortex/cloud).** Brains routing: Cortex (Ollama)
  is the route, with session stickiness. There is **no spill to
  Grok under load** — Grok is only for testing or a GPU-less
  deployment (decided/corrected 2026-12-14). Chatter budgets and
  the credit balance are the cost brakes; autonomy levels decide
  how much thinking a world asks for.
- **Record load (API/MariaDB).** Hot paths are small and
  indexed: hello resolve by (`apitokenid`, `userhash`),
  balance read, idempotent usage insert + debit, map fetch by
  version/hash with ETag caching. (No memory recall path: clone
  history is Brains-local.)
  Credits are integers, the ledger append-only; nightly jobs
  purge old auth failures and
  verify balance equals ledger sum. Backups and a tested
  restore before outside developers; binary logs for
  point-in-time recovery once credits are real money.
- **Body load (Womb).** Generation is Blender-expensive and
  cacheable: fit wearables on first request, serve GLBs as
  files thereafter. Clients cache bodies; Axon/Brains never
  touch them, so avatar popularity never loads the voice path.

Latency budgets keep the layers honest: Axon relay adds tens
of milliseconds; the clone answer target is under ~1 second
end to end, owned by Brains (streaming partial transcripts so
thinking starts while the human still speaks, sentence
pipelining, warm connections, co-location with Cortex,
listening/thinking state to hide what remains).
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
| Cortex LLM down / overloaded | Clone goes honestly quiet, keeps moving, retries with backoff. **No spill to Grok** (test/GPU-less only). Human relay and Axon speech unaffected | That clone's partners |
| Speech service down / overloaded | Human↔clone conversation degrades honestly (typed chat type 1 still works, clones still talk to clones in text). **No spill to cloud speech** (test/GPU-less only). Human-to-human PCM relay unaffected | Humans talking with clones |
| Cloud provider down | The affected side falls back local (Brains LLM / Axon speech) or winds the turn down; failed requests are not metered | That clone's partners |
| API down while brains run | Live clones continue on cached clone data; usage reports queue in Brains and retry idempotently; local history is unaffected (it never depended on the API); new clone starts may wait | Maintainer accounting, delayed not lost |
| Credits exhausted | Pre-spend check fails; Brains winds the clone down gracefully, in-flight turn finishes. Axon and humans unaffected; hello never refused for money | Clone's partners; maintainer notified |
| Slow/dead participant connection | Backpressure drops movement first, then voice for that recipient; one bad connection never stalls a reality | That participant |
| Bad map / hash mismatch / no map | Reality runs bounds-only and logs loudly; voice between present participants never blocked | World owner; degraded rooms/collision |
| Duplicate clone hosting (same reality) | Second hello for a participant already present **in that reality** refused (decided). Copies of the same clone in *different* realities are allowed and are not duplicates | The second brain |
| Revoked token mid-session | **Decided:** Brains notices at its next API check and stops the clone neatly; refusal at next hello; explicit push to Axon to drop the participant is the stronger form, later | That participant |
| Payment webhook replayed/forged | Unique provider payment id credits once; unverified webhooks credit nothing | Nobody; ledger stays true |
| Usage report retried/late | Unique request id debits once; late reports accepted within the 24-hour window; **balance never goes negative** (decided) | Maintainer sees it in ledger |
| Womb down / generation fails | Existing avatars keep rendering from cache/file service; new creation waits or retries; talking clones unaffected | User creating an avatar |
| Brains machine off (resident clones) | Its clones are simply absent (decided: no adoption in v1, no spill); world and humans continue | World visitors see clones missing |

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
  it to hear. Worlds with resident clones disclose that speech
  in clone earshot is transcribed and **remembered — clones
  remember conversations, like people do, and that cannot be
  turned off** (decided 2026-12-14). Aura shows **one short
  notice** to that effect when a user enters such a world
  (decided 2026-12-14).
- **Cloud consent** (`consentcloud` / `ownhardwareonly`) is
  stored on the clone row and applies to cloud LLM **and any
  cloud speech processing**: enforced in Brains' LLM routing and
  in Axon's speech routing alike. **Decided 2026-12-14: the
  default is `ownhardwareonly`; cloud only by explicit opt-in;
  missing consent = own hardware only** — and cloud use itself is
  only for testing or a GPU-less deployment, never a load
  backup. Consent is refreshed on a TTL; revocation takes effect
  at the next refresh or a refused hello.
- **Cloning another person**, including deceased loved ones,
  needs a clear policy: who may create, steward, pause,
  restrict, delete; how disputes and takedown work. The API
  supports stewardship and takedown; Brains stops embodying a
  revoked clone **[DECISION: policy]**.
- **Children** in family-friendly worlds: policy is still
  **open** (consolidated items 34–44) — nothing here decides
  content, retention, or autonomy defaults for children.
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
  Brains — C decided 2026-12-14): function names in capitals as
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
- **Shared config mechanism (decided 2026-12-15):** every C
  application in the ecosystem — the Yvonta API, Axon, Brains
  and Aura — loads its configuration the Yvonta API's way,
  through a `CONFIG` module in the API's shape. Load order:
  built-in defaults → a `key=value` config file (lowercase
  keys, no underscores, `#` comments) whose path comes from a
  `--config` argument, with an `<APP>_CONFIG` environment
  fallback and a default `./<app>.conf` → environment
  variables as the override layer only, named `<APP>_<KEY>`
  in capitals (`YVONTA_` for the API, `AXON_` for Axon,
  `BRAINS_` for Brains, `AURA_` for Aura). No application
  invents its own config mechanism, and no setting is read
  through scattered `getenv` calls.
- **Database and JSON names:** all lowercase, no underscores,
  no camelCase — tables, fields, indexes, enum values, and
  geometry/rules keys alike.
- **Spelling is protocol:** `persona` (API method; spelled
  `presona` until the coordinated rename of 2026-12-20),
  `userid` / `apikey` (hello fields), and existing load-bearing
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

Updated 2026-12-14: Dirk answered the consolidated decisions
(items 1–33 and 45–48 in `yvonta-decisions-all.md`). The decided
items are **closed** below with the decided wording. Items in
the consolidated 34–44 range remain **open** — listed at the end,
undecided; nothing here closes them.

### Decided / closed (2026-12-14)

**Identity and API**

1. **Canonical API host** — `https://yvonta.net`, pointing to a
   VPS. The port-80 HTTP redirect exists only to redirect website
   visitors.
2. **User-resolve shape** — a **separate API method** (not
   extending `persona`): Axon asks the API whether the participant
   in the hello (`apikey + userid`) has permission; the API
   returns a `sessionid` to Axon, plus the participant context
   Axon needs (for a clone also `voiceid`/`voicesampleref`).
   No persona, no memories, no balance to Axon.
3. **`userid` token rules** — the returned `sessionid` is valid
   for that one Axon connection only. (`userid` itself is
   long-lived and revocable by owner/maintainer, stored hashed;
   one `userid` per `users` row in v1.)
4. **Maintainer signup** — manual or approved signup in v1
   (self-service later), one Api-Token per app, account login
   session 30 days.
5. **How the server knows the user** — the login `sessionid`
   travels as a cookie, alongside the `Api-Token` header
   identifying the app.

**Credits and money**

6. **Payment + pricing** — Mollie first (iDEAL), **1 credit =
   €0.01**, packs, no expiry, free sandbox test credits; family
   subscription first (Yvonta as maintainer), developer credits
   later.
7. **Usage-report rules** — Brains reports LLM usage, Axon
   reports speech usage; `requestid` idempotency, **24-hour
   late-report window**, **balance never negative**, **trusted
   machines only in v1**; the maintainer pays both.
8. **Insufficient credits** — finish the in-flight turn, one
   graceful line, then present-but-quiet or rest; maintainer/
   world policy chooses; never a sales line to visitors.

**Speech conversion (Axon)**

9a. **Speech module placement** — Axon owns and directs STT/TTS
    but calls **Cortex as the shared speech service** for the
    heavy Whisper/Chatterbox work.
9b. **When TTS starts** (mixed audience) — at utterance start if
    a human is in the hearing set then, sentence-by-sentence;
    a human entering mid-utterance hears from the next sentence;
    clone-only audience = no synthesis.
9c. **Partial STT delivery** — **yes: partial transcripts stream
    to Brains** while the human is still speaking, so the clone
    can start thinking sooner; the final transcript confirms
    the turn.
9d. **Voice cache retention** — session-only; dropped when the
    clone leaves or the reality ends.

**Brains and clones**

9. **Brains stack and shape** — **C** (pure C11, Dirk's style);
   **one clone per process** (scaling = many processes); a clone
   **can** have multiple copies, one in each of different worlds
   or realities (within one reality, duplicate hello refused);
   machine-off = its clones are away, no adoption in v1.
10. **Who may start a brain** — maintainer/world-operator
    authority via the API; manual config on Dirk's machine
    acceptable for the MVP; each clone its own scoped `userid`;
    no shared service key that can impersonate all clones.
    Mid-session revocation: Brains notices at its next API check
    and stops the clone neatly; refused at next hello; direct
    push-drop via Axon later.
11. **Speaking arbitration** — between processes via Axon's
    speaking-state packages (packet types 7+, JSON); the resident
    clones of one reality run on one machine; human barge-in
    always wins; clone-to-clone **on** with a small hourly
    budget, living room only. **Autonomy defaults:** `responsive`
    generally, `social` in family-home shared rooms, `silent`
    at night.
12. **Memory — the clone keeps its own history, locally, and it
    cannot be turned off.** Brains remembers who it talked to
    and when and learns from previous conversations, like
    people. No "don't remember this visit", no 90-day transcript
    retention, no quiet-room transcript-off rule, no
    memory/transcript write-back to the API (no such endpoints;
    the API data model drops those tables, 12 → 10). Local
    `requestid` duplicate protection against crash/restart
    doubles. Prompt assembly uses Brains' local history.
17. **Movement numbers** — 10 Hz tick, 30 m nearby, 20 m hearing,
    speed caps, `gain = clamp(1/(1+d),0,1)` tuned by ear;
    presence across rooms see-but-not-hear. (Also settled
    2026-12-14: what brains receive — text, including streaming
    partial transcripts, never audio.)
18. **Voice transport** — WebSocket/TCP; **no UDP path** (UDP is
    not compatible with the web, which is why WebSockets were
    chosen). Human PCM only; clones/Brains exchange text.
20 (part). **Control payloads** — packet types 7+ with JSON
    payloads, shared by Aura, EgoLink and Brains; audio and
    movement stay binary.

**Consent**

13. **Cloud-consent default** — `ownhardwareonly`; cloud only by
    explicit opt-in; missing consent = own hardware only.
    Provider-routing correction: Grok and ElevenLabs are **only
    for testing, or for a machine deployed without a GPU** —
    never a load-based backup or spill. **Recording/remembering:**
    clones remember conversations like people do; Aura shows one
    short notice to that effect when a user enters a world whose
    clones remember (decided 2026-12-14).

**Bodies and clients**

21. **Avatar file authorization** — signed URLs; Womb serves
    directly; the uploaded photo is not retained after
    generation unless the user chooses to keep it; avatar
    generation included in v1.
22. **Birth scope** — neither a growing web app nor just a test
    client: **Birth is incorporated into Aura as a UI made in
    C**; the standalone JavaScript web app does not grow, and
    its character-creator function becomes part of Aura.
    (Aura facts decided the same day: no body = a ghost,
    "spook"; an absent clone is simply not there; credits are
    NOT displayed in Aura; AEC is necessary in Aura.)

### Still open (consolidated items 34–44 — not decided)

14. **Cloning another person / created-after-death policy** —
    creation, steward, dispute, takedown, including after death.
    (Consolidated item 35.)
15. **Children in worlds** — content, retention, autonomy
    defaults. (Consolidated item 36.)
16. **First world + MVP client** — proposal: small family home,
    Dirk's own circle, invite-only; EgoLink/Unity first, Aura
    follows. (Consolidated item 34.)
19. **Map editing** — REST vs JSON-RPC, Axon service token for
    map reads, editor role vs owner-only, one map per world v1,
    publish warn-vs-reject, hot-reload notify. (Consolidated
    item 39.)
20 (rest). **Axon placement model** when a second host is real;
    `PERSONASERVER_*` → `AXON_*` env-prefix cleanup.
    (Consolidated item 43. The env-prefix part was decided
    2026-12-15: `AXON_*` remains, as the override layer of the
    shared config mechanism — §15, consolidated item 51.)
23. **Product client emphasis** — Aura (C) versus Unity
    (EgoLink + persona-cloning + Afterlife) for the first public
    slice, and what persona-cloning and Afterlife each own as
    products versus shared SDK/world content. (Consolidated
    items 34/40 range.)
24. **Legacy deprecation schedule** — PHP AI endpoints and
    remote-storage methods: SDK update, hard cutoff, or
    compatibility shim (not in the API). (Consolidated item 44.)
    Also open in the same range: world time (37), legal review
    (38), public worlds (40), romantic/sexual clone policy
    boundary (41), support signposting (42).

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
| `Yvonta/egolink` | Public Unity API client package (`Runtime`, `package.json`), 11 commits; description: avatar creation, TTS/STT, LLM responses, voice- and persona cloning; CC0 | Method-level facts (`register`/`login`/`balance`/`persona`, `Api-Token`, `sessionid`, legacy storage and AI endpoints, Axon socket without auth) are client-proven per `yvonta-api-design.md`, read 2026-12-12 — not re-verified file by file here |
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

**Inferred:** `persona`'s `role` is persona/system-prompt text
and `voice` a TTS voice id; `balance` is credits; both
`yvonta.net` and `yvonta.com` reach the same backend; the
documentation vault's "Brains" memory concept and Dirk's
Brains project point the same way without proving an
interface.

**Missing / design only:** user resolve, clone CRUD, world/map
records and endpoints, credits
buying, usage-report debiting, hello auth in Axon/EgoLink,
bye/movement handling in Axon, rooms/spatial relay, realities,
all of Brains, resident clones, placement, and every still-open
item in §16. (Memory/transcript *endpoints* are not missing —
they were removed by design on 2026-12-14; clone history is
Brains-local.) The MVP in §11 is the path that turns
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
  against the 10-table model, imports maintainers/users/
  clones/balances into the one `users` table (password
  migration **[DECISION]**: forced reset vs verify-and-rehash),
  keeps the JSON-RPC envelope identical so shipped clients do
  not break, and PHP switches off when only legacy AI remains
  on it.
- **Protocol spellings** (`persona`, Aura's hello field name,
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
participants (Brains on Cortex; cloud LLM only for testing or a
GPU-less machine, with consent — never a load backup), bodies
made from photos (Womb; the creator is Birth, incorporated into
Aura as a C UI), a clone's own memory kept locally in its brain,
and
clients that render and listen (Aura, EgoLink) for two products
(persona cloning, Afterlife — the literal afterlife goal: a clone
that is a real copy of a person, indistinguishable, living on in
these worlds) — built in Dirk's order: API, Axon, Brains, Womb,
Aura, with Afterlife as the composition
on top.
