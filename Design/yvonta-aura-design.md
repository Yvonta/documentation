# Aura — Design Document

**Project:** Yvonta Aura client (https://github.com/Yvonta/aura)
**Status:** Design for review — Dirk reads, fine-tunes and approves
step by step before developing further. No building is authorised
by this document.
**Date:** 2026-12-13; revised 2026-12-14

> **Revision note — 2026-12-14 (Dirk's speech amendment, supersedes
> the 2026-12-13 text where they differ).** Only human users need
> audio; clones communicate by text. **Axon gains shared speech
> conversion (STT/TTS)** while keeping presence, rooms and spatial
> relay — that is not general AI; LLM/persona/memory/autonomy stay
> in Brains. Aura remains an audio client for humans: it captures
> and sends PCM (type 2), receives PCM (type 2) with the spatial
> mix, receives type 1 text (Axon's STT text of human speech, and
> clone reply text as subtitles), type 3 endstream, type 4
> movement, type 5 hello, type 6 bye. Aura does **not** transcribe
> or generate subtitles locally. The clone speech Aura plays is
> Axon's TTS of Brains' text, and lip-sync stays audio-derived
> from the received PCM. Brains no longer sends PCM for normal
> conversations.
>
> **Revision note — 2026-12-14 (Dirk's decision round, items
> 26–33 and 45–48 in `yvonta-decisions-all.md`).** Decided and
> applied throughout this document: the **join mechanism** (Aura
> asks the Yvonta API to join a world; the API returns the Axon
> endpoint + context; Aura then connects to Axon and says hello
> with `apikey + userid`); **`userid` issuance** is simple first
> — login-then-issue, registration website-only in v1, pairing
> code/QR later; **lip-sync** is audio-derived in Aura for all
> speakers in v1, viseme metadata from Brains only an optional
> later extra; **talk defaults** are push-to-talk on Linux and
> voice-activity on Android, both switchable, and **AEC
> (acoustic echo cancellation) is necessary** — not an optional
> later extra; an **absent clone is simply not there** — no
> stand-in, no empty puppet; the **avatar reference is relayed
> by Axon in a control package** (types 7+, JSON) and Aura
> downloads the GLB from Womb, and a participant with **no body
> appears as a ghost** ("spook"), not a shell puppet; the
> **Aura details package** (item 32) is decided as proposed —
> **except credits display in Aura, which is removed entirely**
> ("mag weg, niet nodig"); the one-time notice on entering a
> world whose clones remember conversations **stays**;
> **`lcusrelay` is removed** from Aura (it served a demo that
> has already happened) and **`statetycho` is renamed to
> `stateclone`**; and **Birth is incorporated into Aura** as a
> character-creator UI made in C — the standalone JavaScript
> web app does not grow. Where older text below differed, it
> has been rewritten; §20 now lists only what is still open.
**Companion documents:** `axon-design.md` (Axon voice server,
presence, rooms, Brains contract), `yvonta-api-design.md`
(Yvonta API as reverse-engineered from EgoLink),
`yvonta-api-datamodel.md` (MariaDB model), `axon-decisions.md`.
Where those documents already decided something, this document
uses it and does not re-decide it.

> **Fixed architecture (Dirk, 2026-12-13; speech amendment
> 2026-12-14).** **Axon is the voice-communication server plus
> the shared speech conversion (STT/TTS)** — no LLM or other
> thinking in Axon. Users and clones log in to Axon to
> communicate: hello type 5 with `apikey + userid`, bye type 6
> with empty payload, movement intent type 4, PCM 16000 voice
> for humans, text for clones, rooms as hard audio boundaries,
> spatial volume by distance. Human-to-human PCM is relayed
> directly, with no STT unless a clone, subtitles or a transcript
> require it; Axon transcribes a human speaker once per utterance
> (never per clone) and synthesises a clone utterance once per
> voice, only when a human is in the hearing set. **The Yvonta
> API has no AI either** — user stuff and sessions only: one
> `users` table (`type` maintainer/clone/user), Api-Tokens,
> `userid` login tokens, sessions, worlds/maps, credits, consent.
> **All thinking is Brains, in text**: a clone's brain runs on a
> local machine on top of Cortex, logs in to Axon as a
> participant with the clone's own `apikey + userid`, receives
> speech as text, calls Ollama/Grok (LLM only) directly, replies
> in text sentence by sentence, and reports LLM usage to the API.
> **Womb** makes the body: rigged GLB avatars with visemes and
> blink morphs, plus wearables (hair, clothing, shoes, glasses).
> Aura is the client a human holds: it renders, listens, speaks,
> moves — and thinks and transcribes nothing on the clone's
> behalf.

> **`userid` terminology.** In the hello packet, `userid` is
> the login token (`char[128]`) identifying the end user within
> the maintainer's api key. It is not a session id, not the
> numeric `users.id`, and not the numeric `userid` foreign-key
> columns in the data model. A clone row also has a `userid`
> token (its brain logs in with it); a maintainer has none.
> Aura's hello field is still named `creatureid[128]` in code;
> renaming it to `userid[128]` is decided and still to do.

> **How to read this document.** **Proven** = seen in the public
> repo, in the earlier Aura code review, or in a companion
> document's client-proven sections. **Designed** = decided by
> Dirk in the companion documents but not built. **Proposed** =
> this document's suggestion, awaiting Dirk. **Inferred /
> missing** is marked as such. Open choices are marked
> **[DECISION]** inline and collected in §20. Appendix A
> separates proven from inferred in one table.

---

## 1. What Aura is — and is not

Aura is the **persona clone client**: the app a person opens to
talk with a clone, face to face, and later to walk into a world
where clones live. Pure C, raylib rendering, Linux and Android.
It is the human's side of the ecosystem:

- **Yvonta API** remembers who everyone is (maintainer / clone /
  user), who may talk to whom, which worlds exist, and who pays.
- **Axon** is the room and the air in it: presence, movement,
  rooms, spatial voice relay — plus the room's shared STT/TTS,
  done once per utterance for everyone in it. No thinking.
- **Brains** is the mind: each clone's brain joins Axon as a
  text participant and does all the LLM thinking itself; it
  neither transcribes nor synthesises speech in normal
  conversations.
- **Womb** makes bodies: GLB avatars and wearables.
- **Aura** is the eyes, ears, mouth and legs of the human
  participant — plus the face the human sees.

### 1.1 What Aura does

1. **Shows a person, not a chat box.** A 3D clone (Womb GLB,
   wearables, viseme lip-sync, blinking, idle life) or a built-in
   persona shell (today: `clonedeus`, `clonesanta`), with
   subtitles and an FFT voice visual as supporting cues. A
   participant with no body at all appears as a **ghost**
   ("spook") — decided 2026-12-14, §8.2 — never as a default
   shell puppet.
2. **Carries a real conversation.** Microphone in, PCM 16000 to
   Axon; other participants' voices back, mixed locally,
   lip-sync derived per speaker. Push-to-talk or voice activity,
   barge-in by simply starting to talk.
3. **Places the user in a world.** Movement intent to Axon,
   authoritative nearby presence back, rooms you can enter and
   be alone in, voices that get quieter with distance and stop
   at a closed room boundary.
4. **Knows who you are.** Login/pairing against the Yvonta API,
   persona/clone and world selection from API records, avatar
   and wearables from Womb, cached locally.
5. **Fails honestly.** Offline, brain absent, credits exhausted,
   microphone denied: Aura says which, in plain words, and never
   fakes a clone that is not there.

### 1.2 What Aura is not

- **Not an AI, and not a speech converter.** No STT, LLM or TTS
  in Aura, no provider keys, no prompt assembly, no persona
  logic, no locally generated subtitles. If the clone's brain is
  not in the room, Aura does not improvise one locally. (The
  public README still says Axon "handles the AI persona logic" —
  that sentence is stale under the 2026-12-13 split and should
  be corrected when the repo is next touched; see §19.)
- **Not a registry.** No accounts, clone records, memory or
  credits are stored in Aura beyond a local cache and the user's
  own login credential (§9). The API is the record.
- **Not a world editor or admin tool.** World/map editing
  belongs to a dashboard/API tool. The character creator is a
  different matter: **Birth is incorporated into Aura as a UI
  made in C** (decided 2026-12-14) — the character-creator
  function becomes part of Aura itself (raylib UI, §5.2, §18);
  the standalone JavaScript web app does not grow. It is a
  later step, not v1. Aura may also offer a wardrobe (swap
  wearables on your own avatar, §8.4) — that is selection, not
  creation.
- **Not a general game engine or social network.** One world at
  a time, conversation first, movement in service of meeting
  people.
- **Not EgoLink.** EgoLink is the Unity C# client for developers
  building on the Yvonta API. Aura is Dirk's own C client and
  the reference for how a clone should feel. They share the
  buspackage protocol and the API; they do not share code.

### 1.3 Product principles

1. **Conversation before interface.** First start to talking
   should take as few steps as the credentials honestly allow.
   Every screen either gets you to a person or gets out of the
   way.
2. **Presence is the feature.** Eye contact, blinking, a mouth
   that moves with the voice, volume by distance, a room that
   is actually private. Polish goes here before menus.
3. **Honest states.** Listening, thinking, speaking, absent,
   offline, muted — shown as they are. A clone that is thinking
   looks like it is thinking; a clone whose brain is offline is
   shown absent, not frozen mid-smile.
4. **Privacy you can see.** Microphone live indicator, who can
   hear you (room/hearing set), when a clone in the room may be
   transcribing/remembering. No silent recording, ever (§15).
5. **Dirk's code, Dirk's style.** Small C modules, one class per
   file group, built in approved steps (§5.3). Style mismatch
   is a defect.

### 1.4 The two products Aura serves

1. **Talk to a clone, one-to-one.** Your own clone, a family
   member's clone, Santa. A private reality in Axon: you and
   the brain. This is the MVP (§18).
2. **Visit a world.** A family home, a village, the North Pole
   workshop, later a memorial garden. Several clones and users,
   rooms, walking around, overhearing, joining a conversation.
   Same client, same protocol; the world adds presence and
   movement, not a second app.

---

## 2. What exists today (proven)

### 2.1 Public repo (checked read-only, 2026-12-13)

`Yvonta/aura` is public, `main` branch, 12 commits. The README
describes: an interactive real-time AI persona client in C;
WebSockets to Axon via `libwebsockets`; FFT processor, ring
buffers, audio gain, vowel detection for lip-sync; raylib 3D,
spectrum visualiser, dynamic subtitles; LCUS USB relay control
(`lcusrelay` — removed from Aura by Dirk's 2026-12-14 decision,
§5.2; it was needed for a demo that has already happened);
Linux x86_64 with `.deb` packaging and Android
`arm64-v8a` (NDK, prebuilt static `libcurl`/`libwebsockets`/
mbedTLS); configuration in `/etc/yvonta/aura.conf` when installed
from the `.deb`; CC0. Root holds `assets/`, `config/`,
`packaging/`, `scripts/`, `src/`, `CMakeLists.txt`, `build.sh`,
`buildandroid.sh`, `run.sh`.

`Yvonta/egolink` is public (Unity client; source of the API
facts in `yvonta-api-design.md`). `Yvonta/brains` is public but
contains only a README ("Your next life begins with an upload"),
`.gitignore` and `LICENSE` — one commit. **Brains has no code
yet**; everything Brains-facing in this document is contract
design from `axon-design.md` §8, not observed behaviour.

The Aura README's architecture sentences predate the split
(Axon as AI backend, "voice profile" in config). Treat the
README as build/packaging truth, not architecture truth.

### 2.2 Code as reviewed earlier (proven in prior conversation)

- Pure C, raylib, Linux + Android. WebSocket client to Axon.
  FFT visualisation. Vowel-based lip-sync from received audio.
- Clone shells plug into `clonemanager.c` via callbacks:
  **birth / die / live / appearance** — spelled `apperence` in
  the code, consistently, therefore load-bearing until a
  coordinated rename. Built-in clones: `clonedeus`,
  `clonesanta`.
- Buspackage protocol types: `0` none, `1` chat, `2` PCM,
  `3` end-of-stream, `4` movement, `5` hello. Hello payload is
  `apikey[128] + creatureid[128]` (rename to `userid[128]`
  decided). **Bye type 6 (empty payload) is designed, not in
  Aura yet.**
- `WEBSOCKETCLIENT_SENDHELLO` has an ordering bug: it is called
  before `is_connected` is set, so the hello is never queued —
  and the credentials it would send are empty and hardcoded.
  Aura today effectively connects **without auth**, like
  EgoLink.
- Known bugs from the review (fix order in §19): unchecked
  `payloadlen` in `stateclone.c` (the module was named
  `statetycho` until Dirk's rename decision, 2026-12-14);
  shutdown chain never runs, so websocket/mic are not torn
  down; early websocket text
  can crash on null subtitles; double-free in log; races in
  ring buffers; no reconnect; `free(0)`-class leak in
  `CLONEMANAGER_DESTROY`.
- Dirk paused Aura building on 2026-12-11 — server first
  (API, Axon, Brains, Womb, then Aura), and style matters.
  This document is the design step before resuming.

### 2.3 Step 1 already delivered, not integrated

New files only, existing code untouched, delivered in
`~/workspace/your_files/aura-clonewomb/` (+ zip, with
`INTEGRATION.md`):

- `wombclient.c/.h` — libcurl on a worker thread: generate an
  avatar via the Womb API, capture the avatar id from the
  response header, download hair/clothing/shoes/glasses GLBs
  into a local cache; second run fully from cache, no HTTP.
  One wrong wearable name (404) skips that wearable with a
  warning instead of failing the whole avatar.
- `clonewomb.c/.h` — a Womb-bodied clone for the clonemanager
  callback shape: parses sparse morph deltas itself because
  raylib's glTF loader has no morph targets; maps vowel +
  volume to viseme morphs; blinks.
- Verified against Puja's and Dirk's GLBs and against a local
  mock Womb server; compiles clean with `-Wall -Wextra` against
  stub headers. **Not yet integrated into a full Aura build,
  and raylib rendering in Dirk's own build is untested.** That
  integration is a named step in §18, not an assumption.

### 2.4 Honest limits of today

- One persona at a time, chosen in code/config, not from the
  API. No login, no persona list, no world selection.
- No movement, rooms or spatial audio in the client (type 4
  exists in the enum; Axon does not handle it yet either).
- Received PCM is anonymous broadcast today — no speaker id,
  so multi-speaker lip-sync is impossible until Axon's
  hearing-set relay with speaker sub-header lands (§6.4).
- No reconnect, no offline state worth the name, shutdown
  leaks (§19).
- Android build exists; Android *behaviour* (permissions,
  audio routing, lifecycle, secure storage) is undesigned.
  §13 designs it.

None of this is criticism: Aura already proves the hard feel —
a face that talks with the voice, subtitles, FFT — over the
real protocol. This design turns that vertical slice into the
client for the split architecture, without throwing the slice
away.

---

## 3. User experience

### 3.1 First start

First start must answer three questions without a manual: *Who
am I? Who can I talk to? Is my microphone working?*

1. Aura opens on the **welcome state** (§4): logo/name, one
   plain sentence ("Talk with your clone"), and the one action
   that applies — **Log in** (no credential stored) or
   **Continue as \<name\>** (credential present). No settings
   maze before the first conversation.
2. First run also asks for the microphone at the moment it is
   first needed (entering a conversation), not at install —
   with one line explaining why. Denied microphone is a
   first-class state (§14), not a crash: you can still listen,
   read subtitles and type chat.
3. A short **mic check** is offered once (and later from
   settings): speak, see the level/FFT move, hear nothing
   recorded. This doubles as the echo/headphone prompt (§10.4):
   "Headphones give the best conversation" when speakers are
   in use.
4. If the API or Axon is unreachable on first start, Aura says
   so plainly, keeps the login form usable, and retries —
   it does not show an empty persona list as if nobody exists.

**[DECISION]** First-run default persona: proposal — if the
account has exactly one clone it can talk to, offer it directly
("Talk to \<name\>"); otherwise show the persona list. No
auto-connecting microphone without a tap, ever.

### 3.2 Login and pairing

Three credentials exist in the ecosystem and Aura touches all
three differently (§9 gives the storage rules):

- **`Api-Token` / `apikey`** — identifies the maintainer's app.
  In a shipped Aura this is embedded/extractable; it is app
  identification, not a user secret.
- **`sessionid`** — from API `login`/`register`
  (email + password), for app/API calls: persona list, world
  list. (Aura shows no balance or credits anywhere — decided
  2026-12-14, §7.2.)
- **`userid`** — the bearer login token for the Axon hello,
  identifying this user within the maintainer's app.

The flow (issuance decided 2026-12-14: login-then-issue
first, simple first), in order of preference:

1. **Email + password login** (exists in the API today,
   client-proven via EgoLink): Aura calls `login`, stores the
   `sessionid`, then obtains this device's `userid` token from
   the API. **Gap:** no API method issues/returns a `userid`
   token to a logged-in user yet — that is API finishing work
   (`yvonta-api-design.md` §2.3/§9), and Aura cannot invent it.
   Until it lands, development uses a manually provisioned
   credential (§9.4).
2. **Pairing code / QR** — **later, not v1** (decided
   2026-12-14: "eerst simpel" — login-then-issue first). The
   maintainer's dashboard or another logged-in device will show
   a short code; Aura exchanges it for `sessionid` + `userid`.
   Best on Android/TV-like use where typing a password is
   painful, and the natural way a family member's device gets
   access to a clone without sharing a password. Needs an API
   pairing endpoint (designed here as a requirement, not
   assumed).
3. **Register**: the API method exists (`email, password, name,
   gender, birthdate`), but **registration is website-only in
   v1** (decided 2026-12-14): Aura offers login only, so Aura
   never becomes the account-recovery surface.

After login, Aura shows who you are (name, avatar if any) and
a **Log out** that revokes locally and calls API `logout`;
revoking the `userid` token itself is an API-side action
(maintainer/user), after which Aura's next hello is refused and
Aura returns to the login state with a plain explanation (§14).

### 3.3 Choosing a persona / clone

The persona list is the home screen after login:

- One card/row per clone this user may talk to: name, face
  (avatar thumbnail or shell icon), one-line description/role,
  and **presence**: *here* (brain in a reality now), *can be
  called* (brain starts on demand), *away* (brain offline /
  not resident), *quiet* (credits exhausted — Brains' state,
  relayed honestly, §14). Presence truth comes from the API /
  Axon welcome flow; **how Aura learns it before connecting is
  missing API surface** (§7.3) — v1 may learn it by attempting
  the join and reporting the result.
- Built-in shells (`clonesanta`, `clonedeus`) appear as
  personas whose body is local; their mind is still a brain in
  Brains (Santa is a clone row + brain, not code in Aura).
  Which body a clone has is recorded on the clone record, with
  a local override in settings (decided 2026-12-14, §7.2); a
  participant with no body at all is a ghost, not a shell
  (§8.2).
- Selecting a persona starts the **joining state** (§4):
  resolve → connect Axon → hello → welcome → load body
  (cache first, §8) → conversation. Each step shows progress
  in words ("Connecting…", "Waking \<name\>…", "Loading…"),
  because a brain starting on a local Cortex machine can take
  seconds and silence reads as broken.
- Recent/favourite persona first; search only when the list is
  long. **[DECISION]** list source order and whether worlds and
  personas share one home list (proposal: two sections,
  *People* and *Places*, one screen).

### 3.4 Talking one-to-one

The core screen. The clone fills the view (head and shoulders,
eye line near camera), name and state small at the edge,
subtitles at the bottom, FFT visual subtle — present as Aura's
signature, never competing with the face.

- **You talk.** Mic live indicator always visible when the mic
  is open. Push-to-talk (hold) and open-mic with voice activity
  are both supported; default per platform (§13). Your own
  level shows in the FFT/level meter so you know you are heard.
- **The clone listens, thinks, speaks.** State comes from the
  brain via Axon participant state (§6.6): listening (attentive
  idle, gaze at you), thinking (gaze slightly away, still —
  not frozen), speaking (viseme lip-sync from its voice — Axon's
  TTS of the brain's text — subtitles in step). Answer latency
  target under ~1 s is Brains'/Axon's shared budget; Aura's job
  is to make the wait legible, not to hide it with filler.
- **Barge-in.** Start talking while the clone is audible and
  the clone stops: Aura simply keeps sending your PCM and its
  endstream (type 3) — it does not stop sending or wait.
  **Axon stops the clone's TTS and notifies Brains**, which
  truncates its turn. Aura also ducks local playback of the
  clone while you speak, so you are not shouting over it (§10.4).
- **Subtitles** arrive as chat type 1 (§6.5): the clone's reply
  text (Brains' text, the same text Axon voices) and, where a
  clone/subtitles/transcript require it, Axon's STT text of
  human speech. Aura itself transcribes nothing and generates
  no subtitles locally. Subtitles can be turned off; text size
  is a setting (§15).
- **Typed chat** is always available (accessibility, noisy
  room, no mic): type, send as chat type 1 into the hearing
  set. The clone answers by voice and subtitle.
- **Leave** is one obvious action: bye type 6, back to the
  persona list. No confirmation dialog for leaving a
  conversation.

### 3.5 Entering a world

- World list from the API (name, description, who is there if
  the API/Axon can say, §7.3). Entering joins a reality:
  welcome carries spawn position, world/map identity
  (version + hash), render asset reference (§6.3).
- Aura loads the scene (`renderassetref`) and, under world
  membership, the map geometry for room names and local
  collision *prediction* only — Axon remains authoritative
  (§12). A world without a published map still works:
  bounds-only presence, no rooms, hearing by distance.
- You spawn at a spawn point, see nearby participants (users
  and clones) as avatars with nameplates, hear whoever is in
  your hearing set. Clones already in conversation are visibly
  in conversation (facing each other, speaking state) — joining
  is walking up, not pressing a join button.

### 3.6 Movement, rooms, spatial audio

- **Movement is intent.** Keys/stick/touch produce
  `inputx/inputz/heading/state` (§6.4); Axon integrates speed,
  acceleration, collision and room membership, and replies with
  nearby state at tick rate. Aura interpolates/extrapolates
  between updates and reconciles its own avatar to the
  authoritative position without visible snapping (§12).
- **Rooms are private.** Crossing into a room changes who hears
  you — hard boundary, no audio in or out (door leak per map).
  Aura shows the room name on entry ("Living room") and a
  simple *who can hear me* indicator: names in your hearing
  set, or "Only \<name\> can hear you" / "Nobody can hear you
  here". This indicator is a privacy feature, not decoration.
- **Spatial audio.** Volume by distance is applied per
  recipient in Axon (decided, `axon-design.md` §7.3); Aura
  plays streams as received, mixes simultaneous speakers
  locally, and may add direction panning later from relative
  heading **[DECISION]** (§10.3). Walking away from a
  conversation fades it out; walking up fades it in. That fade
  *is* the interface for joining and leaving groups.
- **Presence across rooms:** proposal in Axon design is
  see-but-not-hear. Aura renders nearby participants in
  adjacent rooms (through doorways/windows as the scene
  allows) but plays no audio from them and shows them as not
  in your hearing set. Decided with the Axon movement numbers
  (2026-12-14): see-but-not-hear; Aura follows Axon's answer.

### 3.7 Subtitles and the FFT visual

- Subtitles: per-speaker, name-prefixed in group settings,
  timed to the voice as closely as Axon's sentence-by-sentence
  TTS of the brain's text allows (§11.3). History scrollback is a setting; default shows the
  current line plus the previous one.
- FFT: Aura's existing spectrum visual, driven by the mixed
  output (or the focused speaker in one-to-one). It is a
  *visualisation*, labelled by nothing and implying no
  recording. Level/FFT also serves as the mic-check and
  "you are being heard" feedback. **[DECISION]** FFT prominence
  default (proposal: subtle in conversation, full in mic-check
  and idle/attract state).

### 3.8 Leaving, returning, being interrupted

- Bye is clean and immediate. Android backgrounding, a phone
  call, or Linux suspend: Aura mutes the mic, keeps or drops
  the connection per §13/§14, and on return shows the true
  state (still here / reconnecting / left while away).
- Reconnect after a network drop rejoins the same reality if
  Axon/API still admit the hello; the conversation with a brain
  continues from Brains' memory, not Aura's — Aura keeps no
  transcript to resume from, by design.

---

## 4. Screens and states

Aura is a state machine first and a set of screens second. The
existing code already has state modules (e.g. `stateclone.c`,
renamed from `statetycho` on 2026-12-14); this design names
the states the product needs and what each
may/may not do. Exact module mapping is §5.

| State | User sees | Mic | Network | Exits to |
|---|---|---|---|---|
| `boot` | Splash/logo, loading config + cache index | off | none yet | `welcome`, `login`, `home` (stored credential), `error` |
| `welcome` | One sentence + Log in / Continue | off | API reachability check | `login`, `home` |
| `login` | Email+password or pairing code | off | API `login` / pairing exchange | `home`, `welcome`, `error` |
| `home` | People (personas) + Places (worlds), own identity, settings entry | off | API lists; presence refresh | `joining`, `settings`, `login` (logout) |
| `joining` | Progress in words: connecting / waking / loading body | off until welcome | Axon connect + hello; Womb/cache load | `talk` (1-on-1), `world`, `home` (refused/absent), `error` |
| `talk` | Clone face, subtitles, FFT, state, leave | per PTT/VAD setting | Axon voice/chat/movement (private reality) | `home` (bye), `reconnecting`, `settings` (overlay) |
| `world` | 3D scene, nearby avatars, room + hearing indicator | per setting | Axon presence/voice/chat | `home` (bye), `reconnecting`, `settings` (overlay) |
| `reconnecting` | Last scene dimmed/frozen honestly, "Reconnecting…", elapsed time, Leave button | muted | hello retry with backoff | `talk`/`world`, `home`, `error` |
| `settings` | Audio, subtitles, accessibility, account, about | mic-check only | API where needed | back to previous |
| `error` | Plain-words failure + Retry / Back; never a raw code alone | off | — | previous safe state |

Rules:

- **The mic is open only in `talk`/`world`** (and mic-check in
  `settings`), and the live indicator is part of those states,
  not an afterthought. No state records or streams audio
  silently in the background.
- **`joining` never hangs silently.** Each phase has a timeout
  and a named failure (§14): API refused, Axon unreachable,
  brain absent, body load failed (fall back to placeholder and
  continue, §8.3 — a missing GLB must not block a conversation).
- **Overlays, not exits:** settings and typed chat overlay
  `talk`/`world` without dropping the connection; leaving the
  conversation is always the explicit bye action.
- **One conversation at a time.** Joining another persona/world
  byes the current reality first. No background realities.

**State naming in code (decided 2026-12-14):** `statetycho`
is renamed to **`stateclone`** — the new name applies
everywhere Aura's modules/states are listed, including the
known-bug list (§19). Other existing state-module names stay;
the table above is product language, not a rename order for
the rest.

---

## 5. Architecture

### 5.1 Shape

```
  input (keys/touch/stick)        microphone
          │                            │
          ▼                            ▼
┌──────────────────────────────────────────────────────────────┐
│ AURA (C, raylib, Linux + Android)                            │
│                                                              │
│  state machine ── screens (home/talk/world/settings)         │
│       │                                                      │
│       ├── clonemanager ── clone shells (deus/santa/womb)     │
│       │        birth/die/live/apperence callbacks            │
│       ├── participants ── nearby users/clones, interpolation │
│       ├── audio ── capture, VAD/PTT, jitter, mix, FFT        │
│       ├── lipsync ── vowel/viseme per speaker, blink, gaze   │
│       ├── websocketclient ── buspackage to Axon              │
│       ├── yvontaapi client ── login, personas, worlds        │
│       ├── wombclient ── avatar/wearables download + cache    │
│       ├── credentials ── secure storage, never logged        │
│       └── config / log / settings                            │
└──────┬──────────────────┬──────────────────┬─────────────────┘
       │ wss buspackage   │ https JSON-RPC   │ https GLB
       ▼                  ▼                  ▼
     AXON            YVONTA API            WOMB
  (voice relay,    (users/sessions,   (body + wearables,
   presence)        worlds, credits)   avatar reference)
       ▲
       │ brain joins as text participant (not Aura's concern)
     BRAINS ── Ollama / Grok (LLM only)
     AXON speech ── Whisper / Chatterbox (local or shared Cortex
                    speech service; Aura never talks to it)
```

Aura has exactly three network peers: Axon (live), Yvonta API
(records), Womb/file service (bodies). It never talks to
Cortex, Grok or ElevenLabs — including for speech: all STT/TTS
for its conversations happens inside Axon's speech
responsibility — and holds no provider keys.

### 5.2 Modules — existing and proposed

Existing = proven in repo/review or delivered step 1.
Proposed = new, in Dirk's style (§5.3), each a named step
before it is built. Names are proposals where marked.

| Module | Status | Responsibility |
|---|---|---|
| `main` | existing | Entry, window, main loop, ordered shutdown (§19). |
| state modules (incl. `stateclone`) | existing | Screen/state machine (§4). Payload validation fixed here first (§19). (`stateclone` was `statetycho` until the 2026-12-14 rename.) |
| `clonemanager` | existing | Clone shell lifecycle: birth/die/live/`apperence` callbacks; owns the focused clone. |
| `clonedeus`, `clonesanta` | existing | Built-in persona shells (rendering only; mind is a brain). |
| `clonewomb` | delivered, not integrated | Womb GLB clone shell: sparse morph deltas, viseme + blink (§8, §11). |
| `wombclient` | delivered, not integrated | Worker-thread Womb generate/download + wearable cache (§8). |
| `websocketclient` | existing | Axon connection, buspackage send/receive. Hello ordering + credentials + reconnect to fix/add (§6, §14). |
| `buspackage` | existing (shared) | Wire format + `BUSPACKAGEMT` enum. Adopt bye 6, `userid` rename, movement/PCM sub-headers (§6). Byte-identical with Axon/EgoLink/Brains. |
| audio / FFT / ring buffers | existing | Capture, playback, gain, FFT, vowel detection. Races to fix; jitter/mix/VAD design in §10. |
| subtitles | existing | Dynamic subtitle rendering. Null-crash fix (§19); per-speaker lines (§6.5). |
| `lcusrelay` | **removed** (2026-12-14) | LCUS USB relay hardware control. Dirk: it was needed for a demo that has already happened, so it goes out of Aura entirely — not in the architecture, the shutdown chain or the bug list. Recorded here only as history. |
| `log`, config (`aura.conf`) | existing | Logging via `E(...)`; config file. Credential logging forbidden (§9); double-free fix (§19). |
| `yvontaapi` (client) | proposed | HTTPS JSON-RPC to Yvonta API: login/logout, persona/world lists, `persona`, join call (§7). No balance/credits display — removed from Aura entirely (2026-12-14). libcurl + cjson, worker thread, double `code/message/data` convention. Name mirrors Axon's `yvontaapi.c/.h` deliberately. |
| `credentials` | proposed | Secure storage of `sessionid` + `userid` (+ pairing), per platform (§9). The only module that touches credential values. |
| `participants` | proposed | Nearby participant table: identity, avatar ref, authoritative state, interpolation, speaking state, hearing-set membership for the indicator. |
| `world` / `scene` | proposed | World scene load (`renderassetref`), map geometry for room names/prediction, camera, movement input → intent. |
| `settings` | proposed | Persisted user settings (§15), separate from system `aura.conf`. |
| `platform` | proposed | Linux/Android differences behind one interface: paths, permissions, audio routing, lifecycle, secure storage backend (§13). |
| `birth` (character creator) | proposed, later | Birth incorporated into Aura as a UI made in C (decided 2026-12-14): the character-creator function (photo + macros → Womb avatar, wearable choices) as a raylib UI inside Aura. The standalone JavaScript web app does not grow. Generation itself stays Womb's job. |

Threading rules (proposed, keep it boring):

- **Main thread renders and owns state.** raylib calls only
  here. Clone `live` callbacks run here.
- **Network and disk on worker threads** (websocket receive,
  `yvontaapi`, `wombclient` — the latter already does this),
  handing results to the main thread through bounded queues.
  No worker touches raylib objects or clone state directly.
- **Audio callback is sacred:** capture/playback callbacks only
  move samples through ring buffers; no allocation, no locking
  beyond the ring's own, no logging, no network. Ring-buffer
  races are fixed before new audio features (§19).
- **Shutdown is a chain, in order:** stop mic → bye → close
  socket → join workers → free clones → close window. Every
  step NULL-safe and idempotent. The current never-runs
  shutdown is bug #2 in §19.

### 5.3 Coding style contract

Dirk's rules, as stated 2026-12-12 and recorded in
`axon-design.md` §14 — they govern all new Aura code:

- Function names in capitals: `FILENAME_FUNCTIONNAME`, the only
  underscore after the filename (`WOMBCLIENT_DOWNLOAD`,
  `CREDENTIALS_LOAD`).
- One `typedef struct` per `.h`/`.c` group holding all its
  properties, named as the filename in capitals (`WOMBCLIENT`,
  `CREDENTIALS`). Protocol structs in `buspackage.h` are the
  wire-format exception.
- `#pragma once`, never `#ifndef` guards.
- Properties variable always lowercase `v`.
- Pure C11, `MODULE_CREATE`/`MODULE_DESTROY` lifecycle,
  `BOOL/TRUE/FALSE`, early returns, constructor =
  malloc → NULL check → memset 0 → init; destructor NULL-safe.
- Debug via `E(...)` from `log.h`, not scattered `printf`;
  credentials and voice/text content never logged.
- Match the file being edited (indentation, blank lines,
  comment style, brace style); new files follow the
  brace-on-own-line style of `main.c`/`clonemanager.c`
  (decided in `axon-decisions.md`: opening brace on its own
  line for new files; match the file when editing).
- Load-bearing spellings stay until a coordinated rename step:
  `apperence` (Aura callbacks). (The API method `presona` was
  renamed to `persona` on 2026-12-20.) New names are spelled
  correctly.
- Before writing a module, read two existing modules end-to-end
  and mirror them. Style mismatch is a defect — it is part of
  why Aura building paused.

---

## 6. Protocol with Axon (detailed)

Aura speaks buspackage over WebSocket (`persona-protocol`
subprotocol, `wss://` in production; plain `ws://` only for
localhost/dev). The frame is shared byte-for-byte with Axon,
EgoLink and Brains (`axon-design.md` §10): 16-byte header —
magic `0xDEADBEEF`, version, type, serial, payloadlen — plus up
to 4096 bytes payload. EgoLink pads frames to a fixed 4112
bytes; Aura's side is **decided (2026-12-14): send exact frame
lengths, accept padded**.

### 6.1 Package types

| Type | Name | Aura sends | Aura receives |
|---|---|---|---|
| 0 | `BUSPACKAGEMT_NONE` | — | ignore |
| 1 | `BUSPACKAGEMT_CHAT` | typed chat only (Aura produces no subtitles locally) | clone reply text, typed chat, and Axon STT text of human speech, from hearing set, with speaker id |
| 2 | `BUSPACKAGEMT_PCM` | mic PCM 16000 chunks | per-speaker PCM 16000 (human speech, and Axon TTS of clone text), gain already applied by Axon |
| 3 | `BUSPACKAGEMT_ENDSTREAM` | end-of-speech (PTT release / VAD end) | speaker stopped; close that speaker's utterance |
| 4 | `BUSPACKAGEMT_MOVEMENT` | movement intent | nearby participant state list |
| 5 | `BUSPACKAGEMT_HELLO` | `apikey[128] + userid[128]`, first package, exactly 256 bytes | — |
| 6 | `BUSPACKAGEMT_BYE` | empty payload, on leave/logout/shutdown | — (designed; add to Aura) |
| 7+ | welcome, error, participant state, recording indicator, ping/pong, redirect | — (state requests if agreed) | JSON control payloads (decided 2026-12-14: control messages use new packet types from 7 with JSON payloads, shared by Aura, EgoLink and Brains; audio and movement stay binary) |

### 6.2 Hello, welcome, refusal

1. Connect, then **hello first** — no voice, movement or chat
   before hello. Fix the `SENDHELLO` ordering bug so hello is
   queued only on a live connection, with real credentials from
   the `credentials` module, field renamed to `userid[128]`,
   strings NUL-padded to the fixed fields. Empty credentials =
   do not connect; go to `login` instead.
2. Axon forwards `apikey + userid` to the API (user resolve)
   and answers with **welcome** (type 7+, JSON): participant
   id, display identity, reality/world, spawn position/state,
   map version + geometry hash, render asset reference, and —
   proposed — the initial nearby set with avatar references
   (§8.2). Aura enters `talk`/`world` only on welcome.
3. **Refusal** is a clean error package with a reason code
   (invalid credential, revoked, no world access, service
   unavailable), then close. Aura maps reason codes to plain
   words (§14) and never retries a refused credential in a
   loop — that is how lockouts happen.
4. Version field is set honestly; serial increments per
   connection. Aura accepts current and previous protocol
   version from Axon and refuses anything else with a clear
   "update Aura" message **[DECISION]** version policy.

**Choosing where to join (decided 2026-12-14).** Hello carries
identity only — no persona name, no world id, no `sessionid`
(the struct does not grow). *Which* persona/world a hello joins
is settled before the hello, against the **API first** (§7):
**Aura asks the Yvonta API to join a world; the API returns
the Axon endpoint + context (who you are, where you spawn);
Aura then connects to that Axon endpoint and says hello
(`apikey + userid`).** The hello itself is unchanged. Until
the API join call exists, one-to-one with the account's
default clone/world is the MVP path (against the mock API,
§7.2), and the persona list is honest about it.

### 6.3 Presence and movement (type 4)

- Aura sends **intent**: strafe `inputx` and forward `inputz`
  in −1..1 ("go left 1, top 1"), desired `heading` in radians,
  requested state (idle/walk/run/sit). Sent on change and at a
  steady rate while moving (proposal 10 Hz, matching Axon's
  tick proposal); identical intent is not spammed.
- Axon replies with the **nearby state list**: per participant
  — id, position (meters), heading, speed, acceleration,
  animation/player-or-clone state, room index (0 = outdoors).
  Aura interpolates others, reconciles self, spawns/despawns
  avatars as participants enter/leave the nearby set (§12).
- Join/leave rides the nearby mechanism; identity/avatar
  details for a new participant id arrive via welcome/control
  packages (decided carrier, §8.2: Axon relays the avatar
  reference in a control package). Aura must handle a
  movement update for an unknown id by showing a placeholder
  until identity lands, never by crashing.
- Movement is latest-wins: a dropped update is replaced by the
  next, never retransmitted or queued.

### 6.4 Voice (type 2) and end-of-speech (type 3)

- **Format: PCM s16le mono 16000 Hz everywhere** (decided).
  Aura resamples the device rate to 16000 on capture and
  16000 to the device rate on playback, locally (§10). No MP3,
  no codec negotiation.
- Chunk size (decided 2026-12-14): 20–40 ms per package
  (640–1280 bytes), inside the 4096 payload with room for the
  sub-header; WebSocket/TCP transport, no UDP path.
- Received PCM carries a **speaker sub-header**: speaker
  participant id, sequence, distance/gain info. Aura routes
  each stream to that participant's jitter buffer, mixer
  channel and lip-sync (§10, §11). Anonymous PCM (today's
  broadcast) is treated as the focused clone in one-to-one
  during migration, then dropped.
- Separate streams per speaker, mixed in Aura (Axon proposal,
  `axon-decisions.md` entry 6) — required for per-avatar
  lip-sync. Simultaneous audible speakers capped by Axon
  (nearest first); Aura additionally caps mixer channels and
  drops oldest audio rather than delaying (§10.3).
- End-of-speech (type 3) is sent on PTT release and VAD end;
  received type 3 closes that speaker's subtitle line and
  returns its avatar to listening idle. In Aura it is a display
  signal only. In Axon it closes the speaker's utterance for
  the shared STT (final text then triggers Brains); Brains
  itself receives text, not this marker's audio meaning.
- No clone PCM arrives in the normal design: a clone's audible
  speech is always Axon TTS (type 2 sourced by Axon from
  Brains' type 1 text). Aura treats any PCM stream by its
  speaker sub-header, whoever the speaker is.

### 6.5 Chat and subtitles (type 1)

- Received chat is relayed by Axon to the hearing set only —
  same room rule as voice. Type 1 text in a conversation is:
  **clone reply text** from Brains (shown as that clone's
  subtitles, and the exact text Axon synthesises for human
  listeners), **typed chat** from clients, and **Axon's STT
  text of human speech** where a clone, subtitles or a
  transcript require it. Aura generates no subtitles and
  transcribes nothing locally for this design.
- Chat payload (decided 2026-12-14): fixed speaker sub-header
  (same shape as PCM, for speaker id + kind: subtitle vs typed)
  + UTF-8 text after it, bounded length, invalid UTF-8 dropped.
- Aura sends typed chat the same way. Own typed line echoes
  locally immediately; Aura does not wait for relay-back.

 Participant state (listening / thinking / speaking)

Animation state rides movement updates (§6.3) and, for
one-to-one where nobody moves, a control package (type 7+ JSON,
decided 2026-12-14).
States Aura renders: idle, walking, running, sitting,
listening, thinking, speaking, away/absent. A brain sets its
clone's listening/thinking/speaking; Aura sets its own user's
speaking (mic activity) and requested movement state. Axon
relays, never decides. Aura never invents a thinking state for
a clone whose brain did not send one — silence plus listening
idle is the honest fallback.

### 6.7 Validation, rate limits, backpressure (client side)

Aura validates everything it receives, because the
`stateclone.c` bug class must not recur: magic, version,
`payloadlen ≤ 4096` **before** any copy or NUL-termination,
type known, PCM payload even length, movement floats finite
and clamped, chat bounded UTF-8, JSON control payloads parsed
defensively with size caps. Violations are counted and logged
(reason, never content); repeated violations disconnect with
an honest error. Outgoing: mic/chat/movement rate-limited to
the agreed rates; a stalled socket drops voice oldest-first
and never blocks rendering or the audio callback.

---

## 7. Persona selection via the Yvonta API

### 7.1 What the API proves today

From EgoLink (`yvonta-api-design.md` §3.1): JSON-RPC 2.0 over
HTTPS POST, `Api-Token` header, results wrapped in
`{code, message, data}` inside the JSON-RPC result (success is
`code == 0` at both levels — Aura's `yvontaapi` client must
honour the double convention). Proven methods Aura needs:
`login`, `register`, `logout`, `isloggedin`, `balance`,
`userstats`, and **`persona(name, invars)`** → `{owner, name,
role, voice}` (renamed from `presona` on 2026-12-20). `invars`
carries `location, clothing, datetime, conversationpartner`;
prompt assembly from `role` + `invars` is Brains work, never
Aura's and never the API's going forward.

Aura's use of `persona` is therefore narrow: display identity
(name, owner) for a known persona name. Aura must not render
`role` as a system prompt, must not use `voice` to synthesise
anything, and must not treat a successful `persona` fetch as
"the clone is present" — presence is a brain in Axon, not a
record in the API.

### 7.2 What Aura needs that does not exist yet

Designed in the API documents, not in code; Aura requirements
are stated here so the API steps can satisfy them:

1. **Clone list for this user** — clones owned by / shared with
   the logged-in user: id, name, description, avatar reference
   (`wombavatarid`, `avatarurl`, `wearables` JSON), body hint
   (built-in shell vs Womb body vs no body — no body renders as
   a ghost, §8.2), home world. Source: `users` rows
   `type=clone` (`ownerid`, `stewards`).
2. **World list + membership** — worlds the user may enter:
   id, name, description, `renderassetref`, public/member.
   Source: `worlds` + `worldmembers`.
3. **Join/placement** — given a chosen clone or world, where to
   connect (Axon endpoint, reality context) and waking the
   brain if it starts on demand (§6.2). This is the single
   biggest missing piece between "list" and "talk".
4. **`userid` issuance to a logged-in device** (§3.2) and
   pairing exchange.
5. **Presence hints** — brain here / callable / away / quiet,
   for the persona list (§3.3). May start as join-attempt
   results only.
6. **No balance/credits display in Aura** (decided
   2026-12-14: showing credits in Aura "mag weg, niet nodig").
   The API's `balance` method exists, but Aura does not call it
   for display and has no credits UI at all — no balance, no
   "credits low", no purchase. Insufficient-credits behaviour
   belongs to Brains (`axon-decisions.md` entry 15); Aura only
   renders the resulting clone state (present but quiet, §14)
   honestly, without mentioning credits.

Until 1–4 land, Aura development runs against a **mock API**
(same approach as Axon's mock, `axon-design.md` §5.5):
login, persona, clone/world lists, join, refusal cases — so
Aura steps are testable before the API finishing work, with no
real credentials and no invented server behaviour baked into
the client.

### 7.3 Persona selection flow (proposed)

```
home ── tap persona ──▶ API join(clone) ──▶ endpoint + context
     ──▶ Axon connect ──▶ hello apikey+userid ──▶ welcome
     ──▶ load body (cache → Womb) ──▶ talk
```

- `invars` Aura may supply at join time (location = world/room
  name, clothing = own wearable names, datetime = local time,
  conversationpartner = own display name) are context for
  Brains via the API record — Aura sends facts, Brains decides
  what they mean. **[DECISION]** whether invars travel via API
  join call or are dropped in favour of Brains fetching clone
  data itself (proposal: Brains fetches; Aura sends nothing
  persona-shaped).
- Switching persona = bye, then join the next. No parallel
  realities, no background brains kept warm by Aura.

---

## 8. Avatar loading: Womb bodies and wearables

### 8.1 The body pipeline

Womb serves a rigged GLB body (visemes, blink morphs, humanoid
skeleton) plus separate wearable GLBs — **hair, clothing,
shoes, glasses** — fitted to the same skeleton, swappable
without reloading the body (wearable API delivered 2026-12-10:
`GET /v1/avatar/{id}/hair/{name}`, `.../shoes/{name}`,
`.../glasses/{style}`, clothing likewise, `GET /v1/wearables`
catalogue; fitted on first request, then cached server-side).
The API stores only the reference (`wombavatarid`,
`avatarurl`, `wearables` names on the `users` row); GLBs are
served by Womb or a file service, never Base64 in a record,
never through Axon.

`wombclient` (delivered) already implements the client half:
worker-thread libcurl, generate + capture avatar id, download
wearables to cache, skip-on-404 per wearable, full-cache second
run. Integration work is wiring it to `clonemanager`/
`participants` and to real avatar references from the API,
not rewriting it.

### 8.2 Whose body, from where

- **Focused clone (one-to-one):** avatar reference from the
  clone record (§7.2) or join response. Built-in shell if the
  record says so (Santa/Deus), else Womb body + wearables.
- **Nearby participants (world):** each participant's avatar
  reference reaches Aura via **Axon control packages**
  (decided 2026-12-14): Axon relays the avatar reference in a
  control package (type 7+, JSON) — participant id, display
  name, user-or-clone kind, avatar id/URL + wearable names,
  body hint. Aura downloads the GLB from Womb (or cache).
  Axon never proxies GLB bytes.
- **No body = ghost (decided 2026-12-14).** A participant with
  no body — no Womb avatar, no built-in shell — appears as a
  **ghost** ("spook"): Dirk chose a ghost over an angel or a
  standard shell puppet. The ghost is the default no-body form
  in one-to-one and in worlds. A local override (e.g. showing
  someone simplified on a weak phone, §8.5) is a rendering
  choice on top of a body that exists; it does not replace the
  ghost as the no-body default.
- **Own avatar:** the user's own `users` row reference, shown
  in home/settings and as others see you (Aura need not render
  self in first person; a mirror/preview in wardrobe is enough).

### 8.3 Cache rules

- Cache key: avatar id + wearable category + wearable name +
  content hash/version when the server provides one. A changed
  wearable selection is a new key, never an overwrite in place.
- Downloads are atomic (temp file → rename), size-capped,
  GLB-header validated before use; a corrupt cache entry is
  deleted and refetched once, then placeholder.
- Cache lives in the per-user app data directory (§13), with a
  size budget and LRU eviction (decided 2026-12-14: **512 MB
  LRU**, settings-visible, clear-cache button).
- **Placeholder while a body loads:** a simple built-in
  figure/name plate renders instantly while a body that exists
  downloads, and remains if that download fails. Conversation
  never waits on a GLB. This placeholder is a loading state,
  not a body choice: a participant who has **no body at all**
  is shown as a ghost (§8.2), not as this placeholder.
  Wearables pop in as they arrive; body first, then hair/
  clothing, shoes/glasses last.
- Offline: cached bodies render; uncached participants are
  placeholders. No cache, no network, still a conversation.

### 8.4 Wardrobe (later)

Swapping own hair/clothing/shoes/glasses from the Womb
catalogue, previewed on own avatar, selection saved back to
the API record (`wearables` JSON). Creation (photo → new body)
is the Birth character creator, which becomes part of Aura
itself as a C UI (decided 2026-12-14, §5.2) — a later step,
not Aura v1; the generation itself is Womb's. **[DECISION]**
whether wardrobe is MVP-adjacent or later (proposal: later,
§18).

### 8.5 Rendering many bodies

One-to-one can afford full detail. A world cannot assume it:
cap fully-rigged nearby avatars (proposal: nearest 8 full,
rest simplified/placeholder), share wearable meshes/textures
across participants wearing the same item, and drop morph
updates for participants outside the hearing set. Numbers are
tuned on Android hardware, not guessed (§17).

---

## 9. Credentials: storage, handling, never logged

### 9.1 Rules (non-negotiable)

1. `userid` is a bearer credential: whoever presents
   `apikey + userid` *is* that user in Axon. `sessionid` is
   likewise a bearer credential for API calls. Both are stored
   only in platform secure storage (§9.2), held in RAM only
   while needed, and wiped from memory buffers after use where
   practical.
2. **Never logged** — not in `E(...)` debug, not in error
   messages, not in crash reports, not in config dumps. Log
   numeric ids and reason codes. A grep for credential logging
   across Aura is a release gate (`yvonta-api-design.md` §2.4).
3. **Never in `aura.conf`** or any world-readable file. The
   `.deb` config in `/etc/yvonta/aura.conf` holds endpoints and
   display settings only. The current empty hardcoded
   credentials in code are removed, not filled in.
4. **TLS everywhere:** `wss://` to Axon, `https://` to API and
   Womb, certificate verification on. Plain `ws://`/`http://`
   only behind an explicit dev flag for localhost, visibly
   indicated in the UI when active.
5. Passwords are typed, sent once to API `login` over HTTPS,
   and never stored. Aura stores the resulting `sessionid` +
   `userid`, nothing else secret.
6. The embedded `Api-Token` is app identification, extractable
   from any shipped binary; Aura's security must not depend on
   hiding it. Per-user security is the `userid` token, scoped
   to that token, revocable server-side.

### 9.2 Secure storage per platform

- **Android:** Android Keystore-backed storage (encrypted
  preferences / keystore-wrapped key). Credential survives app
  update, dies on uninstall/clear-data. Biometric unlock to
  open Aura is a setting, **off by default** (decided
  2026-12-14).
- **Linux:** Secret Service (libsecret) when available
  (decided 2026-12-14); fallback is a per-user file with
  `0600` permissions in the app data directory, clearly
  documented as weaker. Never `/etc`, never the working
  directory.
- The `credentials` module hides the backend; no other module
  reads credential files or keystore entries directly.

### 9.3 Lifecycle

- Login/pairing stores; logout deletes locally and calls API
  `logout`; server-side revocation surfaces as hello refusal →
  Aura deletes the dead credential and returns to `login` with
  a plain message ("This device was signed out").
- Expiry (`userexpiresat`, session lifetime) is handled the
  same way: one clean re-login, no retry loop.
- Multiple accounts on one device: **[DECISION]** proposal —
  one active account in v1 (family devices use pairing per
  person later); switching = logout + login.

### 9.4 Development credentials

Until API issuance/pairing lands, developers provision
`apikey + userid` via environment variables or a `0600` dev
file read by the `credentials` module only, with a visible
"dev credentials" indicator. Dev provisioning must be
impossible to mistake for production login, and must not ship
enabled in release builds.

---

## 10. Audio pipeline

### 10.1 Capture

- Device capture at native rate → resample to **16000 Hz mono
  s16le** → ring buffer → VAD/PTT gate → 20–40 ms chunks →
  buspackage type 2. End-of-speech (type 3) on gate close.
- **Push-to-talk** (hold key/button) and **open mic with voice
  activity detection** both supported. Defaults **decided
  2026-12-14: push-to-talk on Linux desktop (keyboard),
  voice-activity (VAD) on Android (hands-free), both
  switchable**, current mode always visible.
- VAD is simple energy/zero-crossing with hangover, tuned to
  not clip first syllables (small pre-roll buffer). Aura does
  no STT; VAD only gates transmission and speaking state.
- Mic gain: automatic level with manual override in settings;
  clipping indicator in mic-check. Mute is instant, local, and
  visible to the user; muted state is also sent as participant
  state so others see it **[DECISION]**.

### 10.2 Playback

- Per-speaker stream: jitter buffer (proposal 60–120 ms
  adaptive, late audio dropped, never played late) → mixer
  channel → resample to device rate → speaker/headphones.
- Separate streams mixed locally (§6.4); focused speaker
  (one-to-one partner, or nearest speaker in a world) drives
  subtitles emphasis and FFT.
- Gap concealment: short silence/fade on underrun; no
  time-stretching in v1. TCP head-of-line stalls are measured
  and reported, but the transport stays **WebSocket-only —
  there is no UDP path** (decided 2026-12-14; `axon-decisions.md`
  entry 5) — Aura instruments chunk arrival vs playback for
  that measurement.

### 10.3 Spatial rendering

Gain by distance arrives already applied from Axon. Aura adds
only: local master volume, per-conversation ducking (§10.4),
and — later, **[DECISION]** — stereo panning from relative
heading, which requires Axon to send pre-gain audio or gain
metadata instead of pre-gained samples. V1 is mono distance
gain, identical in Aura and EgoLink, by design.

### 10.4 Echo and feedback

The clone's voice (Axon's TTS) out of loudspeakers into the open
mic is the classic failure: Axon transcribes its own clone back,
Brains receives that as user speech, and barge-in triggers on the
clone's own speech. Layered defence, in order:

1. **Headphones prompt** when output is loudspeakers (§3.1).
2. **Ducking:** while the user speaks (PTT/VAD), local playback
   ducks; while a clone speaks loudly, VAD threshold rises.
3. **Half-duplex fallback:** if echo is detected (mic energy
   correlated with playback), Aura suggests PTT and can switch
   automatically with a visible notice.
4. **Real AEC (acoustic echo cancellation) is necessary**
   (decided 2026-12-14 — Dirk explicitly: AEC is necessary,
   not an optional later extra). Aura includes an AEC library;
   the library choice still has licensing/size consequences on
   Android to work out, but the capability is a requirement,
   not something measures 1–3 can substitute for. Measures 1–3
   stay as supporting defences alongside AEC.

Aura never sends its own playback back as mic audio knowingly.
Barge-in itself is Axon's job (stop the TTS, notify Brains,
§3.4); Aura's job is only to keep sending its PCM/endstream
honestly and not make echo inevitable.

### 10.5 FFT and levels

FFT from the mixed output (conversation) and from the mic
(mic-check, own-speaking feedback), reusing the existing FFT
processor. Visual only; no audio is stored for it. Frame cost
capped so FFT never starves rendering on Android.

---

## 11. Lip-sync, face and idle life

### 11.1 Decision (settled): lip-sync is audio-derived from received PCM

Aura does vowel-based lip-sync from the audio it actually
receives, and EgoLink estimates mouth vowel from RMS/peak
locally. That works for *every* audible speaker — human users
and clones alike (a clone's audible voice is Axon's TTS PCM) —
with no protocol change, and it cannot desync from the voice the
user actually hears, because it is derived from that voice.

**Settled 2026-12-14 and no longer open:** lip-sync is
audio-derived in Aura for **all** speakers in v1 (for clones,
from the TTS audio Axon sends). There is no Brains
viseme/metadata stream in v1. Brains sends text only; it has no
TTS timing or phoneme metadata to send, because it does not
synthesise the speech. Any earlier proposal of
"subtitles/metadata from Brains' TTS" or "PCM from the clone"
is superseded. Viseme metadata from Brains is only an
**optional later extra** if audio-derived quality is judged
insufficient on Womb faces — and the more natural metadata
source then would be Axon's speech conversion, not Brains.

 Viseme mapping

- Per-speaker analysis of the jitter-buffered stream (so mouth
  matches heard audio): volume envelope + vowel estimation
  (existing FFT/vowel code) → viseme weights → `clonewomb`
  sparse morph deltas for Womb bodies; shell-specific mouth
  shapes for `clonedeus`/`clonesanta`.
- Smoothing with attack/release so the mouth does not chatter;
  silence returns to closed/rest mouth, not a frozen vowel.
- Speaking state (§6.6) gates the mouth: no audio, no lip
  movement, even if state says speaking (state can lag; audio
  is truth).

### 11.3 Subtitle timing

Clone subtitles (chat type 1 — Brains' reply text) are displayed
on arrival, aligned to the start of the corresponding Axon TTS
voice as closely as Axon's sentence-by-sentence synthesis
allows. Aura does not word-time subtitles in v1; sentence-level
display with the voice is enough, and honest.

### 11.4 Blink, gaze, idle

- **Blink:** `clonewomb` blink morphs on a natural irregular
  timer per avatar; shells blink their own way. Blink rate
  rises slightly while listening, pauses mid-sentence rarely —
  small life, cheap.
- **Gaze:** focused clone looks at the user (camera) while
  listening/speaking; thinking gaze drifts slightly away;
  in a world, avatars look toward their conversation partner
  or movement heading. Eye bones may not exist on Womb bodies
  (known limit); gaze is then head-direction + morph/texture
  approximation, honestly limited.
- **Idle:** breathing-scale motion, small head sway, weight
  shift for standing avatars — procedural, per-avatar phase so
  a room of clones does not sway in unison. Idle stops being
  subtle the moment it looks like a screensaver; tune by eye.
- **Listening/thinking/speaking** body language follows §6.6
  state. **Absent brain = the clone is simply not there**
  (decided 2026-12-14: "dan is hij er gewoon niet"). No
  stand-in, no empty puppet, no idle-animated placeholder as if
  present: in one-to-one Aura shows an "away" state (the clone
  is not rendered one-to-one); in worlds the clone is not
  spawned. An "away" indication in the people list (§3.3) is
  the honest way to show it.

---

## 12. World rendering, camera and movement input

- **Scene:** loaded from `renderassetref` (GLB/scene per world
  record), cached like avatars (§8.3). Map geometry (rooms,
  walls, spawns) fetched under membership for room names and
  local prediction; Axon's compiled map is authoritative for
  collision, rooms and hearing.
- **Camera:** one-to-one is a fixed portrait framing with
  subtle drift; world camera is **third-person in v1**
  (decided 2026-12-14) — follow with orbit, collision-aware so
  walls do not swallow the camera; third person shows your own
  avatar and who is near you. A first-person option is a later
  extra, not v1.
- **Input:** WASD/arrows + mouse orbit (Linux), virtual stick +
  drag orbit (Android), gamepad if raylib exposes it cleanly.
  All input becomes intent (§6.3); Aura never sends positions.
- **Interpolation:** others rendered between authoritative
  updates using position + speed + acceleration; self predicted
  locally and reconciled gently. Teleports (spawn, room clamp
  after map hot-reload) are fades, not slides through walls.
- **Nameplates and state icons:** name, speaking indicator,
  muted/away marks, hearing-set membership (§3.6). Clones and
  users are visually distinguishable only where it matters for
  honesty (e.g. recording indicator, §15) — not by making
  clones look lesser.
- **Performance:** nearby-only rendering matches nearby-only
  presence; distant scene detail is the world author's budget.
  Target frame rate and quality scaling per platform (§13)
  **[DECISION]** numbers after Android measurement.

---

## 13. Android and Linux differences

One codebase, one `platform` module (§5.2). Differences are
designed, not discovered:

| Concern | Linux | Android |
|---|---|---|
| Install | `.deb`, `/etc/yvonta/aura.conf` (endpoints/display only), `aura` command | APK (`arm64-v8a`, NDK, static curl/websockets/mbedTLS as today) |
| Data/cache | XDG app data dir, `0600` credential fallback | App-private storage, Keystore credentials |
| Mic permission | OS/PulseAudio/PipeWire device choice | Runtime permission at first conversation; denied = listen/type mode |
| Audio routing | Device picker in settings | Speaker/earpiece/Bluetooth routing, audio focus, call interruption handling |
| Input | Keyboard/mouse, PTT default proposal | Touch stick/orbit, VAD default proposal, on-screen PTT |
| Lifecycle | Window close = bye + ordered shutdown | Background = mic mute + keep/drop socket per below; process death = clean re-login state |
| Network | Wired/Wi-Fi assumed | Wi-Fi/mobile transitions, metered-data respect for GLB downloads |
| Performance | Desktop GPU headroom | Thermal/battery budget: quality scaling, FFT cap, avatar cap (§8.5) |
| Updates | Package manager | APK/store update; protocol version refusal message (§6.2) |

Android lifecycle rules (decided 2026-12-14): backgrounding
**mutes the mic immediately** and shows a persistent
notification while connected ("In conversation with \<name\>
— mic muted"); Aura **keeps the socket briefly, then sends a
clean bye**; returning unmutes only by user action. A phone
call pauses Aura audio and mutes; the reality sees you as
away/muted, not vanished, until bye or timeout.

Linux specifics: respect XDG paths, no root-owned user data,
`.deb` upgrades preserve `/etc` config and never touch user
credentials/cache. Wayland/X11 via raylib as today.

---

## 14. Offline, error and reconnect states

Every failure gets: what happened in plain words, what still
works, and the one action that helps. No raw error codes alone,
no infinite spinners, no silent retries of refused credentials.

| Failure | Aura behaviour |
|---|---|
| No network at start | Welcome/login still usable; "No connection" banner; cached personas/bodies shown as cached, join disabled with reason. |
| API unreachable (login/lists) | Retry with backoff; stored credential still allows Axon join attempt if placement known; lists marked stale. |
| Axon unreachable | Joining fails by name ("Cannot reach the conversation server"); retry button; home remains usable. |
| Hello refused: bad/revoked credential | Delete dead credential, back to login, plain message. No retry loop (lockout). |
| Hello refused: no world access | Back to home, name the world, suggest asking the owner. Credential kept. |
| Brain absent / clone away | Persona shows away; joining explains and offers "try again" / pick another. No fake local clone. |
| Brain starts slowly | Joining progress in words with elapsed time; cancel returns home (bye if connected). |
| Credits exhausted (clone quiet) | Clone present but silent per Brains behaviour; Aura shows the state plainly. Aura has no credits display and no purchase — credits are not shown in Aura at all (decided 2026-12-14). |
| Network drop mid-conversation | `reconnecting` state: mic muted, scene held honestly, backoff retry (proposal 1s→2s→5s→15s cap, jitter), re-hello same identity; success resumes in place, failure after timeout returns home with explanation. |
| Axon restart / reality closed | Same reconnect path; if reality is gone, home with "the world closed" message. Positions may reset to spawn — shown, not hidden. |
| Mic denied / no mic | Listen + subtitles + typed chat mode; banner with fix-it guidance; speaking state never claimed. |
| Speaker/headphone change mid-call | Re-route playback, keep conversation; brief duck, no disconnect. |
| Body/wearable download fails | Placeholder body, conversation continues; retry in background once. |
| Map/scene load fails | Bounds-only world or plain room backdrop; presence/voice unaffected; logged. |
| Protocol version mismatch | "Update Aura" / "server too new" message; no partial connection. |
| Invalid packages from server | Count, drop, disconnect on repetition (§6.7); honest error, never crash. |

Reconnect identity rule: reconnect re-presents the same
`apikey + userid` hello. If Axon/API refuse because the old
session still exists, Aura waits and retries within the
backoff, then asks the user — it never creates a second
identity to get in.

---

## 15. Settings, accessibility, privacy indicators

### 15.1 Settings (persisted per user, §5.2)

- **Audio:** input/output device (Linux), mic gain, master
  volume, PTT vs VAD + PTT key/button, echo fallback mode.
- **Conversation:** subtitles on/off + size, subtitle history,
  FFT prominence, typed-chat default open/closed.
- **World:** camera sensitivity/invert, quality level,
  nameplates on/off.
- **Account:** who you are, log out, clear cache, dev-credential
  indicator (dev builds only).
- **About:** version, protocol version, licences (CC0),
  diagnostics export (logs with credentials/content excluded
  by construction, §9.1).

System config (`aura.conf`) stays endpoints/display defaults
for the maintainer; user settings never write there.

### 15.2 Accessibility

- Subtitles are a first-class path, not an afterthought:
  scalable text, high-contrast backing, speaker names in
  groups, history scrollback.
- Typed chat always available; full conversation possible with
  no microphone and no voice output (subtitles + typing).
- Visual speaking/listening indicators duplicate audio cues;
  mic-live and hearing-set indicators are visual, not sound-only.
- Keyboard-only operation on Linux (focus order, PTT key,
  leave shortcut); large touch targets on Android.
- Motion: reduce idle/camera drift setting; no flashing FFT
  modes. **[DECISION]** colour/contrast themes (proposal:
  light/dark following system where raylib allows, else dark
  default with high-contrast subtitle option).

### 15.3 Privacy indicators

- **Mic live** whenever capture is open; **muted** state
  distinct from mic-closed.
- **Who can hear me:** hearing-set names / room name (§3.6),
  updated as people move. If nobody can hear you, Aura says so
  before you talk to an empty room.
- **Clone listening/transcribing:** when a clone in the room
  may be receiving your speech as text and remembering it
  (signalled via control package), Aura shows it on that clone
  and in the room header. The transcription itself is Axon's
  shared STT; remembering is the brain's. The honest limit,
  stated in help text: the indicator is as truthful as the
  signal; the architecture guarantee is the hearing set — no
  clone in the room, no transcription for a clone happens.
- **Consent surfaces:** cloud-routing and recording consent
  live in the API and are enforced by Brains (cloud LLM) and by
  Axon's speech routing (any cloud speech processing); Aura displays
  the clone's consent state where the API exposes it and links
  to where owners change it. Aura never asks consent on
  Brains' behalf mid-conversation. **Decided (2026-12-14): the
  one-time notice stays** — when entering a world whose clones
  remember conversations, Aura shows one short notice, once:
  the clones here remember conversations, like people do. (A
  clone's memory cannot be turned off — see the Brains and
  Afterlife designs; the notice informs, it does not offer an
  opt-out.)

---

## 16. Configuration, packaging, diagnostics

- `aura.conf` (system): Axon endpoint, API base URL, Womb base
  URL, display defaults. No credentials, no persona logic, no
  provider keys. Canonical host (`yvonta.net` vs `yvonta.com`)
  is an open API decision; Aura takes base URLs from config so
  the answer lands in one place.
- **Config mechanism (decided 2026-12-15):** Aura follows the
  shared rule for all C applications (ecosystem design §15,
  consolidated decision 51): defaults → a `key=value`
  `aura.conf` file (lowercase keys, no underscores, `#`
  comments) whose path comes from `--config`, with an
  `AURA_CONFIG` environment fallback and a default
  `./aura.conf` → `AURA_<KEY>` environment variables as the
  override layer only. Honest status: Aura's current setup —
  `aura.conf` sourced into environment variables by
  `run.sh`/`aura.sh`, with the C code reading those variables
  (e.g. the `PERSONACLIENT_*` dev credentials in §9.4) — only
  approximates this rule. The C-side `CONFIG` module in the
  Yvonta API's shape is the target when Aura is built further;
  Aura's code does not have that module yet.
- Build: CMake as today, Linux + Android; `-Wall -Wextra`
  clean; ASan as a build option for development, off in
  release (mirroring Axon). Version string in binary, About
  screen and hello diagnostics (never credentials).
- README correction (stale Axon-AI sentences, §2.1) rides with
  the first code step that touches the repo — documentation
  honesty is part of the step, not a separate favour.
- Diagnostics: `E(...)` logs with state transitions, join
  phase timings, relay/jitter statistics, package violation
  counts — ids and numbers only, never credential values,
  never voice/text content. Export is user-initiated.

---

## 17. Testing

- **Unit:** buspackage validation (hello exactly 256, bye 0,
  payloadlen bounds, PCM even length, movement clamping, chat
  UTF-8), credential storage round-trip per platform backend,
  cache key/eviction, VAD gating, jitter drop-late, viseme
  smoothing, subtitle line handling. The §19 bug list becomes
  regression tests first.
- **Contract:** mock Yvonta API (login, persona, lists, join,
  refusals, double error convention) and mock Womb (existing
  `test/mock_womb.py` pattern) — Aura steps testable with no
  real server, no real credentials.
- **Integration:** headless/fake Axon speaking buspackage:
  hello/welcome/refusal, two fake participants talking
  (per-speaker PCM + subtitles + end-of-speech), movement
  nearby updates, room hearing-set changes, reconnect, bye.
  A scripted fake brain (canned reply **text** + state — no PCM;
  Axon's speech conversion voices it) proves the
  clone-as-participant path before real Brains. Tests also cover
  the text paths: Axon STT text arriving as type 1 subtitles,
  clone text with no human in the hearing set producing no PCM,
  and barge-in (Aura keeps sending PCM/endstream; the clone's
  TTS stream stops).
- **Audio:** loopback latency measurement (capture→package,
  package→playback), echo/ducking checks on speakers, device
  switching, Android routing/interruption.
- **Soak/robustness:** malformed package fuzzing against the
  receiver (the `stateclone` class), socket stall/backpressure,
  cache corruption, GLB corruption, 1-hour conversation memory
  stability under ASan.
- **Platform:** Linux `.deb` install/upgrade preserving config;
  Android permission denial, background/foreground, call
  interruption, network transition, low-end device frame rate.
- **Human judgement:** lip-sync, blink/idle, spatial fade and
  thinking-state legibility are tuned by Dirk watching real
  conversations, not by metrics alone. Show comparisons; his
  verdict is evidence.

---

## 18. MVP vs later, and build steps

Build order context (Dirk): Yvonta API, Axon, Brains, Womb,
then Aura. Aura steps below assume the API/Axon pieces they
name, or run against mocks until those land. **No step starts
before Dirk approves it; existing code untouched except where
the step says so; Aura runs after every step.**

### 18.1 MVP — talk to one clone, honestly

In: login (or dev credential until issuance lands), persona
list from API/mock, join one-to-one, hello/bye with real
credentials, per-speaker PCM (human + Axon TTS) + type 1
subtitles, PTT/VAD, barge-in via Axon, echo ducking, Womb body
or built-in shell with placeholder fallback, audio-derived
lip-sync + blink, reconnect, plain-words errors, Linux first,
Android conversation parity.

Out of MVP: worlds/movement (needs Axon presence), wardrobe,
pairing QR (later, §3.2), any viseme metadata stream (optional
later extra only, §11.1), multi-account, and any credits UI —
Aura never displays or sells credits (§7.2). **AEC is not on
this list: it is necessary** (§10.4) and part of the
conversation work, not a later extra.

### 18.2 Steps (proposed order)

1. **Bug-fix foundation** (§19 order): payload validation,
   shutdown chain, subtitle null-crash, log double-free, ring
   races, clonemanager leak. Regression tests. README
   architecture correction. No new features.
2. **Hello/bye + credentials:** `credentials` module, dev
   provisioning, `SENDHELLO` ordering fix, `userid` rename,
   bye type 6, refusal handling. Against mock/fake Axon.
3. **`clonewomb` + `wombclient` integration:** full Aura build,
   Womb body in clonemanager, cache, placeholder fallback.
   Dirk's build is the real test (§2.3).
4. **`yvontaapi` client + home:** login, persona list
   (API/mock), persona display, join flow, joining states.
5. **Conversation polish:** per-speaker streams, jitter/mix,
   subtitles per speaker, state rendering
   (listening/thinking/speaking), echo ducking **and AEC**
   (necessary, §10.4), reconnect. MVP complete here.
6. **Android parity:** permissions, routing, lifecycle,
   Keystore, touch input, performance caps.
7. **Worlds:** movement intent + nearby interpolation,
   participants + avatar refs, scene/map load, rooms +
   hearing indicator, spatial fade. (After Axon presence.)
8. **Later:** wardrobe, pairing (code/QR), the Birth character
   creator as an in-Aura C UI (§5.2), panning, first-person,
   themes.

### 18.3 Later, explicitly

Resident-clone visiting at scale, group conversation UI
refinements, world creation/editing (not Aura), developer
embedding (EgoLink's job), UDP voice (not compatible with the
web — decided out, 2026-12-14). The Birth character creator
belongs here as a step too: it becomes part of Aura as a C UI
(§5.2, §18.2 step 8), while avatar generation stays Womb's.
(`lcusrelay` productisation is no longer listed: the module is
removed, §5.2. A Brains metadata blend is no longer listed
either — viseme metadata is at most an optional later extra,
§11.1.)

---

## 19. Known bugs — fix order

From the earlier review (§2.2), ordered by harm. Each fix
lands with a regression test (§17) in step 1 of §18.2, before
new features build on the broken part.

| # | Bug | Harm | Fix direction |
|---|---|---|---|
| 1 | Unchecked `payloadlen` in `stateclone.c` (renamed from `statetycho.c`, 2026-12-14) | Memory corruption from any server/network input; the `payload[payloadlen]='\0'` class | Validate magic/version/`payloadlen ≤ 4096` before any copy (§6.7); fuzz the receiver |
| 2 | Shutdown chain never runs (websocket/mic not torn down) | Hangs, leaked devices, mic left open — a privacy bug, not just tidiness | Ordered idempotent shutdown (§5.2); bye before socket close |
| 3 | `SENDHELLO` ordering bug + empty hardcoded credentials | Aura connects unauthenticated; blocks the whole hello design | Queue hello on live connection; credentials from `credentials` module; `userid` rename (§6.2, §9) |
| 4 | Early websocket text crashes on null subtitles | Crash on first subtitle before UI ready | Subtitle queue exists from boot; drop/buffer until screen ready |
| 5 | Ring-buffer races (audio/network) | Glitches, corruption under load; blocks audio work | Single-producer/single-consumer discipline or locked rings; ASan + soak |
| 6 | Double-free in log | Crash on shutdown/error paths | Ownership rule for log entries; NULL-after-free |
| 7 | No reconnect | Any network hiccup ends the conversation | `reconnecting` state + backoff + re-hello (§14) — feature-sized; after 1–6 |
| 8 | `free(0)`-class leak in `CLONEMANAGER_DESTROY` | Slow leak per clone switch | Destructor audit against §5.3 lifecycle |
| 9 | Stale README architecture (Axon as AI backend) | Misleads every new reader/contributor | Correct with first repo-touching step (§16) |

Also from the Axon-side review, Aura-adjacent: consistent
`apperence` spelling stays until a coordinated rename; do not
"fix" it drive-by in one file.

---

## 20. Decisions for Dirk

Already decided elsewhere (not re-asked): Axon voice +
shared speech conversion / API no-AI / Brains all thinking, in
text (2026-12-14); hello `apikey + userid`, bye type 6 empty;
PCM 16000; movement authority in Axon, nearby-only updates;
rooms hard audio boundaries; gain per recipient in Axon;
coding style (§5.3); build order API → Axon → Brains → Womb →
Aura.

**Decided by Dirk on 2026-12-14** (decision round, items
26–33 and 45–48 in `yvonta-decisions-all.md`; applied in the
sections named):

1. **Join mechanism** (§6.2, §7): API join call — Aura asks
   the Yvonta API to join a world; the API returns the Axon
   endpoint + context (who you are, where you spawn); Aura
   then connects to Axon and says hello (`apikey + userid`).
2. **`userid` issuance + pairing** (§3.2): simple first —
   login-then-issue (the API issues a `userid` to the
   logged-in device); registration website-only in v1; pairing
   code/QR later.
3. **Lip-sync source** (§11.1): audio-derived in Aura for all
   speakers in v1 (for clones, from the TTS audio Axon sends);
   viseme metadata from Brains is an optional later extra only.
4. **Talk defaults** (§10.1): push-to-talk on Linux,
   voice-activity (VAD) on Android, both switchable.
5. **Echo strategy** (§10.4): headphones prompt, ducking and
   half-duplex fallback stay as supporting measures — and
   **AEC is necessary**, not an optional later extra.
6. **Absent clone** (§11.4): "dan is hij er gewoon niet" — an
   absent clone is simply not there. No stand-in, no empty
   puppet, no fake one-to-one rendering; an "away" indication
   in the people list is fine.
7. **Avatar carrier in worlds** (§8.2): Axon relays the avatar
   reference in a control package (types 7+, JSON); Aura
   downloads the GLB from Womb. A participant with **no body
   appears as a ghost** ("spook") — Dirk's choice over an angel
   or a standard shell puppet. Body choice is recorded on the
   clone record, with a local override.
8. **Control package types 7+** (§6.1): welcome/error/presence/
   speaking-state/recording-indicator payloads are JSON on new
   packet types from 7, shared by Aura, EgoLink and Brains;
   audio and movement stay binary.
9. **Aura details package** (§6.5, §9.2, §13, §8.3, §12):
   fixed speaker sub-header + UTF-8 chat; send exact frame
   lengths, accept padded; Android mute + keep the socket
   briefly then a clean bye; credentials in libsecret on
   Linux, else a `0600` file; biometric unlock off by default;
   512 MB LRU cache for avatars/wearables; third-person camera
   in v1. **Exception: credits display in Aura is removed
   entirely** — no balance display, no credits UI, no purchase
   (§7.2, §14).
10. **Remembering-clone notice** (§15.3): the one-time short
    notice when entering a world whose clones remember
    conversations **stays** — "the clones here remember
    conversations, like people do".
11. **Aura cleanup** (§5.2, §19): `lcusrelay` is **removed**
    (it was needed for a demo that has already happened);
    `statetycho` is **renamed to `stateclone`** everywhere,
    including the known-bug list.
12. **Birth** (§1.2, §5.2, §18): Birth is incorporated into
    Aura as a UI made in C — the character-creator function
    becomes part of Aura itself. The standalone JavaScript web
    app does not grow.

Still open:

13. **Home screen shape** (§3.3): People + Places sections,
    one screen (proposal); first-run single-clone shortcut
    (§3.1). Dirk:
14. A few small inline proposals remain open where marked
    **[DECISION]** in the text (FFT prominence §3.7, protocol
    version policy §6.2, muted-state signalling §10.1, stereo
    panning §10.3, multiple accounts §9.3, wardrobe timing
    §8.4, performance numbers §12, colour/contrast themes
    §15.2). None of them blocks the steps above. Dirk:

---

## Appendix A — Proven vs inferred

| Claim | Status | Source |
|---|---|---|
| Aura is public C/raylib client, Linux + Android, FFT, vowel lip-sync, subtitles, `lcusrelay`, `.deb` + `/etc/yvonta/aura.conf` | Proven | Public repo README/root, checked 2026-12-13 (`lcusrelay` removed by Dirk's 2026-12-14 decision, §5.2) |
| Clones `clonedeus`/`clonesanta`, `clonemanager.c` birth/die/live/`apperence` callbacks | Proven | Earlier code review |
| Buspackage types 1 chat, 2 PCM, 3 endstream, 4 movement, 5 hello; hello `apikey[128]+creatureid[128]` | Proven | Earlier review; `axon-design.md` §2.2 |
| `SENDHELLO` ordering bug, empty hardcoded credentials, hello never sent | Proven | Earlier review; `axon-design.md` §2.2 |
| Bug list §19 (payloadlen, shutdown, subtitle null, log double-free, ring races, no reconnect, clonemanager leak) | Proven | Earlier review |
| `clonewomb`/`wombclient` delivered, mock-tested, not integrated in full Aura build | Proven | Step-1 delivery + `INTEGRATION.md` |
| Womb wearable API (hair/clothing/shoes/glasses, catalogue, cache) | Proven | Wearable API delivery 2026-12-10 |
| API methods `login/register/logout/isloggedin/balance/userstats/persona`, double error convention, `Api-Token` + `sessionid` | Proven (client-side) | EgoLink via `yvonta-api-design.md` §3.1 |
| Axon voice + shared STT/TTS, API no-AI, Brains all thinking in text, hello/bye/PCM 16000, rooms, spatial gain, movement authority | Designed (Dirk, 2026-12-13; speech amendment 2026-12-14) | This document §6; ecosystem design §2.1 (companion Axon documents predate the amendment) |
| One `users` table maintainer/clone/user; avatar reference fields; worlds/maps records | Designed, not in code | `yvonta-api-datamodel.md` |
| Brains repo has code | **False today** — README only, 1 commit | Public repo, checked 2026-12-13 |
| Clone/world list, join/placement, `userid` issuance, pairing, presence hints | Missing API surface | §7.2; `yvonta-api-design.md` §9 |
| Welcome/control packages type 7+, speaker sub-headers, state packages | Proposed here / Axon design | §6; `axon-design.md` §10 |
| Clone speech reaching Aura as Axon TTS of Brains text; human STT done once in Axon; no PCM or metadata from Brains | Designed (Dirk, 2026-12-14) | §3.4, §6.4–§6.5, §11.1 |
| Screens, states, UX flows, settings, accessibility | Proposed here | §3–§4, §15 |
| Secure-storage backends, Android lifecycle, talk defaults, cache budget, camera, chat sub-header, frame padding | Decided (Dirk, 2026-12-14) | §9, §13, §10.1, §8.3, §12, §6.5, §6 |
| AEC necessary in Aura; absent clone simply not rendered/spawned; no-body participant renders as a ghost; Birth character creator becomes an in-Aura C UI; credits never displayed in Aura | Decided (Dirk, 2026-12-14) | §10.4, §11.4, §8.2, §5.2, §7.2 |
| Aura README architecture sentences | Stale (pre-split) | §2.1; fix in §19 #9 |

## Appendix B — Sources

- `axon-design.md` — protocol, presence, rooms, spatial audio,
  Brains contract, style contract, roadmap.
- `yvonta-api-design.md` — API as proven by EgoLink, auth
  credentials, `persona`, gaps.
- `yvonta-api-datamodel.md` — `users` types, avatar/world/map
  records, login identity fields.
- `axon-decisions.md` — decided vs open, sorted by blocking.
- Public repos read-only via browser, 2026-12-13:
  https://github.com/Yvonta/aura ,
  https://github.com/Yvonta/egolink ,
  https://github.com/Yvonta/brains . No cloned code was run.
- Earlier Aura review and step-1 `clonewomb`/`wombclient`
  delivery, as recorded in prior conversation.

*End of design. Nothing here is built until Dirk approves the
step that builds it.*
