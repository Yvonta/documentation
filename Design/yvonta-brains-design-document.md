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

> **Revision 2026-12-13 — Brains designed (Dirk).** The last
> undesigned project. Axon is a voice-communication server only, the
> Yvonta API is user stuff and sessions only, and **all AI lives in
> Brains**: a clone client that runs on a local machine on top of
> Cortex, logs in to Axon as a clone participant, hears the room,
> decides when to speak, thinks, speaks back, moves the clone's
> body, remembers, and reports usage metering. This document designs
> Brains itself: runtime, turn-taking, provider routing, latency,
> scaling, failure modes, modules, protocol, MVP, decisions.

---

## 1. What Brains is

One line: **Brains are the minds in the room.** The Yvonta API is the
registry, Axon is the room and the air in it, Womb makes the body,
Aura and EgoLink are the eyes and ears of the humans — and Brains is
where a clone actually listens, decides, thinks and speaks.

A **brain** is one clone's live runtime inside Brains. It logs in to
Axon as a participant, exactly like a user: hello type 5 with the
clone's own `apikey + userid`. There is no special brain protocol and
no privileged channel. To Axon, a clone is indistinguishable in kind
from a human — a participant with a position, a voice stream and
movement intent. That is deliberate: Axon stays a dumb, fast voice
server, and everything smart is testable, replaceable and scalable on
the Brains side.

Brains runs **on top of Cortex on a local machine** (Dirk's GPU
machine), co-located with Whisper, Chatterbox and Ollama so the AI
hops are localhost, not network. It is **outbound-only**: no inbound
ports, works behind NAT and a home firewall. Its connections are:

- WebSocket to Axon — one per live clone participant;
- HTTPS to the Yvonta API — clone data, memories, balance, usage
  reports, transcript/memory write-back;
- local calls to Cortex — STT, LLM, TTS, voice cloning;
- HTTPS to Grok and ElevenLabs — backup only, when local load
  requires it and the clone's consent allows it.

Nothing connects into Brains. The API never calls Brains and never
depends on its source IP; anything Brains must learn (consent
change, revocation, balance) is pulled by Brains.

What Brains never does:

- render anything, or load a GLB (Womb/file service serves bodies to
  clients; Brains needs identity, persona, voice and memory only);
- store the record of truth (the API/MariaDB does; Brains caches);
- decide identity or balance (it asks the API);
- serve inbound requests of any kind;
- put AI into Axon or the API by the back door — no package type
  asks Axon to think, and no API endpoint proxies a provider.

### 1.1 Proven vs designed

Honest state, 2026-12-13: the `brains` repository is README-only —
public, CC0, one commit, `.gitignore`, `LICENSE` and a README saying
"Your next life begins with an upload". No Brains code exists.
Cortex exists (FastAPI; Whisper/Chatterbox/Ollama) but was offline
during design, so Brains is designed and first tested against mock
providers. Of the API surface Brains needs, only `presona` and
`balance` exist today (client-proven via EgoLink); clone-row fetch,
memory recall/append, transcript append, usage report and user
resolve are API finishing work with shapes designed in the companion
documents. Axon today dispatches raw types 1/2/3 with no hello,
movement or bye handling yet. Appendix A separates proven, designed
and inferred.

---

## 2. Language and runtime shape

### 2.1 Proposal: C, in Dirk's style

Brains is proposed as **pure C11**, matching Axon, Aura and the
planned standalone Yvonta API, reusing the modules that move out of
Axon (`grokstt`, `grokllm`, `ollama`, `elevenlabstts`,
`chatterboxtts`, `llmmanager`) and the libraries Axon already links:
libwebsockets for the Axon socket, libcurl for API/provider HTTPS,
cJSON for JSON. Dirk's style contract applies in full (§13).

The honest trade-off: Brains is the most logic-heavy project in the
ecosystem — prompt assembly, memory extraction, arbitration,
schedules, routing policy. Python would iterate faster on that logic
and sits next to Cortex's FastAPI. But Python would be a second
language island in a C ecosystem, reuse none of the Axon modules,
complicate many-clones-per-process concurrency, and Dirk would be
maintaining a style he did not choose. The logic-heavy parts are
mitigated by making behaviour data-driven where it changes often:
prompt templates, world-rules interpretation, autonomy parameters
and routing thresholds live in config/JSON, not compiled constants,
so tuning a clone's behaviour does not mean recompiling Brains.

**[DECISION 1]** C as proposed, or Python next to Cortex. The Axon
protocol and API contract are identical either way; this document
assumes C.

### 2.2 Process shape: many brains per process

One Brains process hosts **many brains** — proposal: tens of clones
per process, bounded by simultaneously *talking* clones, not by
resident count (sleeping/dozing clones cost almost nothing, §9).
Each brain is a state machine with its own Axon connection, hearing
buffers, history window and turn state; a failure in one brain
(abort its turn, drop its connection, restart that brain) must not
take the process or the other clones down. Process-per-clone is
rejected for v1: a family home with three residents plus visitors'
clones would be process soup, and arbitration between clones in one
reality is far simpler inside one process (§6.3).

Concurrency model, proposal: one event thread per brain for its
Axon socket and turn state machine, plus a shared worker pool for
provider calls (STT/LLM/TTS are network waits, not CPU, from
Brains' side; the GPU work happens in Cortex or the cloud). Audio
paths never block on API calls: memory write-back and usage reports
go through a local outbox queue (§11.3). Exact threading is a build
step detail; the contract is per-brain isolation and no global lock
on the voice path.

### 2.3 What one brain holds in RAM

- identity: numeric clone `users.id`, name, maintainer id, world id;
- clone record cache: `roletext`, `personavars`, `voiceid`,
  `voicesampleref`, consent flags, stewards, autonomy ceiling;
- recalled memories (bounded selection) and the live history window;
- hearing state: per-speaker audio buffers, who is nearby, room key,
  participant states;
- turn state: listening / thinking / speaking, floor holder,
  interruption flags;
- route state: current provider route (`cortex` or `cloud`) and
  stickiness, balance cache, chatter budget counters;
- pending outbox items: usage reports, transcript batches, memory
  appends not yet acknowledged by the API.

Nothing in RAM is the record of truth. A Brains restart loses live
history windows and in-flight turns; clones leave Axon (leave
updates to others), reconnect with fresh hellos, re-fetch clone data
and memories, and continue. Humans and Axon are unaffected.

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
| Provider keys | Brains to Cortex/Grok/ElevenLabs | config/secret store on the Brains machine only | provider calls; never Axon, API, clients or logs |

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
- a clone is embodied by **exactly one brain in exactly one
  reality at a time** — duplicate hello is refused (exact rule
  **[DECISION 8]**), so two Brains machines can never double-embody
  grandmother.

How clone credentials are provisioned to a Brains machine without a
human pasting tokens — maintainer/world-operator authority via the
API, never hardcoded — is **[DECISION 7]**. Until then, manual
config on Dirk's own machine is acceptable for the MVP, and the
design must not bake that in as the only path.

---

## 4. The per-clone runtime: listen, decide, think, speak, move, remember

Each brain runs the same loop. The shape is inherited from Axon's
current `app.c` pipeline (streaming, sentence-level), moved to where
it belongs: per clone, in Brains.

### 4.1 Listen

The brain consumes hearing-set audio from Axon: per-speaker PCM
16000 streams (s16le mono 16 kHz, no codec negotiation anywhere in
the ecosystem), each chunk carrying speaker participant id, sequence
and distance/gain information in the sub-header (§12). Axon applies
per-recipient spatial gain; the brain hears what a participant at
the clone's position would hear, and uses speaker id plus distance
to normalise for STT. Whether Brains additionally receives pre-gain
audio for STT quality is **[DECISION 11]** — proposal: gained audio
plus distance metadata in v1, because a brain that hears better than
a human at the same spot breaks the room illusion and the privacy
story.

Hearing is architecture, not policy: human voice reaches AI **only**
through a clone brain in the hearing set. No brain in earshot means
no STT, no transcript, no memory, no credits. Rooms are hard audio
boundaries enforced by Axon from authoritative position; a brain
cannot eavesdrop, fake its room, or turn up a distant conversation.

Per speaker, the brain buffers audio and runs turn detection:
end-of-speech package type 3 (PTT release / VAD end from the
client), local VAD, and silence timeout, whichever the speaker's
client provides. Streaming STT partials run while the human is
still talking where the provider supports it (Whisper in Cortex,
Grok in cloud), so the final transcript is nearly ready at speech
end. Typed chat (type 1) enters the same turn pipeline as a
transcript with no STT stage. A dozing resident clone (§9) runs
only cheap local VAD/wake checks — STT off — until addressed by
name or proximity.

Echo discipline: the brain must never trigger on its own voice
coming back through a human's microphone. Aura layers headphones
prompt, ducking and half-duplex fallback; Brains' side is
barge-in design (§6.2): known own-output timing, energy comparison,
and not treating its own subtitle text echoed back as a new turn.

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
(target within ~200 ms of speech end, §10), so Aura/EgoLink can
animate nod/blink/thinking while the answer is generated. Brains
sets state truthfully; Axon relays and never decides; clients never
invent a thinking state the brain did not send. Silence plus
listening idle is the honest fallback.

### 4.3 Think: prompt assembly in Brains

Prompt assembly is Brains work, identical for every clone it runs.
The API returns raw records; Brains renders. The assembled prompt
contains, in order of stability:

1. system frame: what a clone is, honesty rules (§14), world
   content rules, language;
2. persona: `roletext` plus `personavars` from the clone row,
   rendered with `invars` — location, room, clothing, datetime,
   conversation partner, nearby participants;
3. memories: bounded selection recalled from the API (importance
   and recency, provenance respected, §11.2), attributed where
   family-contributed ("your mother told me…");
4. live history window: this conversation so far, including turns
   the brain heard but did not answer;
5. the current turn.

The LLM streams tokens (Ollama in Cortex, Grok in cloud). Brains
never sends the maintainer Api-Token or clone `userid` to a
provider, and what leaves to the cloud is exactly the assembled
prompt plus heard voice — which is why cloud consent is enforced
here (§8). History hygiene is a quality duty: correct vars, clean
turn boundaries, interrupted turns marked as interrupted, no
leaking one visitor's private-room words into another visitor's
prompt (§11.2).

### 4.4 Speak: sentence-by-sentence TTS pipelining

The brain sentence-splits the LLM token stream and starts TTS on
the first complete sentence while the LLM generates the rest —
the single biggest perceived-latency win (§10). TTS is Chatterbox
with the clone's voice mapping (`voiceid` → Chatterbox sample via
`voicesampleref`, held Brains/Cortex-side, never in MariaDB) or
ElevenLabs voice id in cloud. Output is **PCM 16000** streamed into
Axon at full volume; Axon applies distance gain per recipient.
Legacy MP3 TTS output must never enter the Axon path.

Subtitles ride alongside as chat type 1, sent before or with the
audio, sentence-level in v1, name-prefixed in groups. Clients
generate no subtitles and transcribe nothing; if a brain sends no
subtitle, there is none. Speaking state gates the client-side
mouth; **lip-sync v1 is audio-derived in Aura** for all speakers,
so Brains owes no viseme stream. Optional viseme/phoneme timing
metadata as a type 7+ enhancement is designed in §12.3 — clients
may blend it when present and in sync, ignore it when absent;
never a requirement for a moving mouth.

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

### 4.6 Remember

During the session, in small batches, and at bye, the brain writes
back through dedicated API endpoints: transcript appends (clone,
speaker, world, `roomkey`, text, time) and extracted memories
(fact/event/preference/relationship/summary, importance,
provenance). Only what consent and retention policy allow, only
conversations the brain could hear. Selection and extraction
intelligence is Brains'; storage, retention and expiry enforcement
are the API's. Detail in §11.

---

## 5. One conversation, end to end

1. Brain starts (on demand, by schedule, or resident): fetch clone
   row + consent + world rules behaviour subset + recalled
   memories from the API; check maintainer balance.
2. Connect WebSocket to Axon (`persona-protocol` subprotocol),
   send hello type 5 `apikey + userid` as the first package,
   nothing before hello.
3. Axon forwards the pair to API user resolve; on success the
   clone joins its reality (private reality for one-to-one, world
   reality for Afterlife), spawns, and Brains receives welcome:
   participant id, display identity, world, spawn position/state,
   map version + `geometryhash`.
4. Human speaks; Axon relays per-speaker PCM to the hearing set;
   brain buffers, runs STT partials, sees end-of-speech type 3.
5. Decide: addressed, autonomy allows, floor free, budget and
   balance allow → set thinking state (~200 ms), assemble prompt,
   stream LLM, sentence-split, stream TTS PCM + subtitles into
   Axon; Axon gains per recipient; clients lip-sync from audio.
6. Barge-in or completion: turn closes, end-of-speech relayed,
   state back to listening/idle; transcript of what was *actually
   played* queued for write-back; usage report queued (§11.3).
7. Idle: autonomy/schedule behaviour (§6.4, §9) — greet, join,
   wander, doze. Bye type 6 (empty payload) on shutdown, pause,
   revocation learned, or schedule sleep; disconnect without bye
   is equivalent.

---

## 6. Turn-taking, barge-in, arbitration, autonomy

This is the hardest Brains logic and the part no other component
can do: Axon relays, clients render, only brains decide who speaks.

### 6.1 Floor discipline (one brain)

- Do not speak over a human mid-sentence; a clone that talks over
  visitors is broken, however good its sentences are.
- Yield when interrupted (§6.2), respect world-rule turn timeouts
  (`turntimeoutseconds`), cap own turn length by autonomy and
  context — a responsive clone answers, it does not monologue.
- In a group, answer the person who addressed the clone; if two
  humans talk to each other, listen and remember, do not insert.
- Silence is a designed state: in a quiet room or at a memorial
  place the clone sits with the visitor and does not fill silence.

### 6.2 Barge-in

Human barge-in always wins; clones yield to visitors mid-sentence.
On detected barge-in (human speech energy + end-of-speech
discipline, not own-echo, §4.1) the brain **actually aborts**
provider TTS/LLM streams — or it pays for unheard audio — truncates
the turn, marks the interruption in history, meters only what was
used, and transcripts keep what was actually played, not what was
generated. The interrupting human's turn then runs through the
normal decide path; often the right answer is short ("sorry — go
on") or simply listening.

### 6.3 Arbitration between brains

Clones must not all speak at once, loop forever, or burn credits
chattering to an empty room. Rules:

- **One floor-holder per conversation group.** Other brains listen;
  their history windows still receive the transcript, so a clone
  that joins later knows what was said.
- Bounded exchanges: maximum turns, then cooldown; topic seeded
  from shared memory or world events, not free-running improv.
- Pairing prefers relationship memory (`memories.kind =
  relationship`: spouses, friends, neighbours) over random pairs;
  a clone does not confide in a stranger clone.
- `chatterbudgetperhour` per reality is a hard cap in turns and
  credits, with a maintainer balance check before clone-to-clone
  spend; empty world plus no budget means clones rest quietly.
  Clone-to-clone chatter is the first cut when balance runs low.
- A visitor joining a clone conversation is included naturally;
  witnessable at distance volume via the hearing set. No clone-only
  secrets from stewards — same transcript retention and access as
  visits.

Arbitration channel: brains in one process arbitrate in-process.
Across Brains machines, coordination is **inside Brains** —
peer-to-peer between machines or a per-reality coordinator brain —
**never in Axon** (Axon must not grow a speaking scheduler).
Sharding placement by world (§9.2) keeps most arbitration local.
Exact cross-machine mechanism is **[DECISION 9]**; v1 proposal:
one Brains machine per reality's resident clones, so arbitration
is in-process and the channel question is deferred honestly.

### 6.4 Autonomy levels

Set per world (`cloneautonomy` in `worlds.rules`), enforced by
Brains, never Axon; a steward can lower a clone's level, never
raise it above the world level. A world rule can only restrict
clone consent, never widen it.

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

## 7. Providers: Cortex primary, Grok/ElevenLabs backup

### 7.1 Routing

Brains calls providers directly; there is no proxy anywhere.
**Cortex is primary** — Whisper STT, Ollama LLM, Chatterbox TTS and
voice cloning, on the same local machine. **Grok (STT/LLM) and
ElevenLabs (TTS) are backup depending on local GPU/CPU load.**
Routing is per stage (STT, LLM, TTS can spill independently) with
**session stickiness**: a conversation does not change voice or
brain mid-conversation because a threshold wobbled. Health signals
(local queue depth, GPU memory, provider latency/error rate) and a
circuit breaker per provider prevent retry storms; spill thresholds
are config, tuned by measurement, **[DECISION 10]**.

Warm persistent keep-alive connections Brains→Cortex and
Brains→cloud; no per-request TLS handshake on the latency path.
PCM 16000 at both edges: into STT, out of TTS. Provider keys live
only in Brains config/secret store (§13.2). Retries only when safe:
no double provider spend, no double metering; a failed provider
request is not reported and never debits.

### 7.2 Consent gates routing

Clone data leaves to cloud providers **from Brains**, so the
consent flag stored in the API is enforced in Brains routing:
`consentcloud = ownhardwareonly` (the data-model default) means
Cortex only, however loaded — the clone waits or rests rather than
spills. `consentcloud = allow` permits backup. Missing or unknown
consent is treated as own-hardware-only. Proposed Afterlife
default: `ownhardwareonly`, cloud opt-in. No training on clone
material ever; cloud is inference only. Consent is read with the
clone-row fetch and refreshed on a TTL; revocation stops future
spill from the next refresh — freshness TTL is **[DECISION 12]**.

### 7.3 Voice

`voiceid` + `voicesampleref` on the clone row map in Brains to a
Chatterbox sample (local) or an ElevenLabs voice id (cloud).
Voice cloning is a Brains/provider flow: sample in, named voice
out, reference stored on the clone row via the API; samples live
Brains/Cortex-side, never in MariaDB. Voice consent is the
sharpest consent (§14); a clone without voice consent speaks in a
neutral voice or not at all, per steward setting. Route switch
must not audibly change the person: same voice identity both
routes, or stickiness keeps the conversation on one route.

---

## 8. Latency: under one second, instrumented

Answer target: **under ~1 s** from user stops speaking to clone
starts answering; over ~2 s feels broken. The budget spans speaker
→ Axon relay (10–40 ms under load, event-driven, never batched) →
Brains → Cortex/cloud → Brains → Axon → listener. There is no
gateway hop; Brains↔Cortex localhost is the biggest structural
win, and Axon should be network-close to participants and Brains
machines (another continent adds 80–150 ms per round trip).

Method: **instrument first, then optimise.** Every turn timestamps
and logs (milliseconds, numeric ids only):

1. speech end heard in Brains (end-of-speech / VAD);
2. STT final transcript ready;
3. LLM request sent, first token back;
4. first complete sentence to TTS, first TTS audio back;
5. first PCM package into Axon;
6. thinking state sent (target ~200 ms after point 1).

Fix the biggest term first — expected: LLM time-to-first-token and
TTS start. Stream everything: STT partials while the human talks,
LLM token streaming, sentence-by-sentence TTS pipelining; never
buffer a whole turn anywhere in Brains. Load routing is also
latency-aware: a loaded local GPU that would answer in 3 s is
worse than a consented cloud spill that answers in 0.8 s — subject
always to §7.2 consent. The listening/thinking state within
~200 ms hides the remainder honestly: it feels responsive even if
voice starts at 900 ms, and it is never faked before the brain has
actually taken the turn.

---

## 9. Resident clones, schedules, sleep, scaling

### 9.1 Resident lifecycle (Afterlife)

A resident clone (`resident = 1`, `worldid` = home world,
`worldmembers` role `member`, never `editor`) is a brain that
stays: to Axon, a participant who never says bye. Exactly one
reality at a time, one home world in v1. Brains executes the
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
| `awake` | Connected, social/responsive per autonomy | Full pipeline when addressed |
| `dozing` | Connected, silent, at rest place; STT off until addressed by name/proximity (cheap local VAD/wake check); wake on visitor entering room or name spoken | Near zero |
| `sleeping` | Disconnected, absent or shown resting per steward choice; wake on schedule, visitor entering world, or event | Zero |
| `paused` | Steward, credits or consent stop | Zero |

Empty world by day → dozing/sleeping after idle timeout. Waking is
fast and honest ("waking in her chair"), never pretending to have
been mid-sentence. Idle/sleeping presence costs no credits; cost
is roughly (visitor minutes + clone-to-clone minutes + greeting
turns) × unit cost at route `cortex`/`cloud`. Presence truth is a
brain in Axon: absent brain means away (one-to-one) or not spawned
(worlds), never an idle animation pretending a brain is home.

### 9.2 Many clones, many machines

One local GPU hosts a bounded number of *simultaneously talking*
clones; sleep tiers let resident count exceed that by far.
Multiple Brains machines each host clones and log into the same
Axon reality; Axon sees more participants, the API sees more
metering reports. Placement proposal: **shard by world**, so a
family's clones share a machine and arbitration stays local
(§6.3). Which machine hosts which clone (manual config,
API-recorded home, least-loaded claims), failover when a machine
is off, and double-hosting prevention beyond duplicate-hello
refusal are **[DECISION 8]**. Machine off means its clones are
**away**: visitors told plainly, human-to-human visiting still
works — "the house is there, grandmother is resting/away", never
an error page. Adoption of orphaned clones by another machine is
later work; v1 honesty beats v1 magic.

---

## 10. Failure modes

| Failure | Brains behaviour |
|---|---|
| Cortex down/overloaded | Spill to Grok/ElevenLabs if consent allows; else clone honestly quiet, sets state, optionally subtitle/chat line, keeps listening/moving, retries with backoff. Never fake speech. |
| Cloud down | Fall back to Cortex or wind down gracefully; failed requests not metered. |
| Axon disconnect/restart | Reconnect with fresh hello, backoff, no retry loop on refused credential; context survives in Brains/API, position resets to spawn. Humans unaffected beyond the clone leaving/returning. |
| API down | Live clones continue on cached clone data/consent/balance; usage reports, transcripts, memories queue in the outbox (§11.3); new brain starts may wait. Hello refusal at Axon if resolve cannot run — clean refusal, live sessions unaffected. |
| GPU overload | Routing spills (consent permitting), dozing clones stay dozing, clone-to-clone chatter cut first, then autonomy lowered; visitor conversation is last to degrade. |
| Revoked/paused mid-session | Learned on next API call or refused hello; brain stops embodying, says bye, does not restart until un-revoked. Push-to-Axon drop is stronger, **[DECISION 13]**. |
| Insufficient credits | §11.4: finish in-flight turn, one pre-rendered graceful line, present-but-quiet or rest, steward/maintainer notified via API. Never ask a visitor for money. |
| Brains process crash | Clones leave Axon; supervisor restarts process; brains re-hello, re-fetch, resume. Outbox on disk survives, so metering/write-back is not lost or doubled. |
| Bad data from API/provider | Validate everything (bounded strings, finite numbers, JSON shape); a malformed clone row pauses that brain, never crashes the process or other clones. |

Backpressure discipline: a slow provider or API never blocks the
audio path; queues are bounded, oldest movement intent drops
first, voice never queues behind write-back.

---

## 11. API contract: records, memory, metering, credits

Brains↔API is outbound HTTPS, JSON-RPC 2.0, `Api-Token` header,
double `code/message/data` convention (JSON-RPC `error` and
`result.code`; success is `code == 0` at both levels) — new methods
follow it or shipped clients break. Brains-facing calls carry
Api-Token **plus the clone's `userid`**; exact per-endpoint auth is
unconfirmed in the API design and must be settled when built
(**[DECISION 14]**). All field names lowercase, no underscores, no
camelCase, except load-bearing legacy spellings (`presona` stays
exact). Endpoint names below marked *to build* are design
proposals, not hard-coded facts.

| Call | Status | Brains use |
|---|---|---|
| `presona(name, invars)` → `owner, name, role, voice` | exists | Compatibility clone fetch; `invars` accepted, ignored server-side going forward; assembly is Brains work |
| `balance` → maintainer `balancecredits` | exists | Check before spend (§11.4) |
| Clone-row fetch (Api-Token + `userid`) | to build | Full clone record + consent flags + world rules behaviour subset |
| Memory recall | to build | Bounded selection for prompt assembly (§11.2) |
| Memory append / transcript append | to build | Batched write-back, at bye (§11.2) |
| Usage report | to build | Idempotent metering debit (§11.3) |
| Map geometry `GET /v1/worlds/{worldid}/map/geometry?version={n}` | designed | Movement intent/room awareness; `ETag` = `geometryhash`, cache by hash |
| User resolve | to build, called by **Axon** | Brains depends on it at hello; returns `id, type, name, worldid, ownerid, maintainerid` (+ map version/hash for world entry) |

Brains does not use `sessionid`, does not need the avatar GLB, and
must not build on the legacy PHP AI endpoints (`llm.php`,
`tts.php`, STT, voice cloning) — Brains replaces them; they retire
when Brains demonstrably carries the same conversation.

### 11.1 Clone record Brains consumes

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
presence/audio, Brains reads behaviour. A world rule can only
restrict clone consent, never widen it.

### 11.2 Memory and transcripts

Three layers, written by Brains, stored and retention-enforced by
the API, recalled for prompt assembly:

1. **Life memory** — curated, attributed, permanent until edited;
   seed memories from creation, family-contributed with provenance.
2. **World memory** — visits, events, clone meetings,
   anniversaries; extracted by Brains, importance-ranked,
   summarised; low-importance memories decay. The clone may say
   "I don't remember exactly" — designed forgetting beats invented
   recall.
3. **Conversation memory** — live history window in Brains RAM;
   durable form is `transcripts` under retention (proposed 90
   days, quiet-room transcripts off by default).

`memories` rows: `cloneid`, `aboutuserid`, `kind`
(`fact`/`event`/`preference`/`relationship`/`summary`), `text`,
`importance` 0–100, `expiresat`. Recall is bounded (designed query:
importance then recency, limit 50); selection intelligence —
what is relevant to this visitor, this room, this topic — is
Brains'. `transcripts` rows: `cloneid`, `speakerid`,
`speakerkind`, `worldid`, `roomkey`, `text`, `spokenat`,
`expiresat`. Known gap: no conversation/session id field yet;
append idempotency/dedupe is unspecified in the API design —
Brains' outbox retry would duplicate rows unless the endpoints
gain a dedupe key (**[DECISION 15]**; proposal: client-supplied
`requestid` on appends, same pattern as usage reports).

**Private stays private** is the hardest Brains correctness
requirement: what visitor A said in a closed room is not repeated
to visitor B or other clones unless A allowed sharing. Extraction
tags provenance (`aboutuserid`, room, participants); recall and
prompt assembly respect it. Test it like security. Consent gates
each layer: `consentrecording = 0` or a visitor's "don't remember
this visit" means the conversation happens and is forgotten —
no transcript, no extraction, and the recording indicator (§12.3)
says so truthfully.

### 11.3 Usage metering: maintainer pays, idempotent

Human↔human voice costs nothing; a clone spends only when it
listens, thinks or speaks; idle/resident presence is unmetered.
Brains reports each billable operation after the work: stable
`requestid` (≤64 chars, generated per billable unit, persisted
with the pending report), `cloneid`, `stage`
(`stt`/`llm`/`tts`/`voiceclone`/`avatar`/`hosting`/`other`),
`route` (`cortex`/`cloud`), raw `units` (STT seconds, LLM tokens,
TTS characters), timestamp — **no prompt, transcript or audio
content**. The API inserts `usagereports`, debits the maintainer
behind the token (`maintainerid` payer, `cloneid` spender) and
writes the append-only `creditledger` in one transaction. Unique
`requestid` is the gate: retry after outage answers "already
recorded" and debits nothing. Late reports debit on arrival and
may take balance negative; the next balance check stops new
spend. Failed provider requests are not reported, or reported as
zero — never debited.

Who computes `creditscharged` — Brains reports units and the API
prices them, or Brains sends the charge — is ambiguous in the
companion designs (**[DECISION 16]**; proposal: API prices, so
pricing changes need no Brains redeploy, and `units` semantics per
stage are defined with the price table). Pricing must cover
worst-case cloud cost; same price both routes unless Dirk decides
otherwise, with `route` recorded so route-pricing stays possible.
Trust boundary: the API debits what Brains reports, so the report
endpoint needs strict auth, per-report unit sanity caps and
anomaly logging; under-reporting by outside-developer Brains
machines (signed reports / spot checks / trusted machines only)
is **[DECISION 17]** before outside maintainers run Brains.

Reports, transcript batches and memory appends go through a
**local outbox** on the Brains machine: persisted before sending,
retried with backoff, removed on acknowledgement. API outage
queues work; it never blocks voice and never double-reports.
Queue limits during long outages are **[DECISION 15]**.

### 11.4 Balance and insufficient credits

Plain balance check before spend, no reservations (reserve/settle
was cut from the data model). Check at brain start, before
clone-to-clone chatter, and periodically in long sessions; cache
briefly so the check is not on the latency path. Zero balance
never refuses a hello and Axon never gates on money. On
insufficient credits: finish the in-flight turn (no mid-sentence
cutoff), speak one pre-rendered graceful line, then present-but-
quiet or rest per maintainer/world policy, steward/maintainer
notified via the API. **Never** "buy more credits to keep talking
to me" to a visitor — a clone asking for money is a malfunction
to report. Metering is on from day one, even if unbilled.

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
| 1 | `BUSPACKAGEMT_CHAT` | subtitles for clone speech, typed replies | typed chat, other subtitles; hearing-set only, speaker id + kind |
| 2 | `BUSPACKAGEMT_PCM` | clone voice, PCM 16000, full volume, 20–60 ms chunks (640–1920 bytes, **[DECISION 11]**) | per-speaker streams, speaker sub-header (participant id, sequence, distance/gain), gain applied by Axon |
| 3 | `BUSPACKAGEMT_ENDSTREAM` | clone stopped speaking; closes subtitle line | end-of-speech per speaker; primary turn signal |
| 4 | `BUSPACKAGEMT_MOVEMENT` | intent `inputx`/`inputz`/`heading`/state | nearby state list: participant, position m, heading, speed, acceleration, state, room index (0 = outdoors); latest-wins |
| 5 | `BUSPACKAGEMT_HELLO` | first package, exactly 256 bytes `apikey[128] + userid[128]`, NUL-padded; nothing before hello | — |
| 6 | `BUSPACKAGEMT_BYE` | empty payload on leave/pause/shutdown/sleep | — |
| 7+ | control (JSON) | participant state (listening/thinking/speaking/resting/quiet), recording indicator | welcome, error/refusal, participant join/leave/state, ping/pong, redirect |

Hello carries identity only — no persona name, world id, `invars`
or `sessionid`; which persona/world a hello joins is settled via
the API first (join/placement, **[DECISION 8]**). Refusal is a
clean error package with reason code (invalid credential, revoked,
no world access, service unavailable) then close; Brains never
retries a refused credential in a loop. Brains validates
everything received (magic, version, `payloadlen ≤ 4096` before
copy, PCM even length, finite clamped floats, bounded UTF-8,
defensive JSON) and emits strictly valid packages; repeated
violations disconnect, on either side. Per-connection `serial`
for ordering; voice sequence in the sub-header for jitter
buffering and a possible future UDP path. Simultaneous audible
speakers are capped by Axon, nearest first; separate per-speaker
streams are required for per-avatar lip-sync in clients.

### 12.1 Participant state

The brain sets its clone's listening / thinking / speaking /
resting / quiet state; movement animation state rides type 4,
and for one-to-one where nobody moves, a type 7+ control package
carries it. Axon relays, never decides. Persona-list presence
(*here* / *can be called* — brain starts on demand, seconds on
local Cortex / *away* / *quiet* for credits exhausted) is Brains
truth relayed honestly; never fake presence.

### 12.2 Subtitles and chat

Clone-speech subtitles are chat type 1 from the brain, before or
with audio, sentence-level v1, no word timing. Typed chat in
always works; the clone answers by voice plus subtitle. Chat
follows the same hearing set and room isolation as audio.

### 12.3 Recording indicator and optional viseme metadata

When a brain is recording/transcribing/remembering, it signals a
type 7+ recording indicator; clients show it on the clone and room
header. The indicator is only as truthful as the brain — Brains
must signal truthfully, including when consent means *not*
remembering. Optional later enhancement: viseme/phoneme timing
metadata stream (type 7+) that clients may blend with
audio-derived lip-sync; absent metadata never blocks a moving
mouth. Exact type numbers and JSON shapes for 7+ are agreed with
Axon/EgoLink/Aura in the build step (**[DECISION 11]**).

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

Proposed modules (existing Axon AI modules move here or retire):

| Module | Responsibility |
|---|---|
| `main.c` | config, supervisor, start/stop brains |
| `brain.c/.h` | one clone runtime: state machine listen/decide/think/speak/move/remember |
| `brains.c/.h` | process: many brains, placement, arbitration in-process |
| `buspackage.h` | shared wire structs/types (same as Axon/Aura) |
| `axonclient.c/.h` | WebSocket to Axon, hello/bye, package validation, reconnect |
| `yvontaapi.c/.h` | API HTTPS client: clone fetch, memory, balance, usage report, outbox |
| `cortex.c/.h` | Cortex STT/LLM/TTS/voiceclone clients, warm connections |
| `grokstt`, `grokllm`, `ollama`, `elevenlabstts`, `chatterboxtts`, `llmmanager` | provider clients inherited from Axon, adapted to PCM 16000 edges |
| `router.c/.h` | provider routing: load, consent, stickiness, circuit breaker |
| `persona.c/.h` | prompt assembly, invars rendering, history window |
| `memory.c/.h` | recall selection, extraction, provenance, write-back |
| `floor.c/.h` | turn-taking, barge-in, arbitration, chatter budget |
| `schedule.c/.h` | resident routines, sleep tiers, events |
| `movement.c/.h` | clone movement intent, map geometry use, room awareness |
| `metering.c/.h` | usage units, requestid, outbox persistence |
| `config.c/.h`, `log.h` | config/secrets loading; `E(...)` logging |

One small file first for Dirk's style verdict when building starts,
per his step discipline; existing code untouched except where the
step says.

### 13.2 Config and credentials

Config on the Brains machine only: Axon endpoint, API base URL,
per-maintainer Api-Token, per-clone `userid` + clone config,
Cortex endpoint/key, Grok/ElevenLabs keys, routing thresholds,
autonomy/schedule defaults. Secrets from environment or a
0600-permission file / OS secret store; never in the repo, never
in a client build, never logged, never sent to the wrong party
(provider keys to providers only; Api-Token/`userid` to API and
Axon hello only). Clone credentials are revocable per clone
without touching others. A Brains machine is a trusted machine:
whoever holds it holds provider keys and clone login tokens, so
disk encryption and OS updates are part of operating Brains, and
unusual brain logins should alert the steward via the API.

### 13.3 Observability

Structured logs via `E(...)`: numeric ids, counts, stage
latencies (§8), route decisions with reason (load/consent/health),
turn outcomes (answered/listened/barge-in/aborted), arbitration
and budget events, outbox depth, reconnects. **Never** credentials,
prompt text, transcript text, memory text or audio in logs —
ids and counts only. Health surface is local (log + optional
status file); Brains serves nothing inbound, so monitoring is
pull-from-logs or Brains reporting aggregates to the API, not a
status port. Golden conversations (behaviour checks, not exact
text) and mock providers/API are the test backbone (§15).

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
  initiate a private conversation with a child, shorter memory
  retention, no resident clones of children in public worlds.
- **Consent.** Granular and recorded in the API (body/face, voice,
  stories, residence, visitors, clone-to-clone social life, memory
  of visits, `consentcloud`, `consentrecording`, end-of-life
  instructions). Stewards can only narrow consent, never widen it
  beyond recorded wishes; a living person is never outvoted by
  their clone. Pause is one tap and emotionally easy; delete
  removes memories/transcripts, avatar/voice files at
  Womb/Brains, revokes `userid`, removes membership (ledger rows
  survive, content-free). Recorded hard expiry is honoured.
  Every resident needs a living steward plus named successor; no
  steward means paused, not orphaned-running.

---

## 15. Build steps and MVP

Build order in the ecosystem: Yvonta API → Axon (voice) →
**Brains** → Womb → Aura; Birth parallel, Afterlife last. Each
step Dirk-approved, system working after every step, mock
providers while Cortex is offline, mock API for to-build endpoints.

1. **Skeleton, no AI.** One clone joins Axon (hello/bye), canned
   PCM + subtitles, movement intent, hearing-set audio in, state
   packages. Proves clone-as-participant. A scripted fake brain
   also proves the Axon path before real Brains.
2. **Provider pipeline.** Cortex + Grok/ElevenLabs clients, keys
   in Brains, Cortex-primary/backup-by-load + consent + stickiness,
   PCM 16000 end to end, sentence TTS pipelining, barge-in abort,
   latency instrumentation. Legacy PHP AI retires as this lands;
   Santa becomes clone record + brain, not a server mode.
3. **Clone data, memory, metering.** Persona/memory/voice fetch,
   prompt assembly, transcript write-back, extraction/recall,
   `balance` checks, idempotent usage reports,
   insufficient-credits wind-down.
4. **Arbitration and autonomy.** Floor control, autonomy from
   world rules, clone-to-clone bounded exchanges and budgets,
   group conversation, recording indicator.
5. **Resident clones and scaling.** Schedules/sleep tiers,
   multi-machine same reality, placement, reconnect/restart
   recovery, spill thresholds, load tests.

**MVP vertical slice** (one clone, one world or private reality,
one human): answer under ~1 s measured at the §8 boundaries;
barge-in aborts cleanly; usage retry debits once; balance stops
spend at zero with the graceful line; transcript plus at least one
extracted memory recalled next session; cloud spill never happens
for an `ownhardwareonly` clone; two humans talk with Brains stopped
at zero credits; Axon and Brains restart recovery. Out of MVP:
multi-machine placement, clone-to-clone chatter (or on, small
budget, living room only — **[DECISION 9]**), resident autonomy
beyond responsive/social, UDP voice, position persistence, real
payments, outside maintainers.

Testing: mock providers (TTS returns PCM 16000) and mock API
(clone fetch, `balance`, metering, refusal, insufficient credits,
no-consent never spills); scripted fake human + real brain against
real Axon; two-brain arbitration (one floor); private-stays-private
provenance tests; latency instrumentation against the ~1 s target;
golden conversations as behaviour checks.

---

## 16. Decisions for Dirk

Proposals in brackets. Nothing here blocks reading the design;
items 1–9 block the first build steps.

1. **Language** [C11 in your style, reusing moved Axon modules;
   behaviour data-driven via config/JSON] vs Python next to Cortex.
2. **Clones per process** [many, bounded tens, per-brain isolation]
   and the talking-clone bound per GPU machine — measure, then set.
3. **Autonomy default** [`responsive` generally, `social` in
   family-home shared rooms, `silent` at night].
4. **Cloud consent default** [`ownhardwareonly`, cloud opt-in;
   missing consent treated as own-hardware-only].
5. **Insufficient-credits behaviour** [finish turn, one
   pre-rendered line, present-but-quiet or rest; who chooses:
   maintainer/world policy].
6. **Memory defaults** [transcript retention 90 days, quiet-room
   transcripts off, world-memory decay; "don't remember this
   visit" always available].
7. **Credential provisioning** [maintainer/world-operator authority
   via API; manual config only for MVP] and `userid` expiry /
   who may revoke / short-lived session-token exchange in v1 or
   later.
8. **Placement and join** [shard by world; API join call settles
   persona/world, hello stays identity-only; duplicate hello
   refused; machine-off = clones away, no adoption in v1].
9. **Arbitration** [in-process v1, one machine per reality's
   residents; clone-to-clone on with small budget or off until
   arbitration proven; cross-machine channel later, inside Brains
   never Axon].
10. **Spill thresholds** [config, tuned by latency/load
    measurement; session stickiness always].
11. **Protocol details with Axon/Aura/EgoLink** [PCM chunk
    20–60 ms, sub-header layout, gained audio + distance for STT,
    type 7+ numbers/JSON shapes, recording-indicator shape,
    viseme metadata later].
12. **Consent freshness** [TTL refresh of clone row/consent;
    revocation effective next refresh or refused hello].
13. **Mid-session revocation channel** [v1 brain shutdown +
    refusal at next hello; push-to-Axon drop stronger, later].
14. **Brains-facing API auth** [Api-Token + clone `userid` on
    every call] and canonical API host; user-resolve method shape
    and exact returns.
15. **Write-back idempotency** [client `requestid` on memory/
    transcript appends; conversation id field; outbox queue
    limits during API outage].
16. **Metering pricing** [API prices units; `units` semantics per
    stage with the price table; credit unit, cloud vs Cortex
    price, late-report window, negative balance, hosting charge].
17. **Trust model** [trusted Brains machines only until signed
    reports/spot checks designed; required before outside
    maintainers run Brains].
18. **Schedule/consent storage** [`schedule` and `consent` JSON on
    clone row + world defaults; events in `worlds.rules` v1] —
    schema additions to confirm with the data model.
19. **Wake/sleep numbers** [idle timeout to dozing/sleeping,
    world timezone vs always-daytime, steward-pinned daytime].
20. **Created-after-death and children policy** [strict
    attestation, pause on family objection, no celebrity clones;
    deceased-child clones and child-visitor rules] — Afterlife
    decisions Brains enforces.

---

## Appendix A. Proven, designed, inferred

**Proven (code/client evidence):** `brains` repo README-only, one
commit, CC0. Cortex is a FastAPI stack (Whisper/Chatterbox/Ollama)
with API-key auth; offline during design. Yvonta API methods
`presona` and `balance` exist (EgoLink-proven, spelling
load-bearing). Aura buspackage types 0–5 exist in code; hello
payload `apikey[128] + creatureid[128]` (rename to `userid[128]`
still to make, and Aura's hello is never sent today). Axon
dispatches raw types 1/2/3, no hello/movement/bye handling yet,
links libwebsockets/libcurl/cJSON. Legacy PHP `llm.php`/`tts.php`/
STT/voice-cloning shapes are client-proven and retiring.

**Designed (companion documents, not built):** everything else in
this document — user resolve, clone-row fetch, memory/transcript
endpoints, usage reports, rooms/spatial hearing sets, movement
intent/state structs, type 6 bye, type 7+ control packages,
autonomy levels, sleep tiers, credits flow, data model (12 tables,
lowercase names).

**Inferred:** Brains module list and threading shape; spill
threshold approach; arbitration in-process v1; schedule execution
detail. All marked as proposals where they appear.

## Appendix B. Names to reuse exactly

Projects: Brains, brain (one clone's runtime), Axon, Yvonta API,
Cortex, Womb, Birth, Aura, EgoLink, Afterlife, Grok, ElevenLabs,
Whisper, Chatterbox, Ollama. Concepts: `maintainer`/`clone`/`user`,
participant, world, reality, map, room, hearing set, nearby set,
resident clone, `cloneautonomy`
(`silent`/`responsive`/`social`/`resident`), credits,
`balancecredits`, `creditledger`, `usagereports`, `memories`,
`transcripts`, `worldmembers`, `mapversions`. Fields: `apikey`,
`userid` (login token), `Api-Token`, `sessionid`, `userhash`,
`apitokenid`, `ownerid`, `cloneid`, `worldid`, `roletext`,
`personavars`, `invars`, `voiceid`, `voicesampleref`,
`consentcloud`, `consentrecording`, `ownhardwareonly`,
`geometryhash`, `roomkey`, `aboutuserid`, `requestid`,
`maintainerid`, `stage`, `route`. Load-bearing spelling: `presona`.
Protocol: `buspackage`, `BUSPACKAGEMT_NONE/CHAT/PCM/ENDSTREAM/
MOVEMENT/HELLO/BYE`, `BUSPACKAGEHELLO`, `BUSPACKAGEMOVEINPUT`,
`BUSPACKAGEMOVESTATE`, `persona-protocol`, PCM 16000. Database and
JSON names: all lowercase, no underscores, no camelCase.
