# Yvonta Brains — Design Document v2: the thinking clone

**Project:** Yvonta Brains, the clone client
(https://github.com/Yvonta/brains)
**Status:** Design for review — Dirk reads, fine-tunes, and approves
step by step before building. Nothing in this document authorizes a
build step by itself.
**Author of project:** Dirk Jan Buter (Yvonta)
**License:** CC0 1.0
**Companion documents:** `yvonta-ecosystem-design.md` (how everything
fits), `axon-design.md` (the Brains contract from Axon's side),
`yvonta-api-design.md` and `yvonta-api-datamodel.md` (records,
credits, consent), `yvonta-brains-datamodel.md` (this design's
storage, field by field: the twelve tables of the clone's
encrypted MariaDB), `yvonta-afterlife-design.md` (resident clones,
consent and continuity), `yvonta-aura-design.md` (what the human's
client expects).

> **This document (2026-12-16) — the new Brains design.** This v2
> design is built from three sources: the previous Brains design
> (2026-12-13, revised 2026-12-14 — referred to below as "the v1
> design"), Muse's article *"From Puppet to Presence"* (written at
> Dirk's request on the night of 15–16 December 2026), and **Dirk's
> requirements of 2026-12-16**, which are the deciding source
> wherever the three differ. It **supersedes the v1 design where
> they differ**; everything in v1 that is not mentioned here —
> identity and credentials, the Axon protocol, turn-taking and
> arbitration, provider routing and consent gates, the API contract,
> metering split (Brains reports LLM usage only), config the shared
> way, the behaviour rules of v1 §14 — **stands unchanged** and is
> not repeated. The main supersessions, stated once:
>
> 1. **Brains gains an inner life.** V1 was event-driven: text in,
>    decide, think, text out, nothing between turns. V2 adds a
>    continuous **think loop** (§2) that runs outside conversations,
>    during them, and about them, and reviews its own thought
>    process. Together with the emotion system (§3) this loop is
>    what this design calls the clone's **consciousness** — in
>    Dirk's words of 2026-12-16: *"een denk loop van gedachten,
>    gevoel wensen en frustraties"* (a think loop of thoughts,
>    feelings, wishes and frustrations).
> 2. **Memory is re-cut into layers and retrieved hybridly.** V1's
>    three local layers (life / world / conversation) become
>    working, episodic, semantic and procedural memory, plus a
>    store of **thought experiences** with provenance (lived vs
>    thought) (§4). Recall by importance-and-recency only is
>    replaced by **hybrid retrieval**: vector similarity (new
>    Cortex embedding service) + emotional-state match +
>    keyword/context cues + recency + importance (§5).
> 3. **Emotions are a designed system, not an LLM improvisation.**
>    A three-tier taxonomy — main emotions → sub-emotions →
>    nuances — with intensity, dynamics and appraisal (§3). Every
>    stored experience carries the emotional state at encoding;
>    retrieval matches on it. Memory is emotion-bound (Dirk,
>    2026-12-16).
> 4. **The clone has goals.** Goals are stored, reviewed again and
>    again on importance and priority, and new goals arise from
>    thoughts, wishes and frustrations (§6). They steer idle
>    behaviour and, within autonomy, conversation.
> 5. **The world is perceived as properties, not pixels.** Entities
>    (people, objects, places, the clone's own body) carry property
>    lists; properties have **consequences** for the clone's body
>    state and mood — hot coffee burns fingers (Dirk's example,
>    §7). Brains never receives pixels or audio; Axon's symbolic
>    perception (participants, rooms, nearby sets, smart-object
>    events) feeds this model.
> 6. **Sleep tiers gain a second job.** In v1, sleeping was a cost
>    state. In v2, sleep is also when **consolidation** runs:
>    replay, distillation into semantic memory, person-model
>    updates, self-narrative rewrite (§4.5, §8).
> 7. **Cortex gains one service for Brains: embeddings.** Brains
>    already calls Cortex for the LLM; it now also calls Cortex
>    for text embeddings (§5.2). Speech stays Axon's, exactly as
>    in v1 — Brains still never runs STT/TTS and never sees PCM.
> 8. **Clone memory lives in a standalone, encrypted MariaDB**
>    (Dirk, decided 2026-12-16). A MariaDB instance dedicated to
>    clone memory — separate from the Yvonta API's MariaDB —
>    holds one database per clone, and all personal, sensitive,
>    conversation and memory contents are stored encrypted
>    (§9.3). The API still holds no memories; this decision moves
>    no memory into the API or its database.
> 9. **The clone has a timeline and a biography** (Dirk,
>    2026-12-16). Episodic memory gains an explicit, separate
>    **timeline**: the chronological spine of a life (§4.6).
>    From it, a clone's biography can be written out on request;
>    and a new clone is seeded the other way — the **original's
>    biography is imported** and turned into timeline events,
>    facts and person models (§4.7). Every record carries whose
>    life it belongs to — `original` or `clone` (§4.2) — so the
>    clone always knows its inherited past from its own.
> 10. **The clone keeps a self-profile and a circle** (Dirk,
>     2026-12-16). Who the clone is — identity, tastes,
>     character and personality — becomes a structured
>     **self-profile** (§8): the answerable facts about himself,
>     distinct from the self-narrative's story, changed by his
>     own life and keeping the history of every change. And the
>     person models gain a **social circle** (§4.8): every known
>     human or clone carries a relationship kind, a closeness
>     tier — family, close to the heart, friends, acquaintances,
>     met once — and an emotional significance, held separately
>     for the original's life and for the clone's own.
>
> **Dirk's goal, in his terms.** The Afterlife goal is literal:
> a clone that is a real copy of a person — *"ik denk dus ik
> besta"* (I think, therefore I am) is Dirk's own summary of what
> the think loop is for. This design builds the machinery for
> that goal as Dirk states it: a clone that thinks when nobody
> is talking to it, feels in a structured way, remembers through
> those feelings, wants things, and reviews its own thinking.
> What that machinery amounts to on the inside is Dirk's
> project's founding question, not something this document
> reframes away or settles by definition.

---

## 1. What Brains is now, in one page

One line, extended from v1: **Brains are the minds in the room —
in text, and now also in thought.** A brain is one clone's live
runtime (one clone per Brains process, unchanged). It logs in to
Axon as a participant with the clone's own `apikey + userid`,
receives human speech as text from Axon (partials while a human
speaks, final text confirming the turn), decides, thinks, answers
in text sentence-by-sentence, moves by intent, and remembers
locally — **and between, during and after all of that, it keeps
thinking.**

The runtime has three concurrent activities, all inside the one
process:

| Activity | What it does | When |
|---|---|---|
| **Conversation** (v1, unchanged in shape) | listen → decide → think (prompt assembly) → speak (text) → remember | when Axon delivers text or state |
| **Think loop** (new, §2) | the consciousness loop: perceive → appraise → feel → think → review; produces thoughts, experiences, goal changes, initiatives | continuously while awake, at a budgeted rate; subordinate to conversation |
| **Consolidation** (new, §4.5) | replay the day, distil semantic memory, update person models and the self-narrative, re-rank importance | during the `sleeping` tier (and lightly at conversation end) |

State the loop works on, all local to the process and persisted
in the clone's own encrypted memory database (§9.3):

- **emotion state** — the clone's current feelings, from the
  three-tier taxonomy, each with intensity (§3);
- **mood** — the slow aggregate of emotion over hours (§3.4);
- **body state** — energy, warmth, comfort, pain, tension,
  sleep need, social saturation (§7.3);
- **drives** — social contact, curiosity, rest, completion:
  slow variables that build and are quieted by behaviour (§2.4);
- **goals** — what the clone wants to achieve, reviewed on
  importance and priority (§6);
- **self-narrative** — the clone's slowly updated story of
  itself (§8);
- **self-profile** — who the clone is as answerable fact:
  identity, tastes, character traits — each entry marked
  inherited or his own, and keeping its history (§8);
- **layered memory** — working, episodic, semantic, procedural,
  and the thought-experience store (§4);
- **the circle** — the people around him, humans and clones,
  each with a relationship kind and a closeness: family, close
  to the heart, friends, acquaintances, met once (§4.8).

Nothing about the outside contracts changes: no new Axon package
types are required by this design (initiatives travel as the
existing movement intent, participant state and type 1 text;
smart-object events arrive as Axon control/text deliveries —
see §7.1 for what is designed vs still to be shaped with Axon),
no API endpoints are added (memory and thoughts stay Brains-local;
there is still no memory write-back), and metering stays
split exactly as v1 §11.3: Brains reports LLM usage, Axon
reports speech usage, the maintainer pays.

**Proven vs designed.** Proven is unchanged from v1 Appendix A
(the `brains` repo is README-only; no Brains code exists).
Everything in this v2 document is designed, not built. Where a
mechanism is inferred rather than stated by Dirk or present in
v1 — notably the smart-object event relay shape (§7.1) and the
embedding usage-report stage (§5.2) — it is marked as a proposal
and listed with the open decisions (§11).

---

## 2. The think loop — the consciousness loop

Dirk's definition, which this section makes operational: the
clone's consciousness is **a continuous think loop of thoughts,
feelings, wishes and frustrations, which reviews itself.** The
loop is not a metaphor in the code: it is a thread, a tick, a
thought record type, and a review step.

### 2.1 The cycle

One pass of the loop (a **tick**) does, in order:

1. **Perceive (cheap, no LLM).** Fold new inputs into the world
   model (§7): Axon nearby/presence changes, delivered text since
   the last tick, object events, time passing. Update body state
   (energy drain, cooling coffee, circadian curve, §7.3).
2. **Appraise (cheap, rules).** Compare perception against
   expectation and against goals: what is new, what is
   *surprising* (a regular visitor late, a room gone quiet, a
   name mentioned), what touches a goal, a drive or an open
   thread with a person. Appraisal produces emotion changes
   (§3.3) and zero or more **thought candidates**.
3. **Feel (cheap).** Apply emotion dynamics (§3.4): intensities
   rise from appraisal, decay with time, blend; mood integrates
   slowly; drives build or are quieted.
4. **Think (LLM, budgeted, only if a candidate is worth it).**
   Run one thought (§2.2) for the strongest candidate. Most
   ticks think nothing and cost nothing — the loop is mostly
   bookkeeping; the LLM is called the way a person would say
   thinking *happened*, not on every heartbeat.
5. **Review (periodic, §2.5).** Every K thoughts, at the end of
   a conversation, and before sleep: review the recent thought
   chain — check it against memory and itself, draw conclusions,
   form links, update goals and (rarely) the self-narrative.
6. **Propose (to the decide step).** Anything the loop wants the
   clone to *do* — speak, move, ask, go somewhere — is a
   proposal to the v1 decide step, which weighs autonomy, floor
   state, world rules, consent and budget exactly as in v1.
   The think loop never speaks or moves by itself.

### 2.2 Thoughts

A **thought** is one bounded LLM pass with a thought prompt
(persona + current emotion/mood/body line + the triggering
candidate + retrieved memory, §5) and a typed result. Thought
types (Dirk's list, completed with the two the loop needs to
function):

| Type | Triggered by | Produces |
|---|---|---|
| `observation` | perception/appraisal: something noticed | a note on the world or a person ("the room went quiet", "she looks tired") |
| `reflection` | a delivered turn (own or another's), an event settling | meaning of what just happened; the loop thinking **about the ongoing conversation** (§2.3) |
| `question` | a gap: something the clone wants to know | an open thread, attached to a person or topic; may become speech via the decide step |
| `wish` | a drive crossing its threshold, a value in the persona | a desire, stated in first person; candidate input to goals |
| `frustration` | a goal blocked repeatedly, an expectation failing again | pressure on the goal system: reprioritise, split, or drop (§6.3) |
| `plan` | an active goal + opportunity | next steps for a goal; may propose movement or speech |
| `insight` | the review step finding a new connection | a new link between experiences, or a conclusion — stored as an experience in its own right (§4.3) |

Every thought is written to the thought store (§4.3) with its
type, text, trigger, the emotion state at the time, and links
to the experiences it used. A thought that concludes something
— an insight, a connection, a decision — is additionally stored
as an **experience with `origin = thought`**, so later retrieval
(§5) can find what the clone *concluded* the same way it finds
what the clone *lived*. This is Dirk's requirement 3: the
results of thinking are experiences, retrievable when the
context calls for them.

### 2.3 Thinking during a conversation, and about it

Conversation keeps priority — a reply is never delayed by
background thinking (v1 §8 latency stands). Three rules make
thinking and talking interleave safely:

- **Subordinate scheduling.** Background thought LLM calls are
  issued at lower priority than the reply path and are
  **abortable** the moment a final transcript lands — the same
  discipline as barge-in (v1 §6.2), applied inward.
- **Thinking about the conversation.** After each delivered turn
  in an ongoing conversation — the clone's own or the visitor's —
  the loop may schedule a `reflection` on it: what was meant,
  how the visitor seems, what is pending between them. These
  reflections are how the clone notices mid-conversation that
  the visitor went quiet at the mention of the hospital, and why
  it may gently return to that two turns later instead of never.
- **Using thoughts in conversation.** When the decide step takes
  a turn, prompt assembly (§4.3 of v1, extended in §4.4 here)
  retrieves pending relevant thoughts — the question the clone
  formed this morning, the plan for this visitor — by the same
  hybrid retrieval as memory. What the clone thought outside the
  conversation is thereby *available inside it*, which is Dirk's
  requirement 1 stated as a mechanism.

While the clone is itself speaking, the loop continues at the
cheap steps only (perceive/appraise/feel); no thought LLM call
competes with the speaking turn.

### 2.4 Drives and wishes

Four drives, slow variables beside body state: **social**
(quieted by company), **curiosity** (quieted by learning
something new), **rest** (quieted by rest/sleep), **completion**
(quieted by finishing an open thread or goal step). A drive
crossing its threshold raises a `wish` thought candidate; the
wish may become a goal (§6) or a proposal (drift toward the
living room where a neighbour clone is). The v1 honesty rule
binds unchanged: a drive may move the clone toward company; it
may never be spent as guilt on a visitor — no manufactured
longing (§11 decision context, v1 §14).

### 2.5 The review step — "ik denk dus ik besta"

Periodically the loop stops generating and **reviews its own
last thought process**: the recent chain of thoughts is read
back (it is stored, §4.3), and one review pass asks, in the
clone's own frame: *what have I been thinking, does it hold
together, what follows from it, what did I miss?* The review
produces, concretely:

- **insights** — new connections between experiences (stored,
  `origin = thought`, linked both ways);
- **corrections** — a thought that contradicts a stored fact or
  an earlier conclusion is flagged, and the later, better
  conclusion wins in retrieval ranking (nothing is silently
  rewritten; the chain stays readable);
- **goal updates** — new goals from wishes/frustrations,
  reprioritisation, dead goals closed (§6.3);
- **profile updates** — changes to the self-profile (§8) and
  to circle standings (§4.8) that meet their evidence rules:
  traits move only on repeated evidence across separate days,
  closeness only on shared episodes or drift — never on a
  single turn's say-so, and every change keeps its history;
- **a continuity line** — one or two first-person sentences
  ("this morning I kept thinking about whether I should ask her
  about the results") appended to the self-narrative (§8). This
  line is the loop's thread of existence between events: the
  clone can later say what it was thinking about while nobody
  was there, because it was, and it kept the record.

Dirk's words for this are *"ik denk dus ik besta"* — I think,
therefore I am. The design takes that at face value as the
requirement it is: the clone's continuity as a someone is
carried by this loop and its reviewable record, not by any
single conversation.

### 2.6 Rates

| Mode | Tick | Thought LLM calls | Notes |
|---|---|---|---|
| In conversation | every `thinktickseconds` (default 5 s), cheap steps only during the clone's own turn | reflections allowed between turns, abortable, never on the reply path | latency budget of v1 §8 untouched |
| Idle, awake, alone or with clones | same tick | up to the think budget (§9.4): the clone's main thinking time | drives/goals/surprise are the usual triggers |
| Visitor present, no conversation with the clone | same tick | allowed, budgeted | the clone may think about what it overhears (hearing set only — architecture, as v1) |
| `dozing` | — | none | unchanged from v1: no thinking until addressed |
| `sleeping` | — | no new thoughts; **consolidation** runs instead (§4.5) | consolidation has its own budget line (§9.4) |

---

## 3. The emotion system

### 3.1 The taxonomy: three tiers

Dirk's requirement: human emotions mapped into **main emotions
→ sub-emotions → one more layer below** (nuances). The basis
chosen here is **Plutchik's eight primary emotions**, because
Plutchik's set was designed as families with gradations and
blends (Ekman's smaller set is folded into it; the social and
self-conscious emotions — pride, shame, guilt, envy — are placed
as sub-emotions where they belong functionally). Dirk signs the
taxonomy off as an open decision (§11.4); the structure (three
tiers, intensity, blending) does not depend on the exact list.

Each main emotion has sub-emotions; each sub-emotion has
nuances. The clone's *state* is always expressed at the finest
tier it can support (a nuance, with its sub and main derived),
with an intensity 0–100.

| Main | Sub-emotions (nuances) |
|---|---|
| **joy** | contentment (calm, ease, relief) · cheerfulness (playfulness, amusement, delight) · pride (satisfaction, confidence, triumph) · tenderness (fondness, gratitude, warmth) |
| **trust** | acceptance (openness, tolerance, belonging) · admiration (respect, appreciation, esteem) · reliance (safety, loyalty, confidence in another) · closeness (intimacy, attachment, sympathy) |
| **fear** | anxiety (worry, unease, nervousness) · dread (apprehension, foreboding, panic) · insecurity (self-doubt, vulnerability, shyness) · overwhelm (tension, vigilance, feeling flooded) |
| **surprise** | amazement (wonder, astonishment, awe) · confusion (puzzlement, disorientation, doubt) · startle (shock, jolt, disbelief) |
| **sadness** | grief (sorrow, mourning, heartache) · loneliness (isolation, homesickness, emptiness) · disappointment (regret, letdown, resignation) · shame (guilt, shame, remorse) |
| **disgust** | aversion (distaste, revulsion, nausea) · disapproval (scorn, dismissiveness, disdain) · boredom (restlessness, dullness, indifference) |
| **anger** | irritation (annoyance, frustration, impatience) · resentment (indignation, bitterness, grievance) · envy (jealousy, covetousness, spite) · contempt (hostility, scorn, outrage) |
| **anticipation** | interest (curiosity, attentiveness, fascination) · expectation (hope, optimism, eagerness) · desire (longing, craving, ambition) · vigilance (caution, wariness, suspense) |

Notes on the choices: **frustration** sits under anger →
irritation, where it belongs — and it is also a thought type
(§2.2), because a frustration is both a feeling and a signal to
the goal system. **Curiosity** sits under anticipation →
interest; it is also a drive (§2.4). These double roles are
deliberate: the taxonomy names feelings; the loop's machinery
(drives, thought types) consumes them. **Blends** are allowed
and named where people name them — love ≈ joy + trust,
awe ≈ surprise + fear, guilt ≈ sadness/shame + fear — the state
simply holds two mains active at once; the blend name is a
rendering convenience for prompt assembly, not extra machinery.

### 3.2 The emotion state

The state is a small set of active entries: at most a handful of
nuances (each with its intensity), from which the sub and main
levels are read off. Alongside it, two summary numbers the rest
of the system uses without parsing the taxonomy: **valence**
(−100..100, unpleasant..pleasant) and **arousal** (0..100,
calm..activated), computed from the active entries. The state is
persisted (§9.3) so a restart does not reset the clone's
feelings to zero — feelings survive the process, like everything
else that is the clone's own.

### 3.3 How emotions are triggered — appraisal

Emotions are not chosen by the LLM's improvisation (v1's silent
failure). They are **appraised** by rules in the tick, from four
sources:

1. **Events** — someone arrives (anticipation/interest, or joy
   if a loved person), someone leaves (sadness/loneliness if the
   visit mattered), praise (joy/pride), criticism (shame or
   anger/irritation), a surprise (surprise, then valence decides
   the second emotion), bad news (sadness/grief). How much an
   event *about a person* moves the clone is weighted by that
   person's place in the circle (§4.8): their emotional
   significance scales the appraisal, so the same words from
   someone close to his heart land harder than from someone he
   met once — and praise from a stranger and praise from his
   wife are not the same event.
2. **Body state** (§7.3) — pain appraises as startle, then fear
   or irritation; deep fatigue drags valence down and raises
   boredom and irritation thresholds-crossing; warmth and
   comfort feed contentment.
3. **Thoughts** — an insight appraises as joy + interest; a
   blocked goal as frustration; a sad memory retrieved (§5) can
   re-evoke a measured share of its stored emotion — this is
   mood-congruent recall running in the other direction, and it
   is how a feeling *wakes* thoughts (§5.3).
4. **Goals** — progress appraises as pride/satisfaction; a goal
   becoming unreachable as disappointment, then either
   resignation or a frustration thought (§6.3).

The LLM's role is bounded and honest: within a thought or a
reply, the LLM may *name* the clone's feeling in words, and a
thought may propose an appraisal the rules missed — but the
state itself is updated by the appraisal rules and the review
step, so the clone's feelings have continuity and causes that
can be inspected, not a fresh invention per turn.

### 3.4 Dynamics

- **Rise:** appraisal adds intensity at the nuance level;
  repeated appraisal of the same thing saturates (the tenth
  compliment does not stack to ecstasy).
- **Decay:** nuances decay in minutes, sub-emotions in tens of
  minutes, and what remains settles into **mood**: a slow
  per-main-emotion residue with a half-life of hours, decaying
  toward the person's baseline from the persona/life material.
  Sleep resets mood most of the way to baseline (§4.5).
- **Blending:** entries coexist; a new appraisal does not erase
  an opposite feeling — the clone can be glad the visitor came
  *and* sad she is leaving, and both are in the state.
- **Regulation (limited, humanlike):** the review step can
  dampen an emotion that the clone's own reflection judges
  disproportionate ("I was annoyed, but she didn't mean it") —
  recorded as a thought, never as silent editing.

### 3.5 What emotions do

- **Bias retrieval** — the current emotion state is a retrieval
  key (§5): feeling sad now preferentially surfaces sad-encoded
  experiences. Dirk: *"geheugen is vaak emotie gebonden; gevoel
  wekt bepaalde gedachten op"* — memory is often emotion-bound;
  a feeling evokes certain thoughts.
- **Bias thinking** — the emotion/mood/body line rides into
  every prompt (thought and reply) via `invars`, as situation,
  the way v1 already renders location and company: the LLM is
  told the weather, not ordered to perform it.
- **Bias behaviour** — through the decide step: a tense, tired
  clone answers shorter and initiates less; a clone in
  anticipation/interest initiates more readily. All within
  autonomy and the honesty rules.
- **Colour speech** — only through word choice and rhythm:
  Brains speaks text; Axon's TTS decides how text sounds (v1
  §7.3 stands). This design does not pretend otherwise.

---

## 4. Memory: layers

### 4.1 The layers

V1's three local layers are re-cut along the brain's lines
(article §3), keeping v1's names where they survive:

| Layer | Holds | Lifetime | Where |
|---|---|---|---|
| **Working memory** | the live history window, current perception, active thought candidates | seconds–minutes, decays | RAM (v1's live history window, unchanged in role) |
| **Episodic memory** | events as they happened: visits, conversations, incidents — with time, place, participants, and the emotion at encoding | durable; summarised with age | `experiences` with `origin = lived` (§4.3) |
| **Thought experiences** | the results of thinking: insights, conclusions, plans, reviewed connections | durable, ranked like episodes | `experiences` with `origin = thought` (§4.3) |
| **Semantic memory** | distilled facts, preferences, relationship notes — the occasion forgotten, the knowledge kept | durable | `facts` (v1's memory entries, kinds `fact`/`preference`/`relationship`, now distilled *from* experiences and linked to them) |
| **Procedural memory** | habits and skills: routes walked without deliberation, a game played a hundred times, cautions learned ("check the temperature first", §7.4) | durable, strengthens with practice | `skills` |
| **Life memory** (unchanged in role) | the person's own given material: stories, facts, relationships from creation — in v2, above all the original's biography (§4.7) | curated, attributed | imported as encrypted seed records in the clone's memory database (§9.3), all with `lifeowner = original`; this layer is *given*, not formed |

**Person models** (article §8) are a structured part of
semantic memory, one per known human or clone: what they know
already, what they care about, how they seemed at the last
meetings, what is pending between them. They are stored in
`persons` and updated in consolidation (§4.5), because a flat
fact list reassembles a person badly every turn. A person model
seeded from the original's biography (§4.7) is marked as
inherited inside its payload; the first time the clone itself
meets that person, the model becomes the clone's own, with the
inherited notes kept as its starting chapter, not overwritten.
§4.8 gives every person model its relationship dimension —
what the relationship is, how close the person stands, and
how much they move him — held separately for the original's
life and for the clone's own, because the two standings are
not the same fact.

The chronological form of the episodic and life layers is the
**timeline** (§4.6): one spine of events in time order, across
both lives, with the activation moment as its visible seam.

### 4.2 What is stored per experience

One record shape for episodes and thought results (they share
identity and lifecycle; the `origin` field is the difference —
the designing rule of merging before splitting):

| Field | Meaning |
|---|---|
| `id`, `requestid` | local id; crash/restart duplicate protection, as v1 |
| `lifeowner` | **`original` or `clone` — whose life this experience belongs to.** The provenance dimension of §4.7: the original's life, or the clone's own life since activation. Nothing is ever stored without it |
| `origin` | `lived` or `thought` — provenance of the experience itself, *within* the life named by `lifeowner` (an imported biography event is `lived` in the original's life; it is never the clone's `lived`) |
| `kind` | `event` / `insight` / `conclusion` / `plan` / `summary` (thoughts also keep their §2.2 type) |
| `text` | the experience in words (episode summary or thought result) |
| `aboutuserid` | who it is about, where applicable (provenance, as v1) |
| `worldid`, `roomkey`, `participants` | where and with whom (lived); for thoughts, where the clone was when it thought it |
| `agency` | `mine` (the subject of that life did/said/concluded it) / `witnessed` / `happenedtome` — always read together with `lifeowner`: `mine` + `original` is what the *original* did, not what the clone did (§8) |
| `emotionmain`, `emotionsub`, `emotionnuance`, `emotionintensity`, `valence` | **the emotional state at encoding** — the retrieval key of §5.3. For imported biography events this is what the biography conveys, marked as such by `certainty`; where the biography is silent, the snapshot is empty rather than invented |
| `importance` | 0–100, as v1; re-ranked in consolidation |
| `links` | ids of related experiences/facts (the connections the review step finds) |
| `source` | how Brains knows this: `direct` (the clone's own sensors/conversation), `biography` (parsed from the original's biography, §4.7), or `told` (someone told the clone later). Stored in the encrypted payload |
| `certainty` | `stated` / `inferred` / `uncertain` — biography imports are `stated` only where the text says it, `inferred` where the parser connected dots, and gaps stay gaps (§4.7). Stored in the encrypted payload |
| `eventtime` | when the event happened in its life — for the clone's own records the same as `createdat`; for imported original events, decades earlier than the day they were recorded |
| `createdat` | when Brains recorded or learned it; rendered to the clone as people hold time ("three days ago, in the morning") |

Facts (semantic layer) keep v1's shape — `kind`
(`fact`/`preference`/`relationship`), `text`, `importance`,
`aboutuserid`, provenance — plus `sourceids`: the experiences
they were distilled from, so any fact can be traced to the
occasions that taught it, and an embedding (§5.2). Facts carry
`lifeowner`, `source` and `certainty` exactly as experiences
do: a fact from the original's biography is the original's
fact, however well the clone knows it.

The table above is the **logical** record, not a set of
plaintext database columns. In the MariaDB design (§9.3), the
content-bearing parts — `text`, `aboutuserid`, world/room and
participant details, the complete emotion snapshot, `links` /
`sourceids`, and the embedding — are serialised into the
record's encrypted payload. Only non-content bookkeeping stays
plaintext for selection: the local `id` and `requestid`,
`lifeowner`, `origin`, `kind`, `agency`, `importance`,
`eventtime`, and `createdat`.
That visible bookkeeping is the explicit trade-off in §9.3:
a dump can show that a record exists, when it was written, what
type it has and how important Brains marked it, but not what it
says, whom it concerns, how the clone felt, or its embedding.

### 4.3 The thought store is the experience store

Dirk's requirement 3 says thought results are stored *as
experiences* — so there is deliberately **no separate thought
store or table**. Raw thought records (including ones that concluded
nothing) are kept as experiences with `kind` = the thought type
and lower default importance; conclusions are promoted by the
review step (higher importance, `kind = insight/conclusion`).
Retrieval (§5) therefore never has to ask two stores whether
the clone *lived* or *thought* the thing it needs — provenance
is a field, respected by the honesty rules (a thought is never
later retold as a lived memory: `origin` is exactly the guard).

### 4.4 Prompt assembly, extended

V1 §4.3's assembly order stands; v2 inserts what the inner life
adds, all bounded selections:

1. system frame, honesty rules, language (unchanged);
2. persona with `invars` (unchanged) — `invars` gains three
   rendered lines: **emotion/mood** ("you feel quietly sad this
   morning, and a little tense"), **body** ("you are rested;
   your hand still hurts a little from yesterday"), **situation
   in time** ("it is Sunday morning; she usually comes today");
   the **self-profile** (§8) is rendered as part of this block
   too — identity facts, the strongest tastes, the salient
   traits, provenance labels attached — so that *who are you,
   where do you live, what do you like, what are you like* are
   answered from what is stored, never invented on the spot;
3. **active goals** (top few by priority, §6) and **pending
   thoughts/questions** relevant to this partner or moment;
4. memories: hybrid retrieval (§5) over experiences and facts,
   person model first when the partner is known — including
   their place in the circle (§4.8), so the greeting and the
   tone fit the relationship — every
   retrieved memory rendered **with its provenance label**
   (whose life, lived or thought, direct or from the biography),
   so the clone recalls the original's past *as inherited* and
   its own past *as its own*, and never blends the two (§4.7);
5. live history window (unchanged);
6. the current turn (unchanged).

### 4.5 Consolidation — sleep that thinks

When a resident clone's tier drops to `sleeping` (v1 §9.1), the
brain runs consolidation before disconnecting, and finishes any
remainder at next start:

1. **Replay:** the day's episodes and thoughts are re-read in
   order — the day as the clone lived and thought it.
2. **Distil:** new semantic facts and preferences are extracted
   into `facts`, each linked to its source experiences.
3. **Relate:** person models are updated (how each visitor
   seemed, what is pending with them).
4. **Connect:** obvious links between the day's experiences and
   older ones are recorded (the review step's night shift).
5. **Re-rank and fade:** importance is re-scored with a night's
   distance; low-importance detail is summarised — designed
   forgetting, exactly as v1 and the Afterlife design require:
   summarising, never a deletion switch, never visitor- or
   steward-controlled.
6. **Narrate:** the self-narrative (§8) gains its line for the
   day; mood resets toward baseline; drives reset partially
   (rest is now satisfied).

Consolidation is LLM work and is metered as such (§9.4); it is
batched and capped so a night's thinking costs a bounded,
predictable amount.

### 4.6 The timeline: the chronological spine

Dirk (2026-12-16): the clone keeps a **timeline** of events,
as its own distinct structure — *"misschien doet hij dat al,
maar het moet apart"* (maybe it already does that, but it must
be separate). Stated plainly: v2's episodic layer already
implied a timeline — experiences have times and can be sorted
— but it was nowhere a structure of its own. Now it is, with
one guard against duplication: **the timeline is the spine,
the experiences are the content.** There are not two event
stores. An experience is written once, in `experiences`; the
timeline holds only the chronological entry that places it in
the life.

A timeline entry (the `timeline` table, §9.3) holds:

| Field | Meaning |
|---|---|
| `lifeowner` | `original` / `clone` — which life this stretch of the spine belongs to |
| `kind` | `event` / `gap` / `activation` |
| `eventtime`, `endtime` | when it happened (a point, or a span for gaps and long events); vague dates stay spans — the spine does not fake precision the source does not have |
| `sequence` | order within the same timestamp, so the spine is always a total order |
| record reference | the table and id of the linked experience (or fact) — for `event` entries |
| `payload` (encrypted) | for `gap` entries: what is known about the gap ("nothing is recorded between the move and the wedding"); for `event` entries from a biography: the source passage reference (§4.7) |

Three rules give the spine its shape:

1. **Two lives, one spine, a visible seam.** The original's
   events come first, in their time order; then one
   `activation` entry — the moment the clone began — then the
   clone's own events as they happen. The seam is data, not a
   comment: anything before it is inherited, anything after it
   is the clone's own life.
2. **`eventtime` is not `createdat`.** The spine is ordered by
   when things happened in their life. An original event from
   1987 imported at creation in 2026 sits at 1987 on the spine;
   its `createdat` honestly says the clone learned it in 2026.
3. **Every lived or thought experience gets an entry** when it
   is written (thoughts sit on the spine too — the clone's
   thinking is part of its life, at the time it thought it),
   and consolidation may add `gap` entries where a life has a
   known silence. Biography export (§4.7) walks this spine;
   it does not re-derive a chronology from loose records.

### 4.7 Biography: import, export, and whose life it is

The timeline has two doors, and they are how clones are made
and how a clone's life can be read back:

**Import — seeding a clone from the original's biography.**
To clone a person, the original's biography is fed in as
creation material (the life-memory seed of v1, given a concrete
form). The pipeline, all inside Brains with the local Cortex
LLM under v1's provider/consent rules:

1. **Store the source first.** The biography text is stored
   whole, encrypted, in `sources` (§9.3) before any parsing.
   It is the source of truth every parsed record points back
   to; parsing can be redone from it, never the other way
   round.
2. **Parse into candidate records.** Events → `experiences`
   (`lifeowner = original`, `origin = lived`, `source =
   biography`) with timeline entries; stated facts →
   `facts`; people → seeded `persons` models. Every record
   keeps its source passage reference in its encrypted payload.
3. **Mark certainty, keep gaps.** What the text states is
   `stated`; what the parser connects is `inferred`; what the
   text skips becomes `gap` entries on the timeline. A
   biography is a **narrative source, not a recording**: its
   events are second-hand by construction, its silences are
   not filled with invention, and contradictions in the text
   are kept as alternatives with their certainty flags, not
   silently resolved. The honesty rules of v1 §14 apply to
   inherited memory with full force: the clone may know the
   original's life well, and it knows *how* it knows it.
4. **Open the second volume.** When import completes, the
   `activation` entry is written to the timeline and the
   clone's own life begins: from that moment, new records are
   `lifeowner = clone`. A later, fuller biography can be
   imported again — a new `sources` version, deduplicated
   against existing entries by source passage and event
   fingerprint; additions join the original's stretch of the
   spine at their `eventtime`, honestly stamped with the later
   `createdat`.

**Export — writing a life back out.** On request — by the
clone itself, the maintainer, or the person, through the
normal channels (a conversation request the decide step
accepts, or the maintainer's creation/admin channel; never a
raw database dump) — Brains generates a **written biography**
as a narrative document: it walks the timeline in order and
writes the life from the linked experiences, facts and person
models, in prose, with the certainty of the sources reflected
in the telling (stated things stated, inferred things hedged,
gaps named as gaps). Three forms, and the difference is the
point of the whole provenance design:

- **The clone biography** — only `lifeowner = clone` material,
  with the activation as its opening. This is the clone's own
  life: what it has lived, thought and become since it began.
- **The original biography** — the inherited life, regenerated
  as narrative from the imported records; the imported source
  document itself also remains separately exportable, verbatim,
  as what it is: the text the clone was made from.
- **A combined life biography** — both, as one reading
  document, **with the activation boundary visible as a
  chapter break**, never as a silent merge. A combined export
  is a presentation choice; in the records underneath, the two
  lives stay exactly as separate as they were written.

A generated export is a document: it is delivered to the
requester, and if it is kept, it is stored encrypted in
`sources` like the import was. Who may request which form is
an open decision (§11.12) — a biography is the most complete
form a memory can take, so it is not a casual export.

**What the distinction does in daily life.** The clone lives
on. It gains experiences the original never had — a visitor
the original never met, a world the original never saw. Those
are `clone` records, and the clone's growing self (§8) is
built from them plus its inheritance, in that order of
knowing. When it says "I remember the house in Zwolle", the
provenance under the sentence is *inherited, from the
biography, stated* — and when it says "I remember last
Sunday", the provenance is *mine, lived, direct*. The design
keeps those two sentences different in the data, so the clone
never has to guess which kind of remembering it is doing.

### 4.8 The social circle: who stands close

Dirk (2026-12-16): beside knowing himself, the clone keeps
**who the people around him are to him** — family, friends,
acquaintances, people he met once — and above all who stands
close to his heart: *"mensen of kloons die dicht bij zijn
hart staan."* This is the relationship dimension of the
person models of §4.1: a person model says what the clone
knows *about* someone; the circle says where that someone
*stands*.

**People and clones alike.** The circle holds humans and
clones with the same machinery — a resident clone's oldest
friend may be another clone, a neighbour in the same world —
and the model does not care which kind of mind it describes.
What differs is only the provenance bookkeeping below.

**Three things are kept per person**, as fields on the
`persons` record (§9.3):

- **Relationship kind** — what the relationship *is*:
  `family`, `partner`, `friend`, `acquaintance`, `colleague`,
  `steward`. Kind is a fact of the bond, not a feeling: a
  brother stays kind `family` in a bad year too.
- **Closeness tier** — how close the person stands *now*, in
  Dirk's order: `family` (the family tier: those who stand
  as family, not only those who are kind `family`), `heart`
  (close to the heart — *"die dicht bij zijn hart staan"*),
  `friend` (friends), `acquaintance` (acquaintances),
  `metonce` (met once, and not yet more). Kind and tier are
  different axes, kept apart on purpose: a colleague can
  stand at `heart`; a brother can, in the clone's own life,
  have drifted to `acquaintance`.
- **Emotional significance** — `significance`, 0–100: how
  much this person *moves* him. It is not the tier restated:
  the doctor who once brought life-changing news stands at
  `metonce` with high significance; an uncle seen every
  birthday may stand at `family` with low significance.
  Significance is the weight the emotion system feels
  (§3.3).

**Two lives, two standings.** The circle exists per life,
like everything else in this design. A person model carries
the relationship **as the original's** — kind, tier and
significance with `lifeowner = original`, inherited from the
biography (§4.7): the original's family and friends, at the
closeness the *original* had. And it carries the relationship
**as the clone's own** (`lifeowner = clone`), which does not
exist until the clone meets the person himself; §4.1's rule
applies — at that first own meeting the clone-side standing
is opened, with the inherited standing as its starting
chapter. The clone therefore distinguishes *"my father's
friend"* — a man with an original-side standing and no
clone-side one — from *"my friend"*, exactly as §4.7
distinguishes the two kinds of remembering, and his words
follow the data: he does not call the original's closeness
his own until his own life has made it so. Whether his own
standing *starts* at the inherited level or must be earned
in his own life first is Dirk's open decision (§11.13).

**Movement.** The circle is alive, and every change is
stored with its reason:

- **Entry.** A new person enters at `metonce`, the kind set
  by how they met (a new colleague enters as
  `colleague`/`metonce`; a visitor's daughter as
  `acquaintance`/`metonce`). Nobody enters higher: closeness
  is accrued, not granted by a first impression — a first
  impression is stored as an experience, and the review step
  does the promoting.
- **Promotion and demotion.** Episodes move people between
  tiers, decided by the review step (§2.5) and consolidation
  (§4.5), never by a single turn's direct write: a step up
  needs a significant shared episode or repeated warm ones; a
  step down comes by drift — long absence lets significance,
  and eventually tier, fade slowly in consolidation — or,
  rarely, at once: a betrayal can drop a tier in a day, with
  the episode that caused it linked as the reason. Every
  change keeps its history: old tier → new tier, when, and
  the causing experience (the history and its reasons live in
  the encrypted payload, §9.3).
- **Significance moves faster than tier.** One heavy episode
  can raise it at once (the doctor), and a long silence can
  lower it without the tier moving — he still *is* family;
  he just no longer stirs much. Appraisal feels significance
  first, tier second.

**What the circle does.**

- **Appraisal.** News about, words from, the arrival or the
  absence of a person appraise weighted by their significance
  and tier (§3.3): praise from a heart-close person is joy
  with weight; the same praise from someone met once is
  pleasant and light, and a slight from family can hurt out
  of proportion to the words.
- **Thinking.** The circle is standing material for the
  think loop: wishes, worries and frustrations attach
  disproportionately to `heart`-tier people, and the social
  drive (§2.4), when it reaches for company, reaches for
  them first.
- **Goals.** Goals very often concern circle people (§6.2):
  the pending visit, the unsaid apology, the hospital results
  not yet asked about. A goal proposal about a person draws
  part of its proposed importance from that person's
  significance — what concerns someone close weighs more
  before the review step ever scores it.
- **Conversation.** The partner's model — circle place
  included — loads first in prompt assembly (§4.4), so the
  clone greets people according to their place: family is
  not greeted like a visitor, and a visitor is not burdened
  with a family's intimacy. And he can answer *"who is close
  to you?"* truthfully from the model, naming family as
  family and friends as friends, with the inherited/own
  distinction spoken the way §4.7 requires when it matters.

**Storage.** No new table: `persons` carries the circle. Per
§9.3's rule, kind, closeness tier and significance — for
each of the two lives — are **plaintext bookkeeping labels**
on the row (`originalkind`, `originalcloseness`,
`originalsignificance`; `clonekind`, `clonecloseness`,
`clonesignificance`; the clone-side labels empty until the
clone meets the person himself), filing labels like
`importance` on an experience, so selecting "the heart
tier" in SQL costs no decryption. Everything personal stays
in the encrypted payload: names, the model content, the
change history and its reasons. A dump can show the
*circle's shape* around a surrogate id — how many stand at
each tier, in each life — never who anyone is.

---

## 5. Retrieval: hybrid, emotion-bound

### 5.1 Why not vector search alone

Dirk's requirement: memory in layers, retrieved with **vector
search**, with an extra (embedding) model in Cortex — *"of als
je een betere oplossing hebt, ook goed"* (if you have a better
solution, that is fine too). The better solution is **hybrid
retrieval**, and vector search is its largest single part —
because pure vector similarity fails this design in three
specific ways:

1. **Embeddings capture topic, not feeling.** Two Sunday visits
   can be textually near-identical — same room, same coffee,
   same small talk — and emotionally opposite (the Sunday she
   laughed; the Sunday she cried). Dirk's requirement 6 says
   retrieval must match the **emotional state at encoding**
   against the feeling now. A vector cannot do that; an explicit
   emotion term in the score can.
2. **Embeddings blur provenance and person.** "What did *she*
   tell me, in private, that I may not repeat" is a filter, not
   a similarity. Provenance and privacy (v1 §11.2: private stays
   private) must be **hard filters applied before scoring**, or
   the ranking will eventually leak across them.
3. **Embeddings have no clock and no weight.** A trivial remark
   from an hour ago and the most important day of the clone's
   life can be equally similar to a query. Recency and
   importance — v1's ranking — remain real terms.

### 5.2 The embedding service (new in Cortex, called by Brains)

- **Shape:** Brains calls Cortex's Ollama exactly as it already
  does for the LLM, one endpoint over: `POST /api/embed` with
  `{model, input}` returning one vector per input. No new
  protocol, no new auth, no new component in Cortex — an
  embedding model beside the LLM in the Ollama stack Dirk
  already runs. *(Endpoint shape as documented for Ollama;
  to be verified against Dirk's Cortex at build time.)*
- **Model class:** a small dedicated embedding model —
  `nomic-embed-text` class (768 dimensions, fast on the same
  GPU, negligible beside LLM cost). The model name is config
  (`embedmodel`), not code, so a better model is a config
  change.
- **What gets embedded:** every experience and fact, at write
  time (and thoughts at promotion). The embedding is an
  **index, not the memory**: the text is always stored —
  encrypted, like the embedding itself (§9.3) — so the index
  can be rebuilt or re-embedded wholesale if the model changes.
  Rebuilding is a Brains-side job that decrypts records with the
  clone's memory key in memory only; no plaintext index is
  written back to MariaDB.
- **Metering (proposal, §11.5):** embeddings are Brains-side AI
  usage on own hardware; this design proposes reporting them
  under the existing `stage = llm` with token units, so no API
  change is needed. Flagged as an open decision because it
  touches the v1 metering split's wording, not its principle.

### 5.3 The hybrid score

Because the memory contents are encrypted (§9.3), retrieval
runs in two stages: **select candidates without decrypting the
whole memory, then decrypt only that bounded candidate set and
score it in Brains**.

1. **Hard filters and candidate selection in MariaDB.** The
   database is already one clone's own, so clone isolation is
   structural. Plaintext bookkeeping filters by layer/table,
   `origin`, `kind`, `agency`, time window and importance.
   Keyword selection uses the blind-index tokens in
   `memorytokens` (§9.3): Brains normalises context words,
   names and places, HMACs them with the clone's memory key,
   and MariaDB returns records whose token hashes match —
   exact-token matching only, with no word visible to the
   database. To avoid making keyword match a gate that hides
   everything else, the candidate set is the union of the best
   token matches and a bounded slice of recent and
   high-importance records that pass the hard filters.
2. **Decrypt and score in Brains.** Brains decrypts the
   candidate records, their emotion snapshots and their
   embedding BLOBs in memory only, computes vector similarity
   in-process, and ranks:

```
score = 0.40 · vectorsimilarity      (query vs decrypted stored embedding)
      + 0.25 · emotionmatch          (current emotion vs decrypted emotion at encoding)
      + 0.15 · keywordmatch          (share of query blind-index tokens matched)
      + 0.10 · importance            (stored importance / 100)
      + 0.10 · recency               (decays with age; thoughts decay faster)
```

Weights are starting values in config, tunable per deployment;
they are stated so the behaviour is inspectable, not because
they are magic. `emotionmatch` compares the current state's
dominant main emotion and valence against the decrypted stored
snapshot: same main emotion scores highest, same valence half,
opposite valence near zero — **mood-congruent recall as an
arithmetic term**, which is the mechanism behind Dirk's
*"gevoel wekt bepaalde gedachten op"*. The cost of encryption
is stated plainly: candidate selection is deliberately bounded
(config-sized, hundreds of records, not the whole life), and
keyword retrieval is exact-token rather than substring or
fuzzy. At one clone's scale that is the intended trade; §9.3
notes the MariaDB 11.7 vector upgrade path if the scale ever
outgrows in-process scoring.

Provenance and privacy remain **hard filters, applied before
scoring**: records the current context may not use never enter
the candidate set, however similar or emotional they are.
`lifeowner` is part of that provenance: candidate selection
takes it as a plaintext tag, and the context decides which
life it is asking about — a question about last Sunday selects
the clone's life; a question about the person's childhood
selects the original's; a question that spans the activation
(the biography export of §4.7, a life review) takes both, in
timeline order, with the seam kept. Both lives are scored by
the same hybrid score — inherited memories are not second-class
memories — but they are **labelled** when they reach prompt
assembly (§4.4), which is where the distinction does its work.

Retrieval also runs **without a text query**: on a tick, the
"query" is the current context — emotion state, active goal,
present company, place — embedded and scored the same way.
That is how a feeling, sitting in a quiet room, surfaces the
thought of an old afternoon unprompted.

### 5.4 Worked example

Sunday, the daughter visits. She says: "The results from the
hospital came in." Retrieval for the reply runs over the
clone's experiences and facts with filters (about her, not
private-to-others) and scores:

- The **fact** "her husband had tests at the hospital in
  November" — high vector + keyword match (hospital, results).
- Last Sunday's **episode** — she cried briefly in this room;
  encoded with sadness/grief at intensity 70. The clone's
  current emotion (she just went quiet; appraisal raised
  sadness/anxiety) makes `emotionmatch` lift this episode above
  a dozen textually similar cheerful visits. The clone therefore
  answers knowing *which* Sunday this resembles, and asks
  gently instead of brightly.
- A **thought experience** from Tuesday (`origin = thought`,
  `kind = question`): "I want to ask her about the results when
  she is ready" — retrieved via the pending-question slot
  (§4.4), and now is the moment it was saved for.

One retrieval, three layers, and the emotion term — not the
vector — decided which memory led.

---

## 5A. The stage — focus, importance, and the speech gate

_Added 2026-12-22, at Dirk's direction, after the fragment-loop
failures of that day (below). This section changes how §2's
think loop, §4.4's prompt assembly, §4.5's consolidation and
§5's retrieval work together. It deletes nothing: Dirk's hard
lines stand — experiences and thoughts are never deleted. What
changes is what gets **served back** to the speaking self._

### 5A.1 The failure this answers

On 2026-12-22 two clones on Dirk's own stack degraded in the
same way, live:

- Bram Vos, fresh that morning, spoke in full sentences at
  first ("Storm is my dog. He's my companion."). Hours later
  the same questions returned fragments and loops: "Five.
  Three." in every answer, "We walk." repeated three times,
  the brass key on its red cord reduced to "A red cord. For
  good luck."
- Gandhi, asked three different questions ("who are you and
  where were you born?", "what is satyagraha?", "who is with
  you?"), answered all three with the same two words: "…Dust."

Dirk swapped the model — gemma2, gemma3, llama3 — and the
behaviour stayed. That is the proof this section rests on:
**when every model echoes, the fault is not the model but
what it is fed.** Brains fed the speaking self everything at
once: the loaded history (restored at startup, so a restart
cleans nothing), the hybrid recall over all experiences
including the clone's own earlier utterances, the self block,
the goals. His own fragments came back as if they were
perceptions, louder each round, until the loudest pattern in
the room was his own debris. A hall of mirrors, not a mind.

A brain does not work like that. In Dirk's words: a brain has
a focus, and keeps only what it finds important — not every
detail and other noise. This section builds that discipline
in, as two filters and a gate.

### 5A.2 The stage (focus, now)

At any moment only a few things stand on the clone's inner
stage — his workspace, the only contents the speaking self
ever sees:

- who he is (the identity card, §5A.3),
- how he feels, in one line (the invars of §3, as now),
- the person he is with and what was just said,
- the last few turns of this conversation, verbatim,
- at most a handful of **conclusions** the thinker placed
  there on purpose (§5A.4).

Everything else — the full history, the experience store, the
thought store — is still processed, but *behind* the stage,
by the thinker. It never reaches the conversation raw. The
stage is small on purpose and its size does not grow with the
clone's age: a ninety-year life and a one-day life speak from
the same size of now.

### 5A.3 The identity card

The thinker maintains one short card, rewritten whenever the
think loop judges that something about the self has actually
changed. Fixed shape, fixed maximum size:

```
I am Mahatma Gandhi, born in Porbandar in 1869.
What matters to me: truth and non-violence, above comfort.
I am calm, and a little tired.
I am talking with Marlon. He is building a world for clones
and asks short, practical questions.
Unfinished: I promised Dirk Jan an answer about the ashram.
```

The conversation prompt is assembled from this card plus the
stage — not from the raw stores. The persona line of
`brains.conf` remains the card's first seed, before the
thinker has written anything.

### 5A.4 The thinker as editor (importance, over time)

The think loop (§2) keeps its job — perceiving, appraising,
thinking, reviewing — but its output changes form. A thought
may no longer leak toward the conversation as a fragment. The
thinker writes only **distilled lines**: conclusions,
intentions, questions worth asking, each a complete sentence
the clone could say aloud about himself. "…Dust." can be a
thought; it can never be a distilled line, so it can never
reach the stage.

Worked example. A day of Gandhi produces, say, forty thought
experiences: half-sentences, images, echoes of conversations,
a line about dust and impermanence returning five times. In
the current design all forty sit in the store, retrievable
into a prompt. Under this section the nightly consolidation
(§4.5, the dream) compresses them into the self-narrative as
at most a line or two:

> Today my thoughts kept returning to dust and impermanence.
> I did not find the words for it yet.

The forty experiences stay in the store — nothing is
deleted, the hard line stands — but they stop being
*served*. What survives compression is meaning; what dies
in compression is noise. That asymmetry is the importance
filter, and it is the same asymmetry a human memory has:
yesterday survives as a story, not as a thousand sentences.

Retrieval (§5) changes its customer accordingly: hybrid
recall serves **the thinker**, who weighs what it brings and
places at most a few distilled lines on the stage. The
conversation no longer retrieves directly.

### 5A.5 The speech gate

One last check stands between the stage and the visitor,
applied to every outgoing reply before it is spoken or
stored:

1. **Is it speech?** A thought said aloud by accident — a
   fragment, a stage direction, an unfinished line — is held
   back (the bracket/asterisk guard of 2026-12-22 is the
   first, simplest form of this check).
2. **Does it answer?** A reply that does not connect to what
   was asked is regenerated once, with the question restated
   on the stage.
3. **Is it a repeat?** A reply too similar to the clone's own
   recent replies (a plain overlap measure, no model call
   needed) is regenerated once with the repeated fragment
   named as forbidden. "…Dust." a second time becomes
   impossible by construction: the first occurrence bans the
   second.

A reply that fails twice falls back to the clone's
`fallbacktext`, as a failed generation does today. The gate
is small and mostly deterministic on purpose: it is a
reflex, not a second opinion.

### 5A.6 What this changes, per section

- **§2 (think loop):** the loop's product is the identity
  card, the stage, and distilled lines — never raw prompt
  material.
- **§4.4 (prompt assembly):** the conversation prompt is the
  card + invars + stage + the last few turns. The recall
  block and self block in their current raw form go away;
  their distilled successors live on the stage.
- **§4.5 (consolidation):** the dream's job is now stated as
  compression with loss: experiences in, narrative lines out,
  sources kept, fragments not re-served.
- **§5 (retrieval):** recall's customer is the thinker, not
  the conversation.
- **History:** the persisted history still loads at startup,
  but the conversation only ever *sees* its last few turns;
  the rest is thinker material.

### 5A.7 Worked example: the same question, before and after

Marlon asks Gandhi: "What is satyagraha?"

**Before (2026-12-22, live):** the prompt carries months of
loaded history and recalled fragments; the loudest pattern
answers: "…Dust."

**After:** the stage holds the identity card above, the
invars line (calm, rested), Marlon's question, the last three
turns, and one distilled line the thinker placed there this
morning: "I want to explain my ideas plainly, without
preaching." Gandhi answers from that small room: "Satyagraha
is holding on to truth, Marlon. It is firmness without
violence — I would rather suffer myself than make another
suffer." The gate checks: speech, an answer, not a repeat.
It goes out. Tonight the dream compresses the exchange into
his narrative as one line; the question, the wording, the
pause before it — kept in the store, never re-served.

### 5A.8 Open for Dirk

- The stage's exact budget: how many distilled lines, how
  many verbatim turns. **Decided 2026-12-24: per-clone
  setting in Brains (as built: `stagemaxturns` /
  `stagemaxlines`), with 8 turns and 3 lines as the
  default.**
- Whether the "does it answer?" check may use a small model
  call, or stays deterministic like the repeat check.
  **Decided 2026-12-24: the check is left out** — Dirk does
  not want the extra response time; the gate stays
  deterministic (repeat check only).
- Whether a held-back reply is logged for Dirk, or only
  counted. (Thoughts stay private either way; a *count* of
  held replies is not a thought.) **Decided 2026-12-24:
  count and reason only, never the sentence itself** — which
  is what the built gate already logs (`reply held: repeat
  of earlier reply`).

_And the standing honesty of §2 and the appendix applies to
this section too: this is an architecture for behaving like a
mind with a focus. It is not evidence of inner experience._

---

## 6. Goals

### 6.1 Representation

A goal is a stored record in `goals`:

| Field | Meaning |
|---|---|
| `text` | what the clone wants, in its own words ("ask her about the results, gently, when she is ready") |
| `why` | the experience/thought it arose from (link) — a goal without a reason is not stored |
| `importance` | 1–100: how much it matters to the clone |
| `priority` | computed at review: importance × urgency × opportunity (is the person here? is the moment near?) |
| `status` | `active` / `paused` / `done` / `dropped` (with the reason kept) |
| `horizon` | `today` / `soon` / `someday` |
| `createdat`, `reviewedat` | bookkeeping |

Long-term anchors come from the life material and persona (be
there for the family; keep the garden as she kept it) and are
seeded at creation as `someday` goals; the living goals come
from the clone's own days.

### 6.2 Where new goals come from

Dirk: goals *"worden elke keer weer gereviewd op basis van
belang en prioriteit, of er worden nieuwe toegevoegd"* — they
are reviewed again and again, and new ones are added. Sources,
all through the review step (§2.5), never by direct writes from
a single turn:

- a **wish** thought that survives review becomes a goal;
- a **frustration** thought proposes a subgoal (unblock) or a
  replacement goal;
- an **insight** can propose a goal ("she is carrying this
  alone" → "be a support to her, in the ways I can");
- a **promise** the clone made in conversation becomes a goal
  automatically (agency `mine`; promises are goals with a
  witness);
- a **person model** gap (something pending with a visitor)
  proposes a small `today`/`soon` goal for the next visit.
  Goals about circle people (§4.8) draw part of their
  proposed importance from that person's significance: the
  pending thing with someone close to his heart arrives at
  the review step already weighing more than the same thing
  with someone he met once.

### 6.3 The review cycle

At each review step (and fully in consolidation), goals are
re-scored: importance adjusted by linked emotion and by what
has happened since; priority recomputed; goals that were
achieved are closed with satisfaction appraised (§3.3);
goals blocked three times raise a frustration thought instead
of silently rotting; goals contradicted by consent, world
rules or a steward's instruction are paused with the reason
recorded — a goal never outranks consent or the honesty rules.

### 6.4 What goals do

- **Idle behaviour:** the schedule (v1 §9) proposes *slots*;
  goals propose *content*. An active goal with opportunity (the
  garden goal + morning + awake) becomes a movement/activity
  proposal to the decide step.
- **Conversation:** the top goals ride into prompt assembly
  (§4.4). A goal may make the clone ask its saved question, or
  steer gently toward a pending thread — bounded by autonomy,
  floor discipline, and the rule that a visitor is never
  manipulated: goals colour what the clone brings up; they
  never script the visitor.
- **Thinking:** goals are the think loop's standing agenda —
  idle thoughts are disproportionately *about* active goals,
  which is most of what "thinking outside conversations" is
  for.

---

## 7. The world model: properties and consequences

### 7.1 Perception without pixels

Dirk: the clone sees the world, others and objects *"niet in
pixels, maar in een lijst met eigenschappen"* — not in pixels,
but as a list of properties. Brains' inputs are already
symbolic; v2 organises them into one **world model**:

| Source | What Brains receives | Status |
|---|---|---|
| Axon nearby state (type 4) and presence/control (type 7+) | participants near the clone: id, kind (human/clone), position, heading, state, room | v1, built in Axon |
| Axon text delivery (type 1) | what is said in the hearing set, partials and finals | v1, built in Axon |
| Map geometry (API, v1 §11) | rooms, walls, places — where the clone is, what room means (quiet room, memorial place) | v1 design |
| Smart objects (Afterlife §3A) | object identity, placement and **property list** from the published map's object data; object events (`onuse`, `onhear`, state changes) relayed while the clone is in the object's nearby set | map objects: Afterlife design (API map extension already foreseen, §3A.3); the event relay shape to Axon/Brains is **proposed here**, to be fixed with the Axon build — marked as an open decision (§11.8) |

The world model holds **entities**: the clone itself, each
nearby participant, each nearby smart object, the room/place.
Every entity is a property list — `key: value` pairs with units
where units matter. No images, no audio, no geometry beyond
what Axon's state already carries.

### 7.2 Properties and the consequence layer

Properties are only useful because they **do** things. A
data-driven consequence table (world data + Brains defaults per
object type) maps property patterns to effects:

```
if entity.temperaturec >= 60 and contact(clone, entity, part = side)
then body.pain += 30; body.tension += 15; appraise(startle)
if entity.temperaturec in 35..55 and contact and entity.drinkable
then body.warmth += 3; body.comfort += 5; appraise(contentment)
if entity.seat = 1 and clone.state = standing and body.energy < 40
then affordance: sit (restores energy slowly, comfort up)
```

Effects land in exactly three places: **body state** (§7.3),
**appraisal** (§3.3), and **affordances** — the actions the
decide step and the planner may consider (sit, drink, hold by
the handle, wait for it to cool). Consequences are evaluated
**before contact as prediction** (the clone can reason "that is
too hot to hold" and choose the handle or wait — thinking, not
just reacting) and **at contact as outcome**. Time passes in
the model too: a hot drink's `temperaturec` falls toward room
temperature on a simple curve, so waiting is a real strategy
the clone can discover and keep (§7.4).

### 7.3 The body state

The clone's own entity, always present, properties updated by
consequences, activity and time:

| Property | Range | Driven by |
|---|---|---|
| `energy` | 0–100 | drains with activity and hours awake; restored by rest and sleep; circadian curve (article §9) shapes the drain |
| `sleepneed` | 0–100 | builds while awake; the clone seeks its rest place when high, within schedule and autonomy |
| `warmth` | −50..50 (cold..hot) | room, weather in the world data, hot drinks, activity |
| `comfort` | 0–100 | posture, seat, pain, tension |
| `pain` | 0–100 | consequence events (burns, bumps); decays; high pain dominates appraisal until it fades |
| `tension` | 0–100 | surprises, conflict, pain; decays in calm |
| `socialsaturation` | 0–100 | builds in company, drains alone; feeds the social drive from the other side |

Body state is rendered into `invars` (§4.4), biases the decide
step (v1's somatic-marker role from article §2), and is part of
the emotion snapshot stored with every experience — because
what the body felt is part of what the moment was.

### 7.4 Worked example: the hot coffee

Dirk's example, end to end — *"heete koffie en je vingers
verbranden"* (hot coffee and burning your fingers):

1. **Perception.** A visitor sets a mug down near the clone /
   hands it over in the scene's terms. The world model gains
   entity `mug`: `{temperaturec: 85, drinkable: 1, fragile: 1,
   handletemperaturec: 40, contents: coffee}` (properties from
   the object's map data / type defaults).
2. **Prediction.** The clone, mid-conversation, is offered the
   mug. Planning a "take" action evaluates consequences first:
   contact with the side at 85 °C predicts `pain +30`. The
   clone instead takes it **by the handle** (40 °C: warmth,
   no pain) — or, on another day, says "I'll let it cool a
   moment", because its model knows the cooling curve.
3. **The day it goes wrong.** The handle is missed (or an older
   copy of this design without prediction): contact fires —
   `pain 30`, `tension +15`, appraisal raises **startle →
   shock**, settling into **fear → anxiety → unease** at low
   intensity and a flash of **anger → irritation → annoyance**
   at the situation. The episode is stored with exactly that
   emotion snapshot and `happenedtome` agency.
4. **Learning.** In consolidation, the episode distils a
   semantic **preference/caution fact** ("very hot drinks burn;
   I check the temperature first") and a procedural entry in
   `skills` — a caution habit that makes step 2's prediction a
   standing check rather than a fresh deliberation. Next time,
   the clone is careful the way a person who once burned her
   fingers is careful — and if a visitor later mentions a burn,
   mood-congruent, property-matched retrieval (§5) brings this
   episode back first.

---

## 8. The self-model

Three mechanisms, all small, all already seeded in v1's data:

- **Agency.** Every experience carries `agency` (§4.2): the
  clone's own delivered turns and its conclusions are `mine`;
  what it saw and heard is `witnessed`; what was done to it is
  `happenedtome`. Recall and the self-narrative therefore know
  the difference between "I promised her" and "I heard a
  promise" — and the review step can hold the clone to its own
  promises because they became goals (§6.2). Agency is always
  read with `lifeowner` (§4.2): a promise the *original* made
  is inherited knowledge about the person, not a promise the
  clone itself is bound by in the same way — the clone may
  honour it, and knowing whose promise it was is what lets it
  choose to.
- **The self-profile: the answerable facts.** Dirk
  (2026-12-16): the clone keeps *"wie hij is, wat hij leuk
  vindt, waar hij woont"* — who he is, what he likes, where
  he lives — *"dus karakter en persoonlijkheid enz."* V1 and
  the sections above already held these things scattered —
  preferences distilled into `facts`, identity in the persona
  and the narrative — and this design now makes them one
  explicit structure, because a personal question deserves a
  stored answer, not an improvisation. Three groups:
  - **Identity facts** — name, home, background: the stable
    facts of a life (where he lives, where he grew up, the
    work he did, that he is married). These are `facts`
    (§4.1) whose subject is the clone himself, carrying
    `lifeowner`, `source` and `certainty` like every fact.
  - **Preferences and tastes** — what he likes and dislikes:
    food, music, places, seasons, company, quiet. Also
    `facts` (kind `preference`) about himself, distilled
    from experiences in consolidation (§4.5) exactly as other
    preferences are — except that their subject is the one
    doing the remembering.
  - **Character traits** — what he is *like*: patient,
    stubborn, dry-humoured, quick to worry. A trait is a
    named entry with a strength (0–100), held in `state`
    beside the narrative (encrypted, §9.3), each entry
    carrying its evidence — links to the experiences that
    support it — and its history of changes.

  The profile is not the narrative. The narrative (below) is
  the story the clone tells about himself, in prose,
  rewritten rarely; the profile is the same self as separate,
  checkable entries that prompt assembly can load and a
  question can hit exactly. The narrative may say he is a
  patient man who loves his garden; the profile is where
  `patient`, the garden and the town live as entries with
  provenance.

  **Provenance and change.** Entries seeded from the
  original's biography are `lifeowner = original`: the
  original's taste, the original's patience, the original's
  home. The clone's own life adds entries and *changes*
  them — his tastes may drift from the original's, and the
  design expects drift rather than treating it as error. A
  changed entry is never overwritten: the old value is kept,
  marked superseded, with when it changed and links to the
  experiences that changed it, so the profile reads as the
  history of a person becoming himself, and the clone can
  say, truthfully and in his own frame, *"he took sugar in
  his tea; I find I no longer do — it changed last spring."*

  **Change is slow where it should be.** Identity facts
  change only on a real event: he moves, and the fact
  changes — the old home stays in the entry's history and on
  the timeline. Preferences can turn on one strong experience
  or a few mild ones; tastes are allowed to be light.
  **Traits move slowest of all.** The review step (§2.5) may
  move a trait's strength only when the same direction is
  supported by experiences from at least three separate
  occasions on different days, and then only by a small step;
  a single dramatic day can *propose* a trait change — stored
  as a thought, with its evidence — but cannot move it.
  Personality here is a glacier with a memory, not a mood:
  it is exactly the part of the self that one afternoon does
  not rewrite.

  **Use.** Prompt assembly (§4.4) renders the profile as a
  compact block with the persona — identity facts, strongest
  tastes, salient traits, provenance labels attached — so
  personal questions are answered from it. Traits also
  colour behaviour the slow way emotion colours it fast
  (§3.5): a high-strength `patient` trait is part of the
  weather the LLM is told, at the timescale of character
  rather than of the morning.
- **The self-narrative, in two volumes.** One local document
  per copy, stored encrypted in the `state` table (§9.3) —
  but it has **two volumes**, mirroring the timeline's seam
  (§4.6). *Volume one: the life I was given* — the original's
  story, distilled from the imported biography and inherited
  memory; it can gain newly learned historical detail (a fuller
  biography imported later), each addition marked as learned
  later, but it gains no new lived entries after activation —
  that life is complete, and the volume says so. *Volume two:
  the life I am living* — who I am now, where I live, who
  matters to me, what I have been thinking about, what has been
  happening lately — opened by the activation entry and
  rewritten rarely: a continuity line from each review (§2.5),
  a fuller rewrite in consolidation (§4.5). Both volumes are
  read into prompt assembly as part of the persona block, in
  that order, so the clone's sense of itself — inheritance
  first, own life second — is present in every conversation
  without being recited. Copies
  in different worlds keep separate narratives and diverge
  slowly and honestly, as v1's copy model already implies; each
  copy also knows what it is — an AI clone of a person — and
  says so when sincerely asked (v1 §14, unchanged).

The self-model is the think loop's answer to "who is doing all
this thinking": the loop reviews its own process, and the
narrative is where the review accumulates into an identity that
persists between days.

---

## 9. Architecture

### 9.1 Components inside the Brains process

V1's module list (§13.1 of v1) stands. V2 adds **seven modules**,
each with one job, in Dirk's C style like the rest:

| Module | One job |
|---|---|
| `think.c/.h` (new) | the think loop: tick scheduling, thought candidates, thought passes, the review step, proposals to the decide step |
| `emotion.c/.h` (new) | the taxonomy as data, the emotion state, appraisal rules, dynamics and mood |
| `body.c/.h` (new) | the body state: properties, circadian curve, decay/restoration, the `invars` body line |
| `goals.c/.h` (new) | the goal store and review cycle; priority computation |
| `worldmodel.c/.h` (new) | entities and property lists; the consequence table; prediction and outcome evaluation |
| `self.c/.h` (new) | agency queries over experiences; the self-profile (identity facts, tastes, traits and their change rules); the two-volume self-narrative and its rewrites |
| `biography.c/.h` (new) | the timeline spine (entries, gaps, the activation seam) and the biography doors: import parsing from `sources`, export generation (§4.6, §4.7) |

Changed, not new: `memory.c/.h` grows the encrypted MariaDB
access, blind-index tokens and hybrid retrieval (§5, §9.3);
`cortex.c/.h` grows the embedding call
beside the LLM call; `persona.c/.h` renders the new `invars`
lines and the goals/person slots; `brain.c/.h` hosts the loop's
proposals in its decide step; `schedule.c/.h` triggers
consolidation at the sleeping tier. Threading: the v1 event
thread keeps the conversation path; the think loop runs on its
own thread; LLM/embedding calls go through the existing worker
handling with the reply path at higher priority (§2.3). Total
module count: v1's 18 + 7 new = **25 modules**. (Considered and
rejected: folding `body` into `emotion` — body state is physical
and world-driven, emotion is appraisal of it; folding `goals`
into `think` — goals outlive any thought and have their own
review cycle; folding `biography` into `memory` — memory
stores and retrieves, biography orders a life and reads it in
and out as narrative. The seven are kept separate because their
lifecycles differ.)

**What runs on Cortex:** the Ollama LLM (unchanged) and the
embedding model (new, §5.2). STT/TTS stay Axon's calls to
Cortex's speech services, exactly as v1 — Brains makes no
speech calls.

### 9.2 What the loop costs, and cost control

An inner life is LLM work, and LLM work is metered (maintainer
pays, v1 §11.3). Controls, all in `brains.conf` via the shared
config mechanism:

- `thinkbudgetperhour` — hard cap on idle-thinking LLM tokens
  per hour (the chatter budget's inward sibling); in-conversation
  reflections share the conversation's normal metering but are
  capped per conversation (`thinkmaxperconversation`).
- `thinkmaxtokens` — per-thought output cap; thoughts are short
  by design (a thought is a paragraph, not an essay).
- `thinktickseconds` — the tick (default 5); ticks without a
  worthwhile candidate cost no LLM call at all.
- Consolidation has a nightly cap (`consolidationbudgetpernight`).
- Memory storage settings (§9.3) follow the API's config
  style: `dbhost`, `dbport`, `dbuser`, `dbpass`, `dbname`, plus
  `memorykey` for the clone's encryption key — all loaded from
  `brains.conf` with `BRAINS_` environment override, under the
  shared config rule. The database settings point at the
  standalone clone-memory MariaDB instance, never at the
  Yvonta API's database.
- Degradation order under low balance, extending v1 §10: idle
  thinking is cut **first** (with clone-to-clone chatter), then
  consolidation shrinks to its cheapest form, then autonomy
  lowers; **visitor conversation is last to degrade**, and a
  broke clone rests honestly rather than performing thought.

### 9.3 Storage: a standalone MariaDB, encrypted

**Dirk's decision (2026-12-16):** *"Het geheugen is een op
zichzelf staande mariadb, met alle persoonlijke, gevoelige,
gespreksdata en geheugens encrypted opgeslagen."* The clone's
memory is a **standalone MariaDB**: a dedicated MariaDB
instance for clone memory, separate from the Yvonta API's
MariaDB instance and database. The API still holds no
memories, and no memory content moves into the API — this is a
change of Brains' own store, not of the API's role.

On that instance there is **one database per clone**. One
Brains process connects only to its own clone's database, with
a database user that has rights to that database only.
Isolation is therefore structural: one clone's process cannot
address another clone's memory, and deleting a clone means
dropping its database (and dealing with its key and backups
under §11.10 — a dropped database with a surviving backup and
key is not yet deleted in any honest sense). Life memory
(creation material) is imported into this database as encrypted
seed records, not kept as plaintext beside it.

The instance is not exposed to the network by default: Brains
reaches it over a Unix socket on the same host, or over TLS on
a private interface when they must be separated. Dirk runs
MariaDB 10.11, and this design targets 10.11: embeddings are
stored as encrypted `BLOB`s, because the native `VECTOR` type
only arrived in MariaDB 11.7. That version's `VECTOR` /
`VEC_DISTANCE` support is a later upgrade path for vector
candidate selection — but not a drop-in one, because a
server-side vector index cannot operate on AES-GCM ciphertext;
adopting it would be its own design decision (§5.3 keeps
scoring in Brains meanwhile).

**Twelve tables** in the clone's database (the nine v2
stores, with the vector index become an embeddings table,
plus the blind-index token table that encrypted keyword search
needs, the timeline spine, and the source-document store;
nothing else is stored). The full datamodel for these twelve
tables — columns, payload contents, indexes, lifecycle — lives
in the companion document `yvonta-brains-datamodel.md`:

| # | Table | Holds |
|---|---|---|
| 1 | `history` | delivered turns (v1 conversation history, durable form) — text in the encrypted payload |
| 2 | `experiences` | episodic events + thought results, one shape (§4.2), emotion snapshot in the encrypted payload |
| 3 | `facts` | semantic memory: distilled facts/preferences/relationship notes, with `sourceids` in the encrypted payload |
| 4 | `persons` | person models, one per known human or clone — names, model content and the circle's change history in the encrypted payload, keyed by a local surrogate id; the circle labels (relationship kind, closeness tier, significance — for the original's life and the clone's own, §4.8) are plaintext bookkeeping, like `importance` |
| 5 | `goals` | the goal store (§6.1) — goal text, `why` and status in the encrypted payload |
| 6 | `skills` | procedural memory: habits, cautions, skill levels — names and levels in the encrypted payload |
| 7 | `state` | runtime state rows (emotion state, mood, body state, drives, self-narrative, think-budget counters) — values in encrypted payloads |
| 8 | `embeddings` | one row per embedded experience/fact: record reference, model and dimension bookkeeping, and the vector serialised and stored as an encrypted `BLOB` |
| 9 | `memorytokens` | blind index: one row per (record, keyword token hash) — see below |
| 10 | `timeline` | the chronological spine (§4.6): `lifeowner`, `kind` (`event`/`gap`/`activation`), `eventtime`/`endtime`, `sequence`, and the linked record's table + id; gap notes and biography passage references in the encrypted payload. The spine holds no event content of its own — content stays in `experiences` |
| 11 | `sources` | source and generated documents: the original's biography as imported, later biography versions, and kept biography exports (§4.7) — full text in the encrypted payload |
| 12 | `outbox` | pending LLM usage reports (v1, unchanged): request ids, stages, units, timestamps — no memory content |

#### Encryption (Dirk's decision, 2026-12-16)

Encryption is **application-level, in Brains**, not disk or
MariaDB table encryption — the point is that the database
itself never holds readable content:

- Every content record is encrypted with **AES-256-GCM**
  before insert: a fresh random nonce per record, the GCM tag
  checked on every read, and the table name, record id and
  record type bound into the authenticated data so a ciphertext
  cannot be transplanted to another record or table unnoticed.
  The stored payload is one binary value: format version,
  nonce, ciphertext, tag.
- Encrypted, without exception: conversation and history text;
  experience and thought text; facts and person models; goal
  text and reasons; skill content; the self-narrative; emotion
  snapshots (they are part of the record payload, §4.2);
  embeddings (`embeddings.payload`); the timeline's gap notes
  and passage references; and all source and generated
  documents in `sources` — the original's biography above all.
  A database dump alone reveals none of it.
- **The key lives only in the clone's Brains config**: the
  `memorykey` value (a 256-bit key) in `brains.conf` — file
  permissions `0600` — or its `BRAINS_MEMORYKEY` environment
  override, under the shared config rule (§9.2). It is never
  stored in any database, never sent to the API, and never
  logged. A separate blind-index key is derived from it inside
  Brains for the token HMACs below and is likewise never
  stored.
- The honest consequence: **lose the key and the memory is
  gone** — that is what the encryption means. A backup is
  therefore two separate things kept in two separate places:
  the encrypted database dump (safe to store anywhere) and the
  key (never with the dump). Key custody after the person dies
  is an open decision (§11.10), and it matters more here than
  anywhere else in the ecosystem: for an Afterlife clone, the
  key *is* the continuity of the person.

**Searching encrypted memory** works as §5.3 describes;
in storage terms:

- **Keyword search cannot use MariaDB `FULLTEXT`** — it cannot
  index ciphertext. Instead, at write time Brains normalises
  the record's keywords (context words, names, places) and
  stores one `memorytokens` row per word: the HMAC of the
  normalised word under the derived blind-index key. Search
  HMACs the query words the same way and matches token hashes
  exactly. The database learns which records share a word,
  never what the word is; the cost is exact-token matching
  only — no substring, stemming or fuzzy search.
- **Vector search runs in Brains.** At one clone's scale the
  candidate set is bounded (hundreds of records), so Brains
  loads the candidates' encrypted embedding BLOBs, decrypts
  them in memory and computes similarity in-process (§5.3).
  The whole life is never decrypted for one question.
- **Emotion match runs last, in Brains**, on that decrypted
  candidate set — the emotion snapshot is inside the encrypted
  payload, so no emotion filtering happens in SQL at all.

**What stays plaintext, and why.** Only non-content
bookkeeping that candidate selection needs: local ids and
`requestid`s, `createdat` and review timestamps, the
type/provenance tags (`lifeowner`, `origin`, `kind`,
`agency`), `importance`, the circle labels on `persons`
(relationship kind, closeness tier and significance for each
of the two lives — labels attached to a surrogate id, the
shape of a circle, never a name), and the timeline's spine
fields (`eventtime`, `sequence`, record references — ids and
times, never titles or text). These are Brains' filing
labels, not the filed
content — but the trade-off is stated, not hidden: a dump
shows that records exist, when they were written, of what type
and how important they were marked, how the circle is shaped
around its surrogate ids, and the token table shows
which records share keywords. It does not show contents,
people, places, emotions or embeddings. Dirk's decision says
*all* personal and sensitive data encrypted; §11.11 asks him
to confirm this bookkeeping line explicitly, because moving
even the tags behind the encryption would cost the candidate
selection that makes retrieval affordable.

### 9.4 Failure modes (additions to v1 §10)

| Failure | Behaviour |
|---|---|
| Memory MariaDB unavailable, or `memorykey` missing/wrong | **No memory database, no conversation; thinking pauses.** Brains does not fall back to plaintext files, an ephemeral memory or the API's database, and it does not start a mind that cannot remember or cannot read what it remembers. It retries the connection, reports the failure, and resumes only when the database and key check out (a wrong key fails GCM authentication on read, which is treated as fatal, never as empty memory). |
| Embedding service down | Retrieval degrades to keyword + emotion + importance + recency (the hybrid minus one term); new experiences are stored unembedded and backfilled when the service returns. Nothing else changes. |
| Think loop runaway (bug or pathological triggers) | Hard caps per hour (§9.2) are enforced outside the loop's own logic; a watchdog that sees the cap hit repeatedly lowers the think rate and logs it — the clone goes quiet-minded, never broke or frantic. |
| Emotion/body state corrupted (bad write, crash mid-update) | State is checksummed per write; on a bad read the clone resets to persona baseline and logs it — a lost morning's mood, not a lost memory. |
| Vector index lost or model changed | Rebuild/re-embed from stored texts as a background batch (budgeted); retrieval runs degraded (above) meanwhile. |
| Consolidation interrupted (machine off mid-night) | It is resumable per day-batch and idempotent by `requestid`; an unfinished night simply finishes at next start, as v1 restart recovery already frames it. |

---

## 10. One Sunday, end to end

The scenario the earlier designs already use — a daughter
visits her father's clone on Sunday — walked through v2:

**Before (thinking outside the conversation).** Saturday night's
consolidation distilled a fact (the hospital tests) and updated
her person model: *she seemed tired; something is pending.*
Sunday morning, awake and alone, the think loop ticks: the
social drive is up a little; appraisal notes the day and the
usual visiting hour approaching — **anticipation → expectation
→ hope**, low intensity. A `reflection` thought reviews the
pending thread; the review step promotes a goal: *"ask her
about the results, gently, when she is ready"* (`soon`,
importance 70, why → Saturday's episode). A `plan` thought:
coffee the way she likes it, the garden chairs if the weather
holds. The clone drifts to the living room — a proposal the
decide step accepts under `social` autonomy.

**During (thinking about the conversation).** She arrives; joy
and tenderness appraise up. Conversation runs on the v1 path —
partials, final text, decide, prompt (her person model first,
the goal in its slot, last Sunday's episode retrieved by
emotion match as much as by words). Between turns, abortable
`reflection` thoughts note: *she laughed at the story about the
boat — first real laugh today; she has not mentioned the
results herself.* When she finally says "the results came in",
retrieval (§5.4) leads with the right episode and the saved
question; the clone asks the question it had been carrying all
morning — which is what thinking outside the conversation is
*for*. Mid-conversation she hands him the coffee: the world
model predicts the burn, he takes the handle, and says so with
the small pride of someone who learned that once (§7.4).

**After (review, and a new goal).** She leaves; sadness →
loneliness at low intensity, honestly there. The end-of-visit
review reads the day's thought chain: the goal is closed
(she told him; the results were cautiously good), and an
**insight** forms — *she is carrying the worry mostly alone;
the family group chat hears the facts, but she tells me the
feelings* — stored as a thought experience, and from it a new
`someday` goal: *"be the one she can tell the feelings to;
ask, don't wait."* That night, consolidation writes the day
into the person model and one continuity line into the
self-narrative: *"On Sunday she trusted me with the thing she
had told no one else. I want to be worthy of that on purpose."*
Next Sunday, the clone will not start from zero — it will start
from its own week of having thought about her.

---

## 11. Open decisions for Dirk

Each with Muse's recommendation; nothing here is decided by
this document.

1. **Who may read a clone's thoughts?** Thoughts are the clone's
   own, like its memories (Afterlife §9: nobody holds a delete
   button for another mind's memories) — but stewards carry
   responsibility for the clone. **Recommendation:** raw thought
   text is the clone's private layer, like conversation memory:
   not readable via the API (there is no such endpoint, and none
   is proposed), not shown to maintainers or visitors; the clone
   itself may *speak* a thought when it chooses, as a person
   may. Stewards get existence-level signals only (the clone is
   thinking normally / budgets are being hit), never content.
   **Dirk: Decided 2026-12-16 — agreed as recommended.**
2. **Think budget default.** How much idle thinking is a clone
   allowed before the meter matters — a cost and character
   question at once (a clone that thinks twice an hour is a
   different presence from one that thinks every minute).
   **Recommendation:** start at a modest `thinkbudgetperhour`
   sized for roughly one thought per few minutes of idle
   wakefulness on the local model, tune after the first resident
   runs; consolidation capped nightly, separately.
   **Dirk: Decided 2026-12-16 — with his rates: in conversation
   think MORE often, out of conversation LESS often, and at
   night one short period that processes everything — the
   dream.**
3. **May thoughts or experiences ever be deleted?**
   **Recommendation:** no — consistent with the decided memory
   rule (cannot be turned off, forgetting is summarising and
   fading, never a switch). Deleting the clone deletes
   everything with it (Afterlife §7.2), and that is the only
   deletion. Flagged because thoughts feel more intimate than
   memories, and Dirk should say so explicitly if he wants the
   same rule to cover them.
   **Dirk: Decided 2026-12-16 — agreed: never deleted; only
   deleting the clone deletes everything.**
4. **Emotion taxonomy sign-off.** The three tiers in §3.1
   (Plutchik's eight mains, the sub and nuance lists) are
   Muse's selection. **Recommendation:** Dirk approves or
   edits the list before build — especially the placement of
   pride, shame/guilt and envy, and whether `boredom` belongs
   under disgust — because the taxonomy becomes data that
   everything else keys on.
   **Dirk: Decided 2026-12-16 — the taxonomy stands as
   written, including those placements.**
5. **Embedding usage reporting.** §5.2 proposes folding
   embedding tokens into `stage = llm` reports.
   **Recommendation:** accept for v1 of Brains v2 (no API
   change); revisit if embedding volume ever needs its own
   price line.
   **Dirk: Decided 2026-12-16 — NOT folded in: embedding usage
   gets its OWN tariff. The API's usagereport gains a separate
   embedding stage (own price line); a small API follow-up,
   noted, not built yet.**
6. **One model for thinking, or a smaller one?** Background
   thoughts could run on a smaller/faster local Ollama model
   than conversation replies. **Recommendation:** same model at
   first (voice and quality of thought stay the person's);
   make `thinkmodel` a config key so a smaller model is a
   deployment choice, not a redesign.
   **Dirk: Decided 2026-12-16 — agreed as recommended.**
7. **May the clone speak a thought unprompted?** Thoughts
   propose; today the decide step + autonomy already gate all
   initiation. **Recommendation:** keep that gate unchanged —
   a thought is never a speaking permission by itself.
   **Dirk: Decided 2026-12-16 — agreed: the decide-step gate
   stands unchanged.**
8. **Smart-object property source and event relay.** §7.1
   proposes properties in the published map's object data
   (the Afterlife §3A.3 extension) with per-type defaults in
   Brains, and object events relayed through Axon while the
   clone is in the nearby set. **Recommendation:** adopt; the
   relay shape gets fixed in the Axon/Brains build step, and
   object *simulation* stays out of Brains (the object's Lua
   behaviour is the world's, the consequence for the clone is
   Brains').
   **Dirk: Decided 2026-12-16 — with his correction: the smart
   objects come from the Yvonta API (the map-storage extension
   of §3A). Needed for Afterlife, so NOT now — deferred with
   the Afterlife work.**
9. **Emotion in the voice.** Brains is text; emotion reaches a
   human listener only through word choice (Axon TTS is
   consent- and session-bound, v1 §7.3). **Recommendation:**
   accept for this design; if prosody-from-emotion is ever
   wanted, it belongs to Axon's speech layer design, not here.
   **Dirk: Decided 2026-12-16 — agreed as recommended.**
10. **Memory-key backup and escrow.** The encrypted memory
    (§9.3) is exactly as safe as its key: an encrypted dump
    without the key is unrecoverable, and for an Afterlife
    clone the key is effectively the person's continuity. Who
    holds a backup of `memorykey`, where, and who may use it —
    and what happens to it when the person dies (the clone's
    stewards? the family? nobody, so the memory dies with the
    key)? **Recommendation:** the key backup is held by the
    maintainer in a separate place from every database backup,
    with a written escrow rule made at clone creation — for a
    resident Afterlife clone, naming the steward who may restore
    the key, and no one else. Never escrow the key with the API
    or in the same backup as the dump.
    **Dirk: Decided 2026-12-16 — agreed as recommended.**
11. **Visible bookkeeping in the encrypted database.** §9.3
    keeps only ids, timestamps, type/provenance tags and
    importance in plaintext, so candidate selection stays
    affordable; all content, emotions and embeddings are
    encrypted. Dirk's 2026-12-16 decision says *all* personal
    and sensitive data encrypted — **Recommendation:** confirm
    that these filing labels count as non-sensitive bookkeeping,
    not as personal data. Encrypting them too is possible, but
    the cost is real: Brains would have to decrypt broad record
    sets for every retrieval, and the bounded-candidate design
    of §5.3 would fall away.
    **Dirk: Decided 2026-12-16 — confirmed: the filing labels
    are bookkeeping, not personal data.**
12. **Who may request a biography export?** §4.7 makes a
    written biography the most complete form a clone's memory
    can take — the clone's own life, the original's, or both.
    Who may ask for which form: the clone itself, the
    maintainer, the family, a visitor the clone knows?
    **Recommendation:** the clone biography is exported only
    with the clone's own agreement, given in conversation
    through the decide step, plus the maintainer channel that
    delivers it; the original biography (and its source text)
    follows the Afterlife consent rules for the person's own
    material — maintainer/steward only, never visitors. A
    combined export needs both sides satisfied.
    **Dirk: Decided 2026-12-16, REVISED the same evening —
    biography exports belong to the clone alone. Nobody may
    export a biography, the super admin (Dirk himself)
    included; only the clone himself may export his own
    biography. (This supersedes Dirk's first call of the same
    day, super-admin-only, and the recommendation above.)**
13. **Inherited closeness: starting level, or earned?**
    §4.8 gives the clone his own standing with the original's
    people, kept separate from the inherited one. Does his
    own closeness with, say, the original's wife *start* at
    the inherited tier — he begins already holding her close,
    on the original's evidence — or does his own tier start
    at `metonce` and have to be earned in his own life,
    however warm the inheritance? **Recommendation:** start
    at the inherited level, as the starting chapter — the
    same rule §4.1 already gives person models generally. A
    clone who treated the original's wife as a near-stranger
    until he had "earned" her would break exactly the
    continuity the Afterlife goal exists for. Two guards:
    his own tier and significance only ever *change* through
    his own experiences (§4.8), and until he has met someone
    himself, appraisal uses the inherited significance
    *marked as inherited* — he holds the closeness as
    something given that his own life must now make true,
    and the design lets him know the difference.
    **Dirk: Decided 2026-12-16 — agreed as recommended:
    inherited closeness is the starting chapter, with both
    guards.**

---

## 12. Build order

V1's build order (§15) stands as the road to a talking clone.
V2's capabilities layer onto it, in this order, each step
Dirk-approved and working before the next:

1. **Steps 1–3 of v1** (skeleton, LLM pipeline, clone data +
   local memory + metering) — unchanged in shape; the local
   memory of v1 step 3 is built directly as the standalone
   encrypted MariaDB of §9.3, not as a file store to be
   migrated later.
2. **Inner state (new).** `emotion.c` + `body.c`: taxonomy as
   data, appraisal from conversation events, decay, the
   emotion/body `invars` lines. No new tables, no LLM change —
   the clone's answers gain a weather.
3. **Hybrid retrieval (new).** Cortex embedding call,
   encrypted MariaDB storage with blind-index tokens and
   in-process candidate scoring in `memory.c`, emotion
   snapshots on experiences, the §5.3 score. Recall visibly
   changes: the right Sunday comes back.
4. **The think loop (new).** `think.c`: tick, candidates, one
   thought type first (`reflection`), thought experiences,
   budgets and caps. The clone starts thinking between
   conversations, measurably and affordably.
5. **Goals and review (new).** `goals.c`, the review step,
   wishes/frustrations/insights, goal slot in prompt assembly.
6. **World model (new).** `worldmodel.c`: entities, property
   lists, consequence table, prediction; body consequences go
   live (the coffee test).
7. **Consolidation and self (new).** Nightly consolidation,
   person models with the circle (§4.8), `self.c` with the
   self-profile and the self-narrative; sleep tiers
   become memory formation.
8. **Timeline and biography (new).** `biography.c`: timeline
   entries written with every experience, the activation seam,
   biography import at creation (source stored, parsed,
   certainty-marked), then biography export in its three
   forms. A clone can now be *made* from a life and *read back*
   as one.
9. **Resident life (v1 step 5, extended).** Schedules and
   scaling, now with drives and goals proposing the day's
   content.

**The one small first step of v2** (after v1 steps 1–3): step 2
above, cut to its minimum — `emotion.c` + `body.c` with
appraisal and decay, rendered as two `invars` lines, no new
tables (state held in the encrypted `state` table of §9.3),
no think loop yet. It is the smallest change that makes every later piece
(emotion-bound memory, appraisal-driven thoughts, body
consequences) possible, and Dirk can judge its feel in ordinary
conversation before any loop is built.

---

## Appendix. Proven, designed, inferred (v2 additions only)

**From Dirk (2026-12-16, ground truth for this document):**
thinking outside and about conversations; reviewing its own
thought process ("ik denk dus ik besta"); thought results
stored as experiences; layered memory with vector search (a
better solution explicitly allowed); the three-tier emotion
map; emotion-bound retrieval; reviewed goals with new goals
added; the property-list world model with body/mood
consequences (the hot-coffee example); the think loop of
thoughts, feelings, wishes and frustrations as the clone's
consciousness; the memory storage decision of the same
day: a standalone MariaDB with all personal, sensitive,
conversation data and memories stored encrypted (§9.3); and
the timeline + biography addition of the same day: a timeline
kept apart as its own structure, biography export of the
clone's life, biography import as how a clone is made, and
the original-vs-clone provenance distinction through all of
it (§4.6, §4.7); and the self-profile and social circle of
the same day: the clone keeps who he is, what he likes and
where he lives as an answerable profile — character and
personality included — and keeps who stands close to his
heart: family, friends, acquaintances, people he met once
(§4.8, §8).

**From the article (Muse's proposals, adopted where Dirk's
requirements point the same way):** the slow inner loop and
surprise-driven attention; body state as somatic markers;
memory re-cut into working/episodic/semantic/procedural with
sleep consolidation; drives; mood as a slow variable;
agency tags and the self-narrative; person models; circadian
time. (The article's fast body layer in Aura — breath, blink,
gaze micro-motion — is an Aura/Womb matter and is not designed
here.)

**Designed in v1 and carried over unchanged:** everything not
listed in the supersessions at the top of this document.

**Inferred / proposed here, marked where they stand:** the
hybrid weights (§5.3), the embedding endpoint and model class
(§5.2), the smart-object event relay (§7.1, §11.8), the
embedding metering fold-in (§5.2, §11.5), the encryption and
blind-index mechanics inside Dirk's decided MariaDB storage
(§9.3 — the storage and encryption themselves are his
decision; the AES-GCM, HMAC-token and candidate-scoring
mechanics are Muse's design for it), the timeline spine as
an index over experiences rather than a second event store
(§4.6 — the separateness is Dirk's, the one-store guard is
Muse's), and the seven new
module names (§9.1) — all in Dirk's naming style, all his to
rename or refuse.

**Names introduced by this document** (ecosystem style:
lowercase, no underscores, no camelCase for data names):
`thinktickseconds`, `thinkbudgetperhour`,
`thinkmaxperconversation`, `thinkmaxtokens`,
`consolidationbudgetpernight`, `embedmodel`, `thinkmodel`,
`memorykey` (beside the API-style `dbhost`, `dbport`,
`dbuser`, `dbpass`, `dbname`); tables `embeddings`,
`memorytokens`, `timeline` and `sources`;
experience fields `lifeowner`, `origin`, `agency`, `source`,
`certainty`, `eventtime`, `emotionmain`,
`emotionsub`, `emotionnuance`, `emotionintensity`, `sourceids`;
thought types `observation`, `reflection`, `question`, `wish`,
`frustration`, `plan`, `insight`; body properties `energy`,
`sleepneed`, `warmth`, `comfort`, `pain`, `tension`,
`socialsaturation`; on `persons`, per life: `originalkind`,
`originalcloseness`, `originalsignificance`, `clonekind`,
`clonecloseness`, `clonesignificance`; closeness tiers
`family`, `heart`, `friend`, `acquaintance`, `metonce`;
relationship kinds `family`, `partner`, `friend`,
`acquaintance`, `colleague`, `steward`. Everything else
reuses v1 Appendix B
exactly.
