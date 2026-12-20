# Axon / Brains — decisions, sorted by when they actually block you

Updated 2026-12-14. Companion to `axon-design.md`.

> **Revision 2026-12-14 (speech amendment — Dirk).** Only human users
> need audio; clones have enough with text. **Speech conversion moves
> from Brains to Axon: Axon owns shared STT/TTS.** Human speech is
> transcribed once per speaker in Axon and delivered as text to the
> clones in the hearing set (speaker identity preserved); clone
> replies stay text inside the system, and Axon synthesises each clone
> utterance once, in that clone's voice, only when a human in the
> hearing set needs audio, spatialised per listener. **Brains is
> text-first** — LLM/persona/memory/autonomy only: it does not run
> Whisper/Chatterbox for normal Axon conversations and does not send
> PCM normally. This supersedes the 2026-12-13 statements below that
> gave Brains STT/TTS and a PCM path. Entries S1–S4 were the new
> decisions it created — all four were decided the same day (see
> the decision-round note below).

> **Revision 2026-12-14 (decision round applied — Dirk).**
> Dirk answered the consolidated decisions (items 1–33 and
> 45–48 in `yvonta-decisions-all.md`). Every item he decided
> has been moved out of the open lists below into **Already
> decided** with the decided wording — including the corrected
> ones: **one clone per Brains process** (not many), **partial
> transcripts do go to Brains**, **no UDP anywhere**, **no
> load-based spill to Grok/ElevenLabs**, and the clone's
> history kept **by Brains itself, locally, impossible to
> turn off** (no write-back to the API, no "don't remember
> this visit", no 90-day retention). Items 34–44
> (Afterlife/policy and the can-wait list) remain open below.

**Major changes (Dirk, 2026-12-13, speech part superseded
2026-12-14 above): Axon is a voice communication server, and the
Yvonta API has no AI. There is no LLM in Axon and no AI in the
Yvonta API.** Users and clones log in to Axon to communicate —
voice (humans) / text (clones), movement, presence, rooms. The
Yvonta API is only user stuff and sessions: one `users` table
(`type` maintainer/clone/user), Api-Tokens, `userid` login tokens,
sessions, worlds/rules,
credits buying/balance, and permissions/consent — it is not an AI
proxy. The clone intelligence lives in a separate project,
**Brains**: a clone's brain joins Axon as a text participant,
receives transcripts and sends replies as text, talks to
Cortex directly for LLM only (Grok only for testing or a
GPU-less machine), holds the LLM
provider keys, fetches clone data from the Yvonta API and
assembles prompts in Brains, and reports LLM usage
to the Yvonta API so the maintainer's credits can be debited there.
Axon reports speech usage (STT/TTS) to the API the same way — one
reporter per stage, no double counting. A clone's history is
kept by Brains itself, locally — it is not an API record and
nothing is written back (decided 2026-12-14). Scheduling and
autonomy are Brains concerns, not Axon concerns;
credit buying and balance are Yvonta API concerns, LLM spending
and usage reporting are Brains concerns, speech spending and its
reporting are Axon concerns.

Where this sheet and the older AI-in-Axon parts of
`axon-design.md` disagree, this sheet and the 2026-12-13 split as
amended 2026-12-14 win.

Build order: **Yvonta API first, then Axon (voice), then Brains,
then Womb, then Aura.** Brains is inserted between Axon and Womb:
Axon must be able to carry a conversation before a brain joins one,
and Womb/Aura then build on a working voice + brain path.

You do not need to answer all of these before building can start,
and no step starts before you approve it. Where there is a
proposal, it is written out so you can just say "ok" or cross it
out. Every entry has a blank `Dirk:` line for your answer.

## Already decided — no need to answer again

- **`userid` terminology (Dirk, 2026-12-13)** — hello is
  `apikey + userid`. Here `userid` is the login token
  (`char[128]`) identifying the end user within the
  maintainer's api key; it is not the numeric `users.id`, and
  not the numeric `userid` foreign-key columns elsewhere
  (e.g. `apitokens.userid`, `worldmembers.userid`). A clone
  row also has a `userid` token, to log in to Axon as a
  participant; a maintainer has none. Renaming Aura's hello
  field to `userid` is a client change still to make.
- **One `users` table (new, 2026-12-13)** — maintainers,
  clones and users are one MariaDB table `users` in the
  Yvonta API, `type` enum `maintainer`/`clone`/`user`. Maintainer =
  developer/app holding the api key (`apitokens.userid` →
  maintainer), the paying customer: credits debit the
  maintainer based on usage. Clone row holds
  `ownerid`/persona/voice/avatar/consent, no password, logs
  in to Axon as a participant via its `userid` token.
  User = end user / app user, identified within the
  maintainer's api key by its `userid` token. A maintainer
  has no `userid` token. Login identity on the row:
  `userhash`, `apitokenid` scope, `userexpiresat`,
  `lastseenat`, unique (`apitokenid`, `userhash`); one login
  identity per row in v1 (multiple app identities later =
  decision, entry 3). User resolve returns
  `id`/`type`/`name`/`world`.
  `memories`/`transcripts.cloneid` = `users.id` of type
  `clone`; `worldmembers.userid` (numeric foreign key) any
  type. Axon hello: `apikey + userid` (login token, see the
  terminology note above). No separate developer
  account/role — that is `type=maintainer`.
- **Axon is voice communication + shared speech conversion, no LLM
  in Axon (2026-12-13, speech amended by Dirk, 2026-12-14)** — Axon
  carries communication between participants: users and clones log
  in to communicate. Axon does no LLM, holds no prompts, personas or
  credits — but it **does own shared STT/TTS** (Dirk, 2026-12-14:
  only human users need audio; clones have enough with text). Axon
  transcribes each human speaker once and delivers the text, with
  speaker identity, to the clones in the hearing set; it synthesises
  each clone utterance once in that clone's voice only when a human
  in the hearing set needs audio, and spatialises it per listener.
  The clone intelligence is **Brains**, a separate project: each
  clone's brain joins Axon as a **text** participant and calls
  Cortex directly itself for LLM only (Grok only for testing
  or a GPU-less machine).
  The clone's own history, scheduling and autonomy live in
  Brains — the history locally, and it cannot be turned off.
- **Yvonta API also has no AI (new, 2026-12-13)** — the API is
  only user stuff/sessions: one `users` table
  (maintainer/clone/user), Api-Tokens, `userid` login tokens,
  sessions, worlds/rules, credits
  buying/balance, and permissions/consent. It is not an AI proxy:
  no STT/LLM/TTS calls pass through it, it holds no provider
  keys, and it does not inject clone data into AI requests or
  assemble prompts. Brains talks to Cortex / Grok
  directly for LLM, holds the LLM provider keys, fetches clone data
  from the API, assembles prompts in Brains, and reports LLM usage
  back to the API for credit debit. The existing PHP `llm.php`
  endpoint is legacy and moves to Brains; the legacy `tts.php` / STT
  endpoints are legacy and move to **Axon's speech conversion**;
  none of them stays in the API.
- **PCM 16000 on the human audio path only (amended 2026-12-14)** —
  human participant ↔ Axon socket, and between Axon and its speech
  service where that is a separate service. **Brains exchanges text
  with Axon and sends no PCM normally**; there is no Brains-side
  STT/TTS audio path. The Yvonta API is not in the audio path and
  needs no PCM support.
- **Hello / bye** — hello is type 5 with
  `apikey[128] + userid[128]`; bye is type 6, empty payload.
  `userid` here is the login token (`char[128]`), not a
  session id and not the numeric `users.id` or the numeric
  `userid` foreign-key columns elsewhere: it identifies the
  end user — a `users` row of type `user` — within the
  maintainer's api key (scoped by `apitokenid`). A clone row
  also has a `userid` token, and clone brains log in the
  same way, as participants — clone rows have no password.
  A maintainer has no `userid` token. Renaming Aura's hello
  field to `userid` is a client change still to make.
- **Coding style** — function names `FILENAME_FUNCTIONNAME` in
  capitals, underscore only after the filename; one typedef struct
  per `.h`/`.c` file group, named as the filename in capitals;
  `#pragma once`; the properties variable is always lowercase `v`.
- **Movement authority** — Axon tracks position, direction, speed,
  acceleration and animation/player-or-clone state, integrates
  client intent, and replies with nearby participants only. A
  clone brain sends movement intent like any other participant;
  Axon does not decide where a clone wants to go.
- **Rooms** — hard audio boundaries inside a world/reality: no
  audio in or out. Rooms are defined on the map (map storage/
  loading designed 2026-12-13, `axon-design.md` §7.6).
- **`userid` security design** — the `userid` login token is
  treated as a bearer credential: random, hashed at rest as
  `userhash` on the `users` row, scoped by `apitokenid`
  (unique (`apitokenid`, `userhash`)), revocable,
  `userexpiresat`/`lastseenat` on the row, never logged,
  failed hellos rate-limited; in place before outside
  maintainers. The open remainder is Axon entry 3 below.
  (The latency design — under ~1 s target, instrument first,
  sentence-by-sentence TTS pipelining — is split since 2026-12-14:
  the TTS pipelining belongs to **Axon's speech conversion**, the
  LLM streaming to Brains and its direct provider calls. No AI call
  passes through the Yvonta API.)
- **Canonical API host (Dirk, 2026-12-14)** — the API host is
  `https://yvonta.net`, pointing to a VPS. The port-80 HTTP
  redirect only redirects website visitors. No more
  yvonta.net-vs-.com question.
- **User resolve is a separate API method (Dirk, 2026-12-14)** —
  not `persona` extended. Axon sends `apikey + userid`; the API
  answers whether the participant has permission and returns a
  `sessionid` to Axon, valid for that **one connection only**.
  `userid` itself is long-lived, revocable, stored hashed, one
  per `users` row in v1. Axon gets id/type/name/world, spawn,
  speak/move permissions, and for clones
  `voiceid`/`voicesampleref`/`consentcloud` — no persona, no
  memories, no balance.
- **Movement numbers (Dirk, 2026-12-14)** — decided as starting
  values, tunable later by ear and measurement: 10 Hz tick,
  30 m nearby radius, 20 m hearing radius, speed caps,
  `gain = clamp(1/(1+d),0,1)`. Presence across rooms is
  see-but-not-hear. Positions are **not** persisted.
- **Brace style (Dirk, 2026-12-14)** — opening brace on its own
  line in new files; when editing an existing file, match that
  file.
- **Control messages (Dirk, 2026-12-14)** — packet types 7+ with
  JSON payloads (welcome/error/presence/speaking-state), shared
  by Aura, EgoLink and Brains. Audio and movement stay binary.
- **Voice transport (Dirk, 2026-12-14)** — WebSocket **only**.
  **No UDP anywhere**: UDP is not compatible with the web.
  PCM chunks 20–40 ms, per-speaker streams, nearest 4 audible,
  jitter buffer 60–120 ms.
- **Speech module placement (Dirk, 2026-12-14)** — option B:
  Axon owns and directs STT/TTS, but calls **Cortex as the
  shared speech service** for the Whisper/Chatterbox work.
- **When TTS starts (Dirk, 2026-12-14)** — at utterance start if
  a human is in the hearing set at that moment,
  sentence-by-sentence; a human entering mid-utterance hears
  from the next sentence; clone-only audience = no synthesis.
- **Partial STT delivery (Dirk, 2026-12-14)** — partial
  transcripts **do** go to Brains while the human is still
  speaking, so a clone can start thinking sooner; the final
  transcript confirms the turn.
- **Voice cache (Dirk, 2026-12-14)** — session-only: dropped
  when the clone leaves or the reality ends.
- **Brains shape (Dirk, 2026-12-14)** — Brains is **C**. **One
  clone per Brains process**. A clone **can** have multiple
  copies — one in each of different worlds or realities.
  Speaking arbitration runs **between processes via Axon's
  speaking-state packages**; the clones of one reality run on
  one machine; human barge-in always wins; clone-to-clone
  conversation is on with a small hourly budget, living room
  only. Autonomy defaults: `responsive` generally, `social` in
  family-home shared rooms, `silent` at night. Who may start a
  brain: maintainer/world-operator authority via the API, each
  clone its own scoped `userid`, no shared service key.
- **Provider routing (Dirk, 2026-12-14, corrected same day)** —
  Grok and ElevenLabs are **only** for testing, or for a
  machine deployed without a GPU — **never** a load-based
  backup/spill. Cloud consent default is `ownhardwareonly`;
  cloud only by explicit opt-in. LLM keys live only in Brains;
  speech credentials live with Axon's speech conversion.
- **Clone memory (Dirk, 2026-12-14)** — the clone/Brains keeps
  its **own history itself, locally**. It remembers who it
  talked to and when, and learns from previous conversations.
  This **cannot be turned off**, just as it cannot with people.
  There is **no** "don't remember this visit" option, **no**
  90-day transcript retention default, **no** quiet-room
  transcript-off memory rule, and **no** memory/transcript
  write-back to the API — history is not an API record. The
  only idempotency left is a local `requestid` duplicate
  protection inside Brains. Usage reports do stay: Brains
  reports LLM usage, Axon reports speech usage.
- **Mid-session `userid` revocation (Dirk, 2026-12-14)** —
  Brains notices at its next API check and stops the clone
  neatly; the clone is refused at its next hello; a direct
  push-drop from Axon comes later.
- **Credits (Dirk, 2026-12-14)** — Mollie first (iDEAL),
  1 credit = €0.01, credit packs, no expiry, free sandbox test
  credits, family subscription first (Yvonta as maintainer),
  developer credits later. Usage reports: `requestid`
  idempotency, 24-hour late-report window, balance never
  negative, trusted machines only in v1; the maintainer pays
  both reporters (Brains for LLM, Axon for speech), no stage
  counted twice. Insufficient credits: the clone finishes its
  turn, says one neutral line, then goes quiet or rests per
  maintainer/world policy — never a sales line to visitors.
- **Aura-side facts (Dirk, 2026-12-14)** — a participant with no
  body appears as a **ghost** ("spook"); an absent clone is
  simply not there; `statetycho` in Aura is renamed
  **`stateclone`**; `lcusrelay` is removed from Aura.

## Removed — stale AI-in-Axon decisions, do not answer

These were open only while the AI lived in Axon. The Brains split
removes them from Axon; where they still matter, they reappear as
Brains entries below.

- **STT partials in Axon** — *historical (2026-12-13): removed when
  STT was Brains' job. Superseded and decided 2026-12-14:* STT
  is Axon's again, and partial transcripts **do** go to Brains
  while the human is still speaking (see Already decided
  above). The Yvonta API is not in that path at all.
- **Insufficient-credits UX in Axon** — gone from Axon (Axon knows
  nothing about credits); the Brains behaviour is decided
  (see Already decided, Credits). Credit buying and
  balance live in the Yvonta API, but no AI metering happens
  there: usage is reported to the API for debit (entry 14 —
  Brains for LLM, Axon for speech since 2026-12-14).
- **Dev fallback Santa AI in Axon** — gone. No AI path in Axon to
  fall back to; a test clone is a brain like any other.
- **Transcript convention in Axon** — gone from Axon.
  *Corrected 2026-12-14:* there is no transcript write-back at
  all — Brains keeps the clone's history itself, locally; it
  is not an API record and there are no memory/transcript
  endpoints for it. (Generic remote storage is removed from
  the design entirely, Dirk 2026-12-13; clone/world data are
  proper API records, avatar GLBs are served by Womb/file
  service with only the reference in the API.)
- **Provider defaults in Axon** — *partly historical.* LLM routing
  (Cortex vs Grok/ElevenLabs) is Brains policy, executed by Brains
  calling the providers directly with keys Brains holds; the
  Yvonta API has no provider routing. Since 2026-12-14 Axon does
  have speech providers again — its own STT/TTS via the Cortex
  speech service (cloud only by explicit opt-in, never as a
  load-based spill) under the clone's `consentcloud` flag —
  which is Axon speech policy, not a return of the old picture:
  API as AI gateway/proxy, clone data injected into AI requests
  server-side in the API, AI usage metered in the API as calls
  pass through — that stays superseded by the 2026-12-13 split.

---

# Axon decisions

*Entries 1–7 and S1–S4 were decided by Dirk on 2026-12-14 and
moved to **Already decided** above. What remains open here is
the can-wait list (items 34–44 of the consolidated list).*

## Can wait for the world steps

8. **Placement model**
   Proposal: client directed by the API — the Yvonta API tells a
   client (and a brain) which Axon host/reality to connect to.
   Only matters when a second host is real; one Axon process
   until then, no redirect protocol in v1.
   Dirk:

## Cleanup, whenever

9. **Env prefix**
   Proposal: migrate `PERSONASERVER_*` to `AXON_*` in the cleanup
   step that removes the legacy AI configuration, keeping the old
   prefix as an alias for one release so existing deployments do
   not break silently.
   Dirk: Decided 2026-12-15 — `AXON_*` remains, as the
   env-override layer of the shared config mechanism
   (consolidated decision 51); Axon now loads config the
   Yvonta API way (defaults → `axon.conf` file → `AXON_*`
   override), implemented 2026-12-15.

# Brains decisions (new section)

Brains is where the clone intelligence lives, **text-first**: a
clone's brain joins Axon as a text participant, receives
transcripts from Axon's STT and sends replies as text, calls
Cortex directly for LLM (Grok only for testing or a GPU-less
machine — never a load-based backup) with LLM provider keys
Brains itself holds, fetches clone data from the Yvonta API,
assembles prompts in Brains, reports LLM usage to the API for
credit debit, and keeps the clone's own history itself,
locally — it cannot be turned off. It
does not run Whisper/Chatterbox for normal Axon conversations and
does not send PCM normally. The legacy PHP `llm.php` endpoint
moves here; `tts.php` / STT move to Axon's speech conversion.
*Entries 10–16 were decided by Dirk on 2026-12-14 and moved to
**Already decided** above; only the policy entries remain open.*

## Policy — yours to decide, no rush

17. **Consent, stewardship and children policy**
    Proposal: a clone of a person is created only by that person
    or with documented consent / a named steward, including after
    death; the steward can pause, restrict or delete the clone
    and its memory. Children in worlds get stricter defaults —
    content limits, no resident
    autonomy directed at them — recorded as permissions/consent
    (memory itself is settled, not a default to tune: a clone
    always remembers, see Already decided, Clone memory)
    and world rules in the Yvonta API, fetched and enforced by
    Brains, never improvised by a brain.
    Dirk:
18. **First world**
    Proposal: a small family home first — one or two rooms, a
    couple of clones — because it exercises rooms, presence and
    resident behaviour at the smallest scale. Village and
    memorial garden after; the memorial garden waits until the
    consent/stewardship policy (entry 17) is settled.
    Dirk:

---

Credits pricing/payment and the canonical API host were
**decided on 2026-12-14** (see Already decided above); other
API-side (user stuff/sessions) decisions live in
`yvonta-api-design.md` §12 — not duplicated here. There are no
LLM routing thresholds to tune: Grok/ElevenLabs are never a
load-based backup, and the cloud-consent default is decided —
`ownhardwareonly`, cloud only by explicit opt-in.
