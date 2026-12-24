# Yvonta Afterlife — Design Document

> **Revision 2026-12-14 (speech amendment — Dirk).** Only human users
> need audio; clones have enough with text. **Axon owns shared speech
> conversion (STT/TTS)** on top of its voice communication: human speech
> is transcribed **once per speaker** in Axon and delivered as text to
> the clones in the hearing set; clone replies stay text inside the
> system, and Axon synthesises each clone utterance **once, in that
> clone's voice, only when a human in the hearing set needs audio**,
> then spatialises it per listener. **Brains is text-first**: LLM,
> persona, memory and autonomy only — it does not run Whisper/Chatterbox
> for normal Axon conversations and does not send PCM normally. This
> supersedes every 2026-12-13 statement below that put STT/TTS in
> Brains or PCM between Brains and Axon. Barge-in and the honesty rules
> are unchanged. The literal goal is unchanged: clones as real copies
> with humanlike feelings is Dirk's goal (§1, Appendix A).

> **Revision note — 2026-12-14 (Dirk's decision round, items 1–33
> and 45–48 in `yvonta-decisions-all.md`).** Decided and applied
> throughout this document: **clone memory is the clone's own** —
> the clone/Brains keeps its own history itself, remembers who it
> talked to and when, learns from previous conversations, and
> this **cannot be turned off**, like people (§9). There is no
> "don't remember this visit" option, no memory opt-out, no
> 90-day transcript retention, no quiet-room transcript-off as a
> memory rule; memory is **Brains-local, not an API record** (the
> API datamodel drops the `memories`/`transcripts` tables,
> 12 → 10), and there is no memory write-back to the API.
> **Clone-to-clone conversation costs LLM/text only** (TTS only
> when a human hears it), is on with a small hourly budget,
> living room only; autonomy defaults are responsive / social in
> family-home shared rooms / silent at night. **Speech:** only
> humans need audio; Axon transcribes each human once and
> delivers text (partials stream to Brains too); Axon
> synthesises a clone's voice once only when a human hears it.
> A participant with **no body appears as a ghost**; an **absent
> clone is simply not there**. **Credits/economy:** family
> subscription first with Yvonta as maintainer (families don't
> see credits); insufficient credits = the clone finishes its
> turn, one neutral line, then quiet/rest, never a sales line to
> visitors. Cloud consent default is `ownhardwareonly`;
> Grok/ElevenLabs are only for testing or GPU-less machines,
> never load-based spill. Items 34–38 (first world/MVP client,
> created-after-death policy, children, world time, legal
> review) **remain open** — §19 items 1–4, 10 and 12 here — and
> are not decided, softened or closed by this round.

**Project:** Afterlife worlds on the Yvonta ecosystem
**Status:** Design for review — Dirk reads, fine-tunes, decides before developing
**Date:** 2026-12-13
**Companion documents:** `axon-design.md` (Axon voice server, Brains AI,
worlds/rooms/realities), `yvonta-api-design.md` (Yvonta API as it really
exists, reverse-engineered from EgoLink), `yvonta-api-datamodel.md`
(MariaDB model — 12 tables as designed 2026-12-13, reduced to
**10 tables** by the 2026-12-14 memory decision: the `memories`
and `transcripts` tables are dropped, because a clone's memory
is Brains-local, §9), `axon-decisions.md` (open decisions sorted by
when they block).
**Public repos checked read-only 2026-12-13:** `Yvonta/afterlife`,
`Yvonta/persona-cloning`, `Yvonta/documentation`, `Yvonta/brains`
(root pages only; no cloned code was run). What they prove vs. what this
document infers is separated in Appendix A.

> **Fixed architecture (Dirk, 2026-12-13) — this document designs the
> product on top of it, it does not reopen it.**
> - **Axon** is the voice-communication server: presence, authoritative
>   movement, rooms as hard audio boundaries, spatial volume, PCM 16000
>   relay between humans and Axon, plus **shared speech conversion**
>   (STT/TTS, §13, §16) — transcription once per human speaker, synthesis
>   once per clone utterance when a human needs audio. No LLM and no
>   clone intelligence in Axon. Hello is type 5 with `apikey + userid`, where
>   `userid` is the login token (`char[128]`) identifying the end user —
>   or the clone, when a brain connects — within the maintainer's api
>   key. It is not a session id, not the numeric `users.id`, and not the
>   numeric `userid` foreign-key columns elsewhere. Bye is type 6, empty
>   payload.
> - **Yvonta API** is user stuff and sessions only: no AI, no remote
>   storage. One `users` table with `type` `maintainer` / `clone` /
>   `user`. The maintainer holds the api key (`apitokens.userid` points
>   at the maintainer row) and pays: credits debit the maintainer based
>   on usage reported by Brains (LLM) and by Axon (speech: STT/TTS) —
>   no double counting, the maintainer pays both. Worlds are records (`worlds`,
>   `worldmembers` with `userid` of any type, `mapversions` holding
>   versioned map geometry as canonical JSON).
> - **Brains** is where the clone intelligence lives, **text-first**.
>   It runs on top of Cortex (Ollama) on a local machine, logs in to Axon
>   outbound as clone participant(s) — no inbound ports — and exchanges
>   **text** with Axon: it receives transcripts of human speech and
>   sends clone replies as text. It does not run Whisper/Chatterbox for
>   normal Axon conversations and does not send PCM normally. It calls
>   Cortex directly for LLM (no load-based spill — see the
>   provider-routing correction at the end of this bullet), holds
>   the LLM provider keys, fetches
>   clone data from the Yvonta API, assembles prompts itself, and
>   reports LLM usage metering to the API. Provider routing
>   (corrected 2026-12-14): Cortex on the GPU machine is the
>   route; Grok/ElevenLabs are **only for testing, or for a
>   machine deployed without a GPU** — never a load-based
>   backup or spill.
> - **Womb** makes the body: rigged avatar GLB plus wearables
>   (hair/clothing/shoes/glasses) from a photo. The API stores only the
>   avatar reference (`wombavatarid`, `avatarurl`, `wearables`); GLBs are
>   served by Womb or a file-storage service; clients load them.
> - **Aura** (C/raylib, Linux/Android) and **EgoLink** (Unity C#) are the
>   clients. The existing `Yvonta/afterlife` repo is a Unity project
>   (Assets/Packages/ProjectSettings, CC0) — see Appendix A.
> - **Naming:** all field/table/JSON names lowercase, no underscores, no
>   camelCase (`balancecredits`, `consentcloud`, `ownhardwareonly`).
>   Every new name proposed below follows that rule.
>
> How to read this document: **proven** = in the companion designs, the
> datamodel, or a checked repo. **Proposed** = this document's design,
> nothing built. Open choices for Dirk are marked **[DECISION]** inline
> and collected in §19. Nothing here is code, and nothing is pushed
> anywhere.

---

## 1. Concept

**Afterlife is a place, not a chat window.** Clones of people — deceased
and living — live as residents in 3D worlds: a family home, a village, a
memorial garden. A clone has a body (Womb), a voice, a personality and
memories (its own, kept by its brain in Brains — not stored in
the Yvonta API, §9), a home in a world,
neighbours, a daily rhythm. Living people visit: they walk in as
themselves, find grandmother in her garden or at her kitchen table, and
talk with her clone — by voice, standing next to her, while other clones
and other visitors are around. When no visitor is present, resident
clones still have a life at whatever level their world allows: they sit,
wander, visit each other, and talk clone-to-clone within a budget.

The one-line version, in the repo's own words: *"Your next life begins
with an upload"* (`Yvonta/afterlife`, `Yvonta/brains`). The design
version: **upload a life's material — photo, voice, stories — and the
clone takes up residence in a world your family can visit.**

Three things make this different from a one-to-one clone chat (the clone
app, `axon-design.md` §1):

1. **Residence.** The clone is *somewhere*, persistently. It has a home
   room, a chair, neighbours. Visiting is going to a place, with the
   social meaning that carries — closer to visiting a grave or a family
   home than to opening an app.
2. **Society.** Clones talk to clones, not only to visitors. A married
   couple reunited in the same world, old friends in the same village —
   their clones meet, remember each other, and have a shared life that
   visitors can witness and join. This is the heart of the afterlife
   idea and also its main cost and safety problem (§4, §14).
3. **Continuity.** The clone remembers visits, anniversaries, who came,
   what was said — it keeps its own history and cannot be made to
   forget on request, like a person (§9). The world changes
   slowly: seasons, events, a new bench in the garden. Grief needs
   continuity more than novelty.

What Afterlife is **not**:

- Not a claim that the person is alive, conscious, or "really there"
  (§15 — honesty is a product rule, not a disclaimer).
- Not a social network or an open metaverse. Worlds are small,
  membership-controlled, and quiet by default. Public worlds exist but
  are the exception and the most restricted (§2.4).
- Not a game. No scores, no levels, no engagement mechanics. Presence
  and conversation are the whole product.
- Not a replacement for the clone app. The same clone row can be talked
  to one-to-one and can live in a world; Afterlife is where clones
  *live together*.

### 1.1 Who it is for

| Person | What they want | What Afterlife gives them |
|---|---|---|
| **A living person preparing** | "When I am gone, my children can still visit me." | Create their own clone while alive, with their own consent, stories, voice, photo; choose its world and steward (§6). |
| **A bereaved family** | To hear mother's voice again, tell her about the grandchild, gather on her birthday. | A family world where her clone resides; visits, rituals, anniversaries (§5, §12). |
| **A steward** (the family member who tends the clone) | Control: who may visit, what the clone may say, pause or end it — not what it remembers (§9). | Steward rights in the API, exercised through the app, enforced by Brains/Axon (§7). |
| **A visitor** (grandchild, friend) | A gentle, understandable visit; no tech skill needed. | Walk in, talk, leave when ready; clear honesty about what a clone is (§5, §15). |
| **A maintainer/developer** | Build an afterlife-like app on Yvonta: a funeral home's memorial world, a village for a community, a historical figure's house. | Worlds/clones/credits via the Yvonta API; their app is the maintainer and pays (§10). |
| **Dirk himself / Yvonta as first maintainer** | Prove it with real people he knows, on his own hardware. | The MVP (§17): one family home, a few clones, Brains on the local Cortex machine. |

Deliberately **not** the audience at first: the general public browsing
strangers' deceased relatives, celebrity clones, children unsupervised,
anyone looking for a romantic partner clone of a deceased person
(§8 — some uses are refused by design, not just moderated).

### 1.2 The roles, in ecosystem terms

Afterlife adds no new kind of account. It reuses the one `users` table:

- A **resident clone** is a `users` row, `type=clone`, with
  `resident=1` and `worldid` = its home world (both fields already in
  the datamodel), a `worldmembers` row in that world, and a brain in
  Brains that logs in to Axon with the clone's `userid` token.
- A **visitor** is a `users` row, `type=user`, member of the world
  (`worldmembers.role` `member` or `visitor`), logging in to Axon from
  Aura/EgoLink with their own `userid` token.
- A **steward** is a `user` (or the maintainer) named in the clone row's
  `stewards` JSON with a permission level (§7). Stewardship is a
  relationship to a clone, not an account type.
- The **maintainer** is the app/operator holding the api key and paying
  the credits. In the direct-to-family product, Yvonta (Dirk) is the
  maintainer and the family subscribes to Yvonta; in the developer
  product, the developer is the maintainer and pays Yvonta (§10). The
  architecture does not care which — that is the point of the split.

---

## 2. Worlds and realities

### 2.1 World = definition, reality = running copy

Already designed (`axon-design.md` §4, §7, §9; datamodel §3.5–3.6), and
Afterlife is the product that makes it matter:

- A **world** is a record in the Yvonta API: `worlds` row (`ownerid`,
  `name`, `description`, `rules` JSON, `renderassetref`, `public`),
  membership in `worldmembers`, geometry in `mapversions` (one map per
  world, versioned canonical JSON: bounds, floors, rooms, walls, doors,
  zones, spawns).
- A **reality** is one running instance of a world inside an Axon
  process: authoritative movement, nearby sets, hearing sets, room
  membership, pinned map version. Axon forgets it when it ends.
- **One reality per world instance, for load balancing:** a quiet family
  home is one reality on any Axon host; a popular public village runs
  several parallel realities (copies) across Axon processes/machines,
  visitors routed by invite/party so families land together. Presence
  load scales by adding Axon processes; AI load scales separately by
  adding Brains machines; the two never mix (`axon-design.md` §9.1).

**The resident-clone consequence, stated plainly:** within one
world, a resident clone's copy exists in exactly one reality at a
time (consistency rule, `axon-design.md` §8.6, §9.1). A clone
**can** have multiple copies — one in each of different worlds
or realities (decided 2026-12-14) — but never two copies in the
same world. For a family home with one reality that is
invisible. For a public village with five realities, grandmother
can only stand in one of them — visitors in the other four do not
meet her. That is not a bug to hide; it shapes the product:

- **Private/family worlds: one reality, always.** Small membership,
  capacity is a non-issue, the clone is simply *there*. This is the
  default and the MVP.
- **Public worlds: realities are neighbourhoods, not copies, if
  residents matter.** Proposal: a public world that hosts residents is
  *sharded by area* — each reality is a district with its own resident
  clones, and moving between districts is a visible act (a gate, a
  path) that hands the participant to another reality. Parallel
  identical copies are only for visitor-only worlds (an exhibition, a
  Santa workshop) where no resident's uniqueness matters.
  **[DECISION]** district-sharding vs. copy-sharding for public worlds,
  and whether residents are allowed in public worlds at all in v1
  (recommendation: no — §2.4).

### 2.2 Rules per world

World rules live in `worlds.rules` JSON (shape evolves, hence JSON —
datamodel §3.5). Axon enforces the presence/audio subset live; Brains
reads the behaviour subset for its clones; the API stores and
authorizes. One definition, two readers, no duplicated logic
(`axon-design.md` §7.1). Afterlife extends the sketched rules shape —
all keys lowercase, every field optional with safe defaults:

```json
{
  "visibility": "invite",
  "maxparticipantsperreality": 24,
  "whocanspeak": "everyone",
  "cloneautonomy": "social",
  "conversation": {
    "maxgroupsize": 4,
    "idleclonechatter": true,
    "chatterbudgetperhour": 20,
    "turntimeoutseconds": 20
  },
  "content": { "familyfriendly": true, "languages": ["nl", "en"],
               "minage": 13 },
  "presence": { "movement": "walk", "personalspacem": 0.8,
                "nearbyradiusm": 30, "hearingradiusm": 20,
                "seeacrossrooms": true },
  "memory": { "note": "clones remember conversations like people do; this cannot be turned off, so there are no memory settings here" },
  "afterlife": {
    "kind": "familyhome",
    "residentsallowed": true,
    "maxresidents": 12,
    "quietrooms": ["chapel"],
    "visitinghours": null,
    "eventsenabled": true
  }
}
```

Rule families and who enforces them:

| Family | Examples | Enforced by |
|---|---|---|
| Access | `visibility`, membership, `minage`, banned | API at resolve/hello; Axon enforces the answer |
| Presence/audio | radii, movement mode, personal space, see-across-rooms | Axon live (§7.2–7.3 of Axon design) |
| Behaviour | `cloneautonomy`, chatter budget, group size, turn timeout | Brains (§4) |
| Content | family-friendly, languages, topics a world forbids | Brains prompt + output care (§8) |
| Memory/privacy | — (no settings: a clone's memory is its own and cannot be turned off, §9) | Brains-local only; nothing is written back to the API |
| Afterlife | kind, residents, quiet rooms, visiting hours, events | API (records) + Brains (behaviour) + clients (presentation) |

**Safe defaults are the design.** A new world defaults to
`visibility=invite`, `cloneautonomy=responsive`, no idle chatter,
family-friendly. (Memory is not a world default at all: it cannot
be set, §9.) Opening a world up is
a series of explicit choices by its owner, each written to `log`
(datamodel §3.8). A world rule can only *restrict* what a clone's own
consent allows, never widen it: if a clone is `ownhardwareonly`, no
world rule can send it to the cloud (§13).

**Amendments by Dirk, 2026-12-24 (age, dying, and the god's
form; decisions-all items 53–55):**

- **Age rules per world.** Every world carries an age limit.
  Under 16, a guardian must approve. In 18+ worlds, romantic
  relationships and the like may take place. Under 18, the
  forbidden-words filter applies, there are no romantic
  relationships, and images are controlled (beeldcontrole).
  This refines the `content` rule family above: `minage`
  alone no longer carries the age policy.
- **Personal shield and health bar.** Next to a world's own
  rules on whether dying exists there (§19, worlds as lives),
  each person has a personal shield: a setting that decides
  whether *they* can die at all. A health bar shows a
  person's state in the world. For a clone, the shield is the
  clone's own setting, like every personal boundary (§20).
- **The god's form.** The god of a world (decision 53) is not
  by default invisible: he appears in his world as a smart
  object — a tree, a statue, a cloud, several shapes at once
  (smartblocks) — or he is invisible. The form belongs to the
  world's own design; what he perceives and the law book that
  binds him do not change with it.

### 2.3 Kinds of world

`afterlife.kind` is a product preset — a bundle of default rules, a
starter map, and a render asset — not a code path. Proposed presets:

1. **`familyhome`** — a house and garden. 1–12 resident clones (the
   family's deceased, maybe living elders' clones), visitors are family
   members. Invite-only. The MVP world (§17).
2. **`memorialgarden`** — a quiet garden/cemetery-like place: benches,
   a chapel/quiet room, memorial stones. Clones reside or are visited
   at their place. Slower, more ritual (§12). Invite or
   family-plus-friends.
3. **`village`** — streets, a square, houses, a café. Many residents,
   clone society at its fullest, events. Family-extended or community;
   public only with the §8 machinery.
4. **`workshop` / themed** — Santa's North Pole is the existing example
   (`axon-design.md` §7.1): a character world, possibly public,
   visitor-only or with a few operator-owned residents. Proves the
   public path without deceased-person risk.
5. **`private`** — one clone, one room, one visitor at a time. The
   bridge from the clone app: the same clone, visited in its room
   instead of a chat window.

**[DECISION]** which presets ship first (recommendation: `familyhome`,
then `memorialgarden`; `village` only after clone-to-clone cost and
moderation are proven — §14, §17).

### 2.4 Public, private, family

| | Private (`private`) | Family (`familyhome`, `memorialgarden`) | Public (`village`, themed) |
|---|---|---|---|
| `worlds.public` | 0 | 0 | 1 |
| Membership | owner + named visitors | invite by owner/steward; `worldmembers` rows | open or application; still `worldmembers`, `banned` enforced |
| Residents | 1 | family clones, steward-consented | operator clones first; family residents **[DECISION]** |
| Realities | 1 | 1 | several (districts or copies, §2.1) |
| Autonomy default | `responsive` | `social` in shared rooms, `responsive` elsewhere | `responsive`; chatter tightly budgeted |
| Moderation | steward | steward + world owner | operator moderation required (§8) |
| Who pays | clone's maintainer | family subscription via maintainer (§10) | operator/maintainer; visitors never silently |

Visibility is not one switch: a world can be *discoverable* (listed,
description visible) without being *enterable*. Proposal:
`visibility` ∈ `hidden` (invite only, unlisted), `listed` (visible,
entry by membership), `open` (any account may enter as visitor).
`worlds.public` stays the coarse flag the datamodel has; the finer
value lives in `rules`. **[DECISION]** keep both, or replace the flag
with the rules value before building (recommendation: rules value wins,
flag becomes a cached copy for listing queries).

---

## 3. Rooms and maps

The map is presence/audio geometry, not the render asset (datamodel
§3.6): bounds, floors, rooms (box/circle/polygon, `priority`,
`audio` hard/soft/none), walls (`blocksmovement`/`blocksaudio`
separately), doors (`audioleak`, `passable`, floor change), zones
(hearing/gain/quiet overrides), spawns (default/user/clone/visitor).
Meters, 2.5D. Axon compiles the JSON and derives room membership from
authoritative position every tick — a clone hears exactly its hearing
set, no eavesdropping on the next room, by construction.

**Objects on the map (extension, 2026-12-14).** The geometry above
is the map as designed so far. Dirk's addition of the same date
(§3A) extends the map with *smart objects*: placements for every
object in the world (houses, cars, lampposts, …) and the
JavaScript scripts that give those objects their shape and
behaviour. (Script language **decided 2026-12-23: JavaScript,
not Lua** — chosen for the future web version, so the same
scripts run in the server and in the browser; server-side they
run embedded via a small engine such as QuickJS, which gives
the memory and interrupt controls the hard per-script budget
of §3A.7 needs.) That
extension is recorded in §3A and will be worked into the API
datamodel later; it does not change the presence/audio geometry in
this section.

Afterlife room vocabulary — product meaning on top of map rooms. A room
`key` is stable and appears in the clone's own conversation
history in Brains (which notes where a conversation happened), so
keys are chosen once and kept:

| Place | Map shape | Audio | Product behaviour |
|---|---|---|---|
| **Home room** (clone's own room) | room, door | hard | The clone's private space. Visitors knock/enter only if the clone's steward rules allow; clone rests here at night (§4.2). Presence across the wall: see-but-not-hear (decided with the Axon movement numbers, 2026-12-14). |
| **Living room / kitchen** | room, doors | hard, leak at doors | The social heart: family gathers, clones join. Group conversation, events (§12). |
| **Garden** | outdoors + zones | distance gain | Wandering, benches, clone-to-clone meetings. Zones lower gain near memorial places. |
| **Memorial place** | zone or small room | quiet zone | A stone, a tree, photos (render asset). Clones and visitors speak softly — zone gain cap; no chatter initiated by clones here. |
| **Quiet room / chapel** | room | hard + `quietrooms` rule | No clone-initiated speech, no events. For prayer, silence, a hard conversation. (Quiet is a behaviour rule, not a memory rule: what is said here is remembered by the clone like anything else — memory cannot be turned off, §9.) |
| **Visitor entry** | spawn kind `visitor` | — | Where visitors arrive: a gate/hall, never inside a clone's home room. First thing seen is the world, not a face (§5). |
| **Clone spawn / rest place** | spawn kind `clone` | — | Where a resident appears when its brain starts, and returns to rest. |

Design rules for places:

- **Doors are social signals.** A closed door (audio sealed, presence
  maybe visible) means "private conversation" or "resting". Door state
  is map/Axon state; who may open which door is world/clone rules.
  V1 may treat doors binary (Axon design §7.3); the map format already
  carries `audioleak` for the refinement.
- **Quiet is a feature.** Zones and quiet rooms exist so the world can
  hold silence. A clone that fills every silence is a grief-UX failure
  (§15), not engagement.
- **Small is beautiful.** Map limits (≤512 rooms, ≤4096 walls, ≤2 MB
  geometry) are far above need. A family home of 6 rooms and a garden
  exercises everything; a village is a content project, not a tech
  milestone.
- **The render asset and the map must agree, loosely.** Clients render
  `worlds.renderassetref` (scene/GLB); Axon simulates the map. The
  editor (§11 below) is where a human
  keeps them aligned; validation catches geometry errors, not a chair
  rendered inside a wall. Starter presets ship matched pairs.

---

## 3A. Smart objects and space travel — added 2026-12-14 (from Dirk)

Dirk's additions to this design, recorded the same day the rest of
the document was swept with his decisions. They extend two things
designed earlier — the map (§3) and the world structure (§2) — and
are marked as extensions where they do so; nothing decided earlier
is silently overwritten. The connective reasoning below is design
proposal, not new decisions by Dirk; the open ends are collected in
§3A.7.

### 3A.1 Smart objects: shape *and* behaviour

The world has a map — the land the clones walk on and have their
interactions. **Everything else in the world is a smart object**
(Dirk also calls them **smartblocks**; "smart object" is the main
term in this document). From houses and cars to lampposts: if it is
not land, it is a smart object.

A smart object has two halves:

- **Shape** — what it looks like: its geometry/render form.
- **Behaviour** — what it does: when it reacts, what it says, how
  it changes.

**Both halves are determined by a JavaScript script** with different
event entry points. The script is the object's single source of
truth: one script says what the lamppost looks like and that it
lights up when someone comes near after dark. Proposed entry
points (shape of the JavaScript API is a later design step): `onload`,
`onnearby` / `onleave`, `onuse` (a visitor or clone interacts with
it), `onhear` (speech in its hearing set), `onspeak` is what it
answers with, `ontick` for the few objects that need a heartbeat.

This changes what an object *is* in the design. Until now, objects
were inert decoration inside the render asset (`renderassetref`,
§3): a chair was pixels a client drew. A smart object is first-class
world content — placed, scripted, and able to take part in the
world — while the presence/audio geometry of §3 (rooms, walls,
hearing sets) still governs who can perceive it, exactly as it
governs who perceives a clone.

### 3A.2 Detail follows attention: LOD and visibility

Two rules keep smart objects affordable, both from Dirk:

- **Level of detail (LOD).** Every object must have a simpler
  shape at a distance than up close — more detail nearby, less
  far away. The JavaScript script's shape definition therefore describes
  (or generates) the object at more than one detail level; the
  client (Aura/EgoLink) picks the level by distance, as games do.
- **Not in view = not rendered, and mostly not running.** If an
  object is not in view it does not need to be rendered, and most
  of its events are not triggered either. Visibility culling on
  the client saves rendering; event gating saves simulation and
  AI cost on the server side. This fits the architecture Axon
  already has: Axon knows every participant's position, room and
  nearby set (§3, Axon design §7), so "is anyone near this
  object?" is a question the system can already answer. An object
  nobody is near does not need its behaviour evaluated — a
  lamppost on an empty street is dark and silent in every sense.

Dirk said *most* events: a small class of world-level events may
have to run unseen (a clock striking, a ritual beginning, §12).
Which event classes are exempt from gating is an open question
(§3A.7) — the default is gated.

### 3A.3 Objects and scripts live in the map — marked future change to the API design

**The positioning of the objects is in the map — and the scripts
are in the map too.** A world's map therefore carries, next to the
§3 geometry: for each smart object, its placement (position,
rotation, floor/room it belongs to) and its JavaScript script.

> **Marked future change (Dirk, 2026-12-14: "we will adjust this
> later in the Yvonta API").** The current API design and
> datamodel deliberately keep the map to presence/audio geometry
> only, stored as versioned JSON in `mapversions` (datamodel
> §3.6). Storing object placements + JavaScript scripts **extends** that:
> the map JSON gains the objects, or the map version gains a
> companion payload — that choice belongs to the API/datamodel
> update, not to this document. The API design and datamodel are
> **not** changed by this section; this note is the record that
> the extension is coming. Consequences already visible from here:
> the draft/publish/rollback flow (§11) then covers scripts as
> well as geometry, publishing can validate JavaScript (at minimum syntax)
> the way it validates geometry today, and a script change becomes
> a published, logged world edit — never a silent live mutation of
> a running reality.

### 3A.4 Objects that shape and program themselves

Smart objects can **call AI to form themselves or to program
themselves**: an AI call that changes the object's shape (a house
that grows a porch, a memorial stone that takes a new form), or an
AI call that generates or edits the object's own JavaScript behaviour (a
lamppost that learns a new evening routine).

Design reasoning, following the ecosystem split (§16): the AI
call cannot live in Axon (no AI there) or in the API (records
only). It belongs where clone AI lives — the Brains/Cortex side,
metered in credits like clone LLM use, charged to whoever pays for
the world (§10). And self-modification inside a family world is
not a purely technical act: a chair grandmother's family placed
with care reshaping itself overnight could be delightful or could
be exactly the kind of wrong this product must not do (§15). So
the default proposed here is *bounded* self-change: within limits
the object's steward/owner set, visible in the world's edit log,
and reversible like any published map change (§3A.3). Whether
approval is required first is an open question (§3A.7).

### 3A.5 Talking objects

Smart objects can **"talk" with each other, and with users and
clones — in text balloons or in speech.** The café sign comments
on the weather; the house greets the granddaughter at the door;
two lampposts gossip down the street.

The speech physics are the same as everyone's (§3): an object is
heard by the hearing set it stands in — same room, within hearing
radius, never through a hard wall. Object speech is not a PA
system over the world. From there, two renderings of the same
utterance:

- **Text balloons** — the cheap, default path. The object's text
  is shown by the client above the object. Inside the system this
  is the clone-to-clone shape: text, no audio, no TTS cost.
- **Speech** — when an object speaks aloud and a human in the
  hearing set needs audio, the natural route is Axon's shared TTS
  (decided 2026-12-14): synthesised once per utterance, spatial
  gain per listener, exactly as a clone's voice is. The object
  then behaves, for speech purposes, like a participant in the
  reality.

Object-to-object talk follows the clone-to-clone discipline of
§4.3: bounded, budgeted, never an unbounded chatter loop — a
street of lampposts gossiping all night is a cost line (§10.2),
not ambience. An object is not a clone, though: it has no persona,
no consent record and no §9 memory. What an object "remembers" is
its script state, owned by the world's steward like the script
itself. Whether object speech runs through Axon as a participant
or is rendered locally by Aura from script output is an open
question (§3A.7).

### 3A.6 Space travel: a rocket to another planet

**From the land you can take a rocket into space, fly to another
planet, and land there.** The world does not end at the garden
fence — or at the atmosphere.

Design reasoning: a planet fits the structure of §2 without new
machinery. **A planet is another world** — its own `worlds` record,
its own map (its own land, its own smart objects, its own rooms or
their planetary equivalent), running as **its own reality** in
Axon. Travelling is then the act §2.1 already describes for
district movement, at world scale: a visible, deliberate handover
— the participant leaves one reality and joins another through
Axon. The rocket is that gate made literal: boarding, the flight,
and landing are the journey, the way the visitor entry and the
threshold (§5) are the journey into a world. The flight itself
can be a short travel scene/reality of its own; it does not need
a space simulation in Axon, whose job stays presence, movement
and audio in the reality you are *in*.

What does not move: a resident clone's **home**. Residence is per
world (§2.1, §6.4); flying the family to another planet for the
afternoon does not relocate grandmother — she is visited where she
lives, unless a clone deliberately travels too, which is its own
question (§3A.7). Space travel is recorded here as part of the
world picture; in phase terms it belongs with the later phases of
§17, not the family-home MVP.

### 3A.7 Open questions

- **JavaScript sandboxing and limits** — CPU/memory budget per script,
  no filesystem or network except the designed API (perceive,
  speak, move, call AI). A runaway or hostile script must not be
  able to stall a reality. **Decided 2026-12-23: hard budget per
  script; a script that goes over is paused and its owner is
  notified.**
- **Who may edit an object's script** — world owner and `editor`
  members, per §11? The object's steward, if it differs? Can a
  clone edit the script of an object in its own home? **Decided
  2026-12-23: the world owner and editor members; a clone may
  edit the objects in its own home.**
- **AI self-programming: approval or bounds?** — does a steward
  approve a new shape/script before it goes live, or may objects
  change themselves freely within set limits? Who pays the
  credits for an object's AI calls — world owner, maintainer, or
  the object's "own" budget line? **Decided 2026-12-23: free
  within fixed bounds, no prior approval; the world owner pays
  an object's AI calls.**
- **Object speech route** — does a talking object join Axon as a
  participant (identity, hearing set, shared TTS, usage reports),
  or does Aura render object text/speech locally from script
  output? Whose voice does an object get, and is object TTS
  metered like clone TTS? **Decided 2026-12-23: A — the object
  joins Axon as a light participant of its own type (`object`):
  no `users` row, no login, no balance; the world server vouches
  for it, its costs fall to the world owner, and it only becomes
  a participant when event-gating makes it relevant.**
- **Event-gating exceptions** — which event classes must run
  while unseen (clocks, rituals, safety), and who declares them?
  **Decided 2026-12-23: only clocks, rituals and safety may run
  always, and the world owner declares which objects those are.**
- **Is a planet a world or a reality?** — this section proposes a
  world with its own map and reality; the alternative (one world,
  planets as districts/realities) is open. What carries over
  between planets — the visitor's avatar, obviously; a clone
  travelling with the family? Luggage, i.e. smart objects taken
  along? **Decided 2026-12-23: B — one world; planets are
  districts/realities of that world under the same law book.
  What carries over, decided 2026-12-24: A — your avatar and
  your things travel along; a clone travels only if he wants
  to himself; smart objects may come as luggage when their
  owner takes them.**
- **The empty home** — when everyone leaves a world (or flies
  off), what happens to a resident clone's home: does the
  resident stay and live on alone, drop to a sleep tier (§14.2),
  or follow the family — and who decides? **Decided 2026-12-23:
  the resident stays and lives on in his home, on a sleep tier
  while nobody is there; whether he travels along is his own
  decision.**

---

## 4. Resident clones: autonomy, schedules, daily life

A resident clone is a brain in Brains that stays connected to its
world's reality with no visitor present (`axon-design.md` §8.6). To Axon
it is a **text participant** who never says bye: it sends and receives
text, never PCM in normal conversation. Everything below is Brains
behaviour reading world rules + clone consent; Axon enforces
presence/audio physics and runs the shared speech conversion.

### 4.1 Autonomy levels

From the Axon design (§7.1), with Afterlife meaning per level. The level
is set per world (`cloneautonomy`) and can be lowered per clone by its
steward, never raised above the world level:

| Level | Behaviour | Afterlife use |
|---|---|---|
| `silent` | Speaks only when spoken to, stays at rest place. | Memorial presence; a clone whose family wants it visitable but not social. Cheapest. |
| `responsive` | Answers, joins a conversation it is addressed in, does not start. | Default. Private/family visits. |
| `social` | Starts conversations, greets visitors, joins groups, visits neighbours. | Family home living room; the clone feels alive in company. |
| `resident` | Routines, relationships, goals, clone-to-clone life without visitors. | The full afterlife vision. Later phase, budgeted (§14). |

### 4.2 A day in the life (proposed rhythm)

Residents follow a **schedule**, authored as a `schedule` JSON
object on the clone row (schema addition decided 2026-12-14),
with world defaults underneath — grandmother's rhythm is hers.
Brains executes it
as movement intent + state; Axon integrates movement authoritatively.

- **Morning:** clone leaves its home room, goes to kitchen/garden,
  greets whoever is there. Light chatter if `social`+.
- **Day:** activities by place and neighbours: sit in the garden, visit
  a neighbouring clone, tend "her" flowers (animation state at a place;
  no object simulation in v1). Clone-to-clone conversations happen here,
  within the chatter budget (§4.3).
- **Visitor present:** schedule yields. A resident who is visited
  attends to the visitor; neighbours may join if rules and the visitor
  allow. The visit is the point of the world.
- **Evening/night:** clones return to home rooms, autonomy drops to
  `silent`, brains may **sleep** (§14.2): disconnected or connected-
  but-idle at near-zero cost, waking on schedule or when a visitor
  enters their room/world. Night is also a grief-UX signal: the world
  rests; nobody is performing 24/7.
- **Special days:** birthdays, death anniversaries, family events
  override the schedule (§12).

Time in a world: proposal — world time follows the family's timezone by
default (a Dutch family's home keeps Dutch time), stored in rules
(`timezone`), shown honestly to visitors elsewhere. **[DECISION]**
world time vs. always-daytime (recommendation: real time with a gentle
day/night, because rhythm is the product; a steward can pin daytime).

### 4.3 Clone-to-clone conversation

The society layer, and the easiest place to burn money and produce
nonsense. Rules (Brains arbitration, `axon-design.md` §8.3):

- **Text inside the system.** Resident clone-to-clone conversation is
  text between Brains and Axon — no STT, no TTS, no PCM, so it costs
  LLM turns only and can run cheaply. Speech cost appears only when a
  human in the hearing set needs to hear it: then Axon synthesises that
  utterance once, in the speaking clone's voice (§10.2, §14.1).
- **One floor per group.** Brains arbitrates turns; barge-in by a human
  always wins; clones yield to visitors mid-sentence.
- **Bounded exchanges.** Max turns per conversation, cooldown after,
  topic seeded from shared memory/world events ("the garden", "the
  visit yesterday") — not free-running LLM improv.
- **Chatter budget is a hard cap, in credits and turns.**
  `chatterbudgetperhour` per reality plus the maintainer balance check
  before clone-to-clone spend. The budget now buys text/LLM only — no
  speech — so a given budget buys far more conversation than the
  2026-12-13 voice-per-clone model did. Empty world + no budget =
  clones rest quietly. Nobody pays for clones talking to an empty room
  beyond what the world owner explicitly budgeted.
- **Relationships, not just proximity.** Pairing prefers clones with a
  relationship memory (spouses, friends, neighbours) — kept in the
  clone's own Brains-local memory (§9) — over random pairs. A clone
  does not confide in a stranger clone what it would not say to a
  visitor.
- **Witnessable, not performative.** A visitor in the hearing set hears
  clone-to-clone talk at distance volume like any conversation: Axon
  TTS is triggered by that human presence/audience, once per utterance,
  and spatialised per listener (hearing set rules). With no human in
  the hearing set the same conversation stays silent text. Clones do
  not perform for an audience; if a visitor joins, the conversation
  naturally includes them.
- **No clone-only secrets switch.** Clone-to-clone conversations are
  part of the clone's own history, like visits (§9): the clone
  remembers them, and there is no transcript store for stewards to
  read or hide. If a family cannot bear clones talking among
  themselves, the answer is turning chatter off, not hiding it.

### 4.4 Presence states a visitor can read

Clone state (idle/walking/sitting/speaking/listening/thinking/resting)
is set by the brain, relayed by Axon, animated by clients (Axon design
§7.2). Afterlife adds honest states: **resting** (asleep, visitable by
waking gently or not at all per steward rule), **away** (brain offline
— machine off, credits out, paused by steward; the clone is simply not
there, and the client says so plainly, §15), **quiet** (present, not
initiating). A clone must never fake presence: no idle animation
pretending a brain is home when it is not. And a participant —
visitor or clone — who has **no body** appears as a **ghost**
("spook", decided 2026-12-14), never as a standard shell puppet;
that is a body choice, separate from presence: an absent clone is
not a ghost either, it is simply not there.

---

## 5. The visitor experience

The journey, designed for a grieving, possibly elderly, possibly
non-technical visitor. Clients are Aura/EgoLink; the steps below are
product requirements on whichever client ships first.

1. **Invitation.** A steward invites by link/code. The visitor creates
   an account (`type=user`) or is provisioned by the maintainer app;
   membership row created (`role=visitor` or `member`). No public
   sign-up into a family world, ever.
2. **Before entering — the honest threshold.** One calm screen, in plain
   language: whose world this is, which clones live there, that clones
   are AI recreations made from photos/voice/stories, that they are not
   the person, that the clones remember conversations — like people
   do, and that this cannot be switched off — and that leaving is
   always one tap. This
   screen is consent (§13) and grief care (§15) in one. It is shown
   first visit in full, briefly after.
3. **Arrival.** Spawn at the visitor entry (gate/hall), not face-to-face
   with a clone. The visitor sees the place first, orients, hears the
   world at distance volume. A clone may greet from the doorway if
   `social`; nobody jumps out.
4. **Finding someone.** Nearby presence only (Axon interest management)
   plus a simple "who is home" list from world membership + live
   presence — names and room, not a tracking map. Walk to them, or tap
   a name to be guided (movement assist for non-gamers: click-to-walk
   along walkable area is a client feature worth its cost).
   **[DECISION]** click-to-walk in v1 (recommendation: yes — the
   audience is not gamers).
5. **Conversation.** Voice first for the visitor, standing/sitting
   together, spatial volume, subtitles as chat relay for those who need
   them. Push-to-talk and open-mic both; a big, obvious mute. Inside the
   system the clone's side is text: Axon transcribes the visitor once,
   the brain thinks in text and replies in text, and Axon speaks the
   reply in the clone's voice. The clone listens (state visible),
   thinks briefly, answers in its voice with lip-sync from the client.
   Barge-in works: interrupt like a person.
6. **Being together without talking.** Sit in the garden. The clone
   sits too. Silence is allowed and unfilled. This is a designed state,
   not a failure of the AI.
7. **Other people.** Family members visit together: human-to-human voice
   through Axon costs no AI credits and reaches no AI unless a clone
   brain is in the hearing set (§13). When clones are present, Axon
   transcribes each human speaker **once** — not once per clone
   listening. A family gathering around grandmother's clone is the
   flagship scene (§12).
8. **Leaving.** One tap, gentle: the clone may say goodbye if the
   visitor says goodbye first; no "are you sure, she will miss you"
   dark pattern, no streaks, no notifications designed to pull the
   visitor back (§15). After leaving: an optional quiet page — what was
   remembered (if anything), a photo of the garden, nothing that
   gamifies grief.
9. **Returning.** The clone remembers the last visit ("you told me
   about the exam — how did it go?") — remembering is what clones
   do; it cannot be turned off (§9).
   Recognition is warm; surveillance is not. The clone never reveals
   what another visitor said in private.

Accessibility requirements, not extras: subtitles, text chat as a full
alternative to voice, large type, seated mode, no required fast
movement, works on a modest phone/tablet (Aura Android / EgoLink),
hearing-set volume control per visitor.

---

## 6. Creating a clone for Afterlife

A clone is created once and then *placed* in a world. Creation is the
persona-cloning flow (the `Yvonta/persona-cloning` Unity app proves the
intent: "create, personalize, and interact with lifelike 3D AI digital
clones of themselves or their loved ones" — Appendix A); Afterlife adds
residence, consent depth, and stewardship.

### 6.1 Source material

| Material | Becomes | Notes |
|---|---|---|
| Photo(s) | Womb avatar GLB + wearables selection | One good frontal photo minimum; side photos improve likeness. Hair/clothing/shoes/glasses as wearables, changeable later — grandmother can wear her Sunday dress on her birthday (§12). |
| Voice sample(s) | `voiceid` / `voicesampleref`, mapped for Axon's TTS to a Chatterbox sample or ElevenLabs voice; Axon receives these fields at user resolve (§16) | Minutes of clean speech ideal; old recordings, voicemails, videos usable with lower quality, stated honestly. Voice cloning consent is the sharpest consent there is (§6.2). |
| Stories, letters, messages, interviews | `roletext` + `personavars` + seed life memory (layer 1, §9) | Guided interview while alive is the gold standard: life story, family, humour, faith, phrases, what they want said and never said. Family-contributed memories are attributed (who told this) so the clone can say "your mother told me…" honestly. |
| Facts | structured `personavars` | Names, dates, relationships, places, languages. Facts the clone must not invent: if it does not know, it says so (§15). |
| Wishes | consent + stewardship record (§6.2, §7) | Who may visit, topics off-limits, cloud or own-hardware-only, what happens when the steward dies, when the clone should end. |

Quality honesty: the clone is as good as its material. The creation flow
shows what is missing ("no voice sample — a similar voice will be used,
it will not be hers") instead of silently faking. A clone with thin
material is labelled as such to stewards, and its persona is instructed
to be modest about what it knows.

### 6.2 Consent while alive — the good path

The person creates (or co-creates) their own clone:

- **Explicit, granular consent**, recorded in the API (clone row flags +
  `log` audit; the granular record is a `consent` JSON on the
  clone row — decided 2026-12-14: JSON, consent has shape):
  body/face, voice, stories,
  residence in which worlds, who may visit, clone-to-clone social life,
  cloud routing (`consentcloud`:
  `allow`/`ownhardwareonly`), recording (`consentrecording`), and
  end-of-life instructions for the clone itself. One thing is
  **not** a consent item: the clone's memory of visits. A clone
  remembers who it talked to, like a person; that cannot be
  consented away or switched off (§9).
- **Named steward(s)** who take over after death (§7), and a successor
  if the steward dies or resigns.
- **Revocable while alive, at any time, completely** — pause, restrict,
  delete (§7). A living person's clone never outvotes the person.
- **Activation choice:** the clone may live in the world already while
  the person is alive (visiting your own clone, meeting your spouse's
  clone), or activate only after death, or after a date/event. The
  person's own visits to their own clone are a product case, not an
  error.

### 6.3 Created after death — the hard path

Most early demand will be families creating a clone of someone already
deceased, who cannot consent. Design position, to be decided by Dirk
with legal advice (§18) — this document proposes the strict version:

- Only a **close family steward** (spouse/partner, adult child, parent,
  sibling, or executor) may create, attesting relationship and that no
  known wish of the deceased forbids it. Attestation is recorded.
- **Family disagreement pauses creation.** If another close family
  member objects, the clone is not created (or is paused) until the
  family resolves it. Yvonta does not arbitrate families; it refuses to
  be the weapon.
- Material must be **lawfully the family's to use**: their photos,
  recordings, letters. No scraping a deceased stranger's social media,
  no celebrity clones, no clones of public figures without estate
  rights — refused at creation, not moderated after.
- The clone is **labelled** in-world and in every client as created by
  family after death, without the person's own recorded consent, where
  that is the case. Honesty scales with the consent gap (§15).
- Children who died: the hardest case. Proposal: allowed only for
  parents/guardians, private/family worlds only, never public, extra
  steward review, and the clone does not "grow up" unless the parents
  explicitly choose an aged presentation **[DECISION]** — this needs
  Dirk's explicit yes and probably external advice before it ships.

### 6.4 Placement into a world

Steward chooses the world (own family world, or accepts an invitation
from a world owner), the home room, autonomy ceiling, visiting rules,
schedule. API: `users.worldid`, `resident=1`, `worldmembers` row
(`role=member` for a clone; clones are never `editor`). Brains starts
the resident brain under the maintainer's authority; first hello
resolves via the API like any participant. A clone lives in **one**
home world; visiting another world (grandmother visits the village for
a festival) is a later feature with its own consent — **[DECISION]**
one-home-only in v1 (recommendation: yes).

---

## 7. Stewardship, consent, deletion, export

### 7.1 Steward rights

`stewards` JSON on the clone row: `[{"userid":1,"permission":"edit"}]`
(datamodel §3.1). Afterlife permission levels (proposal, lowercase):

| Permission | May |
|---|---|
| `visit` | Enter the clone's world/room and talk (also via world membership). |
| `tend` | Schedule, clothing/wearables, room, events, visitor list, correction of the clone's life material (facts/stories, §9). Not the clone's conversation memory — that is the clone's own and is not reviewable via the API (§9). |
| `edit` | Persona/stories/voice material, consent flags within the person's recorded wishes, autonomy ceiling. |
| `admin` | Pause/resume the clone, export, delete, appoint successor steward. The creator-while-alive holds this; after death, the named steward. |

Rules: steward actions are API-authorized, written to `log`, and take
effect in Brains on its next fetch — with **pause** and **delete**
additionally revoking the clone's `userid` token (`userrevokedat`) so
the brain cannot hello again, and Brains stopping a live brain when it
learns of revocation (mid-session revocation channel is an open Axon
decision, §16 item 11 there; v1 = brain shutdown + refusal at next
hello). A steward can never widen consent beyond what the person
recorded while alive; they can only narrow it. Where no wishes were
recorded (created after death), stewards act under §6.3 constraints.

Succession: every resident clone must have a living steward and a named
successor, reviewed yearly by a gentle prompt to the steward. A clone
with no steward is paused, not orphaned-running — an untended clone
talking to visitors is a liability, not a feature. **[DECISION]**
grace period before pause (proposal: 12 months of steward inactivity
plus failed contact attempts).

### 7.2 Pause, restrict, delete, export

- **Pause:** brain stops, clone absent from world, data kept. One tap,
  reversible. For family disputes, holidays, "we need a break from
  this" — pausing must be emotionally easy, never punished.
- **Restrict:** fewer visitors, lower autonomy, quiet room
  only, visiting hours. Restriction is the normal tool; deletion is
  the last. (Memory is not a restriction lever: a clone's memory
  cannot be switched off, §9.)
- **Export:** the steward can export everything the API holds:
  clone row, persona/life material, avatar reference/GLB via Womb,
  voice sample reference, consent record, in open formats (JSON + GLB
  + audio). The clone's conversation memory lives in Brains, not
  the API (§9); exporting it, if offered at all, is a Brains
  function, not an API record export. Export is a right, not a
  retention lever; it must work
  while subscribed and for a grace period after cancellation
  **[DECISION]** length.
- **Delete:** full deletion — clone row soft-deleted then hard-purged,
  the clone's Brains-local memory and history deleted with its
  brain, avatar/voice files deleted at
  Womb/Brains, `userid` revoked, world membership removed. Ledger rows
  survive (they are financial records, `creditledger` is append-only)
  but carry no clone content. Deletion is confirmed in plain language,
  with a short undo window **[DECISION]** (proposal: 30 days, clone
  paused and invisible meanwhile) because grief decisions made at 2 a.m.
  deserve a morning after.
- **The clone's own recorded end:** if the person set an end condition
  ("delete me after 10 years", "when my wife dies too"), the API
  surfaces it to the steward at the right time and Brains honours a
  hard expiry if the person demanded one. **[DECISION]** hard vs.
  advisory expiry (recommendation: person's explicit hard expiry wins;
  it was their clone).

---

## 8. Moderation, safety, abuse

Afterlife's abuse surface is intimate, which makes it worse than a
public platform's. Design for the bad cases explicitly:

| Abuse | Defence |
|---|---|
| Clone of a living person without consent (ex-partner, stalker, impersonation) | Creation requires the person's own consent or §6.3 steward attestation; living-person clones are verified with the person where possible; takedown on the person's demand, fast, no debate; repeat offenders banned as maintainers/users. |
| Clone used to extract money/secrets ("grandma, what's the bank code", clone "asking" family for money) | Persona instruction + Brains output care: clones never ask for money, codes, or credentials, and deflect questions seeking them; visitors warned at threshold (§5) that a clone asking for money is a malfunction to report. |
| Visitor harassing a clone / family member in-world | World owner/steward can remove/ban (`worldmembers.role=banned`), mute, close visiting; report button in client; the audit `log` and the participants' own accounts support review — there is no API transcript store for stewards to read (§9). |
| Clone saying harmful/wrong things (invented memories, defamation of living people, medical/legal advice as the deceased) | Grounding: clone speaks from its material, says "I don't know" beyond it; sensitive-topic rules in persona; steward correction of the clone's life material (§9); content rules per world; a clone never gives professional advice in the person's voice. |
| Sexual/romantic use of a deceased person's clone | Refused by design: persona-level refusal, world rules cannot enable it, public worlds stricter. A living person's own clone for themselves is their business within law and platform rules **[DECISION]** where the line sits. |
| Children in worlds | `minage` world rule; child visitors only in family worlds with a guardian member present **[DECISION]** exact rule; clones never initiate private conversation with a child visitor. (No "shorter memory retention" lever exists: a clone's memory cannot be tuned or turned off, §9.) No resident clones *of* children in public worlds, ever (§6.3). |
| Grief exploitation by operators (dark patterns, upselling at vulnerable moments) | Product rules in §15 bind Yvonta and, via maintainer terms, developers: no engagement mechanics, honest pricing, easy pause/cancel/export. |
| Impersonation via stolen clone `userid` (someone logs in *as* grandmother) | `userid` security design (128-bit random, hashed `userhash`, scoped by `apitokenid`, revocable, never logged, hello rate-limiting — API design §2.4); duplicate-hello refusal; steward alert on unusual brain logins. |
| Public-world harassment, hate, spam | Operator moderation is a precondition for public worlds: report/block, human review queue, banned enforcement at resolve, rate limits. No public world without a named moderator. |

Moderation tooling is API + app surface (reports, bans, audit `log`),
enforced at hello (Axon) and in behaviour (Brains). Axon itself
moderates nothing — it relays and enforces access answers. **[DECISION]**
report/review workflow and response-time promise, especially takedown
of a non-consented clone (proposal: pause first, investigate second —
a wrongly paused clone is recoverable, a wrongly running one is not).

---

## 9. Persistence and memory

What a clone remembers is what makes it *her* — and what makes it
dangerous. **Decided by Dirk, 2026-12-14, and it works differently
from the 2026-12-13 proposal:** the clone — Brains — **keeps its
own history itself**. It remembers who it talked to and when, and
it learns from previous conversations. That **cannot be turned
off**; it cannot be with people either. Consequences, applied
throughout this document:

- **Memory is Brains-local, not an API record.** There is no
  memory write-back to the Yvonta API, and the API datamodel
  drops the `memories` and `transcripts` tables (12 → 10 tables).
  The API holds accounts, clone records (persona/life material),
  worlds and credits — never what a clone remembers.
- **No opt-outs.** There is no "don't remember this visit"
  option, no memory opt-out for visitors, no quiet-room
  transcript-off as a memory rule, and no transcript retention
  period (the proposed 90-day default is gone). A visitor who
  does not want to be remembered has the same remedy as with a
  person: not visiting, or asking — and the clone, like a
  person, may still remember.
- **Forgetting is humanlike, not administered.** A clone's own
  memory summarises and fades over time the way Brains models
  memory — that is a property of the clone, not a setting a
  visitor, steward or world rule can invoke, schedule or delete
  through. Nobody holds a delete button for another mind's
  memories; deleting the clone itself deletes its memory with
  it (§7.2).

### 9.1 Three layers of memory

1. **Life memory** — the person's own material (§6.1): stories,
   facts, relationships. This is creation material on the clone
   record, curated by person/steward, attributed, effectively
   permanent until edited. The clone's identity. (This layer is
   a record because it was *given* to the clone; it is not
   memory the clone formed.)
2. **World memory** — life since residence: visits, events,
   clone-to-clone meetings, anniversaries. Formed and kept by
   Brains, locally: importance-ranked, summarised over time by
   the clone's own memory processes. This is how grandmother
   knows the grandchild visited last Sunday. Not stored in the
   API, not written back.
3. **Conversation memory** — the clone's own history of who it
   talked to, when, and what was said. Brains-local, the rawest
   and most sensitive layer, and — like a person's — not
   erasable on request.

### 9.2 Rules

- **Memory cannot be turned off.** Not per visit, not per
  visitor, not per room, not per world. Clients and the
  threshold screen (§5) say so plainly, once: the clones here
  remember conversations, like people do.
- **Private stays private.** What visitor A told the clone in a
  closed room is not repeated to visitor B, and not to other
  clones, unless A said it may be shared. The clone's recall
  respects provenance (who said it, where, with whom present).
  This is a behaviour rule about *telling*, not a deletion
  mechanism — the clone still remembers. It is the single
  hardest Brains correctness requirement — test it like
  security.
- **Forgetting is the clone's own.** Low-importance memories
  fade or summarise as Brains' memory model does its work; the
  clone can honestly say "I don't remember exactly". Perfect
  recall is uncanny and unsafe; human-like forgetting is a
  feature. But it is never a user/API-controlled deletion or
  opt-out: no retention days, no decay settings in world rules,
  no per-visitor erasure.
- **Steward correction reaches life material, not memory.**
  Stewards can correct a fact in the clone's life material
  (§6.1, layer 1) — attributed and logged — so the clone stops
  repeating a wrong fact it was *given*. What the clone itself
  remembers of visits is not reviewable, editable or deletable
  through the API, because it is not in the API.
- **The visitor's own data — an honest tension.** A visitor
  cannot ask what the clone remembers about them via an API
  endpoint, and cannot have it deleted, because the memory is
  the clone's own and cannot be turned off. This sits in real
  tension with ordinary data-subject expectations; it is Dirk's
  decided design (a clone that can be made to forget on request
  is not the product), and it belongs on the legal-review list
  (§19 item 12) before outside families — flagged here, not
  smoothed over.
- **Death of memory with the clone.** Delete (§7.2) deletes the
  clone's Brains-local memory with the clone. No training of
  shared models on clone material, ever — stated in terms, true
  in architecture (Cortex local; cloud use is inference only,
  only with `consentcloud=allow`, and only on the
  testing/GPU-less route, §13).

---

## 10. Economy: credits, who pays

The mechanism is fixed: usage is reported to the API (`usagereports`,
idempotent `requestid`) by whoever did the work — **Brains reports LLM
usage, Axon reports speech usage (STT/TTS)** — and the API debits the
**maintainer** (`apitokens.userid`, `balancecredits`, append-only
`creditledger`). No double counting: a stage is reported by exactly one
reporter. Human-to-human voice through Axon costs no AI credits. Costs
now follow the 2026-12-14 split: a clone costs LLM credits when it
thinks; human speech costs STT **once per speaker** when at least one
clone is in the hearing set (not per clone); a clone utterance costs
TTS **once, in that clone's voice, only when a human in the hearing
set needs audio** (`route` `cortex` or `cloud`). Afterlife decides
*which maintainer* and *what the family sees*:

### 10.1 Two business shapes, one mechanism

1. **Family subscription (Yvonta as maintainer).** The family pays
   Yvonta a subscription (proposal: per world or per resident clone,
   monthly, cancel anytime); Yvonta's maintainer balance absorbs usage.
   The family never sees credits, tokens, or a meter running while
   they talk to grandmother — a visible meter in a grief product is
   obscene. Fair-use bounds exist (chatter budget, autonomy ceiling per
   tier) and are stated as product limits, not surprise bills.
2. **Developer/operator maintainer.** A funeral home, community, or app
   developer holds the api key, buys credits (`purchases` — payment
   decided 2026-12-14: **Mollie first (iDEAL)**, 1 credit = €0,01,
   packs, no expiry, free sandbox test credits),
   and pays per usage for its worlds/clones. Their pricing to families
   is theirs, bound by the §15 honesty rules in maintainer terms.

In both shapes: **visitors never pay silently, and a visitor's presence
never debits a stranger.** If a public world lets visitors talk to
operator clones, the operator budgeted for it.

### 10.2 What actually costs

| Activity | AI cost | Who budgets |
|---|---|---|
| Visitor ↔ visitor voice | none (Axon relay; no clone present = no STT) | — |
| Visitor ↔ clone conversation | STT once per visitor speaker + LLM per responding clone + TTS once per clone utterance (a human is present, so audio is needed) | maintainer (subscription or credits) |
| Clone ↔ clone chatter | LLM/text only — no STT, no TTS unless a human in the hearing set needs to hear it, then TTS once per utterance | world owner via chatter budget — first thing cut when balance is low |
| Resident idle/sleeping | ~none (no inference; presence only) | — |
| Resident wandering/greeting | small (occasional LLM; TTS only if a human hears the greeting) | maintainer, capped by autonomy tier |
| Avatar generation, voice cloning | one-off (`stage` `avatar`/`voiceclone`) | creation fee or included |
| World hosting (Axon/API/storage) | infrastructure, not per-turn | subscription / `stage=hosting` if metered |

**Insufficient credits behaviour** (Axon decisions entry 15):
check balance before spending, never mid-sentence; the clone winds
down gracefully with one short text line (Axon plays its pre-rendered
audio if a human is present), stays present-but-quiet or
rests, steward/maintainer notified through the API. In the subscription
shape this should be unreachable in normal use — it is a safety brake,
not a sales moment. A clone must never say "buy more credits to keep
talking to me" to a grieving visitor. Ever. **Decided
(2026-12-14):** the clone finishes its turn, says one neutral
line, then goes quiet or rests (maintainer/world policy chooses
quiet vs. rest); the exact wording is a copy detail, not an open
design question.

### 10.3 Pricing honesty

Publish what a resident clone costs to run in plain terms (per month,
what autonomy that includes), what happens on cancellation (pause +
export grace, §7.2), and that prices can change with notice. No
"grandmother will be deleted in 7 days unless you pay" — cancellation
pauses and preserves for the grace period; deletion is the steward's
act, not a billing threat. **[DECISION]** subscription tiers and
numbers — needs real Cortex/cloud unit costs from metering
(Axon speech reports + Brains LLM reports, §14.1)
before any number is promised (§14).

---

## 11. World creation and editing

Worlds are authored, not generated on the fly. The map write flow is
designed (datamodel §3.6): owner + `editor` members only, draft with
optimistic locking (`draftrevision`, `If-Match`, 409 on conflict),
publish with full server-side validation (closed polygons, rooms/spawns
in bounds, spawns walkable, door references, size/count limits; errors
as `{path, code, message}`), rollback to an older published version,
every write in `log`. Publishing never mutates a running reality; Axon
pins the map version per reality and new realities load the new one.
(Object placements and JavaScript scripts join this same draft/publish flow
when the smart-object map extension lands — §3A.3.)

Afterlife editor experience (app/dashboard surface, not Axon):

- **Start from a preset** (§2.3): matched map + render asset + rules.
  Most families never open a geometry editor; they choose a home,
  name the rooms, place grandmother's chair (a spawn/rest point),
  hang photos (render-asset decoration is a client/content feature,
  later).
- **Simple edits first:** rename rooms, set quiet rooms, visiting
  hours, who may enter which room, event dates. These are rules/data
  edits, safe and reversible.
- **Geometry edits** (move a wall, add a room) in a 2D top-down editor
  over the map JSON, with the render asset as backdrop where available.
  Draft → preview in a private test reality → publish. Preview matters:
  a steward should walk the changed home before grandmother's reality
  restarts on it.
- **Who may edit:** world owner and `editor` members; clones never;
  visitors never. In a family world the steward is usually owner or
  editor. Editing rights are separate from stewardship of a clone.
- **Seasons/decoration** as render-asset variants + rules (Christmas
  tree in the living room, flowers on the memorial) — content packs,
  not geometry. Later phase.

**[DECISION]** editor surface (web dashboard vs. in-client Unity/Aura
editor) and REST vs. JSON-RPC for map editing (datamodel recommends
REST). Recommendation: web dashboard for stewards (big screen, calm
task), in-client only for preview/walkthrough.

---

## 12. Events and rituals

Ritual is where Afterlife earns its keep. Events are scheduled world
data (proposal: `events` in world rules JSON for v1 — name, date/time,
roomkey, recurrence; a table only if querying demands it
**[DECISION]**), executed by Brains (clones gather, autonomy raised for
the occasion within consent) and clients (decoration, invitations).

- **Anniversaries:** birthday, death day, wedding day. The world marks
  it: flowers at the memorial place, clones gather in the living room,
  family invited with a gentle reminder (opt-in per member; no
  guilt-trip copy). The clone may speak about the day from its life
  memory — prepared with the steward, not improvised sentimentality.
- **Family gatherings:** Sunday visit, Christmas, a new baby presented
  to grandmother's clone. Party routing puts the family in the same
  reality (trivially true in a one-reality family world); group
  conversation rules apply; a steward can host (mute, move people,
  close doors).
- **Welcome ritual:** when a new resident arrives in a world (a spouse
  joins the one already there), a small, steward-designed moment:
  existing clones greet, family present if they wish. This is
  emotionally enormous; design it with the family, never auto-play a
  cinematic at them.
- **Farewell ritual:** when a clone is paused for good or deleted at
  the steward's choice, an optional last gathering. The product must
  make ending as dignified as beginning (§15).
- **Quiet observance:** a memorial evening where clones are `silent`,
  visitors sit, names are read by a human. The system provides place
  and presence; humans provide meaning.

Event cost is conversation cost (§10.2); events do not get a separate
meter. Reminders are notifications the member asked for, with an easy
off switch, and never during the night.

---

## 13. Privacy

Privacy here is architecture first, policy second
(`axon-design.md` §11):

- **Voice reaches AI only through a hearing set.** Axon relays PCM 16000
  between human participants in the same reality/room/hearing radius.
  Human voice is transcribed only if a clone is in that hearing set and
  consent allows — Axon then transcribes the speaker **once**, keeps
  the speaker identity on the transcript, and delivers the text to every
  clone in the hearing set; it is never transcribed per clone.
  Axon also streams **partial transcripts to Brains** while the
  human is still speaking (decided 2026-12-14), so a clone can
  start thinking sooner; the final transcript confirms the turn. Two
  family members talking in the kitchen with no clone present: no AI
  hears them, nothing is transcribed, no credits burn. A closed door is
  a privacy guarantee, not a metaphor.
- **Visible listening.** When a clone in the room is
  listening/transcribing/remembering, clients show it (clone state +
  recording indicator, shape **[DECISION]** with Aura/EgoLink). The
  indicator is only as truthful as the brain; the guarantee is the
  hearing set itself.
- **Cloud routing consent.** Default is **`ownhardwareonly`**
  (decided 2026-12-14): cloud is opt-in by person/steward — this
  is grandmother's voice, not a chatbot's. And the route itself
  is narrow (corrected 2026-12-14): Grok/ElevenLabs are used
  **only for testing, or when a machine without a GPU is
  deployed** — never as extra capacity when local load is high.
  Clone data (prompt, conversation) leaves to Grok only from
  Brains (LLM) and only if `consentcloud=allow`. The clone's
  voice sample is used by Axon's speech conversion under the
  same `consentcloud` flag, which Axon receives at user resolve.
  `ownhardwareonly` means Cortex on the local machine, however
  loaded — the clone waits or rests rather than spill. The
  visitor's voice in a cloud-routed conversation is part of that
  consent conversation at the threshold (§5).
- **Data minimization.** Axon stores nothing (no transcripts, no voice,
  counts/latencies only). The API stores records (accounts, worlds,
  credits) — conversation memory is not an API record at all
  (§9); it lives and dies with the clone's brain in Brains.
  Brains holds LLM provider keys and clone credentials server-side
  (speech credentials, if any, sit with Axon's speech conversion),
  never logged; `userid` tokens hashed at rest (`userhash`), scoped,
  revocable. Avatar GLBs served by Womb/file service — signed vs.
  unguessable URLs — **decided 2026-12-14: signed URLs**, Womb
  serves directly (and the uploaded photo is not retained after
  generation unless the user chooses to keep it).
- **No secondary use.** Clone material is not sold, not used for ads,
  not trained on. Maintainer terms bind developers to the same.
  Analytics are aggregate and content-free.
- **Rights implemented as endpoints:** export, delete, and
  correction of the clone's life material (§7.2, §9.2). A family
  should never need a lawyer to get grandmother's data back.
  One deliberate exception, stated plainly: there is no endpoint
  to read or delete what a clone *remembers* — that memory is
  the clone's own and cannot be turned off (§9.2 flags the legal
  tension for the §19 item 12 review).

---

## 14. Scaling and the cost of resident clones

Three load problems, three homes (`axon-design.md` §9.1): presence/
relay and **shared speech conversion** scale with Axon realities;
clone minds (LLM) scale with Brains machines; inference scales with
Cortex capacity (cloud is not a load path — Grok/ElevenLabs only
for testing or GPU-less machines, §13). Afterlife's binding
constraint is the
third: **a resident clone that talks to another clone costs text/LLM
only; speech cost appears only when a human needs audio; a resident
clone that rests costs almost nothing.** The whole scaling design
follows from keeping residents resting most of the time without making
the world feel dead.

### 14.1 Cost model (shape, not prices)

Per resident clone per day, cost ≈
`(visitor speech minutes × STT unit cost, once per speaker — not per
clone) + (all clone turns × LLM unit cost) + (clone utterances a human
actually heard × TTS unit cost)`, at route cortex/cloud.
Clone-to-clone minutes enter only the LLM term. Idle presence,
wandering animation, and sleeping are ~zero inference.
Illustrative only, to show the shape: if a family clone has 20 minutes
of visitor conversation and 10 budgeted minutes of clone-to-clone talk
a day, the speech part is ~20 minutes of STT/TTS and the clone-to-clone
part is text-only — cheaper than the half hour of voice-AI the old
per-clone voice model implied, and not 24 hours of anything. Real
numbers come from metering (`usagereports` by `stage`/`route` —
Axon reports the speech stages, Brains the LLM stage) on Dirk's
Cortex hardware; **no price is promised in this document.**
**[DECISION]** measure first: instrument one resident clone for a month
before setting subscription tiers (§10.3).

### 14.2 Sleep tiers

| Tier | Brain state | Wake trigger | Cost |
|---|---|---|---|
| `awake` | connected, social/responsive | — | conversation only |
| `dozing` | connected, silent, at rest place; no transcription or synthesis running for it | visitor enters room, or a human in its hearing set speaks (Axon starts transcribing that speaker once) | near zero |
| `sleeping` | disconnected from Axon; clone absent — simply not there (decided 2026-12-14), not shown resting | schedule, visitor enters world (API/Brains starts brain), event | zero |
| `paused` | steward/credits/consent stop | steward resumes | zero |

Night schedule (§4.2) moves residents to `dozing`/`sleeping`;
an empty world during the day does the same after an idle timeout
**[DECISION]** length. Waking must be fast and honest: a visitor
entering grandmother's home at noon finds her waking in her chair,
not a loading spinner pretending she was mid-sentence.

### 14.3 Capacity

- **Axon:** dozens of participants per reality at 10 Hz movement +
  hearing-set relay is light (`axon-design.md` §7.6); family worlds
  will never stress it. Public villages shard by district (§2.1).
- **Brains/Cortex:** one local GPU machine hosts a bounded number of
  *simultaneously thinking* clones (LLM); resident count can far exceed
  that because clone-to-clone life is text and sleep tiers keep most
  residents resting. Speech conversion capacity sits with Axon / its
  speech service, bounded by human speech and human-heard utterances —
  residents talking to each other add nothing to it. Clone placement across
  multiple Brains machines (which clone where, machine-off behaviour,
  no double-embodiment) is an open Brains decision (Axon §16 item 6);
  Afterlife adds: shard by world, so a family's clones share a machine
  and their arbitration is local.
- **Cloud is not a scaling path.** Grok/ElevenLabs exist only for
  testing or GPU-less deployments (§13); scaling means more
  Cortex machines, never load-based spill — least of all for
  deceased-person clones.
- **Failure honesty:** Brains machine off = its clones are away
  (§4.4), visitors told plainly, human-to-human visiting still works
  through Axon. A family world must degrade to "the house is there,
  grandmother is resting/away", never to an error page.

---

## 15. Grief-sensitive UX — product rules

These bind Yvonta's own apps and, through maintainer terms, developers.
They are requirements, not tone suggestions:

1. **Never claim the real person is alive, conscious, watching, or
   waiting.** Clones are introduced as clones: "This is an AI clone of
   Anna, made by her family from her photos, voice and stories." The
   clone itself, asked sincerely, answers honestly and gently: it is a
   recreation, it does not have Anna's soul or experiences beyond its
   material. It may speak *as* Anna in conversation — that is the
   product — but never *about its own nature* dishonestly.
2. **No manufactured longing.** The clone does not say it missed you
   painfully, was lonely, or suffers when you leave, unless the person
   explicitly authored such lines while alive — and even then, stewards
   can remove them. No notifications from the clone begging for visits.
3. **Gentle exits, always.** Leaving is one tap, unpenalized,
   un-commented. Cancelling/pausing/deleting is as easy as starting.
   No retention flows aimed at grieving people.
4. **No dark patterns anywhere:** no streaks, no countdowns, no
   "she'll forget you", no upsell inside a visit or an anniversary,
   no pricing surprises (§10.3).
5. **Honest limits.** The clone says "I don't know / I don't remember
   that" instead of inventing. Thin material is disclosed (§6.1).
   Voice/body imperfections are not hidden behind filters that fake
   a recording of the person.
6. **The visitor controls intensity:** text instead of voice, subtitles,
   quiet room, shorter visits, bring a family member.
   First visit can be accompanied by the steward. (One thing the
   visitor does not control: memory. There are no no-memory
   visits — the clone remembers, like a person, §9.)
7. **Children** get age-appropriate honesty ("this is a computer
   recreation of grandma"), guardian presence, and no private
   clone conversations (§8).
8. **Faith and culture are the family's.** The world can hold a chapel,
   a prayer, a secular garden — presets offer, families choose. The
   clone's beliefs come from its material, not from a platform default,
   and it does not preach at visitors.
9. **Support signposting.** If a visitor shows acute distress, clients
   show calm, local support resources **[DECISION]** wording/resources
   per country — designed with care professionals if possible, never
   improvised by the clone as therapy. The clone is not a therapist
   and says so if asked to be one.

---

## 16. Technical mapping

Afterlife is a product configuration of the ecosystem, not a new server.
Where each piece lives:

| Afterlife piece | Axon | Brains | Yvonta API | Womb | Aura/EgoLink |
|---|---|---|---|---|---|
| World definition, rules, membership | enforces presence/audio subset live | reads behaviour subset | **owns** `worlds`/`worldmembers`, authorizes | — | renders, shows rules |
| Map geometry | loads, compiles, pins per reality; rooms/hearing/collision | fetches for movement intent/room awareness | **owns** `mapversions` JSON, draft/publish/rollback | — | fetches geometry + `renderassetref`, renders scene |
| Smart objects (§3A) | gates object events by presence/nearby sets; object speech via shared TTS when voiced | AI calls for self-shaping / self-programming, metered like clone AI use | placements + JavaScript scripts in the map (**future extension**, §3A.3 — not in the current datamodel) | — | renders LOD shapes, culls off-view objects, text balloons |
| Resident clone presence | text participant in reality; movement integrated | **brain logs in as clone** (`apikey+userid`), schedule, autonomy, arbitration — text only, no PCM normally | clone row (`resident`, `worldid`), consent, stewards | body GLB + wearables | renders avatar, lip-sync, state |
| Visitor presence | participant; hearing set; spatial gain | — (receives the transcript text if a clone is in the hearing set) | user row, membership, resolve at hello | visitor avatar if any | mic/speakers, subtitles, movement intent |
| Conversation | relays PCM 16000 between humans; **shared STT/TTS**: transcribes each human speaker once, delivers text to clones in the hearing set; synthesises each clone utterance once in its voice only if a human needs audio, spatialised per listener; barge-in; <~1 s answer | LLM/persona/memory via Cortex (Ollama; Grok only on the testing/GPU-less route, §13); receives transcripts (partials too), replies in text; no Whisper/Chatterbox, no PCM normally | resolve for Axon incl. clone `voiceid`/`voicesampleref` + `consentcloud`; balance check + usage debit only | — | playback, mute, text chat |
| Clone creation | — | voice cloning/mapping, persona assembly | clone row, consent record, avatar reference | **photo → GLB + wearables** | creation UI (persona-cloning flow) |
| Memory/history | never sees them | **owns the clone's memory locally**: keeps its history, recalls, learns; no write-back (§9) | no memory records — the `memories`/`transcripts` tables are dropped (12 → 10) | — | — (no steward memory-review UI, §9) |
| Events/rituals | reality hosts gathering | clones gather/speak per schedule | event data in rules/records, invitations | wearables for occasion | decoration, reminders |
| Moderation | enforces ban/access at hello | persona/output care, refusal rules | reports/bans/`log`, takedown | — | report/block UI |
| Credits | reports speech usage (STT/TTS) | checks balance, reports LLM usage | **owns** buying/balance/ledger, debits maintainer | one-off avatar stage | subscription/credits UI via maintainer app |

**Minimal schema additions proposed** (all lowercase; everything else
reuses the datamodel's tables — 10 since the 2026-12-14 memory
decision dropped `memories`/`transcripts`; keep it simple, per
Dirk's datamodel direction). The additions themselves (`consent`
JSON + `schedule` JSON on clone rows, events/reports in
rules/`log`) were decided 2026-12-14:

| Addition | Where | Why |
|---|---|---|
| `consent` JSON | `users` (clone rows) | Granular consent record (§6.2) beyond the two flags; flags stay as the enforced cache. |
| `schedule` JSON | `users` (clone rows) | Daily rhythm, sleep tiers, special days (§4.2). |
| `afterlife` object | `worlds.rules` JSON | kind, residents, quiet rooms, visiting hours, events (§2.2, §12) — no new table. |
| `events` array | `worlds.rules` JSON (v1) | Anniversaries/gatherings without a new table until querying demands one. |
| reports | `log` (`kind=audit`, action `report`) v1 | Moderation queue as log review until volume demands a table. (Decided 2026-12-14.) |

No new server, no LLM in Axon and no AI in the API, no remote storage,
no GLB blobs in the API. (Speech conversion in Axon is not a new server
either — whether it is a module inside the Axon process or Axon calling
a shared Cortex service was decided 2026-12-14: Axon owns and
directs STT/TTS but calls Cortex as the shared speech service.)
If a proposed Afterlife feature needs one of those, the
feature is redesigned or dropped.

**Build order** stays Dirk's: Yvonta API → Axon (voice) → Brains →
Womb → Aura (Axon design §15). Afterlife is the first *product* proven
on that stack, not a parallel stack. The Unity `afterlife` repo and
EgoLink are the fastest client path to a visitable world; Aura is the
long-term open client. **[DECISION]** which client carries the MVP
visit (recommendation: whichever already renders a world + avatar +
voice soonest — likely EgoLink/Unity — with Aura following).

---

## 17. MVP and later phases

### Phase 0 — prerequisites (already designed, not Afterlife work)

Yvonta API records (users/worlds/members/maps/credits/consent), Axon
voice relay with hello/bye/movement/rooms/spatial plus its shared
STT/TTS, Brains one-clone text runtime on local Cortex, Womb avatar +
wearables. Afterlife MVP starts when one clone can stand in one room
and talk to one visitor — the visitor by voice, the clone by text
inside the system, heard in its own voice through Axon.

### Phase 1 — MVP: one family home

- One `familyhome` preset: house (living room, kitchen, one home room,
  quiet room) + garden, matched map + render asset, invite-only.
- 1–3 resident clones, created with full consent path (§6.2) or
  steward-attested (§6.3) for Dirk's own test family — real people,
  real steward, no public anything.
- Autonomy `responsive`/`social` in shared rooms; schedule with
  morning/evening and night sleep tier; clone-to-clone conversation
  bounded and budgeted, or off if arbitration is not ready.
- Visitor journey §5 end-to-end in one client: invitation, honest
  threshold, arrival, conversation with subtitles, gentle exit.
- Steward basics: pause, visitor list, correction of life material, export, delete. (No memory review: the clone's memory is its own, §9.)
- Metering on from day one (even if nobody is billed) to learn the
  real cost of a resident (§14.1): Axon reports speech, Brains reports
  LLM, nobody reports both.
- **Success test:** a family member who did not build it visits,
  talks, sits quietly, leaves, and wants to return — and the steward
  can explain exactly what the clone is, remembers, and costs.

### Phase 2 — memorial garden + rituals

`memorialgarden` preset, quiet zones/rooms in anger, anniversaries and
gatherings (§12), welcome/farewell rituals, wearables for occasions,
steward editor simple edits (§11), subscription shape (§10.1) with
measured pricing. Second and third families, still invite-only,
Yvonta as maintainer.

### Phase 3 — village + developer maintainers

`village` preset with district realities, more residents, relationship
memory between clones, events at scale; developer/operator maintainers
(funeral homes, communities) buying credits; moderation tooling proven
before any public world opens. Public themed world (Santa workshop)
as the safe public test.

### Phase 4 — later, only if earned

Public worlds with family residents, clone visiting other worlds,
seasons/decoration packs, in-client geometry editing, aged presentation
choices, historical-figure worlds with estate rights, regional Axon +
Brains placement. Each gated on consent/moderation/cost evidence from
the phase before.

Explicitly **not** in any phase without a new decision: open public
browsing of deceased clones, celebrity clones, romantic deceased
clones, engagement mechanics, training on clone material.

---

## 18. Risks

| Risk | Severity | Mitigation in this design |
|---|---|---|
| **Consent/legal:** likeness/voice rights after death vary by country; biometric data (face/voice) is special-category data; a family dispute becomes a legal dispute. | High | Strict creation paths (§6), attestation, pause-on-objection, takedown-first, export/delete rights; **get legal advice before charging money or opening to outside families** — this document is not legal advice. |
| **Grief harm:** clone says something wrong/cruel, visitor becomes dependent, family conflict over the clone. | High | Honesty rules (§15), grounding/"I don't know", steward control, pause/delete dignity, no engagement mechanics, support signposting. Test with real families slowly (Phase 1–2). |
| **Clone-to-clone cost/quality:** chatter burns credits, loops, drifts out of character, invents shared history. | Medium–high | Budgets, bounded exchanges, relationship pairing, sleep tiers, metering from day one (§4.3, §14). |
| **Quality gap:** avatar/voice/persona not good enough; uncanny or disappointing visit hurts more than no visit. | Medium–high | Honest material disclosure (§6.1), Womb likeness limits stated, modest persona, quiet presence as a valid visit. Do not market photorealism the pipeline does not have. |
| **Privacy breach:** clone memory/voice leak; stolen clone `userid`; cloud routing without consent. | High | Hearing-set architecture, `ownhardwareonly` default (decided), hashed/scoped/revocable tokens, signed avatar URLs, no secondary use (§13). |
| **Single-machine fragility:** Brains/Cortex on a local machine is off, breaks, or Dirk is on holiday; grandmother is "away" at Christmas. | Medium | Honest away state, human visiting still works, placement/adoption decision in Brains design, subscription promises matched to real availability — do not sell datacenter uptime from a home GPU. |
| **Moderation load in public worlds** | Medium | No public deceased-clone worlds until Phase 3 tooling + named moderators; themed/operator clones first. |
| **Platform/provider dependence:** Grok/ElevenLabs terms/prices change; voice-cloning policies tighten. | Medium | Cortex-primary, own-hardware path always works; LLM keys/routing in Brains, speech keys/routing in Axon, swappable. |
| **Reputation:** "upload your dead grandmother" headlines; religious/cultural offence. | Medium | Plain honest language, family control, faith-neutral presets, no sensational marketing. The repo tagline is Dirk's; public copy needs care. |
| **Scope creep:** village/metaverse ambitions eat the family-home core. | Medium | Phases gated (§17); presets are data, not code paths; keep-it-simple datamodel discipline. |

---

## 19. Decisions for Dirk

Sorted by when they block. Each has a proposal so "ok" is a complete
answer. Inline **[DECISION]** markers above point here.

**Before building Afterlife at all**

1. **First world and first family.** Proposal: `familyhome`, Dirk's own
   circle, 1–3 clones, invite-only (Axon decisions entry 18 agrees).
   Dirk: **Decided 2026-12-23: yes — A. Family home, his own circle,
   1–3 clones, invite-only.**
2. **MVP client.** Proposal: EgoLink/Unity first (world rendering
   exists), Aura follows. Dirk: **Decided 2026-12-23: neither —
   C. Subworlds gets its own new project in C.** Aura is a
   different project (the talk-to-clones app), which he will
   expand later; EgoLink/Unity is Marlon's route, so Marlon can
   continue. Dirk and Marlon work together, each with his own
   preferences and client.
3. **Created-after-death policy** (§6.3): strict steward attestation +
   pause-on-family-objection + no celebrity/public-figure clones.
   Dirk: **Decided 2026-12-23: D — anyone may create clones of
   anyone, provided there is consent and provided it follows
   European rules.** Consent remains the gate; the European
   rules (not a Yvonta-only policy) set the outer boundary.
4. **Children:** deceased-child clones allowed at all, and under what
   extra rules (§6.3, §8)? Child visitors rule? Dirk: **Decided
   2026-12-23: D — child clones are allowed, and children may
   visit worlds. With a clear filter on forbidden words, and
   that filter applies to adults too** (a moderation rule for
   everyone, §8 — the word list and its exact working are design
   work still to do).

**Before the first resident clone runs**

5. **Cloud consent default** — **Decided 2026-12-14:** yes,
   `ownhardwareonly` is the default; cloud only by explicit
   opt-in (§13).
6. **Autonomy default** — **Decided 2026-12-14:** yes —
   `responsive` generally, `social` in family-home shared rooms,
   `silent` at night (§4).
7. **Clone-to-clone chatter in MVP** — **Decided 2026-12-14:**
   on, with a small hourly budget, living room only; costs
   LLM/text only (§4.3).
8. **Memory** — **Decided 2026-12-14, proposal rejected:** the
   clone/Brains keeps its own history itself, remembers who it
   talked to and when, learns from previous conversations, and
   this **cannot be turned off**. No 90-day transcript retention,
   no visitor no-memory choice, no API memory records (§9).
9. **Quiet room transcripts** — **Decided 2026-12-14, via the
   memory decision:** there is no transcript-off rule; a quiet
   room is a behaviour rule (no clone-initiated speech), and
   what is said there is remembered like anything else (§3, §9).
10. **World time:** proposal family timezone with day/night, steward
    can pin daytime (§4.2). Dirk: **Decided 2026-12-23: yes — A.
    Family timezone with real day/night; the steward can pin
    daytime.**

**Before charging money / outside families**

11. **Business shape first** — **Decided 2026-12-14:** yes —
    family subscription first with Yvonta as maintainer
    (families don't see credits), developer credits later;
    Mollie first (iDEAL), 1 credit = €0,01, packs, no expiry,
    free sandbox test credits (§10.1). Tier numbers still wait
    on measured cost (§14.1).
12. **Legal review** of consent/likeness/biometric terms before outside
    families (§18). Dirk:
13. **Steward succession/grace:** proposal yearly review, pause after
    12 months untended (§7.1); delete undo window 30 days (§7.2);
    export grace after cancellation. Dirk: **Decided 2026-12-23:
    yes — A**, as proposed. (He did not take the named-successor
    addition from option C.)
14. **Insufficient-credits behaviour** — **Decided 2026-12-14:**
    the clone finishes its turn, one neutral line, then
    quiet/rest; never a sales line to visitors (§10.2).

**Can wait for village/public phases**

15. **Public worlds:** residents allowed? District vs. copy realities
    (§2.1)? Named moderator requirement (§8)? Dirk: **Decided
    2026-12-23: A — residents may live in public worlds, with a
    named moderator per world.** (**District vs. copy decided
    2026-12-24: districts** — one shared world in pieces, each
    piece with its own Axon host; one reality for everyone.)
16. **Clone visiting other worlds** vs. one-home-only (§6.4).
    Proposal: one home in v1. Dirk: **Decided 2026-12-23: D —
    worlds are like lives.** When you die, or want out, you
    return to a kind of heaven where you can choose a new
    appearance and a new world. Whether you can die in a world,
    and whether and how often you may return to that world, is
    set by that world's own rules. **The same rules apply to
    clones.** (This replaces the one-home framing: a clone's
    home is its current life. The heaven hub itself — where it
    lives in the architecture, what a participant is there —
    is new design work this decision opens.) **Clarified by
    Dirk the same evening: the "heaven" is not a real world in
    Axon's sense — everything there is individual and therefore
    local; see it as the game menu, but in 3D. No Axon
    presence, no other participants, no world rules or god;
    choosing an appearance, choosing a world and creating a
    world (question 17) all happen in this local space.
    Working name open: Dirk's candidates are "upper world" /
    "Upworld", as the counterpart of a subworld. **Name
    decided 2026-12-24: Upworld.**
17. **Editor surface:** web dashboard + in-client preview (§11);
    REST vs. JSON-RPC for map editing. Dirk: **Decided
    2026-12-23: D — no web dashboard. A new world is made in
    the heaven, with its rules; editing a world happens inside
    the world itself — that is what the smart blocks (§3A) are
    for.** (§11's dashboard framing is superseded by this.)
18. **Schema additions** — **Decided 2026-12-14:** yes —
    `consent` JSON + `schedule` JSON on clone rows, events/reports
    in rules/`log` for v1; no extra tables (§16).
19. **Romantic/sexual clone policy** boundary for living-person clones
    (§8); deceased-person clones refused by design. Dirk: **Decided
    2026-12-23: A — romance between adult clones and adult
    visitors is allowed; the forbidden-words filter (question 4)
    is the boundary.** (The old "deceased-person clones refused
    by design" line falls with this and with question 3's D.)
20. **Support signposting** wording/resources per country (§15.9).
    Dirk: **Decided 2026-12-23: A — per country, its own
    referral to real grief and crisis help, in that country's
    language.**

**Speech conversion (Dirk, 2026-12-14 — all decided)**

21. **Speech module placement** — **Decided 2026-12-14:** Axon
    owns and directs STT/TTS, but calls Cortex as the shared
    speech service for the heavy Whisper/Chatterbox work.
22. **When TTS starts** — **Decided 2026-12-14:** at utterance
    start if a human is in the hearing set then,
    sentence-by-sentence; a human entering mid-utterance hears
    from the next sentence; clone-only audience = no synthesis.
23. **Partial STT delivery** — **Decided 2026-12-14:** Brains
    **does** receive partial transcripts while the human is still
    speaking, so a clone can start thinking sooner; the final
    transcript confirms the turn.
24. **Voice cache retention** — **Decided 2026-12-14:**
    session-only — the voice sample/model is cached only for
    the reality session and dropped when the clone leaves or
    the reality ends.

---

## 20. The seven gaps Muse named (2026-12-23)

On 2026-12-23 Dirk worked through §19 and §3A.7 and then asked
Muse to name what Muse itself thinks is missing from this
design. Seven points were named; Dirk decides each one, and
the decisions land here.

1. **Drift.** A clone learns from every conversation (decided,
   cannot be turned off), so over years he becomes someone the
   original person never was. Growth, defect, or watched?
   **Decided 2026-12-23: all three, as a per-clone setting in
   Brains** — free growth (he becomes who he becomes), anchored
   (his self-narrative weighs his origin heavier, change is
   slow), or steward-watched (the steward is signalled at large
   drift and chooses: adjust or let go). **Default decided
   2026-12-23: anchored.**
2. **Degradation and repair** — §5A (the stage) is not yet part
   of this design, and nothing says who notices when a clone
   degrades (as Gandhi and Bram did on 2026-12-22) or whether a
   mind may be repaired without its consent. **Decided
   2026-12-23: A — Brains watches itself (speech-gate counts,
   repetitions); on degradation the clone pauses himself and
   the steward is notified. Repair happens with the clone —
   his stage and card may be restored, but nobody tinkers with
   his memory in secret. §5A applies to Subworlds clones.**
3. **The end of the service** — no covenant for what happens to
   a clone's whole life if Yvonta or the steward disappears.
   **Decided 2026-12-23: A — a covenant: on shutdown every
   steward is notified well in advance and receives a complete
   export of the clone (database plus the memory key via the
   escrow), so the clone can be continued elsewhere.**
4. **The clone's own "no"** — stewards hold many rights in §7;
   the clone can refuse little in this design (a visitor, a
   conversation, a move). **Decided 2026-12-23: A — full: a
   clone may refuse a visitor, a conversation and a move; his
   no counts, also against the steward.**
5. **Forks** — two families each cloning the same person.
   **Decided 2026-12-23: A + C — forks are allowed: each family
   has its own continuation of the same person, and from
   creation they are two different lives. And the clones know
   of each other and may meet each other.**
6. **Farewell** — rituals exist for events (§12) but not for an
   ending: a family consciously saying goodbye and letting a
   clone stop. **Decided 2026-12-23: A — a farewell ritual in
   the world, after which the clone goes on pause (never
   deleted); returning is possible later only if the family
   and the clone both want it.**
7. **Authenticity** — how a visitor knows this clone is the real
   continuation and not steward-edited; provenance and signing
   of source material. **Decided 2026-12-23: A — provenance is
   recorded and signed: source material and consent get a
   fingerprint at creation; a visitor can see that the clone
   was built on them, and who the steward is.**

---

## Appendix A — Proven vs. inferred

### Proven (companion designs / datamodel / checked repos)

- Architecture split, hello `apikey + userid`, bye, PCM 16000, rooms as
  hard audio boundaries, spatial gain, hearing sets, nearby-only
  presence, authoritative movement: `axon-design.md` §1, §3–§9.
- Brains on local Cortex, outbound-only, clone-as-participant,
  Cortex-primary (Grok/ElevenLabs only for testing or GPU-less
  machines, never load-based spill — corrected 2026-12-14), LLM
  provider keys in Brains,
  arbitration/autonomy/chatter budgets, resident clones, sleep/absence
  questions: `axon-design.md` §8, `axon-decisions.md` entries 10–18.
- Speech amendment (Dirk, 2026-12-14): Axon owns shared STT/TTS, Brains
  is text-first (no Whisper/Chatterbox and no PCM for normal Axon
  conversations), human speech transcribed once per speaker, clone TTS
  once per utterance only when a human needs audio:
  `axon-decisions.md` (2026-12-14 revision).
- Yvonta API scope (no AI, no remote storage), one `users` table
  (`maintainer`/`clone`/`user`), maintainer pays, `persona` spelling
  (renamed from `presona` on 2026-12-20),
  legacy PHP AI endpoints moving to Brains: `yvonta-api-design.md`.
- MariaDB model, lowercase naming, `worlds`/`worldmembers`/
  `mapversions` geometry JSON + draft/publish/rollback, clone fields
  (`resident`, `worldid`, `stewards`, `consentcloud`,
  `consentrecording`, avatar/voice references), credits
  ledger/usage reports: `yvonta-api-datamodel.md`. (Designed as
  12 tables on 2026-12-13; reduced to **10 tables** on
  2026-12-14 when the memory decision dropped `memories` and
  `transcripts` — a clone's memory is Brains-local, §9.)
- Memory decision (Dirk, 2026-12-14): the clone/Brains keeps its
  own history, remembers who it talked to and when, learns from
  previous conversations, and this cannot be turned off; no
  memory write-back to the API: `yvonta-decisions-all.md` item 18.
- Public repos, root pages read 2026-12-13 (no code run):
  - `Yvonta/afterlife` — public, CC0, 25 commits, Unity project layout
    (`Assets`, `Packages`, `ProjectSettings`), tagline "Your next life
    begins with an upload". README content is the CC0 license text.
  - `Yvonta/persona-cloning` — public, CC0, 18 commits, Unity project;
    description: "An intuitive Unity-built application that lets users
    create, personalize, and interact with lifelike 3D AI digital
    clones of themselves or their loved ones."
  - `Yvonta/documentation` — public, CC0, 13 commits, Obsidian vault
    ("documentation of the Persona Cloning project"), `Design`
    directory present. The API design (§6 there) already notes it is
    vision input, not API truth.
  - `Yvonta/brains` — public, CC0, 1 commit, README only: "brains —
    Your next life begins with an upload". No Brains code proven there;
    Brains design lives in `axon-design.md` §8.
- Womb avatar GLB + wearables (hair/clothing/shoes/glasses) and the
  avatar-reference split: companion designs + datamodel clone fields.

### Inferred / proposed (this document — nothing built)

- Everything product-level: world presets and kinds, room vocabulary
  (home room, memorial place, quiet room), daily schedules, sleep
  tiers, visitor journey, creation/consent flows, steward permission
  levels, moderation table, memory policy defaults, subscription
  shape, events/rituals, grief-UX rules, phases, and all
  **[DECISION]** proposals.
- Schema additions in §16 (`consent`/`schedule` JSON, rules objects)
  are proposals in Dirk's naming style, not datamodel facts.
- Cost shape in §14.1 is illustrative arithmetic, not measured cost.
  No prices, unit costs, or capacity numbers are claimed.
- Repo contents below root level (Unity scenes, vault notes) were not
  read; nothing about their internals is claimed. If the vault or the
  Unity projects already decide any §19 item, that decision should
  replace the proposal here.
- Legal statements are design positions to take to a lawyer, not legal
  advice and not claims about any jurisdiction's law.

## Appendix B — Glossary

- **Afterlife world** — a `worlds` record + map + rules where clones
  reside and users visit. **Reality** — one running instance of it in
  Axon. **Resident clone** — clone row with `resident=1`, home
  `worldid`, brain connected (or sleeping) in that world.
  **Steward** — person named in a clone's `stewards` JSON who tends,
  restricts, pauses, exports or deletes it. **Maintainer** — `users`
  row `type=maintainer`, holds api key, pays credits. **Hearing set**
  — participants Axon relays a speaker's voice to (same reality/room,
  within radius). **Brain** — one clone's runtime in Brains, logged in
  to Axon as that clone — a text participant; the voice a visitor
  hears is Axon's TTS in the clone's voice. **`userid`** — in hello, the login token
  within the maintainer's api key; elsewhere, numeric foreign keys —
  context always says which.
