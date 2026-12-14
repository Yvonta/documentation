# Yvonta — all open decisions in one place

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

Nothing here starts building. Answer in any order, by voice is fine.

## Blocks the Yvonta API build (first)

1. **Canonical API host** — `yvonta.net` vs `yvonta.com`, and the
   endpoint URLs EgoLink does not reveal. [eco 1, brains 14]
   Dirk:
2. **User resolve shape** — new method or extend `presona`; exactly
   what it returns for user vs clone. Proposal: returns
   id/type/name/world plus reality, spawn and speak/move
   permissions; for a clone also `voiceid`/`voicesampleref` +
   `consentcloud` so Axon can TTS in its voice (2026-12-14); no
   persona, no memories, no balance. [eco 2, brains 14, axon 3]
   Dirk:
3. **`userid` token rules** — expiry length, who may revoke,
   short-lived session-token exchange in v1 or later, multiple app
   identities per `users` row later (v1: one). [eco 3, brains 7,
   axon 3]
   Dirk:
4. **Maintainer signup** — self-service or manual; Api-Token per
   app (proposal) or per maintainer; session lifetime. [eco 4]
   Dirk:
5. **How the server knows the user** on JSON-RPC calls after login
   today: cookie, token binding, or not yet user-scoped. [eco 5]
   Dirk:
6. **Schema additions** — `consent` JSON + `schedule` JSON on clone
   rows, events/reports in `worlds.rules`/`log` for v1.
   [afterlife 18, brains 18]
   Dirk:

## Blocks the first Axon step

7. **Movement numbers** — proposal: 10 Hz tick, 30 m nearby,
   20 m hearing, speed caps, `gain = clamp(1/(1+d),0,1)` tuned by
   ear; presence across rooms see-but-not-hear; position
   persistence. [axon 1+7, eco 17]
   Dirk:
8. **Brace style for new files** — proposal: braces on own line,
   match the file when editing existing code. [axon 2]
   Dirk:
9. **Control payloads types 7+** — welcome/error/presence/
   speaking-state/recording-indicator JSON shapes, agreed with
   Aura, EgoLink and Brains. [axon 4, eco 20, aura 10, brains 11]
   Dirk:
10. **Voice transport** — proposal: WebSocket/TCP v1, PCM chunks
    20–40 ms, separate stream per speaker (nearest 4 audible),
    jitter buffer 60–120 ms, UDP only if measurements demand it.
    Human PCM only; clones/Brains exchange text (2026-12-14).
    [axon 5+6, eco 18, brains 11]
    Dirk:

## Blocks the Axon speech-conversion step (added 2026-12-14)

45. **Speech module placement** — inside the Axon process, or Axon
    calling a shared Cortex speech service (Whisper/Chatterbox)?
    Axon owns STT/TTS either way. [axon S1]
    Dirk:
46. **When TTS starts** for a mixed clone/human audience — proposal:
    at utterance start if a human is in the hearing set then,
    sentence-by-sentence; human entering mid-utterance hears from
    the next sentence; clone-only audience = no synthesis.
    [axon S2]
    Dirk:
47. **Partial STT delivery** — proposal: final transcripts only to
    Brains in v1; partials stay in Axon for listening state/barge-in.
    [axon S3]
    Dirk:
48. **Voice cache retention** — proposal: voice sample/model cached
    only for the reality session, dropped at leave/reality end;
    persistent per-clone cache needs a separate yes. [axon S4]
    Dirk:

## Blocks the first Brains step

11. **Brains language** — proposal: pure C11 in Dirk's style,
    reusing the AI modules moving out of Axon, behaviour
    data-driven via config/JSON; alternative Python next to Cortex.
    [brains 1, eco 9]
    Dirk:
12. **Clones per process / placement** — proposal: many brains per
    process (bounded tens, per-brain isolation), shard by world,
    machine-off means clones honestly away, no adoption in v1,
    duplicate hello refused. [brains 2+8, eco 9, axon 10]
    Dirk:
13. **Who may start a brain + credential provisioning** — proposal:
    maintainer/world-operator authority via API, manual config for
    MVP, each clone its own scoped `userid`, no shared service key.
    [eco 10, brains 7, axon 11]
    Dirk:
14. **Provider keys + spill** — LLM keys live only in Brains;
    speech provider credentials (if cloud STT/TTS is used) live
    with Axon's speech conversion (2026-12-14). Cortex primary,
    Grok backup by local load, session stickiness,
    thresholds tuned by measurement.
    [axon 13, brains 10]
    Dirk:
15. **Cloud consent default** — proposal: `ownhardwareonly`, cloud
    opt-in, missing consent treated as own-hardware-only; consent
    refreshed on a TTL, revocation effective at next refresh or
    refused hello. [eco 13, brains 4+12, afterlife 5]
    Dirk:
16. **Speaking arbitration** — proposal: in-process v1, one machine
    per reality's residents, human barge-in always wins,
    clone-to-clone (text-only since 2026-12-14, LLM budget only)
    on with a small hourly budget (living room only) or off until
    arbitration is proven.
    [eco 11, brains 9, afterlife 7, axon 12]
    Dirk:
17. **Autonomy default** — proposal: `responsive` generally,
    `social` in family-home shared rooms, `silent` at night.
    [eco 11, brains 3, afterlife 6, axon 16]
    Dirk:
18. **Memory + transcript defaults** — proposal: transcript
    retention 90 days, quiet-room transcripts off, world-memory
    decay, "don't remember this visit" always available; who may
    read a clone's memories of a user, deletion rights.
    [eco 12, brains 6, afterlife 8+9]
    Dirk:
19. **Write-back idempotency** — proposal: client `requestid` on
    memory/transcript appends, conversation id field, outbox
    limits during API outage. [brains 15]
    Dirk:
20. **Mid-session revocation** — proposal: v1 brain shutdown +
    refusal at next hello; push-to-Axon drop later. [brains 13]
    Dirk:

## Blocks charging money (credits)

21. **Payment + pricing** — Mollie vs Stripe, credit unit and price
    table, pack sizes, expiry, free test credits, cloud-route
    price same or higher; family subscription first with Yvonta as
    maintainer, developer credits later (Afterlife proposal).
    [eco 6, brains 16, afterlife 11]
    Dirk:
22. **Usage-report rules** — schema, late-report window,
    negative-balance handling (or reservation/hold), trust model
    if outsiders run Brains (proposal: trusted machines only until
    signed reports exist). Two reporters since 2026-12-14: Brains
    reports LLM, Axon reports speech (STT/TTS); maintainer pays
    both, no stage counted twice. [eco 7, brains 16+17, axon 14]
    Dirk:
23. **Insufficient credits** — proposal: finish the turn, one
    pre-rendered line, then present-but-quiet or rest; never a
    sales line to visitors; maintainer/world policy chooses.
    [eco 8, brains 5, afterlife 14, axon 15]
    Dirk:

## Blocks Womb / Birth product choices

24. **Avatar file authorization** — signed URLs vs
    public-but-unguessable; Womb behind a PHP proxy or direct;
    photo retention at Womb; avatar generation pricing. [eco 21]
    Dirk:
25. **Birth scope** — stays a Womb test client, or grows accounts +
    saving the avatar reference to the API. [eco 22]
    Dirk:

## Blocks Aura steps

26. **Join mechanism** — proposal: API join call returning Axon
    endpoint + context. [aura 1, brains 8]
    Dirk:
27. **`userid` issuance + pairing** — proposal: login-then-issue
    first, pairing code/QR second, registration website-only v1.
    [aura 2]
    Dirk:
28. **Lip-sync source** — proposal: audio-derived in Aura for all
    speakers v1 (for clones, from Axon's TTS audio), clone-text
    viseme metadata optional later.
    [aura 3, brains 11]
    Dirk:
29. **Talk defaults** — proposal: push-to-talk Linux, VAD Android,
    both switchable; echo via headphones prompt + ducking +
    half-duplex fallback before any AEC library. [aura 4+5]
    Dirk:
30. **Absent clone + home screen** — proposal: not rendered
    one-to-one ("away" screen), not spawned in worlds; People +
    Places on one screen. [aura 6+7]
    Dirk:
31. **Avatar carrier in worlds** — proposal: Axon control package
    relays the avatar reference; shell vs Womb body recorded on
    the clone record with local override. [aura 8+9]
    Dirk:
32. **Aura details** — proposals: fixed speaker sub-header + UTF-8
    chat; send exact frame length, accept padded; Android mute +
    keep socket short-term then bye; libsecret else `0600` file,
    biometric unlock off by default; 512 MB LRU cache;
    third-person camera v1; credits display-only, no purchase v1;
    one-time consent notice entering a remembering-clone world.
    [aura 11–18]
    Dirk:
33. **Aura cleanup** — `lcusrelay` role; keep state-module names
    incl. `statetycho` (proposal) vs rename. [aura 19+20]
    Dirk:

## Blocks Afterlife / policy (decide before outside families)

34. **First world + MVP client** — proposal: `familyhome`, Dirk's
    own circle, 1–3 clones, invite-only; EgoLink/Unity first,
    Aura follows. [eco 16+23, afterlife 1+2, axon 18]
    Dirk:
35. **Created-after-death policy** — proposal: strict steward
    attestation, pause on family objection, no celebrity clones;
    steward yearly review, pause after 12 months untended, delete
    undo window 30 days. [eco 14, afterlife 3+13, brains 20,
    axon 17]
    Dirk:
36. **Children** — deceased-child clones allowed at all, child
    visitor rules, content/retention/autonomy defaults.
    [eco 15, afterlife 4, brains 20]
    Dirk:
37. **World time** — proposal: family timezone with day/night,
    steward can pin daytime; wake/sleep numbers. [afterlife 10,
    brains 19]
    Dirk:
38. **Legal review** of consent/likeness/biometric terms before
    outside families. [afterlife 12]
    Dirk:

## Can wait

39. **Map editing** — REST vs JSON-RPC, Axon service token for map
    reads, editor role vs owner-only, one map per world v1,
    publish warn-vs-reject, hot-reload notify; editor surface web
    dashboard + in-client preview. [eco 19, afterlife 17]
    Dirk:
40. **Public worlds** — residents allowed, district vs copy
    realities, named moderator; clone visiting other worlds vs
    one-home-only (proposal: one home v1). [afterlife 15+16]
    Dirk:
41. **Romantic/sexual clone policy** boundary for living-person
    clones; deceased-person clones refused by design.
    [afterlife 19]
    Dirk:
42. **Support signposting** wording/resources per country.
    [afterlife 20]
    Dirk:
43. **Axon placement** when a second host is real; env prefix
    `PERSONASERVER_*` → `AXON_*` cleanup. [eco 20, axon 8+9]
    Dirk:
44. **Legacy deprecation** — PHP AI endpoints and remote-storage
    methods: SDK update, hard cutoff, or compatibility shim (not
    in the API). [eco 24]
    Dirk:
