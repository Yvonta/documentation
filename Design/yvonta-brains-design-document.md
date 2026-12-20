# Yvonta Brains — Design Document

**Project:** Yvonta Brains, the clone client
(https://github.com/Yvonta/brains)
**Status:** Design for review — Dirk reads, fine-tunes, and approves
step by step before building. Nothing in this document authorizes a
build step by itself.
**Author of project:** Dirk Jan Buter (Yvonta)
**License:** CC0 1.0
**Companion documents:** `yvonta-ecosystem-design.md` (how everything
fits), `axon-design.md` (§8 is the Brains contract from Axon's side),
`yvonta-api-design.md` and `yvonta-api-datamodel.md` (records,
credits, consent), `yvonta-afterlife-design.md` (resident clones),
`yvonta-aura-design.md` (what the human's client expects).

> **Revision 2026-12-14 — speech moves to Axon, Brains becomes
> text-first (Dirk).** This revision supersedes the speech parts of
> the 2026-12-13 design below. Decision: **only humans need audio;
> clones communicate in text.** Axon now owns shared speech
> conversion — speech-to-text (STT) and text-to-speech (TTS) — once
> per conversation / hearing set, instead of every clone's Brains
> repeating the same conversion. Brains is a **text-first** clone
> client: it receives human speech as text from Axon, thinks in
> Brains, and returns text to Axon. Brains does **not** run Whisper
> or Chatterbox for normal Axon conversations, does not receive PCM
> normally, and does not send PCM as its normal speaking path.
> Sections that described Brains-side STT/TTS, Brains-side voice
> mapping/synthesis, or Brains streaming PCM into Axon have been
> rewritten, not left alongside the new text. The literal Afterlife
> goal and maintainer-pays metering are unchanged.

> **Revision 2026-12-14 — decisions round (Dirk).** Dirk answered
> the consolidated decisions (items 1–33 and 45–48 in
> `yvonta-decisions-all.md`); this document is rewritten to match,
> and superseded text is removed, not left standing. In short:
> Brains is **C** (decided); **one clone per Brains process** —
> scaling is many processes, and a clone may have multiple copies,
> one in each of different worlds or realities; speaking
> arbitration runs **between processes** via Axon's speaking-state
> packages; autonomy defaults are decided (responsive / social in
> family-home shared rooms / silent at night); Grok and ElevenLabs
> are **only for testing or a machine deployed without a GPU** —
> never a load-based backup or spill; partial transcripts **do**
> stream to Brains while a human is still speaking; and the clone
> **keeps its own history locally, in Brains — it remembers who it
> talked to and when and learns from previous conversations, and
> that cannot be turned off**, like people. There is no memory or
> transcript write-back to the Yvonta API and no such API
> endpoints; the API data model drops those tables (12 → 10).
> Items 34–44 in the consolidated list remain open and are not
> decided here.

> **Revision 2026-12-13 — Brains designed (Dirk).** *(Historical
> note, kept only as history; where it conflicts with the
> 2026-12-14 revision above, the 2026-12-14 revision wins.)* The
> last undesigned project. Axon is a voice-communication server,
> the Yvonta API is user stuff and sessions only, and the clone
> intelligence lives in Brains: a clone client that logs in to Axon
> as a clone participant, decides when to speak, thinks, remembers,
> and reports its own (LLM) usage metering.

---

## 1. What Brains is

One line: **Brains are the minds in the room — in text.** The
Yvonta API is the registry, Axon is the room, the air in it **and
the shared speech layer (STT/TTS)**, Womb makes the body, Aura and
EgoLink are the eyes and ears of the humans — and Brains is where a
clone actually listens (as text), decides, thinks and answers (as
text).

A **brain** is one clone's live runtime inside Brains. It logs in to
Axon as a participant, exactly like a user: hello type 5 with the
clone's own `apikey + userid`. There is no special brain protocol
and no privileged channel. To Axon, a clone is a participant with a
position, movement intent and a text voice; Axon converts that text
to speech only when a human in the hearing set needs audio (§4.4).
That is deliberate: Axon stays a fast communication and
speech-conversion server, and everything about *what a clone thinks
and says* is testable, replaceable and scalable on the Brains side.

Brains runs **near Cortex for LLM latency** — on a local machine
(Dirk's GPU machine) so the Ollama LLM hop is localhost, not
network. It no longer needs Whisper/Chatterbox co-location for
conversation speech: Axon does that conversion, shared, elsewhere.
Brains is **outbound-only**: no inbound ports, works behind NAT and
a home firewall. Its connections are:

- WebSocket to Axon — one per live clone participant; text in,
  text out (types in §12);
- HTTPS to the Yvonta API (`https://yvonta.net`) — clone data,
  balance, LLM usage reports. Brains' history and memories are
  its own, kept locally (§11.2); the API holds none of them;
- local calls to Cortex — **Ollama LLM only** in the normal Axon
  path. Cortex's Whisper/Chatterbox are not called by Brains for a
  normal Axon conversation; if Cortex speech is used at all, that
  is Axon's speech layer calling it, or a separate non-Axon use
  outside this design — be precise about which;
- HTTPS to Grok — **testing only, or when this machine is deployed
  without a GPU** and the clone's consent allows it (§7). Grok is
  never a load-based backup or spill. Speech providers are Axon's
  concern, not Brains'.

Nothing connects into Brains. The API never calls Brains and never
depends on its source IP; anything Brains must learn (consent
change, revocation, balance) is pulled by Brains.

What Brains never does:

- run STT or TTS for a normal Axon conversation, receive PCM as its
  normal input, or send PCM as its normal speaking path;
- render anything, or load a GLB (Womb/file service serves bodies to
  clients; Brains needs identity, persona and memory only — voice
  identity only as metadata, §7.3);
- store the registry record of truth (the API/MariaDB does;
  Brains caches clone records — but Brains' own conversation
  history is Brains' own, kept locally, §11.2);
- decide identity or balance (it asks the API);
- serve inbound requests of any kind;
- put AI into Axon or the API by the back door — no package type
  asks Axon to think, and no API endpoint proxies a provider.
  Asking Axon to *convert* Brains' text to speech for a human
  listener is Axon's designed speech job, not AI in Axon.

### 1.1 Proven vs designed

Honest state, 2026-12-13 (unchanged 2026-12-14): the `brains`
repository is README-only — public, CC0, one commit, `.gitignore`,
`LICENSE` and a README saying "Your next life begins with an
upload". No Brains code exists. Cortex exists (FastAPI;
Whisper/Chatterbox/Ollama) but was offline during design, so Brains
is designed and first tested against mock providers. Of the API
surface Brains needs, only `persona` and `balance` exist today
(client-proven via EgoLink); clone-row fetch, usage report and
user resolve are API finishing work with shapes designed in the
companion documents. There are no memory or transcript API
endpoints: Brains keeps its history locally (§11.2). Axon today
dispatches raw types 1/2/3 with no hello, movement or bye handling
yet, and no Axon speech layer yet — that layer is designed in the
Axon design. Appendix A separates proven, designed and inferred.

---

## 2. Language and runtime shape

### 2.1 Language: C, in Dirk's style — DECIDED 2026-12-14

Brains is **pure C11** (Dirk decided, 2026-12-14), matching Axon, Aura and the
planned standalone Yvonta API, reusing the LLM modules that move out
of Axon (`grokllm`, `ollama`, `llmmanager`) and the libraries Axon
already links: libwebsockets for the Axon socket, libcurl for
API/provider HTTPS, cJSON for JSON. No speech provider modules move
to Brains (§13.1). Dirk's style contract applies in full (§13).

The honest trade-off: Brains is the most logic-heavy project in the
ecosystem — prompt assembly, memory extraction, arbitration,
schedules, routing policy. Python would iterate faster on that logic
and sits next to Cortex's FastAPI. But Python would be a second
language island in a C ecosystem, reuse none of the Axon modules,
complicate the one-clone-per-process runtime (§2.2), and Dirk would be
maintaining a style he did not choose. The logic-heavy parts are
mitigated by making behaviour data-driven where it changes often:
prompt templates, world-rules interpretation, autonomy parameters
and routing thresholds live in config/JSON, not compiled constants,
so tuning a clone's behaviour does not mean recompiling Brains.

This decision is closed: C. The Axon protocol and API contract
would have been identical either way; this document is written
for C throughout.

### 2.2 Process shape: ONE clone per Brains process — DECIDED 2026-12-14

**One Brains process hosts exactly one clone.** (This reverses the
earlier many-brains-per-process proposal.) Scaling is **many
processes**: a machine that hosts several live clones runs several
Brains processes, and capacity grows by adding processes and
machines, not by packing clones into one process. Each process is
one clone's state machine with its own Axon connection, its own
local history and its own turn state; a failure in one process
takes down only that clone, which leaves Axon like any departing
participant and can be restarted independently.

Concurrency model: one event thread for the clone's Axon socket
and turn state machine, plus worker handling for LLM/API calls
(those are network waits, not CPU, from Brains' side; the GPU work
happens in Cortex or, in the test/GPU-less case, the cloud). The
text path never blocks on API calls: LLM usage reports go through
a local outbox queue (§11.3). There is no per-brain isolation
problem inside a process, because there is only one brain in it,
and no global lock on the conversation path.

Because arbitration can no longer happen inside one process, it
runs **between processes** via Axon's speaking-state packages
(§6.3).

### 2.3 What one brain holds in RAM

- identity: numeric clone `users.id`, name, maintainer id, world id;
- clone record cache: `roletext`, `personavars`, `voiceid`,
  `voicesampleref` (metadata reference only, §7.3), consent flags,
  stewards, autonomy ceiling;
- its local history and memories (bounded selection for prompt
  assembly, §11.2) and the live history window;
- hearing state **as text**: who is nearby, room key, participant
  states, the current partial/final transcripts per speaker;
- turn state: listening / thinking / speaking (speaking = streaming
  text to Axon, §4.4), floor holder, interruption flags;
- route state: current LLM route (`cortex` or `cloud`) and
  stickiness, balance cache, chatter budget counters;
- pending outbox items: LLM usage reports not yet acknowledged
  by the API. (History and memories are not outbox items: they
  are written to Brains' own local store directly, §11.2.)

The clone record of truth stays in the API; Brains' conversation
history lives in Brains' local store on disk, so it survives a
restart. A Brains restart loses only the live history window and
in-flight turns; the clone leaves Axon (leave updates to others),
reconnects with a fresh hello, re-fetches clone data, reloads its
local history, and continues. Humans and Axon are unaffected.

---

## 3. Identity: how a brain proves it may embody a clone

Brains proves embodiment by presenting **that clone's own
`userid` login token** — there is no shared Brains service key that
can impersonate every clone. Three credentials exist in Brains and
must not be conflated:

| Credential | Identifies | Held by Brains as | Used for |
|---|---|---|---|
| Api-Token (`apikey` in hello) | maintainer/app | config on the Brains machine, per maintainer | `Api-Token` header on API calls; `apikey[128]` in hello |
| `userid` login token | one clone (or user) within one maintainer's app | per-clone brain config | `userid[128]` in hello; Brains-facing API auth with the Api-Token |
| Provider keys | Brains to Cortex/Grok (LLM) | config/secret store on the Brains machine only | LLM provider calls; never Axon, API, clients or logs |

`userid` is a `char[128]` bearer token, at least 128-bit random,
API-generated, shown once, stored API-side only as SHA-256 in
`users.userhash`, scoped by `users.apitokenid`, valid only together
with its issuing Api-Token. It is **not** the numeric `users.id`,
**not** the numeric `userid` foreign-key columns, and **not** a
session id; `sessionid` belongs to maintainer/user logins and
Brains never uses it. A maintainer row has no `userid` token — the
maintainer is the app, not a participant.

Rules, inherited from the API/Axon designs and binding on Brains:

- never log `userid`, Api-Token or provider keys anywhere; log the
  numeric `users.id` instead;
- never forward the maintainer Api-Token or a clone `userid` to a
  provider;
- revocation (`userrevokedat`) disconnects the brain and cuts
  Brains-facing API access; Brains learns on its next outbound call
  or refused hello, then stops embodying that clone — persona,
  memory and record survive, only the login identity dies;
- rotation is a new token on the row; Brains config is updated, the
  old token stops working at once;
- within one reality a clone is embodied by **exactly one brain**:
  a second hello for the same clone in the same reality is
  refused, so two Brains machines can never double-embody
  grandmother in the same room. **Across different worlds or
  realities a clone CAN have multiple copies** (decided
  2026-12-14): one copy in each of different worlds or realities,
  each copy its own Brains process with its own local history.

Who may start a brain is **decided (2026-12-14)**: starting a
brain takes maintainer/world-operator authority via the API, and
clone credentials are provisioned that way, never hardcoded.
Manual config on Dirk's own machine is acceptable for the MVP,
and the design must not bake that in as the only path. Each clone
has its own scoped `userid`; there is no shared service key that
can impersonate all clones.

---

## 4. The per-clone runtime: listen, decide, think, speak, move, remember

Each brain runs the same loop, text-first end to end. Axon owns the
speech conversion at both edges of a conversation; Brains never
touches audio in the normal path.

### 4.1 Listen — as text from Axon

The brain receives human speech **as text from Axon**: chat/text
packages (type 1) per speaker, carrying speaker participant id and
kind. Axon runs STT **once per human speaker utterance / hearing
context** — not once per clone listening — and delivers the result
to the clones in the hearing set. **Partial transcripts DO stream
to Brains while the human is still speaking** (decided 2026-12-14,
reversing the earlier final-transcripts-only proposal), so the
clone can start thinking sooner — the decide step, prompt skeleton
and early LLM work may run on partials. The **final transcript
confirms the turn** (§4.3); a spoken reply is based on the final
text, never on a partial alone. Typed
chat (also type 1) enters the same pipeline — for typed chat the
text simply *is* the utterance, with no STT stage anywhere.

Hearing is architecture, not policy: human speech reaches a clone's
AI **only** as text delivered by Axon to a clone brain in the
hearing set. No brain in earshot means Axon delivers the text to no
brain, and there is no clone transcript, memory or LLM spend from
that speech. (Axon's own STT metering/transcript duties are Axon's,
§11.3.) Rooms are hard boundaries enforced by Axon from
authoritative position — for audio and for the text derived from
it; a brain cannot eavesdrop, fake its room, or turn up a distant
conversation.

A dozing resident clone (§9) does no thinking and receives no
transcripts until addressed by name or proximity — wake is an Axon
delivery/participant-state matter, not a Brains-side audio check,
because Brains has no audio to check.

Echo discipline is now simple: Brains never hears its own output as
audio, because it receives no audio. Axon must not deliver a clone's
own synthesised speech back to that clone as a new STT turn; the
clone's own text is already in its history window as its own turn.

### 4.2 Decide

Before any thinking, the brain decides **whether to respond, to
whom, and when**. Inputs: addressing (name mention, proximity,
gaze/participant state, who the conversation is with), autonomy
level (§6.4), world rules behaviour subset, floor state (§6.3),
room kind (quiet room and memorial place suppress initiation),
credits and chatter budget, consent state. Most heard speech in a
busy world should result in *listening and remembering*, not
answering — a clone that answers everything is a malfunction.

When the brain does take a turn, it sets the clone's
**listening → thinking** participant state via Axon immediately
(target within ~200 ms of the final text arriving, §8), so
Aura/EgoLink can animate nod/blink/thinking while the answer is
generated. Brains sets state truthfully; Axon relays and never
decides; clients never invent a thinking state the brain did not
send. Silence plus listening idle is the honest fallback.

### 4.3 Think: prompt assembly in Brains

Prompt assembly is Brains work, identical for every clone it runs.
The API returns raw records; Brains renders. The assembled prompt
contains, in order of stability:

1. system frame: what a clone is, honesty rules (§14), world
   content rules, language;
2. persona: `roletext` plus `personavars` from the clone row,
   rendered with `invars` — location, room, clothing, datetime,
   conversation partner, nearby participants;
3. memories: bounded selection recalled from Brains' **own local
   history/memories** (importance and recency, provenance
   respected, §11.2), attributed where family-contributed
   ("your mother told me…");
4. live history window: this conversation so far, including turns
   the brain heard but did not answer;
5. the current turn — the final STT text (or typed text) from Axon.

The LLM streams tokens (Ollama in Cortex; Grok only on a
test or GPU-less deployment, §7.1). Brains
never sends the maintainer Api-Token or clone `userid` to a
provider, and what leaves to the cloud is exactly the assembled
prompt — which is why LLM cloud consent is enforced here (§7).
History hygiene is a quality duty: correct vars, clean turn
boundaries, interrupted turns marked as interrupted (only the
actually delivered part, §6.2), no leaking one visitor's
private-room words into another visitor's prompt (§11.2).

### 4.4 Speak — stream text to Axon; Axon speaks to humans

The brain sentence-splits the LLM token stream and **streams text
sentence-by-sentence to Axon as chat/text packages (type 1)**,
starting with the first complete sentence while the LLM generates
the rest — the single biggest perceived-latency win (§8). The turn
closes with **endstream semantics preserved**: type 3
(`BUSPACKAGEMT_ENDSTREAM`) from Brains means the clone has finished
its text turn.

What happens to that text is Axon's job, not Brains':

- **A human is in the hearing set:** Axon runs TTS **once per clone
  utterance / voice** (not once per listener), spatialises the
  resulting audio to the human listeners, and distributes it as PCM
  to the human clients. Brains sends no PCM and does no synthesis.
- **No human is in the hearing set (clone-to-clone):** the exchange
  stays **text only** — Axon delivers the text to the other clones'
  brains and runs **no TTS at all**. Clone-to-clone conversation
  costs no speech conversion.
- **Subtitles are the clone's text itself:** the type 1 text Brains
  sent *is* the subtitle source (§12.2). Clients generate no
  subtitles and transcribe nothing.

Speaking state (set by Brains, relayed by Axon) gates the
client-side mouth; **lip-sync is audio-derived in Aura** from the
audio Axon synthesised, so Brains owes no viseme stream and no
audio timing. Optional viseme/phoneme timing, if it ever exists,
would be produced with Axon's TTS, not by Brains (§12.3).

### 4.5 Move

The brain sends movement intent type 4 for the clone's body:
`inputx`/`inputz` (−1..1), `heading`, requested state
(idle/walk/run/sit), proposal 10 Hz on change and steady while
moving. Brains plans *where* — walk to the visitor, sit in the
home room, follow, wander, gather for an event, return home at
night; Axon decides *how fast*, integrating authoritatively with
speed caps, collision and room recomputation. The brain fetches the
same map geometry from the API under world membership for movement
intent and room awareness; Axon does not serve map geometry in v1.
Nearby state updates from Axon tell the brain who walked up, who
left, and who is in which room — presence truth is a brain in Axon,
not an API record.

### 4.6 Remember — locally, and it cannot be turned off

The clone remembers. During the session, in small batches, and at
bye, the brain writes to **its own local history store on the
Brains machine** — never to the Yvonta API (there are no memory or
transcript API endpoints anymore). It records who it talked to
and when, the conversations as text (human turns as Axon's STT
text, clone turns as Brains' own text, trimmed to what was
actually delivered, §6.2), and extracted memories
(fact/event/preference/relationship/summary, importance,
provenance). From that local history the clone **learns from
previous conversations** and recalls them in later prompt
assembly (§4.3, §11.2).

**This cannot be turned off** — decided 2026-12-14, and it is the
same with people. There is no "don't remember this visit" option,
no 90-day transcript retention default, and no quiet-room
transcript-off memory rule. A quiet room still suppresses
*initiation* (§6.1); it does not switch memory off. Local writes
carry a local `requestid` duplicate protection so a crash or
restart never doubles an entry (§11.2). Detail in §11.

---

## 5. One conversation, end to end

1. Brain starts (on demand, by schedule, or resident): fetch clone
   row + consent + world rules behaviour subset from the API;
   load its own local history/memories from its local store;
   check maintainer balance.
2. Connect WebSocket to Axon (`persona-protocol` subprotocol),
   send hello type 5 `apikey + userid` as the first package,
   nothing before hello.
3. Axon forwards the pair to API user resolve; on success the
   clone joins its reality (private reality for one-to-one, world
   reality for Afterlife), spawns, and Brains receives welcome:
   participant id, display identity, world, spawn position/state,
   map version + `geometryhash`, and the participant context/flags
   Brains needs for consent coordination (§7.2).
4. Human speaks; Axon runs STT once for that utterance, delivers
   streaming partial transcripts and then the final text
   (type 1) to the hearing-set brains — partials let the clone
   start thinking sooner, the final text confirms the turn;
   end-of-speech is type 3.
5. Decide: addressed, autonomy allows, floor free, budget and
   balance allow → set thinking state (~200 ms), assemble prompt,
   stream LLM, sentence-split, stream text sentence-by-sentence
   (type 1) into Axon, close with type 3. If a human is listening,
   Axon synthesises the clone's voice once, spatialises it and
   plays it to the human clients; if not, the text stays text.
6. Barge-in or completion: turn closes (§6.2), state back to
   listening/idle; what was *actually delivered* is appended to
   Brains' **local** history; Brains' LLM usage report queued
   (§11.3) — Axon separately reports the STT/TTS usage it
   performed.
7. Idle: autonomy/schedule behaviour (§6.4, §9) — greet, join,
   wander, doze. Bye type 6 (empty payload) on shutdown, pause,
   revocation learned, or schedule sleep; disconnect without bye
   is equivalent.

---

## 6. Turn-taking, barge-in, arbitration, autonomy

This is the hardest Brains logic and the part no other component
can do: Axon relays and converts speech, clients render, only
brains decide who speaks.

### 6.1 Floor discipline (one brain)

- Do not speak over a human mid-sentence; a clone that talks over
  visitors is broken, however good its sentences are. (Final text /
  end-of-speech from Axon is the signal a human turn has ended.)
- Yield when interrupted (§6.2), respect world-rule turn timeouts
  (`turntimeoutseconds`), cap own turn length by autonomy and
  context — a responsive clone answers, it does not monologue.
- In a group, answer the person who addressed the clone; if two
  humans talk to each other, listen and remember, do not insert.
- Silence is a designed state: in a quiet room or at a memorial
  place the clone sits with the visitor and does not fill silence.

### 6.2 Barge-in

Human barge-in always wins; clones yield to visitors mid-turn.
The mechanics are split where the work actually happens:

- **In Axon:** when a human starts speaking over a clone, Axon
  **stops that clone's TTS/playback** to listeners and sends Brains
  an interruption signal using the existing package types — the
  human's incoming text stream (type 1, partials then final) plus
  the endstream/control semantics already in §12; no new audio
  handling is asked of Brains. The exact interruption detail is an
  open decision (§16).
- **In Brains:** on that interruption the brain **actually aborts**
  its LLM/text generation — or it pays for text nobody hears —
  truncates the turn at the last sentence actually delivered,
  marks the interruption in history, and runs the interrupting
  human's turn through the normal decide path; often the right
  answer is short ("sorry — go on") or simply listening.

Metering and transcripts follow **what was actually delivered**:
text/audio that was generated but cut off before delivery counts
for neither the transcript nor metering. Brains meters only the
LLM work actually used under the §11.3 rule for aborted turns;
Axon meters only the STT/TTS actually performed/played.

### 6.3 Arbitration between brains

Clones must not all speak at once, loop forever, or burn credits
chattering to an empty room. Rules:

- **One floor-holder per conversation group.** Other brains listen;
  their history windows still receive the text, so a clone that
  joins later knows what was said.
- Bounded exchanges: maximum turns, then cooldown; topic seeded
  from shared memory or world events, not free-running improv.
- Pairing prefers relationship memory (`memories.kind =
  relationship`: spouses, friends, neighbours) over random pairs;
  a clone does not confide in a stranger clone.
- `chatterbudgetperhour` per reality is a hard cap in turns and
  credits, with a maintainer balance check before clone-to-clone
  spend; empty world plus no budget means clones rest quietly.
  Clone-to-clone chatter is the first cut when balance runs low.
  Clone-to-clone exchange is text-only (§4.4), so its cost is LLM
  cost only — no STT/TTS spend.
- A visitor joining a clone conversation is included naturally.
  No clone-only secrets from stewards — the clone's local history
  of clone-to-clone talk is its own memory, like its memory of
  visits (§11.2).

Arbitration channel (decided 2026-12-14): with one clone per
process, arbitration runs **between processes via Axon's
speaking-state packages** — the type 7+ control packages with JSON
payloads carry who is speaking / wants the floor, and the clone
processes of one reality coordinate through them. The resident
clones of one reality run on **one machine**, so those processes
are local to each other. Axon relays the speaking state; it does
not grow a speaking scheduler — its speech layer converts, it
does not arbitrate. **Human barge-in always wins** (§6.2).
**Clone-to-clone conversation is ON** (decided 2026-12-14), with
a small hourly budget, **living room only**.

### 6.4 Autonomy levels

Set per world (`cloneautonomy` in `worlds.rules`), enforced by
Brains, never Axon; a steward can lower a clone's level, never
raise it above the world level. A world rule can only restrict
clone consent, never widen it. **Defaults decided 2026-12-14:**
`responsive` generally, `social` in family-home shared rooms,
`silent` at night.

| Level | Behaviour |
|---|---|
| `silent` | Speaks only when spoken to, stays at rest place. Memorial presence; cheapest. Night default, quiet observance. |
| `responsive` | Answers, joins conversation it is addressed in, does not start. Default; private and public worlds. |
| `social` | Starts conversations, greets visitors, joins groups, visits neighbours. Family-home shared rooms (proposed default there). |
| `resident` | Routines, relationships, goals, clone-to-clone life without visitors. Full vision, later phase, budgeted. |

Modifiers Brains applies on top: night → `silent`; quiet room →
no initiation; memorial place → no initiated chatter; events may
raise autonomy within consent; child visitor → never initiate a
private conversation; steward ceiling; chatter budget and balance
caps; credits exhausted → quiet/resting (§11.4).

---

## 7. Providers: LLM in Brains, speech in Axon

### 7.1 Routing — LLM only

Brains calls **LLM providers only**, directly; there is no proxy
anywhere. **Cortex is the route for the LLM — Ollama, on the same
local GPU machine.** Grok (LLM) is **not** a backup and there is
**no load-based spill**: Grok and ElevenLabs are used **only for
testing, or when a machine is deployed without a GPU** (decided
2026-12-14, correcting the earlier load-backup framing). That is
the whole Brains routing table. Session stickiness: a conversation
does not change LLM route mid-conversation. Health signals (local
queue depth, GPU memory, provider latency/error rate) and a
circuit breaker per provider prevent retry storms; when Cortex is
unavailable the clone waits or rests honestly (§10) rather than
spilling under load.

**Speech providers are Axon's, not Brains'.** Which STT/TTS engines
Axon uses (its own local stack, or Cortex speech called by Axon as
the shared speech service — decided 2026-12-14), how Axon routes
and sticks speech per conversation, and Axon's speech circuit
breakers are designed in the Axon design. The same no-load-spill
rule holds there: cloud speech (ElevenLabs) is for testing or a
GPU-less deployment, never a load backup. Brains has no speech
routing, no speech keys and no speech routing decision.

Warm persistent keep-alive connections Brains→Cortex (LLM), and
Brains→Grok on a test/GPU-less deployment; no per-request TLS
handshake on the latency path.
Provider keys live only in Brains config/secret store (§13.2) —
for LLM providers only. Retries only when safe: no double provider
spend, no double metering; a failed LLM request is not reported
and never debits.

### 7.2 Consent gates routing — LLM and speech, coordinated simply

Clone data leaves to cloud providers in two places, and consent
must hold in both:

- **LLM (Brains enforces):** the `consentcloud` flag stored in the
  API is enforced in Brains' LLM routing: `consentcloud =
  ownhardwareonly` (**the decided default, 2026-12-14**) means
  Cortex/Ollama only, however loaded — the clone waits or rests
  rather than sending its prompt to Grok. Cloud is **opt-in only**
  (`consentcloud = allow`), and even then Grok is used only for
  testing or on a machine deployed without a GPU — never as a
  load-based backup. **Missing or unknown consent is treated as
  own-hardware-only.** No training on clone material ever; cloud
  is inference only. Consent is read with the clone-row fetch and
  refreshed on a TTL; revocation takes effect at the next refresh
  and stops any future cloud use from then.
- **Speech (Axon enforces, Brains must not undermine):** Axon
  enforces speech consent for its STT/TTS choices. Brains must not
  ask Axon to violate speech consent: Brains sends its text to Axon
  as normal conversation and does not request a voice, route or
  provider that the participant context forbids. Coordination is
  kept simple: Axon gives Brains the participant context/flags at
  welcome and on change (§5 step 3); Brains reads them, and if the
  flags say a clone may not be voiced (or may only be voiced
  own-hardware), Brains simply knows its text will be delivered as
  text/subtitles or voiced within those limits — it does not try to
  override, work around, or re-decide Axon's speech consent.

### 7.3 Voice — Axon consumes the voice record; Brains does not

Brains **does not map, clone or synthesise voice.** It holds
`voiceid` and `voicesampleref` from the clone row only as
**metadata** — identity references it may name in prompt context
("you speak with your own recorded voice") and pass through where
the API contract requires — and nothing more.

The consumer of those fields is **Axon**: when Axon synthesises a
clone utterance for a human listener, Axon resolves `voiceid` /
`voicesampleref` to its TTS voice/sample for that clone. Voice
cloning/creation, sample storage, TTS voice mapping and any
route-switch voice consistency are Axon/provider-side concerns,
designed with Axon's speech layer — not Brains modules, not Brains
routing. Voice consent is the sharpest consent (§14); a clone
without voice consent is delivered as text/subtitles only, or in a
neutral Axon-side voice per steward setting — again Axon's
enforcement, with Brains coordinating only via the §7.2 flags.
Axon's voice cache is **session-only** (decided 2026-12-14):
cached only for the reality session and dropped when the clone
leaves or the reality ends; Brains supplies nothing for it beyond
the clone-row metadata.

---

## 8. Latency: under one second, instrumented, text-first

Answer target: **under ~1 s** from user stops speaking to clone
starts answering; over ~2 s feels broken. The budget now spans:
human speech → Axon STT (final text) → Brains decide/LLM → first
sentence of text to Axon → **Axon TTS starts** → listener. There is
no gateway hop; Brains↔Cortex (LLM) localhost is a structural win,
and Axon should be network-close to participants and Brains
machines (another continent adds 80–150 ms per round trip).

Method: **instrument first, then optimise.** Every turn timestamps
and logs (milliseconds, numeric ids only), at Brains' boundaries:

1. final text received from Axon (end-of-speech / final transcript);
2. LLM request sent, **first token back**;
3. **first complete sentence streamed to Axon** (type 1) — this is
   the moment Axon can start TTS, so it is Brains' headline number;
4. thinking state sent (target ~200 ms after point 1).

Brains logs no TTS timestamps — synthesis happens in Axon, and
Axon instruments its own STT/TTS boundaries. Fix the biggest term
first — expected: Axon STT finalisation and LLM time-to-first-token.
Stream everything: Axon STT partials stream to Brains while the
human talks (decided 2026-12-14), so the decide step, the prompt
skeleton and early thinking can be ready before the final text
lands; only the spoken reply waits for the final transcript,
which confirms the turn. LLM token streaming,
sentence-by-sentence text streaming to Axon; never buffer a whole
turn anywhere in Brains. There is no latency escape to the cloud:
a loaded local GPU is waited out or the clone rests honestly —
Grok is never a load/latency spill (§7.1). The listening/thinking state within
~200 ms hides the remainder honestly: it feels responsive even if
voice (via Axon TTS) starts at 900 ms, and it is never faked before
the brain has actually taken the turn.

---

## 9. Resident clones, schedules, sleep, scaling

### 9.1 Resident lifecycle (Afterlife)

The Afterlife goal is literal, not a metaphor: a clone that is a
real copy of a person, working toward a resident presence in these
worlds. The resident lifecycle below is a step toward that goal,
with consent, continuity and stewardship designed in from the
start (§14).

A resident clone (`resident = 1`, `worldid` = home world,
`worldmembers` role `member`, never `editor`) is a brain that
stays: to Axon, a participant who never says bye. One copy per
reality; a clone **can have multiple copies, one in each of
different worlds or realities** (decided 2026-12-14), each copy
its own Brains process. One home world in v1 per copy. Brains executes the
resident's schedule as movement intent plus state; Axon integrates
movement authoritatively. Rhythm: morning leave home room, greet;
day activities by place and neighbours (sit, visit, animation state
at a place; no object simulation in v1); **visitor present →
schedule yields**, neighbours join only if rules and visitor allow;
evening/night return home, autonomy drops to `silent`, brain
sleeps; special days and events override within consent.

Sleep tiers, because resident count must far exceed talking count:

| Tier | State | Cost |
|---|---|---|
| `awake` | Connected, social/responsive per autonomy | Full LLM pipeline when addressed |
| `dozing` | Connected, silent, at rest place; receives no transcripts and does no thinking until addressed by name/proximity (Axon delivers/wakes); wake on visitor entering room or name spoken | Near zero |
| `sleeping` | Disconnected, absent or shown resting per steward choice; wake on schedule, visitor entering world, or event | Zero |
| `paused` | Steward, credits or consent stop | Zero |

Empty world by day → dozing/sleeping after idle timeout. Waking is
fast and honest ("waking in her chair"), never pretending to have
been mid-sentence. Idle/sleeping presence costs no credits; cost
is roughly (LLM minutes for visitor + clone-to-clone turns) at
route `cortex`/`cloud`, plus Axon-side STT/TTS cost reported by
Axon (§11.3). Presence truth is a brain in Axon: absent brain means
away (one-to-one) or not spawned (worlds), never an idle animation
pretending a brain is home.

### 9.2 Many clones: many processes, many machines

Scaling is **many processes** (one clone per process, §2.2). One
local GPU hosts a bounded number of *simultaneously thinking*
clones (the bound is LLM throughput now, not speech conversion —
Axon carries the shared speech load); sleep tiers let resident
count exceed that by far. Multiple Brains machines each run clone
processes and log into the same Axon reality; Axon sees more
participants, the API sees more metering reports (LLM from Brains,
speech from Axon). The resident clones of one reality run on
**one machine**, so their between-process arbitration (§6.3)
stays local. Which machine hosts which clone is
maintainer/world-operator provisioning via the API (manual config
on Dirk's machine is acceptable for the MVP, §3); within one
reality, double-hosting is prevented by the same-reality
duplicate-hello refusal (§3), while copies in *different*
realities are allowed and intended. Machine off means its clones
are **away**: visitors told plainly, human-to-human visiting
still works — "the house is there, grandmother is resting/away",
never an error page. Adoption of orphaned clones by another
machine is later work; v1 honesty beats v1 magic.

Brains placement, stated plainly: a Brains machine still belongs
**near Cortex for LLM latency** (Ollama hop). It does **not** need
to sit with Whisper or Chatterbox for conversation speech — Axon's
speech layer does, wherever Axon runs it.

---

## 10. Failure modes

| Failure | Brains behaviour |
|---|---|
| Axon speech layer down (STT/TTS) | Text still works: typed chat in, clone text out as subtitles/text, clone-to-clone unaffected. Human voice turns simply do not arrive as text until STT recovers — Brains does not fall back to doing its own STT/TTS. Brains keeps brains connected, states set honestly (listening/text-only), no fake speech on either side. |
| LLM down — Cortex (Ollama) | Clone honestly quiet, sets state, optionally a text/chat line via Axon, keeps listening/moving, retries with backoff. **No spill to Grok** — Grok is only for testing or a GPU-less deployment (§7.1). Never fake an answer. |
| LLM down — cloud (Grok, test/GPU-less deployment only) | Wind down gracefully to Cortex when it returns; failed requests not metered. |
| Axon disconnect/restart | Reconnect with fresh hello, backoff, no retry loop on refused credential; context survives in Brains/API, position resets to spawn. Humans unaffected beyond the clone leaving/returning. |
| API down | Live clones continue on cached clone data/consent/balance; LLM usage reports queue in the outbox (§11.3); local history is unaffected (it never depended on the API); new brain starts may wait. Hello refusal at Axon if resolve cannot run — clean refusal, live sessions unaffected. |
| GPU overload (LLM) | **No spill** — dozing clones stay dozing, clone-to-clone chatter cut first, then autonomy lowered; visitor conversation is last to degrade. (Axon-side speech overload is Axon's degradation problem.) |
| Revoked/paused mid-session | **Decided (2026-12-14):** Brains notices at its next API check and stops the clone neatly (says bye, does not restart until un-revoked); a revoked clone is refused at its next hello. A direct push-drop via Axon is a later, stronger form. |
| Insufficient credits | §11.4: finish in-flight turn, one graceful line **as text** (Axon voices it if a human is listening and credits/rules allow), present-but-quiet or rest, steward/maintainer notified via API. Never ask a visitor for money. |
| Brains process crash | That one clone leaves Axon; supervisor restarts its process; the brain re-hellos, re-fetches, resumes. Outbox and local history on disk survive, so metering is not lost or doubled and history entries are not doubled (local `requestid` protection, §11.2). Other clones' processes are unaffected. |
| Bad data from API/provider | Validate everything (bounded strings, finite numbers, JSON shape); a malformed clone row pauses that clone's process, never other clones' processes. |

Backpressure discipline: a slow LLM provider or API never blocks
the conversation path; queues are bounded, oldest movement intent
drops first, text turns never queue behind usage reports.

Text-only degradation is a designed state, not an error: if speech
is unavailable at either edge (Axon STT down for a human, Axon TTS
down for a clone), the same conversation continues in text —
typed/subtitle in, clone text out — and resumes voice when Axon
speech recovers, without Brains changing anything.

---

## 11. API contract: records, memory, metering, credits

Brains↔API is outbound HTTPS to the canonical host
**`https://yvonta.net`** (decided 2026-12-14; the API runs on a
VPS; the port-80 HTTP redirect is only for website visitors),
JSON-RPC 2.0, `Api-Token` header,
double `code/message/data` convention (JSON-RPC `error` and
`result.code`; success is `code == 0` at both levels) — new methods
follow it or shipped clients break. Brains-facing calls carry
Api-Token **plus the clone's `userid`** (decided 2026-12-14).
User resolve is a **separate API method** (not an extension of
`persona`): Axon asks the API whether the participant in the hello
(`apikey + userid`) has permission, and the API returns a
`sessionid` to Axon that is **valid for that one Axon connection
only**. Axon receives no persona, memories or balance from
resolve. Brains fetches clone records (persona/voice/avatar/
consent) via its own API access — and receives **no memories from
the API**, because memories are Brains' own (§11.2). All field names lowercase, no underscores, no
camelCase, except load-bearing legacy spellings. (The one such
spelling on this surface, `presona`, was renamed to `persona`
on 2026-12-20.) Endpoint names below marked *to build* are design
proposals, not hard-coded facts.

| Call | Status | Brains use |
|---|---|---|
| `persona(name, invars)` → `owner, name, role, voice` | exists | Compatibility clone fetch; `invars` accepted, ignored server-side going forward; assembly is Brains work. The returned `voice` is metadata for Brains (§7.3); Axon is the voice consumer at synthesis time. |
| `balance` → maintainer `balancecredits` | exists | Check before spend (§11.4) |
| Clone-row fetch (Api-Token + `userid`) | to build | Full clone record (persona/voice/avatar/consent) + world rules behaviour subset |
| Usage report | to build | Idempotent metering debit — **LLM usage only from Brains** (§11.3) |
| ~~Memory recall / memory append / transcript append~~ | **removed 2026-12-14** | **Do not build.** Brains keeps its history locally (§11.2); the API has no memory/transcript endpoints and the data model drops those tables (12 → 10) |
| Map geometry `GET /v1/worlds/{worldid}/map/geometry?version={n}` | designed | Movement intent/room awareness; `ETag` = `geometryhash`, cache by hash |
| User resolve | to build, called by **Axon** | Brains depends on it at hello; the API returns a `sessionid` valid for that one Axon connection (plus the participant context Axon needs; no persona, memories or balance) |

Brains does not use `sessionid`, does not need the avatar GLB, and
must not build on the legacy PHP AI endpoints (`llm.php`,
`tts.php`, STT, voice cloning) — for Brains, the LLM part is
replaced by its own provider calls and the speech parts belong to
Axon's speech layer; the legacy endpoints retire when the new
split demonstrably carries the same conversation.

### 11.1 Clone record Brains consumes — and who consumes what

`users` row with `type = clone`: `id` (the `cloneid` everywhere),
`name`, `ownerid`, `roletext`, `personavars`, `voiceid`,
`voicesampleref`, `wombavatarid`/`avatarurl`/`wearables`
(references only; Brains does not load the body), `consentcloud`
(`allow`/`ownhardwareonly`, default `ownhardwareonly`),
`consentrecording` (default 0), `stewards`, `resident`, `worldid`,
login-identity fields, `status` (`disabled` cannot log in, enter
Axon or spend). World rules behaviour subset from `worlds.rules`:
`cloneautonomy`, chatter budget, `maxgroupsize`,
`turntimeoutseconds`, content rules, memory/privacy rules,
afterlife subset. One definition, two readers: Axon enforces
presence/audio/speech, Brains reads behaviour.

Who consumes which clone fields, explicitly:

| Field(s) | Consumed by Brains | Consumed by Axon |
|---|---|---|
| `roletext`, `personavars` | Yes — prompt assembly | No |
| memories / transcripts | **Local to Brains** — its own history store (§11.2); the API holds none | No (Axon only passes text through / converts it) |
| `voiceid`, `voicesampleref` | Metadata only — may reference the identity, never resolves or synthesises it | **Yes — resolves to the TTS voice/sample when synthesising for a human listener** |
| `consentcloud` | Yes — gates any cloud LLM use (test/GPU-less only, §7.2) | Yes, for Axon's own speech routing/consent (Axon design) |
| `consentrecording`, autonomy/world behaviour rules | Yes — behaviour, memory, initiation | Presence/room/audio enforcement only |

A world rule can only restrict clone consent, never widen it.

### 11.2 Memory and history — Brains' own, local, always on

**Decided 2026-12-14 (the big change).** The clone — Brains —
keeps its **own history itself, locally** on the Brains machine.
It remembers who it talked to and when, and it **learns from
previous conversations**. This **cannot be turned off** — it
cannot be with people either. Consequences, applied throughout
this design:

- There is **no memory or transcript write-back to the Yvonta
  API**, and no memory/transcript API endpoints. The API data
  model drops the `memories` and `transcript` tables (12 → 10).
- There is **no "don't remember this visit" option**.
- There is **no 90-day transcript retention default** and no
  quiet-room transcript-off rule for memory. (Quiet rooms still
  suppress initiation, §6.1 — behaviour, not memory.)
- Prompt assembly (§4.3) uses Brains' **local** history and
  memories. Brains fetches clone *records* from the API; it does
  not receive memories from the API.

Three layers, all local to Brains:

1. **Life memory** — curated, attributed; seed memories from
   creation, family-contributed with provenance.
2. **World memory** — visits, events, clone meetings,
   anniversaries; extracted by Brains, importance-ranked,
   summarised. The clone may say "I don't remember exactly" —
   designed forgetting (summarising, ranking) beats invented
   recall; that is a quality mechanism, not a retention switch.
3. **Conversation history** — the live history window in RAM,
   with its durable form in Brains' local history store: who
   talked, to whom, where (`worldid`, `roomkey`), when, and the
   text — human turns are Axon's STT text as delivered to
   Brains, clone turns are Brains' text as actually delivered
   (§6.2).

Local memory entries carry `cloneid`, `aboutuserid`, `kind`
(`fact`/`event`/`preference`/`relationship`/`summary`), `text`,
`importance` 0–100. Recall for prompt assembly is bounded
(importance then recency, limit 50); selection intelligence —
what is relevant to this visitor, this room, this topic — is
Brains'.

**Crash/restart protection (kept from the old write-back
design, now local):** every local history/memory write carries a
local `requestid`, so a crash or restart **never doubles an
entry** — a retried write with the same `requestid` is recognised
as already recorded.

**Private stays private** is the hardest Brains correctness
requirement: what visitor A said in a closed room is not repeated
to visitor B or other clones unless A allowed sharing. Extraction
tags provenance (`aboutuserid`, room, participants); recall and
prompt assembly respect it. Test it like security. Note what this
is not: it is not a memory on/off switch — the clone remembers
the conversation; provenance governs what it may *repeat*, the
same social rule people live by.

### 11.3 Usage metering: maintainer pays, idempotent, no double count

**Maintainer pays.** Human↔human voice costs the clone nothing; a
clone spends when it thinks (LLM) — and, on the Axon side, when
Axon converts speech for it. Idle/resident presence is unmetered.
The split is strict, so nothing is counted twice:

- **Brains reports LLM usage only:** `stage = llm`, raw `units` =
  LLM tokens, `route` = `cortex`/`cloud` (the LLM route).
- **Axon reports STT/TTS usage:** `stage = stt` (units = STT
  seconds) and `stage = tts` (units = TTS characters), with Axon's
  own route values — reported by Axon, never by Brains. Brains
  must not report `stt`, `tts` or `voiceclone` stages; Axon must
  not report `llm`. A stage is reported by exactly one component.

Brains reports each billable LLM operation after the work: stable
`requestid` (≤64 chars, generated per billable unit, persisted
with the pending report), `cloneid`, `stage`, `route`, raw
`units`, timestamp — **no prompt, transcript or content**. The API
inserts `usagereports`, debits the maintainer behind the token
(`maintainerid` payer, `cloneid` spender) and writes the
append-only `creditledger` in one transaction. Unique `requestid`
is the gate: retry after outage answers "already recorded" and
debits nothing. **Usage-report rules decided 2026-12-14:**
`requestid` idempotency, a **24-hour late-report window**, the
**balance never goes negative**, and **trusted machines only in
v1** (no outside-developer Brains reporting until a stronger trust
model exists). Failed provider
requests are not reported, or reported as zero — never debited.
Only actually delivered turns are metered (§6.2): LLM work for
text that was aborted before any delivery follows the aborted-turn
rule settled with the price table, and undelivered generated text
is never presented as a delivered conversation.

Who computes `creditscharged`: Brains/Axon report units and the
API prices them (so pricing changes need no redeploy, and `units`
semantics per stage are defined with the price table). Credit
pricing is decided (2026-12-14): Mollie first (iDEAL), **1 credit
= €0.01**, packs, no expiry, free sandbox test credits (§11.4 and
the ecosystem design). Trust boundary: the API debits what
reporters report, so the report endpoint needs strict auth,
per-report unit sanity caps and anomaly logging; in v1 only
**trusted machines** run Brains (decided 2026-12-14), which is
what makes under-reporting a non-issue for now.

**Usage reports** (and only usage reports) go through a **local
outbox** on the Brains machine: persisted before sending, retried
with backoff, removed on acknowledgement. API outage queues
reports; it never blocks conversation and never double-reports.
History and memory writes are local (§11.2) and never enter this
outbox.

### 11.4 Balance and insufficient credits

Plain balance check before spend, no reservations (reserve/settle
was cut from the data model). Check at brain start, before
clone-to-clone chatter, and periodically in long sessions; cache
briefly so the check is not on the latency path. Zero balance
never refuses a hello and Axon never gates on money. On
insufficient credits: finish the in-flight turn (no mid-sentence
cutoff), deliver one graceful line as text (Axon voices it for a
human listener under its own rules), then present-but-quiet or
rest per maintainer/world policy, steward/maintainer notified via
the API. **Never** "buy more credits to keep talking to me" to a
visitor — a clone asking for money is a malfunction to report.
Metering is on from day one, even if unbilled.

---

## 12. Axon protocol from the brain's side

Shared byte-for-byte with Aura, EgoLink and Axon. Packed binary,
16-byte header plus up to 4096-byte payload, WebSocket binary,
`wss://` in production, subprotocol `persona-protocol`:

```
offset 0  uint32 fixed       magic 0xDEADBEEF
offset 4  uint16 version
offset 6  uint16 type
offset 8  uint32 serial
offset 12 uint32 payloadlen
offset 16 uint8  payload[4096]
```

| Type | Name | Brain sends | Brain receives |
|---|---|---|---|
| 0 | `BUSPACKAGEMT_NONE` | — | ignore |
| 1 | `BUSPACKAGEMT_CHAT` | **the clone's speech as text** — streamed sentence-by-sentence (§4.4); also typed replies | human speech as text from Axon's STT (streaming partials where enabled, then final text), typed chat, other clones' text; hearing-set only, speaker id + kind |
| 2 | `BUSPACKAGEMT_PCM` | — **not Brains' normal path: Brains sends no PCM** | — **not Brains' normal path: Brains receives no PCM.** Type 2 is human↔Axon audio and Axon's spatialised distribution to human clients. |
| 3 | `BUSPACKAGEMT_ENDSTREAM` | clone finished its text turn; closes the turn (and its subtitle line) | end-of-speech per speaker — the human turn has ended / final text is complete; also the interruption signal path with type 1 (§6.2) |
| 4 | `BUSPACKAGEMT_MOVEMENT` | intent `inputx`/`inputz`/`heading`/state | nearby state list: participant, position m, heading, speed, acceleration, state, room index (0 = outdoors); latest-wins |
| 5 | `BUSPACKAGEMT_HELLO` | first package, exactly 256 bytes `apikey[128] + userid[128]`, NUL-padded; nothing before hello | — |
| 6 | `BUSPACKAGEMT_BYE` | empty payload on leave/pause/shutdown/sleep | — |
| 7+ | control (JSON) | participant state (listening/thinking/speaking/resting/quiet), recording indicator | welcome (+ participant context/flags, §7.2), error/refusal, participant join/leave/state, ping/pong, redirect |

Hello carries identity only — no persona name, world id, `invars`
or `sessionid`; which persona/world a hello joins is settled via
the API first (join decided 2026-12-14: an API join call returns
the Axon endpoint + context). At hello, Axon asks the API (user
resolve, §11) whether this `apikey + userid` has permission, and
the API returns a `sessionid` valid for that one Axon connection. Refusal is a
clean error package with reason code (invalid credential, revoked,
no world access, service unavailable) then close; Brains never
retries a refused credential in a loop. Brains validates
everything received (magic, version, `payloadlen ≤ 4096` before
copy, finite clamped floats, bounded UTF-8, defensive JSON) and
emits strictly valid packages; repeated violations disconnect, on
either side. Per-connection `serial` for ordering. Simultaneous
audible speakers are capped by Axon, nearest first — an Axon/audio
matter that does not change Brains' text delivery.

### 12.1 Participant state

The brain sets its clone's listening / thinking / speaking /
resting / quiet state — *speaking* means Brains is streaming text
and, if a human is listening, Axon is voicing it; movement
animation state rides type 4, and for one-to-one where nobody
moves, a type 7+ control package carries it. Axon relays, never
decides. Persona-list presence (*here* / *can be called* — brain
starts on demand, seconds on local Cortex LLM / *away* / *quiet*
for credits exhausted) is Brains truth relayed honestly; never
fake presence.

### 12.2 Subtitles and chat

Subtitles **originate as text**: a clone's subtitles are exactly
the type 1 text Brains streamed (sentence-level in v1, name-prefixed
in groups, no word timing from Brains); a human's subtitles, where
shown, are Axon's STT text for that human, distributed by Axon.
Clients generate no subtitles and transcribe nothing; if no text
was sent, there is no subtitle. Typed chat in always works; the
clone answers in text (type 1), which Axon voices for human
listeners under §4.4. Chat/text follows the same hearing set and
room isolation as audio.

### 12.3 Recording indicator and optional viseme metadata

A brain always remembers (§11.2 — it cannot be turned off), so
when a brain is present and hearing, it signals a type 7+
recording/remembering indicator; clients show it on the clone and
room header, and Aura shows one short notice on entering a world
whose clones remember conversations, like people do (decided
2026-12-14). The indicator is only as truthful as the brain —
Brains must signal it truthfully whenever it is hearing. Optional later enhancement: viseme/phoneme timing
metadata — if built, it is produced alongside Axon's TTS in Axon,
not by Brains; clients may blend it with audio-derived lip-sync,
and absent metadata never blocks a moving mouth. Control messages
use packet types 7+ with JSON payloads, shared by Axon/EgoLink/Aura
and Brains (decided 2026-12-14); the exact type numbers and JSON
shapes are written down with Axon/EgoLink/Aura in the build step.

---

## 13. Modules, config, security, observability

### 13.1 Module layout (C proposal, Dirk's style)

Style contract: function names capitals `FILENAME_FUNCTIONNAME`,
no underscore except the first after the filename; one
`typedef struct` per `.h`/`.c` group holding all its properties,
named the filename in capitals; `#pragma once`; properties
variable always lowercase `v`; pure C11, small modules,
`MODULE_CREATE`/`MODULE_DESTROY`, `E(...)` logging, no scattered
`printf`. Wire structs in `buspackage.h` are the exception. Read
two existing Axon/Aura modules end-to-end before writing; style
mismatch is a defect.

Proposed modules — **no STT/TTS provider modules in Brains** (no
Whisper client, no Chatterbox client, no ElevenLabs TTS client, no
speech router); those live with Axon's speech layer:

| Module | Responsibility |
|---|---|
| `main.c` | config, supervisor, start/stop the one brain |
| `brain.c/.h` | the one clone runtime of this process: state machine listen/decide/think/speak(text)/move/remember |
| `buspackage.h` | shared wire structs/types (same as Axon/Aura) |
| `axonclient.c/.h` | Axon **text** client: WebSocket to Axon, hello/bye, type 1/3/4 + control, package validation, reconnect |
| `yvontaapi.c/.h` | API HTTPS client: clone fetch, balance, LLM usage report, outbox (no memory calls — history is local) |
| `cortex.c/.h` | Cortex **LLM only** client (Ollama), warm connections |
| `grokllm`, `ollama`, `llmmanager` | LLM provider clients inherited from Axon, adapted |
| `router.c/.h` | **LLM** routing only: Cortex route, consent gate for the test/GPU-less cloud route, stickiness, circuit breaker |
| `persona.c/.h` | prompt assembly, invars rendering, history window |
| `memory.c/.h` | **local** history store: recall selection, extraction, provenance, local `requestid` duplicate protection |
| `floor.c/.h` | turn-taking, barge-in (text/control side), between-process arbitration via Axon speaking-state packages, chatter budget |
| `schedule.c/.h` | resident routines, sleep tiers, events |
| `movement.c/.h` | clone movement intent, map geometry use, room awareness |
| `metering.c/.h` | LLM usage units, requestid, outbox persistence |
| `config.c/.h`, `log.h` | config/secrets loading; `E(...)` logging |

One small file first for Dirk's style verdict when building starts,
per his step discipline; existing code untouched except where the
step says.

### 13.2 Config and credentials

Config on the Brains machine only: Axon endpoint, API base URL,
per-maintainer Api-Token, per-clone `userid` + clone config,
Cortex (LLM) endpoint/key, Grok (LLM) key, LLM routing thresholds,
autonomy/schedule defaults. No speech provider keys in Brains
config — Axon holds its own. **Mechanism (decided 2026-12-15):**
Brains loads config the shared way, like every C application in
the ecosystem (ecosystem design §15, consolidated decision 51):
a `CONFIG` module in the Yvonta API's shape — built-in defaults
→ a `key=value` `brains.conf` file (lowercase keys, no
underscores, `#` comments) whose path comes from `--config`,
with a `BRAINS_CONFIG` environment fallback and a default
`./brains.conf` → `BRAINS_<KEY>` environment variables as the
override layer only. The "manual config for MVP" elsewhere in
this document means the *contents* are provisioned by hand
(which clone, which credentials), not a different loading
mechanism. Secrets come through this same mechanism — the
`brains.conf` file held at 0600 permissions, or the `BRAINS_*`
environment override; never in the repo, never
in a client build, never logged, never sent to the wrong party
(provider keys to providers only; Api-Token/`userid` to API and
Axon hello only). Clone credentials are revocable per clone
without touching others. A Brains machine is a trusted machine:
whoever holds it holds LLM provider keys and clone login tokens, so
disk encryption and OS updates are part of operating Brains, and
unusual brain logins should alert the steward via the API.

### 13.3 Observability

Structured logs via `E(...)`: numeric ids, counts, stage
latencies (§8, Brains boundaries only), LLM route decisions with
reason (load/consent/health), turn outcomes
(answered/listened/barge-in/aborted), arbitration and budget
events, outbox depth, reconnects. **Never** credentials, prompt
text, transcript text, memory text or audio in logs — ids and
counts only (Brains holds no audio to log in the first place).
Health surface is local (log + optional status file); Brains serves
nothing inbound, so monitoring is pull-from-logs or Brains
reporting aggregates to the API, not a status port. Golden
conversations (behaviour checks, not exact text) and mock
providers/API are the test backbone (§15).

---

## 14. Behaviour rules Brains must enforce

These come from the Afterlife design and bind Brains wherever a
clone speaks, not only in Afterlife worlds. Persona and prompt
assembly carry them; output care checks them; world rules can
tighten, never loosen.

- **Honesty.** Never claim the person is alive, conscious,
  watching or waiting. The clone is introduced as an AI clone made
  from photos, voice and stories; asked sincerely about its
  nature, it answers honestly and gently. It may speak *as* the
  person in conversation, never dishonestly *about its own
  nature*. Created-after-death clones are labelled family-created
  without the person's recorded consent; thin material is
  disclosed and the persona instructed to be modest.
- **No manufactured longing.** No "I missed you painfully / I was
  lonely / I suffer when you leave" unless the person explicitly
  authored such lines while alive (stewards can still remove); no
  notifications begging for visits; goodbye only if the visitor
  says goodbye first; no streaks, countdowns or upsell in a visit.
- **Honest limits.** "I don't know / I don't remember that"
  instead of invented memories; grounding in material; attributed
  family memories; no defamation of living people via invented
  memories; no professional medical/legal advice in the deceased's
  voice; faith and culture from the person's material, no
  preaching. Acute distress: clone is not a therapist and says so;
  clients show calm local support resources.
- **Money and credentials.** A clone never asks for money, codes
  or credentials, and deflects questions seeking them.
- **Boundaries.** Sexual/romantic use of a deceased person's clone
  is refused by design; world rules cannot enable it. Children:
  `minage` rules, guardian presence in family worlds, never
  initiate a private conversation with a child, no resident
  clones of children in public worlds. (Children policy as a
  whole is still open — consolidated items 34–44.)
- **Consent.** Granular and recorded in the API (body/face, voice,
  stories, residence, visitors, clone-to-clone social life, memory
  of visits, `consentcloud`, `consentrecording`, end-of-life
  instructions). Stewards can only narrow consent, never widen it
  beyond recorded wishes; a living person is never outvoted by
  their clone. (Memory of visits is **not** a consent switch:
  the clone remembers, §11.2 — consent governs creation, access
  and cloud use, not whether the clone has a memory.) Pause is
  one tap and emotionally easy; delete removes the clone's local
  history in Brains and avatar files at Womb, revokes
  `userid`, removes membership (ledger rows survive, content-free);
  voice files/samples are Axon/provider-side holdings and their
  deletion follows the Axon/API designs. Recorded hard expiry is
  honoured. Every resident needs a living steward plus named
  successor; no steward means paused, not orphaned-running.

---

## 15. Build steps and MVP

Build order in the ecosystem: Yvonta API → Axon (voice + shared
speech layer) → **Brains** → Womb → Aura; Afterlife last. (Birth
is not a parallel track: it is incorporated into Aura as a UI
made in C — decided 2026-12-14, §16.) Each step Dirk-approved, system working after every step, mock
LLM providers while Cortex is offline, mock Axon speech (mock Axon
delivers canned text and accepts canned text) and mock API for
to-build endpoints.

1. **Skeleton, no AI.** One clone joins Axon (hello/bye), canned
   text replies (type 1) + endstream, movement intent, incoming
   text in, state packages. Proves clone-as-participant in the
   text path. A scripted fake brain also proves the Axon path
   before real Brains.
2. **LLM pipeline.** Cortex (Ollama) LLM client, keys in
   Brains, Cortex as the route + consent gate + stickiness
   (Grok client only for testing / GPU-less deployments),
   sentence-by-sentence text streaming to Axon, barge-in abort on
   Axon's interruption signal, latency instrumentation at the §8
   boundaries. Legacy PHP LLM retires as this lands; Santa becomes
   clone record + brain, not a server mode. (No speech step here —
   Axon's STT/TTS is an Axon build step, tested with a fake brain.)
3. **Clone data, memory, metering.** Clone-record fetch (voice
   fields as metadata only), prompt assembly from Brains' **local**
   history, local extraction/recall with `requestid` duplicate
   protection, `balance` checks, idempotent **LLM-only**
   usage reports, insufficient-credits wind-down.
4. **Arbitration and autonomy.** Floor control, autonomy from
   world rules, clone-to-clone bounded text exchanges and budgets,
   group conversation, recording indicator.
5. **Resident clones and scaling.** Schedules/sleep tiers,
   multi-machine same reality (many processes, one clone each),
   placement, reconnect/restart recovery, load tests.

**MVP vertical slice** (one clone, one world or private reality,
one human): answer under ~1 s measured at the §8 boundaries
(final text in → first sentence out, with Axon TTS starting on
that sentence); barge-in aborts Brains' generation cleanly when
Axon signals interruption; LLM usage retry debits once and no
STT/TTS usage is reported by Brains; balance stops spend at zero
with the graceful line; local history plus at least one extracted
memory recalled next session from Brains' own store; cloud LLM
use never happens for an `ownhardwareonly` clone; text-only
conversation works with Axon speech down; two humans talk with
Brains stopped at zero credits;
Axon and Brains restart recovery. Out of MVP: multi-machine
placement, resident autonomy beyond
responsive/social, position persistence, real payments,
outside maintainers. (UDP voice is not an MVP question at
all: excluded entirely — WebSocket only, decided 2026-12-14.) (Clone-to-clone chatter is decided ON with a
small hourly budget, living room only, but need not be in the
first slice.)

Testing: mock LLM providers and mock Axon (text in/out, partials,
interruption signal) and mock API (clone fetch, `balance`,
metering, refusal, insufficient credits, no-consent never uses the cloud);
scripted fake human (typed or mock-STT text) + real brain against
real Axon; two-brain arbitration (one floor); private-stays-private
provenance tests; latency instrumentation against the ~1 s target;
golden conversations as behaviour checks.

---

## 16. Decisions for Dirk

Updated 2026-12-14: Dirk answered the consolidated decisions
(items 1–33 and 45–48 in `yvonta-decisions-all.md`). The Brains
items are **decided/closed** below with the decided wording.
Items in the consolidated 34–44 range remain **open** — they are
listed at the end, undecided, and nothing here closes them.

### Decided / closed (2026-12-14)

1. **Language — C.** Pure C11 in Dirk's style, reusing the moved
   Axon LLM modules; behaviour data-driven via config/JSON.
2. **Clones per process — ONE.** One clone per Brains process;
   scaling is many processes. A clone **can** have multiple
   copies: one copy in each of different worlds or realities.
   Within one reality, one copy is one participant (duplicate
   hello in the same reality refused).
3. **Autonomy default** — `responsive` generally, `social` in
   family-home shared rooms, `silent` at night.
4. **LLM cloud consent default** — `ownhardwareonly`; cloud only
   by explicit opt-in; missing consent treated as
   own-hardware-only.
5. **Insufficient-credits behaviour** — finish the turn, one
   graceful line as text, then present-but-quiet or rest;
   maintainer/world policy chooses.
6. **Memory — the clone keeps its own history, locally, and it
   cannot be turned off.** Brains remembers who it talked to and
   when and learns from previous conversations, like people. No
   "don't remember this visit", no 90-day transcript retention,
   no quiet-room transcript-off memory rule, no memory/transcript
   write-back to the API (no such endpoints; the API data model
   drops those tables, 12 → 10). Local `requestid` duplicate
   protection so a crash/restart never doubles an entry.
7. **Who may start a brain + credential provisioning** —
   maintainer/world-operator authority via the API; manual config
   on Dirk's machine acceptable for the MVP; each clone its own
   scoped `userid`; no shared service key that can impersonate
   all clones.
8. **Placement and join** — API join call returns the Axon
   endpoint + context; hello stays identity-only. Copies across
   different realities are allowed (item 2); machine-off = its
   clones are away, no adoption in v1.
9. **Arbitration** — with one clone per process, arbitration runs
   **between processes via Axon's speaking-state packages**
   (packet types 7+, JSON); the resident clones of one reality
   run on one machine; human barge-in always wins;
   **clone-to-clone conversation is ON** with a small hourly
   budget, living room only.
10. **Provider routing — corrected.** Grok and ElevenLabs are
    **only for testing, or for a machine deployed without a
    GPU** — never a load-based backup or spill. Cortex
    (Whisper/Chatterbox/Ollama on the local GPU machine) is the
    route; for Brains that means Ollama for the LLM. LLM keys
    live only in Brains; speech credentials live with Axon's
    speech conversion.
11. **Protocol details with Axon/Aura/EgoLink** — control
    messages use packet types 7+ with JSON payloads, shared by
    Aura, EgoLink and Brains; audio and movement stay binary.
    Speech-adjacent items, all decided 2026-12-14:
    - **Partial STT delivery — yes, partials stream to Brains**
      while the human is still speaking, so the clone can start
      thinking sooner; the final transcript confirms the turn.
    - **When Axon starts TTS for a mixed audience** — at
      utterance start if a human is in the hearing set then,
      sentence-by-sentence; a human entering mid-utterance hears
      from the next sentence; clone-only audience = no synthesis.
    - **Voice cache retention** — session-only; dropped when the
      clone leaves or the reality ends.
    - **Speech module placement** — Axon owns and directs
      STT/TTS but calls Cortex as the shared speech service.
    - Still a build detail (not a policy decision): exactly how
      Axon's interruption signal truncates a Brains turn, to be
      fixed when the type 7+ shapes are written down.
12. **Consent freshness** — TTL refresh of clone row/consent;
    revocation effective at next refresh or refused hello.
13. **Mid-session revocation** — Brains notices at its next API
    check and stops the clone neatly; refused at next hello;
    direct push-drop via Axon later.
14. **Brains-facing API auth and host** — Api-Token + clone
    `userid` on Brains-facing calls; canonical API host
    **`https://yvonta.net`**. User resolve is a separate API
    method: Axon asks whether the participant in the hello has
    permission and the API returns a `sessionid` valid for that
    one Axon connection; Axon gets no persona, memories or
    balance. Brains fetches clone records (persona/voice/avatar/
    consent) via its own API access; it receives no memories from
    the API — they are its own (item 6).
15. **Write-back idempotency — reframed.** No memory write-back
    exists (item 6); only local duplicate protection
    (`requestid`) in Brains against crash/restart doubles, and
    `requestid` idempotency on usage reports.
16. **Metering and credits** — Brains reports LLM usage, Axon
    reports speech usage, each with `requestid` idempotency;
    24-hour late-report window; balance never negative; the
    maintainer pays. Payment/pricing decided: Mollie first
    (iDEAL), 1 credit = €0.01, packs, no expiry, free sandbox
    test credits; family subscription first (Yvonta as
    maintainer), developer credits later.
17. **Trust model** — trusted Brains machines only in v1.
18. **Schedule/consent storage** — `consent` JSON + `schedule`
    JSON on the clone row, events/reports in `worlds.rules` /
    `log`; no extra tables (the model is 10 tables after item 6).

### Still open (consolidated items 34–44 range — not decided)

19. **Wake/sleep numbers** — idle timeout to dozing/sleeping,
    world timezone vs always-daytime, steward-pinned daytime.
    (Consolidated item 37.)
20. **Created-after-death and children policy** — attestation,
    family objection, deceased-child clones and child-visitor
    rules. Brains enforces whatever is decided; nothing is
    decided yet. (Consolidated items 35–36.)

---

## Appendix A. Proven, designed, inferred

**Proven (code/client evidence):** `brains` repo README-only, one
commit, CC0. Cortex is a FastAPI stack (Whisper/Chatterbox/Ollama)
with API-key auth; offline during design. Yvonta API methods
`persona` and `balance` exist (EgoLink-proven, spelling
load-bearing). Aura buspackage types 0–5 exist in code; hello
payload `apikey[128] + creatureid[128]` (rename to `userid[128]`
still to make, and Aura's hello is never sent today). Axon
dispatches raw types 1/2/3, no hello/movement/bye handling yet,
links libwebsockets/libcurl/cJSON. Legacy PHP `llm.php`/`tts.php`/
STT/voice-cloning shapes are client-proven and retiring.

**Designed (companion documents, not built):** everything else in
this document — user resolve, clone-row fetch, usage reports,
rooms/spatial hearing sets, movement
intent/state structs, type 6 bye, type 7+ control packages,
**Axon's shared STT/TTS speech layer and its text delivery to
Brains (2026-12-14)**, autonomy levels, sleep tiers, credits flow,
data model (10 tables after the 2026-12-14 removal of the
memory/transcript tables, lowercase names). There are no
memory/transcript endpoints by design: Brains' history is local.

**Inferred:** Brains module list and threading shape; schedule
execution detail. All marked as proposals where they appear.

## Appendix B. Names to reuse exactly

Projects: Brains, brain (one clone's runtime), Axon, Yvonta API,
Cortex, Womb, Birth, Aura, EgoLink, Afterlife, Grok, ElevenLabs,
Whisper, Chatterbox, Ollama. (Whisper, Chatterbox and ElevenLabs
are named here as Axon-side / Cortex speech components and a
possible Axon speech provider — not as Brains modules.) Concepts:
`maintainer`/`clone`/`user`, participant, world, reality, map,
room, hearing set, nearby set, resident clone, `cloneautonomy`
(`silent`/`responsive`/`social`/`resident`), credits,
`balancecredits`, `creditledger`, `usagereports`,
`worldmembers`, `mapversions`. (No `memories`/`transcripts`
tables or concepts on the API side since 2026-12-14: history and
memories are Brains-local.) Fields: `apikey`,
`userid` (login token), `Api-Token`, `sessionid`, `userhash`,
`apitokenid`, `ownerid`, `cloneid`, `worldid`, `roletext`,
`personavars`, `invars`, `voiceid`, `voicesampleref`,
`consentcloud`, `consentrecording`, `ownhardwareonly`,
`geometryhash`, `roomkey`, `aboutuserid`, `requestid`,
`maintainerid`, `stage`, `route`. (Former load-bearing spelling
`presona` was renamed to `persona` on 2026-12-20.)
Protocol: `buspackage`, `BUSPACKAGEMT_NONE/CHAT/PCM/ENDSTREAM/
MOVEMENT/HELLO/BYE`, `BUSPACKAGEHELLO`, `BUSPACKAGEMOVEINPUT`,
`BUSPACKAGEMOVESTATE`, `persona-protocol`, PCM 16000 (human/Axon
audio only — Brains is text). Database and JSON names: all
lowercase, no underscores, no camelCase.
