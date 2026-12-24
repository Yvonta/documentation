# Yvonta — all decisions in one place

> **Revision 2026-12-14 (decision round — Dirk).** Dirk answered
> the consolidated questions one by one in chat on 2026-12-14.
> Items **1–33 and 45–48 are decided** and recorded below with
> his wording; the design documents have been swept to match.
> Items **34–44 remain open**, deliberately deferred by Dirk to
> another time; they block nothing in the first build steps.

> **Revision 2026-12-14 (speech amendment — Dirk).** Decided, not
> open: only human users need audio; clones have enough with text.
> **Axon owns shared STT/TTS** (human speech transcribed once per
> speaker, delivered as text to clones in the hearing set; clone
> utterances synthesised once in the clone's voice only when a human
> needs audio). **Brains is text-first** — LLM/persona/memory/
> autonomy only, no Whisper/Chatterbox for normal Axon
> conversations, no PCM normally. Speech-conversion location,
> Brains STT/TTS and the clone PCM path are therefore removed from
> the open lists below; the amendment's only new open questions are
> items 45–48. Full text in `axon-decisions.md` (2026-12-14).

Consolidated 2026-12-13 from the four new designs
(`yvonta-ecosystem-design.md` §16, `yvonta-afterlife-design.md` §19,
`yvonta-aura-design.md` §20, `yvonta-brains-design.md` §16) plus the
existing `axon-decisions.md`. Those four lists hold 84 numbered
items, but many are the same question asked in several documents —
cloud consent, autonomy, credits, memory retention and the
created-after-death policy each appear three times. Below each
question appears **once**, sorted by the build step it blocks
(build order: Yvonta API → Axon → Brains → Womb → Aura → Afterlife),
with the proposal from the designs so "ok" is a complete answer.
Source tags like [eco 13] point back to the original lists.

Already decided, not re-asked: Axon voice communication + shared
speech conversion (STT/TTS, 2026-12-14), Yvonta API no AI, Brains
holds the clone intelligence (text-first, LLM only); hello
`apikey + userid`, bye type 6; PCM 16000 on the human↔Axon path
only, clones exchange text; one `users` table
(maintainer/clone/user), all-lowercase field names;
movement authority in Axon, rooms are hard audio boundaries;
Dirk's C style rules. See `axon-decisions.md` for the full list.

Nothing here starts building. Items 1–33 and 45–48 were answered
on 2026-12-14; items 34–44 are still open for a later round.

## Blocks the Yvonta API build (first)

1. **Canonical API host** — `yvonta.net` vs `yvonta.com`, and the
   endpoint URLs EgoLink does not reveal. [eco 1, brains 14]
   Dirk: **Decided 2026-12-14:** the API host is
   `https://yvonta.net`, pointing to a VPS. There is an HTTP
   redirect on port 80, but that is only to redirect website
   visitors.
2. **User resolve shape** — new method or extend `persona`; exactly
   what it returns for user vs clone. Proposal: returns
   id/type/name/world plus reality, spawn and speak/move
   permissions; for a clone also `voiceid`/`voicesampleref` +
   `consentcloud` so Axon can TTS in its voice (2026-12-14); no
   persona, no memories, no balance. [eco 2, brains 14, axon 3]
   Dirk: **Decided 2026-12-14:** yes. Axon makes an API request
   asking whether this user has permission, and the API gives a
   `sessionid` back to Axon.
3. **`userid` token rules** — expiry length, who may revoke,
   short-lived session-token exchange in v1 or later, multiple app
   identities per `users` row later (v1: one). [eco 3, brains 7,
   axon 3]
   Dirk: **Decided 2026-12-14:** the `sessionid` the API returns
   is valid for that one Axon connection only. (Proposal as put:
   `userid` itself is long-lived and revocable by owner/maintainer,
   stored hashed; one `userid` per `users` row in v1.)
4. **Maintainer signup** — self-service or manual; Api-Token per
   app (proposal) or per maintainer; session lifetime. [eco 4]
   Dirk: **Decided 2026-12-14:** "prima" — proposal stands: manual
   or approved signup in v1 (self-service later), one Api-Token
   per app, account login session 30 days.
5. **How the server knows the user** on JSON-RPC calls after login
   today: cookie, token binding, or not yet user-scoped. [eco 5]
   Dirk: **Decided 2026-12-14:** "cookie is prima" — the login
   `sessionid` travels as a cookie, alongside the `Api-Token`
   header identifying the app.
6. **Schema additions** — `consent` JSON + `schedule` JSON on clone
   rows, events/reports in `worlds.rules`/`log` for v1.
   [afterlife 18, brains 18]
   Dirk: **Decided 2026-12-14:** yes — JSON fields on the clone
   row and in `worlds.rules`/`log`, no extra tables. (Table
   count note: item 18 later removed the `memories` and
   `transcripts` tables — history lives in Brains — so the
   model is **10 tables**, not 12.)

## Blocks the first Axon step

7. **Movement numbers** — proposal: 10 Hz tick, 30 m nearby,
   20 m hearing, speed caps, `gain = clamp(1/(1+d),0,1)` tuned by
   ear; presence across rooms see-but-not-hear; position
   persistence. [axon 1+7, eco 17]
   Dirk: **Decided 2026-12-14:** yes — the proposal stands as the
   starting values, tunable later by ear and measurement.
8. **Brace style for new files** — proposal: braces on own line,
   match the file when editing existing code. [axon 2]
   Dirk: **Decided 2026-12-14:** A — opening brace on its own line
   for new files; match the file when editing existing code.
9. **Control payloads types 7+** — welcome/error/presence/
   speaking-state/recording-indicator JSON shapes, agreed with
   Aura, EgoLink and Brains. [axon 4, eco 20, aura 10, brains 11]
   Dirk: **Decided 2026-12-14:** yes — control messages use new
   packet types from 7 with JSON payloads, shared by Aura,
   EgoLink and Brains; audio and movement stay binary.
10. **Voice transport** — proposal: WebSocket/TCP v1, PCM chunks
    20–40 ms, separate stream per speaker (nearest 4 audible),
    jitter buffer 60–120 ms, UDP only if measurements demand it.
    Human PCM only; clones/Brains exchange text (2026-12-14).
    [axon 5+6, eco 18, brains 11]
    Dirk: **Decided 2026-12-14:** WebSockets — UDP is not
    compatible with the web, which is exactly why Dirk chose
    WebSockets. No UDP path.

## Blocks the Axon speech-conversion step (added 2026-12-14)

45. **Speech module placement** — inside the Axon process, or Axon
    calling a shared Cortex speech service (Whisper/Chatterbox)?
    Axon owns STT/TTS either way. [axon S1]
    Dirk: **Decided 2026-12-14:** B — Axon owns and directs
    STT/TTS, but calls Cortex as the shared speech service for
    the heavy Whisper/Chatterbox work.
46. **When TTS starts** for a mixed clone/human audience — proposal:
    at utterance start if a human is in the hearing set then,
    sentence-by-sentence; human entering mid-utterance hears from
    the next sentence; clone-only audience = no synthesis.
    [axon S2]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.
47. **Partial STT delivery** — proposal: final transcripts only to
    Brains in v1; partials stay in Axon for listening state/barge-in.
    [axon S3]
    Dirk: **Decided 2026-12-14:** yes, the other way — Brains
    does receive partial transcripts while the human is still
    speaking, so a clone can start thinking sooner; the final
    transcript confirms the turn.
48. **Voice cache retention** — proposal: voice sample/model cached
    only for the reality session, dropped at leave/reality end;
    persistent per-clone cache needs a separate yes. [axon S4]
    Dirk: **Decided 2026-12-14:** "alleen tijdens de sessie" —
    session-only cache, dropped when the clone leaves or the
    reality ends.

## Blocks the first Brains step

11. **Brains language** — proposal: pure C11 in Dirk's style,
    reusing the AI modules moving out of Axon, behaviour
    data-driven via config/JSON; alternative Python next to Cortex.
    [brains 1, eco 9]
    Dirk: **Decided 2026-12-14:** C.
12. **Clones per process / placement** — proposal: many brains per
    process (bounded tens, per-brain isolation), shard by world,
    machine-off means clones honestly away, no adoption in v1,
    duplicate hello refused. [brains 2+8, eco 9, axon 10]
    Dirk: **Decided 2026-12-14, proposal corrected:** only **1
    clone per process**. And a clone **can** have multiple copies
    — one in each of different worlds or realities.
13. **Who may start a brain + credential provisioning** — proposal:
    maintainer/world-operator authority via API, manual config for
    MVP, each clone its own scoped `userid`, no shared service key.
    [eco 10, brains 7, axon 11]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.
14. **Provider keys + spill** — LLM keys live only in Brains;
    speech provider credentials (if cloud STT/TTS is used) live
    with Axon's speech conversion (2026-12-14). Cortex primary,
    Grok backup by local load, session stickiness,
    thresholds tuned by measurement.
    [axon 13, brains 10]
    Dirk: **Decided 2026-12-14, corrected same day:** keys as
    proposed, but Grok and ElevenLabs are **not** a load-based
    backup. They are used only as a test, or when a machine
    without a GPU is deployed. Cortex on the GPU machine is the
    route; no automatic spill under load.
15. **Cloud consent default** — proposal: `ownhardwareonly`, cloud
    opt-in, missing consent treated as own-hardware-only; consent
    refreshed on a TTL, revocation effective at next refresh or
    refused hello. [eco 13, brains 4+12, afterlife 5]
    Dirk: **Decided 2026-12-14:** yes — `ownhardwareonly` is the
    default; cloud only by explicit opt-in (relevant for test or
    GPU-less deployments, per item 14).
16. **Speaking arbitration** — proposal: in-process v1, one machine
    per reality's residents, human barge-in always wins,
    clone-to-clone (text-only since 2026-12-14, LLM budget only)
    on with a small hourly budget (living room only) or off until
    arbitration is proven.
    [eco 11, brains 9, afterlife 7, axon 12]
    Dirk: **Decided 2026-12-14:** "prima zo" — with one clone per
    process (item 12), arbitration runs via Axon's speaking-state
    packages between the reality's clone processes on one machine;
    human barge-in always wins; clone-to-clone on with a small
    hourly budget, living room only.
17. **Autonomy default** — proposal: `responsive` generally,
    `social` in family-home shared rooms, `silent` at night.
    [eco 11, brains 3, afterlife 6, axon 16]
    Dirk: **Decided 2026-12-14:** yes — "yes, nice".
18. **Memory + transcript defaults** — proposal: transcript
    retention 90 days, quiet-room transcripts off, world-memory
    decay, "don't remember this visit" always available; who may
    read a clone's memories of a user, deletion rights.
    [eco 12, brains 6, afterlife 8+9]
    Dirk: **Decided 2026-12-14, proposal rejected:** it works
    differently. The clone — Brains — keeps its own history
    itself, remembers who it talked to and when, and learns from
    previous conversations. That **cannot be turned off**; it
    cannot be with people either.
19. **Write-back idempotency** — proposal: client `requestid` on
    memory/transcript appends, conversation id field, outbox
    limits during API outage. [brains 15]
    Dirk: **Decided 2026-12-14:** yes, as reframed after item 18 —
    no memory write-back to the API (Brains keeps history
    locally); only local duplicate protection (`requestid`) in
    Brains against crash/restart doubles.
20. **Mid-session revocation** — proposal: v1 brain shutdown +
    refusal at next hello; push-to-Axon drop later. [brains 13]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.

## Blocks charging money (credits)

21. **Payment + pricing** — Mollie vs Stripe, credit unit and price
    table, pack sizes, expiry, free test credits, cloud-route
    price same or higher; family subscription first with Yvonta as
    maintainer, developer credits later (Afterlife proposal).
    [eco 6, brains 16, afterlife 11]
    Dirk: **Decided 2026-12-14:** "juist" — proposal stands:
    Mollie first (iDEAL), 1 credit = €0,01, packs, no expiry,
    free sandbox test credits, family subscription first,
    developer credits later.
22. **Usage-report rules** — schema, late-report window,
    negative-balance handling (or reservation/hold), trust model
    if outsiders run Brains (proposal: trusted machines only until
    signed reports exist). Two reporters since 2026-12-14: Brains
    reports LLM, Axon reports speech (STT/TTS); maintainer pays
    both, no stage counted twice. [eco 7, brains 16+17, axon 14]
    Dirk: **Decided 2026-12-14:** yes — `requestid` idempotency,
    24-hour late window, no negative balance, trusted machines
    only in v1.
23. **Insufficient credits** — proposal: finish the turn, one
    pre-rendered line, then present-but-quiet or rest; never a
    sales line to visitors; maintainer/world policy chooses.
    [eco 8, brains 5, afterlife 14, axon 15]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.

## Blocks Womb / Birth product choices

24. **Avatar file authorization** — signed URLs vs
    public-but-unguessable; Womb behind a PHP proxy or direct;
    photo retention at Womb; avatar generation pricing. [eco 21]
    Dirk: **Decided 2026-12-14:** yes — signed URLs, Womb serves
    directly, uploaded photo not retained after generation
    (unless the user chooses to keep it), generation included in
    v1.
25. **Birth scope** — stays a Womb test client, or grows accounts +
    saving the avatar reference to the API. [eco 22]
    Dirk: **Decided 2026-12-14:** neither — Birth will be
    incorporated into Aura as a UI made in C. The separate
    JavaScript web app does not grow; its character-creator
    function becomes part of Aura.

## Blocks Aura steps

26. **Join mechanism** — proposal: API join call returning Axon
    endpoint + context. [aura 1, brains 8]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.
27. **`userid` issuance + pairing** — proposal: login-then-issue
    first, pairing code/QR second, registration website-only v1.
    [aura 2]
    Dirk: **Decided 2026-12-14:** "eerst simpel" — login-then-issue
    first; pairing code/QR later.
28. **Lip-sync source** — proposal: audio-derived in Aura for all
    speakers v1 (for clones, from Axon's TTS audio), clone-text
    viseme metadata optional later.
    [aura 3, brains 11]
    Dirk: **Decided 2026-12-14:** yes — proposal stands.
29. **Talk defaults** — proposal: push-to-talk Linux, VAD Android,
    both switchable; echo via headphones prompt + ducking +
    half-duplex fallback before any AEC library. [aura 4+5]
    Dirk: **Decided 2026-12-14:** yes — and AEC is interesting
    and **necessary**, not an optional later extra.
30. **Absent clone + home screen** — proposal: not rendered
    one-to-one ("away" screen), not spawned in worlds; People +
    Places on one screen. [aura 6+7]
    Dirk: **Decided 2026-12-14:** "dan is hij er gewoon niet" —
    an absent clone is simply not there; no stand-in.
31. **Avatar carrier in worlds** — proposal: Axon control package
    relays the avatar reference; shell vs Womb body recorded on
    the clone record with local override. [aura 8+9]
    Dirk: **Decided 2026-12-14:** avatar reference via Axon
    control package as proposed — and a participant with **no
    body appears as a ghost** ("spook"), Dirk's choice over an
    angel or a standard shell puppet.
32. **Aura details** — proposals: fixed speaker sub-header + UTF-8
    chat; send exact frame length, accept padded; Android mute +
    keep socket short-term then bye; libsecret else `0600` file,
    biometric unlock off by default; 512 MB LRU cache;
    third-person camera v1; credits display-only, no purchase v1;
    one-time consent notice entering a remembering-clone world.
    [aura 11–18]
    Dirk: **Decided 2026-12-14:** the rest is ok, **except**:
    showing credits in Aura is dropped — not needed. The last
    item (notice when entering a remembering-clone world) he did
    not understand; re-asked in plain words.
    Dirk: **Decided 2026-12-14 (follow-up):** yes, the notice
    stays — one short message that the clones here remember
    conversations, like people do.
33. **Aura cleanup** — `lcusrelay` role; keep state-module names
    incl. `statetycho` (proposal) vs rename. [aura 19+20]
    Dirk: **Decided 2026-12-14:** `lcusrelay` **goes out** — it
    was needed for a demo that has already happened. And
    `statetycho` must be renamed to **`stateclone`**.

## Blocks Afterlife / policy (decide before outside families)

34. **First world + MVP client** — proposal: `familyhome`, Dirk's
    own circle, 1–3 clones, invite-only; EgoLink/Unity first,
    Aura follows. [eco 16+23, afterlife 1+2, axon 18]
    Dirk: **Decided 2026-12-23 (first world half): yes — family
    home, own circle, 1–3 clones, invite-only.** **MVP client
    half decided 2026-12-23: C — Subworlds gets its own new
    project in C; Aura is a separate project (talk-to-clones
    app, later); EgoLink/Unity is Marlon's route.**
35. **Created-after-death policy** — proposal: strict steward
    attestation, pause on family objection, no celebrity clones;
    steward yearly review, pause after 12 months untended, delete
    undo window 30 days. [eco 14, afterlife 3+13, brains 20,
    axon 17]
    Dirk: **Decided 2026-12-23 (policy half): D — anyone may
    create clones of anyone, provided consent and provided it
    follows European rules.** (Steward review/grace half of this
    item still open, see afterlife §19 question 13.)
36. **Children** — deceased-child clones allowed at all, child
    visitor rules, content/retention/autonomy defaults.
    [eco 15, afterlife 4, brains 20]
    Dirk: **Decided 2026-12-23: D — child clones allowed,
    children may visit worlds, with a clear forbidden-words
    filter that applies to adults too.** (**Filter governance
    decided 2026-12-24: A — one platform list per language,
    managed by Yvonta; a world may make it stricter, never
    looser. On a hit, decided 2026-12-24: A — the sentence is
    held, the speaker gets a soft notice; the sentence is
    never spoken and never stored as spoken text.**)
    (Age rules per world added 2026-12-24 as item 54:
    guardian approval under 16; under 18 the filter, no
    romance, and image control.)
37. **World time** — proposal: family timezone with day/night,
    steward can pin daytime; wake/sleep numbers. [afterlife 10,
    brains 19]
    Dirk: **Decided 2026-12-23: yes — A** (**wake/sleep
    decided 2026-12-24: C — a per-clone setting in Brains,
    with A as the default: sleep 23:00–07:00 family time,
    30 minutes wind-down, doze after 15 minutes of quiet —
    the values Brains already ships.**)
38. **Legal review** of consent/likeness/biometric terms before
    outside families. [afterlife 12]
    Dirk: **Decided 2026-12-24: B now — a self-check against
    the GDPR (AVG) and the EU AI Act, done by Muse; Dirk
    himself will investigate A (the full lawyer review)
    afterwards.**

## Can wait

39. **Map editing** — REST vs JSON-RPC, Axon service token for map
    reads, editor role vs owner-only, one map per world v1,
    publish warn-vs-reject, hot-reload notify; editor surface web
    dashboard + in-client preview. [eco 19, afterlife 17]
    Dirk: **Decided 2026-12-23: D — no dashboard; worlds are
    created in the heaven (with their rules) and edited inside
    the world itself, via the smart blocks.** (**Plumbing
    decided 2026-12-24: A — JSON-RPC, like the whole API:
    map and object changes as methods on the same
    /appapi/v2.**)
40. **Public worlds** — residents allowed, district vs copy
    realities, named moderator; clone visiting other worlds vs
    one-home-only (proposal: one home v1). [afterlife 15+16]
    Dirk: **Decided 2026-12-23: public worlds A — residents
    allowed, named moderator per world** (**district vs copy
    decided 2026-12-24: A — districts: one shared world in
    pieces, each with its own Axon host; one reality for
    everyone**). **Visiting/home replaced by D: worlds are like
    lives — death or leaving returns you to a heaven where you
    choose a new appearance and world; whether you can die in a
    world and whether/how often you may return is set by that
    world's rules; the same rules apply to clones.**
41. **Romantic/sexual clone policy** boundary for living-person
    clones; deceased-person clones refused by design.
    [afterlife 19]
    Dirk: **Decided 2026-12-23: A — romance between adult clones
    and adult visitors allowed; the forbidden-words filter is
    the boundary.** (Refined 2026-12-24 by item 54: romance
    belongs to 18+ worlds; under 18 there is no romance, and
    image control applies next to the filter.)
42. **Support signposting** wording/resources per country.
    [afterlife 20]
    Dirk: **Decided 2026-12-23: A — per country, in its own
    language.**
43. **Axon placement** when a second host is real; env prefix
    `PERSONASERVER_*` → `AXON_*` cleanup. [eco 20, axon 8+9]
    (The env-prefix part was decided 2026-12-15 — see item
    51; placement stays open.)
    Dirk: **Placement decided 2026-12-24: A — one Axon per
    world; the world has its host, and districts of that
    world may later live on other hosts, each with its own
    Axon.**
44. **Legacy deprecation** — PHP AI endpoints and remote-storage
    methods: SDK update, hard cutoff, or compatibility shim (not
    in the API). [eco 24]
    Dirk: **Decided 2026-12-24: A — hard cutoff: the old
    endpoints go off on an announced date; whoever still uses
    them must move over.** (The date itself is set when the
    cutoff is planned, not with this decision.)
49. **Non-human clone models** — a clone with a non-human body
    (e.g. a cat, or any other model instead of a Womb human).
    Storage already allows it: `avatarurl` is a plain GLB
    reference and Axon presence/movement is model-agnostic;
    Brains works on text either way. Open: does the clone row get
    a `modeltype` field (`human`/`animal`/`other`) so Aura knows
    which rig and animations to load, and what does Aura do with
    an unknown type (proposal: show the GLB without viseme
    lip-sync)? Womb only makes human bodies, so such a model
    comes from elsewhere (e.g. an uploaded GLB). Raised by Dirk
    2026-12-14; not blocking any first build step.
    Dirk: **Decided 2026-12-23: A — a `modeltype` field on the
    clone row (human/animal/other). Amended by Dirk the same
    day: an animal clone must be able to talk AND lip-sync —
    so no "shown without lip-sync" fallback for animals; the
    client lip-syncs whatever mouth the rig has (a jaw/mouth
    movement in time with the voice).**
50. **World ownership** — a world already has an owner in the
    data model (`worlds.ownerid`), but the rights and limits of
    that owner are not yet thought through: may the owner edit
    the map, place or remove smart objects, set world rules,
    invite or remove members, pause or delete the world? And how
    does the owner role relate to the maintainer (who pays) and
    to clone stewards in Afterlife worlds? Raised by Dirk
    2026-12-14 ("I have not thought everything through yet");
    decide later, with the Afterlife questions 34–44.
    Dirk: **Decided 2026-12-23: A — the owner may do everything
    in his world except touch the clones themselves: map,
    objects, rules, members, pausing. Deleting a world only
    with a grace period so residents can leave first (to the
    heaven or another world).**
51. **Shared config mechanism** — all C applications load
    config the Yvonta API way: a `CONFIG` module in the API's
    shape; built-in defaults → a `key=value` config file
    (lowercase keys, no underscores, `#` comments) via
    `--config` (with an `<APP>_CONFIG` env fallback and a
    default `./<app>.conf`) → `<APP>_` environment variables
    as the override layer only (`YVONTA_`, `AXON_`, `BRAINS_`,
    `AURA_`). No application invents its own mechanism; no
    scattered `getenv` reads for settings. Axon was changed
    to this on 2026-12-15; Brains and Aura follow when built.
    Dirk: Decided 2026-12-15.
52. **Language per user** — speech-to-text (and a clone's
    reply language) needs a language, and the system will be
    used internationally (mainly the Netherlands, possibly
    wider), so the language is a parameter the caller
    supplies, never a hardcoded default. Open question: where
    does the per-user language live — as a field on the
    user/clone row in the Yvonta API, returned by userresolve
    (Muse's preference: language is a property of the
    person, not of the session), or sent by Aura in the hello?
    Until decided: Cortex accepts a language per request or
    stream, Axon passes it through from its `sttlanguage`
    config key, and when no language is supplied Whisper's
    own built-in detection is the fallback (no separate
    detector; the old PHP language detection was for text
    and is not carried over). Raised by Dirk 2026-12-15;
    explicitly NOT decided yet and no API change now —
    revisit later.
    Dirk: **Decided 2026-12-24: A — a language field on the
    user/clone row in the API; userresolve returns it; the
    client may override it per conversation.** (This replaces
    the "no API change now" stance above; the field itself is
    a build step for later, not built with this decision.)
53. **A god per world (new user type, in discussion)** —
    Dirk raised 2026-12-16: a new user type, a **god**, with
    access to every world, charged with seeing that the
    world's rules are lived by. Settled so far in the same
    conversation: the god is an **AI** (not a person at a
    keyboard); there is **one god per world**, not one god
    over all worlds; and every world therefore needs its own
    **rules, made by the group or by the owner of the world**
    (which gives the world owner of item 50 a first concrete
    right). Settled further the same evening: what the god
    may and may not DO is itself defined in the world's
    rules — a law book (Dirk: "een wetboek, zeg maar") that
    binds the residents AND the god; there is no fixed
    platform-wide list of god powers. Perception settled the
    same evening (Dirk): the god can see and hear EVERYTHING
    in his world — closed rooms included — but he cannot read
    thoughts. (A clone's stored memory and biography are not
    world events and are not seen or heard; the sealed layer
    is the inner one, per the Brains §11 decisions of the
    same day.) Oversight settled the same evening: the
    system administrator reviews the god — currently Dirk
    himself. Dirk's own addition: a god might also be
    **voted out** by his world, but that is more technique —
    noted as a later extension, not now. Still open: where
    the rules live as data. Nothing built;
    an idea to think through early, as Dirk put it.
    Added by Dirk 2026-12-19 (at the flea market, as a nice
    addition for later — explicitly not for now): the god
    also keeps the **world news** of his world — a running
    record of what happens there — published as an **RSS
    feed on the web, readable via the Yvonta API**, so the
    world's news can be followed from outside the world too.
    Fits what was already settled: the god sees and hears
    everything in his world, so he is the natural keeper of
    its news; and the news can only ever be about world
    events, never about thoughts, which he cannot read.
    Open with it, undecided: where the news items live as
    data (API storage, alongside the still-open question of
    where the law book lives), and whether the world's law
    book also says what counts as news in that world.
    **Decided 2026-12-23: A — the law book and the news both
    live in the API, with the world; and the law book itself
    defines what counts as news in that world.**
    **Amended by Dirk 2026-12-24 (embodiment): the god is
    not by default invisible. In his world he appears as a
    smart object — a tree, a statue, a cloud, several shapes
    at once (smartblocks) — or he is invisible; the form is
    part of the world's own design. His perception (sees and
    hears everything, thoughts excluded) and the law book
    that binds him are unchanged.**
54. **Age rules per world** (Dirk, 2026-12-24; refines items
    36 and 41). Every world has an age limit. **Under 16: a
    guardian (voogd) must approve.** In **18+ worlds**,
    romantic relationships and the like may take place.
    **Under 18: the word filter applies, no romantic
    relationships, and image control (beeldcontrole).**
55. **Personal shield and health bar** (Dirk, 2026-12-24).
    A personal setting decides whether you can die at all
    (a shield), next to the world's own rules on dying
    (item 40); and a health bar shows your state in the
    world.
