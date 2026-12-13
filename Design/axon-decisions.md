# Axon / Brains — decisions, sorted by when they actually block you

Updated 2026-12-13. Companion to `axon-design.md`.

**Major changes (Dirk, 2026-12-13): Axon is a voice communication
server only, and the Yvonta API has no AI either. There is no AI
in Axon and no AI in the Yvonta API.** Users and clones log in to
Axon to communicate — voice, movement, presence, rooms. The
Yvonta API is only user stuff and sessions: one `users` table
(`type` maintainer/clone/user), Api-Tokens, `userid` login tokens,
sessions, worlds/rules,
credits buying/balance, and permissions/consent — it is not an AI
proxy. All AI lives in a separate project, **Brains**: a clone's
brain joins Axon as a participant, hears and speaks like anyone
else, talks to Cortex / Grok / ElevenLabs directly for STT, LLM
and TTS, holds the provider keys, fetches clone data from the
Yvonta API and assembles prompts in Brains, and reports AI usage
to the Yvonta API so the maintainer's credits can be debited there. Transcripts,
scheduling and autonomy are Brains concerns, not Axon concerns;
credit buying and balance are Yvonta API concerns, AI spending
and usage reporting are Brains concerns.

Where this sheet and the older AI-in-Axon parts of
`axon-design.md` disagree, this sheet and the 2026-12-13 split win.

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
- **Axon is voice-only, no AI in Axon (new, 2026-12-13)** — Axon
  carries voice communication between participants: users and
  clones log in to communicate. Axon does no STT, no LLM, no TTS,
  holds no prompts, personas, transcripts or credits, and never
  calls an AI provider. All AI is **Brains**, a separate project:
  each clone's brain joins Axon as a participant and calls
  Cortex / Grok / ElevenLabs directly itself for STT/LLM/TTS.
  Transcripts, scheduling and autonomy live in Brains.
- **Yvonta API also has no AI (new, 2026-12-13)** — the API is
  only user stuff/sessions: one `users` table
  (maintainer/clone/user), Api-Tokens, `userid` login tokens,
  sessions, worlds/rules, credits
  buying/balance, and permissions/consent. It is not an AI proxy:
  no STT/LLM/TTS calls pass through it, it holds no provider
  keys, and it does not inject clone data into AI requests or
  assemble prompts. Brains talks to Cortex / Grok / ElevenLabs
  directly, holds the provider keys, fetches clone data from the
  API, assembles prompts in Brains, and reports AI usage back to
  the API for credit debit. The existing PHP `llm.php` /
  `tts.php` / STT endpoints are legacy and move to Brains; they
  do not stay in the API.
- **PCM 16000 everywhere** — participant ↔ Axon socket, and on the
  Brains side STT and TTS, i.e. between Brains and the providers
  it calls directly. The Yvonta API is not in the audio path and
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
  audio in or out. Rooms are defined on the map; the map API comes
  later.
- **`userid` security design** — the `userid` login token is
  treated as a bearer credential: random, hashed at rest as
  `userhash` on the `users` row, scoped by `apitokenid`
  (unique (`apitokenid`, `userhash`)), revocable,
  `userexpiresat`/`lastseenat` on the row, never logged,
  failed hellos rate-limited; in place before outside
  maintainers. The open remainder is Axon entry 3 below.
  (The latency design — under ~1 s target, instrument first,
  sentence-by-sentence TTS pipelining — now belongs to Brains and
  its direct provider calls, since Axon no longer runs the voice
  pipeline and no AI call passes through the Yvonta API.)

## Removed — stale AI-in-Axon decisions, do not answer

These were open only while the AI lived in Axon. The Brains split
removes them from Axon; where they still matter, they reappear as
Brains entries below.

- **STT partials in Axon** — gone. STT is a Brains ↔ provider
  question (Cortex / Grok / ElevenLabs, called directly by
  Brains); Axon just carries the audio, and the Yvonta API is
  not in that path at all.
- **Insufficient-credits UX in Axon** — gone from Axon (Axon knows
  nothing about credits); see Brains entry 15. Credit buying and
  balance live in the Yvonta API, but no AI metering happens
  there: Brains reports usage to the API for debit (entry 14).
- **Dev fallback Santa AI in Axon** — gone. No AI path in Axon to
  fall back to; a test clone is a brain like any other.
- **Transcript convention in Axon** — gone from Axon; transcripts
  are written by Brains to the Yvonta API's dedicated
  memory/transcript endpoints — the API stores the records,
  it does not produce or process transcripts. (Generic remote
  storage is removed from the design entirely, Dirk
  2026-12-13; clone/world/memory data are proper API records,
  avatar GLBs are served by Womb/file service with only the
  reference in the API.)
- **Provider defaults in Axon** — gone. Cortex vs Grok/ElevenLabs
  routing is Brains policy, executed by Brains calling the
  providers directly with keys Brains holds; Axon has no
  providers and the Yvonta API has no provider routing either.
  The old picture — API as AI gateway/proxy, clone data injected
  into AI requests server-side in the API, AI usage metered in
  the API as calls pass through — is superseded by the
  2026-12-13 split above.

---

# Axon decisions

## Blocks the first Axon step (buspackage + hello/bye + movement state)

1. **Movement numbers**
   Proposal: 10 Hz tick, 30 m nearby radius, 20 m hearing radius,
   speed caps per state, distance attenuation curve
   (`gain = clamp(1 / (1 + d), 0, 1)`, tuned by ear). These start
   as defaults and are tuned with Aura/EgoLink; world rules may
   override them later.
   Dirk:
2. **Brace style for new files**
   Proposal: braces on their own line in new files (the
   `main.c`/`clonemanager.c` style); when editing an existing
   file, match that file.
   Dirk:

## Blocks hello auth / participant join

3. **User resolve + remaining `userid` security**
   Proposal: one Yvonta API method takes `apikey + userid`
   (login token) and returns the `users` row's `id`, `type`
   (maintainer/clone/user), `name` and `world` — plus only
   what a voice server needs beyond that: reality to join,
   spawn position/room, and speak/move permissions. No persona,
   no prompt, no balance: Axon never refuses a hello for zero
   credits. Balance lives in the Yvonta API (the maintainer's),
   but deciding whether a clone may spend — and reporting the
   usage afterwards — is Brains' job, never Axon's. Remainder
   to decide: `userid` token expiry length
   (`userexpiresat`), who may revoke, short-lived
   session-token exchange in v1 or later, and multiple app
   identities per `users` row later (v1: one login identity
   per row). A mock
   resolve implements the shape meanwhile, so this blocks the real
   hello, not the mock. You said you will think more about
   `userid` security — no answer needed until this step.
   Dirk:
4. **JSON control payloads for types 7+**
   Proposal: a minimal set, numbers fixed in the step that adds
   them, agreed with Aura, EgoLink and Brains — welcome (your
   participant id, world, spawn), error, join/leave presence,
   speaking state (who is talking, for animation), and subtitle/
   chat relay. Subtitles originate in Brains; Axon only routes
   them to the same hearing set as the voice. No listening/
   thinking state from Axon — if a client shows that, the brain
   sends it.
   Dirk:

## Blocks the voice transport step

5. **Transport: UDP vs WebSocket/TCP, jitter buffer, packet loss**
   Proposal: stay on WebSocket/TCP for v1 — it is what Axon,
   Aura and EgoLink already speak, and Brains will usually sit on
   a good network. PCM in small chunks (20–40 ms), a small
   adaptive jitter buffer on the receiving client (roughly
   60–120 ms), late audio dropped rather than played late, no
   retransmission logic of our own. Revisit UDP only if measured
   TCP head-of-line blocking actually hurts conversations; that
   measurement comes before any rewrite.
   Dirk:
6. **Mixing speakers vs separate streams**
   Proposal: separate stream per speaker. Axon forwards each
   audible speaker's PCM with a speaker id in the sub-header and
   distance gain already applied; the client mixes. This keeps
   per-avatar lip-sync and speaking animation possible, which a
   pre-mixed stream would destroy. Cap simultaneous audible
   speakers (proposal: nearest 4 in the hearing set) to bound
   bandwidth and CPU.
   Dirk:

## Can wait for the world steps

7. **Presence across rooms + map format**
   Proposal: see-but-not-hear — nearby updates still show
   participants in adjacent rooms within radius, but audio stays
   hard-isolated. Alternative: rooms hide presence too. Map/room
   geometry format is decided when you add the map API; until
   then rooms are placeholder boxes.
   Dirk:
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
   Dirk:

---

# Brains decisions (new section)

Brains is where the AI lives: a clone's brain joins Axon as a
participant, calls Cortex / Grok / ElevenLabs directly for
STT/LLM/TTS with provider keys Brains itself holds, fetches
clone data from the Yvonta API, assembles prompts in Brains,
reports AI usage to the API for credit debit, and owns
transcripts, scheduling and autonomy. The legacy PHP `llm.php` /
`tts.php` / STT endpoints move here. These entries are sorted
the same way — by when they block.

## Blocks the first Brains step (one clone joins Axon and talks)

10. **Brain placement / clones per process**
    Decided shape (Dirk, 2026-12-13): Brains runs on top of
    Cortex on a **local machine**, co-located with Cortex
    (Whisper/Chatterbox/Ollama) for low AI latency, and **logs
    in to Axon** outbound as clone participant(s) — no inbound
    ports needed; HTTPS out to the Yvonta API for clone data
    and credits metering. Grok/ElevenLabs backup from Brains
    when local GPU/CPU load requires. Multiple Brains machines
    can each host clones and log into the same Axon reality
    (scaling). Open: clone placement across Brains machines
    (which machine hosts which clone, migration when a machine
    goes offline) and clones-per-process cap — proposal: many
    clone sessions per Brains process with a configurable cap,
    not one process per clone; a crashed brain session restarts
    without taking the world down; resident brains are started
    by Brains itself, visitor-triggered brains on demand.
    Dirk:
11. **Brain auth per clone**
    Proposal: each clone brain logs in to Axon with its own
    `userid` token, scoped to that clone and world, issued and
    revocable through the Yvonta API — no shared Brains service
    key that can impersonate every clone. Brains holds these
    credentials server-side only, never logs them, and uses the
    same scoped identity when fetching clone data from the
    Yvonta API and reporting AI usage back to it, so usage
    reports and transcripts attach to the right clone. Provider
    calls are separate: they authenticate with the provider keys
    Brains holds (entry 13), never with a maintainer's Api-Token
    or a clone's `userid` token.
    Dirk:
12. **Speaking arbitration / floor control**
    Proposal: Brains arbitrates, Axon only reports. One clone
    speaks at a time per conversation group/room; a user starting
    to talk (barge-in) stops the speaking clone; other clones
    queue with a cooldown so clone↔clone chatter cannot monopolise
    the floor. Axon's part is limited to communication facts —
    speaking-state events and who is audible to whom — never a
    decision about who *should* talk.
    Dirk:
13. **Provider key custody in Brains**
    Proposal: provider keys live in Brains and nowhere else —
    Cortex, Grok and ElevenLabs credentials are held server-side
    by Brains (environment / secret store, per environment),
    never in Axon, never in the Yvonta API, never in clients,
    and never logged. They move with the legacy PHP `llm.php` /
    `tts.php` / STT code when it moves to Brains, and are removed
    from the PHP/API side at cutover. Keys are rotatable without
    touching Axon or the API; a maintainer's Api-Token and a
    clone's `userid` token are never forwarded to a provider.
    Bring-your-own-key for outside maintainers is not v1; if it
    ever comes, it is a separate decision, not a reason to put
    keys back in the API.
    Dirk:
14. **Usage-report shape, Brains → Yvonta API**
    Proposal: Brains reports raw usage, the API prices and
    debits. One report per billable operation (STT, LLM, TTS),
    sent after the operation: an idempotency id generated by
    Brains, clone id (`users.id`, type `clone`), the maintainer to debit (`apitokens.userid`),
    session/conversation id, provider and model, operation,
    raw units (audio seconds for STT, input/output tokens for
    LLM, characters or audio seconds for TTS), start/end
    timestamps, and success or failure. No prompt, transcript or
    audio content in the report. The API dedupes on the
    idempotency id (Brains retries safely until acknowledged),
    applies its own pricing, debits the balance, and returns the
    remaining balance so Brains knows when to stop. Brains
    checks balance with the API before spending; whether the
    API also needs a reservation/hold so parallel clones cannot
    overspend the same balance, or whether a small negative
    balance is acceptable, is part of this decision.
    Dirk:
15. **Insufficient-credits behaviour in Brains**
    Proposal: Brains checks the balance with the Yvonta API
    before spending (LLM/TTS), never mid-sentence, and reports
    usage afterwards for debit (entry 14). If credits run out,
    the clone says one short line (pre-rendered, so it costs
    nothing), then stays present but silent and responsive no
    longer; the owner is notified through the API. Axon is not
    involved and the participant is not kicked. Exact wording
    and whether the clone leaves instead are yours.
    Dirk:

## Blocks resident clones / autonomy

16. **Autonomy default, resident scope, credit payer**
    Proposal: default is responsive — a clone talks when talked
    to. Resident/social autonomy (clone present and chatting
    without a visitor) is opt-in per world and per clone, with a
    chatter budget. Credit payer: the maintainer pays —
    credits debit the maintainer (`apitokens.userid`) based on
    usage, Brains naming that maintainer in its usage reports;
    resident chatter likewise, never silently by a visitor. Who may start a reality
    with resident clones but no visitors follows from that: the
    world owner, or Brains on the owner's schedule.
    Dirk:

## Policy — yours to decide, no rush

17. **Consent, stewardship and children policy**
    Proposal: a clone of a person is created only by that person
    or with documented consent / a named steward, including after
    death; the steward can pause, restrict or delete the clone
    and its memory. Children in worlds get stricter defaults —
    shorter memory retention, content limits, no resident
    autonomy directed at them — recorded as permissions/consent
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

Credits pricing/payment, canonical API host and other API-side
(user stuff/sessions) decisions live in `yvonta-api-design.md`
§12 — not duplicated here. Provider routing thresholds and the
cloud-consent default for sending audio/text to Grok/ElevenLabs
are Brains-side now, since Brains calls the providers directly;
they belong with the Brains design, not the API design.
