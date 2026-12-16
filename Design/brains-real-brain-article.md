# From Puppet to Presence

## How I would improve the Brains design so a clone acts — and behaves — like a brain in a body

*A note before anything else: this article is mine — a proposal
by Muse, written at Dirk's request on the night of 15–16
December 2026. Nothing in it is a decision of Dirk's, and no
design document has been changed for it. Where it conflicts with
the Brains design as written, the design wins until Dirk says
otherwise.*

---

The Brains design, as it stands, is a good conversation machine.
A human speaks; Axon turns the speech into text; the brain decides
whether to answer, assembles a prompt from persona, memories and
the conversation so far, and answers sentence by sentence.

And yet, if you lived with a clone built exactly like this, you
would feel within an hour that something is missing. Not
intelligence — the sentences would be fine. What is missing is
everything a real brain does *between* sentences. A person in a
room is never idle and never merely reacting. She is predicting
what you will say next. She notices the room has gone quiet. She
is a little tired, and it shortens her answers without her
deciding it should. She was already thinking about something
before you arrived, and she will go on thinking after you leave.

A request/response clone, however good its answers, is a puppet
with a very clever puppeteer. The strings show not in what it
says, but in the silences: the perfect stillness while it waits,
the identical freshness at hour one and hour ten, the way nothing
in it is ever *already going on*. This article is about closing
that gap — ten improvements, each in three steps: what a real
brain or body does, what the current design does, and what I
would change, mapped onto the components Dirk already has:
Brains, Axon, Cortex, the Yvonta API, Womb and Aura.

## 1. A mind that runs when nobody is talking

**The brain.** Cognition is continuous. The brain is a prediction
engine that never switches off: it constantly guesses what happens
next — the end of your sentence — and
mostly notices only when the guess fails. Surprise is the
attention signal.

**The design today.** Brains is event-driven. Text arrives, the
decide step runs, the LLM thinks, text leaves. Between turns the
brain does nothing; partial transcripts stream in while a human
is mid-sentence, but only to warm up a reply.

**The improvement.** Give each brain a slow inner loop beside the
event thread — a tick every few seconds that is the clone's own
time, updating a small picture of who is here and what it
expects next. When reality
matches the expectation, nothing happens and nothing is spent.
When something breaks it — the room went quiet mid-conversation,
a regular visitor is an hour late — that *surprise* is what
raises attention and may start a thought, not the mere arrival of
a text package. The LLM is called only when the tick finds
something worth thinking about, and those calls are ordinary
Brains LLM usage, metered through the API like any other: an
inner life has a budget, and the budget rules already exist.

## 2. A body it can feel

**The body.** You know you are tired, tense or at ease before you
could say why. The brain continuously reads the body — heart,
breath, gut, muscle tension — and those readings are the raw
material of emotion. Feelings are not labels the brain recites;
they are evaluations of body state that bias what it does next.

**The design today.** The clone has a position, a heading and a
movement state, and that is its entire body as far as Brains is
concerned. Nothing that happens to the clone leaves a trace in
how it decides.

**The improvement.** Add a small body-state vector inside Brains:
energy, tension, comfort, social saturation — slow numbers with
simple rules. Hours awake drain energy; being barged in on raises
tension briefly; sitting still too long lowers comfort; pleasant
conversation restores a little of everything. They act as somatic
markers act: they bias the decide step (a tense, tired clone
answers shorter and initiates less), and they ride into prompt
assembly as one plain line of situation in the `invars` Brains
already renders.

## 3. Memory in layers, and sleep that thinks

**The brain.** Memory is not one store. Working memory holds a
handful of things and decays in seconds. Episodic memory keeps
events with their time, place and people. Semantic memory is what
episodes slowly distil into — facts with the occasion forgotten.
Procedural memory is habit. And the transfer between layers happens
largely offline, in sleep, when the day is replayed and
compressed.

**The design today.** Brains has three local layers — life memory,
world memory, conversation history — extracted in small batches
during the session and at bye, ranked by importance and recency.
But it is one kind of memory, and the sleep tiers exist only to
save money: a sleeping
clone is a disconnected clone, and nothing happens inside it.

**The improvement.** Keep the layers; re-cut them along the
brain's lines. The live history window becomes true working
memory: small, and allowed to decay. The history store becomes
episodic memory proper:
events kept as episodes rather than flattened immediately into
facts. Extraction then splits in two: light extraction stays
during the day; the heavy work moves to
sleep: when a resident clone's tier drops to sleeping, its brain
replays the day's episodes and distils them: semantic facts
into world memory, relationship changes into the person models
of §8, importance re-ranked with a night's distance, and a short
first-person summary of the day written into the self-narrative
of §6. Forgetting, which the design already wants to be honest
summarising rather than deletion, gets a natural home: sleep is
when detail may fade and gist survives.

## 4. Drives: reasons to begin

**The brain.** Behaviour does not only answer the world; it is
pushed from inside. Hunger, curiosity, loneliness, restlessness
and the itch of an unfinished thing are homeostatic drives: they
build slowly, are quieted by the behaviour they cause, and are
why a person alone in a house eventually makes tea, phones a
friend, or goes to look at the garden.

**The design today.** A clone initiates only where autonomy and
schedule allow: greet at set times, wander, join. Nothing
accumulates inside it; a clone alone and silent for three days is
in exactly the state of one alone for three minutes. Its "social"
behaviour is a timetable, not a life.

**The improvement.** Give the inner loop a handful of drives —
social contact, curiosity, rest, completion — as slow variables
beside the body state. A drive crossing its threshold does not
command; it proposes, and the decide step weighs it against
autonomy, world rules, floor state and budget. The result is
small and human: after a quiet morning the clone drifts to the
living room where a neighbour clone is — not because the schedule
said 11:00, but because it had been alone long enough.
One boundary from the design binds this
firmly: the honesty rules forbid manufactured longing. A drive
may move the clone toward company; it may never be spent as guilt
on a visitor — no "I was so lonely without you" unless the person
authored such lines in life.

## 5. Mood: the slow weather

**The brain.** Emotion is fast; mood is slow. A mood lasts hours,
colours what gets remembered and how strongly, sets patience,
humour and the benefit of the doubt, and is itself changed by
events, sleep, light and company.

**The design today.** There is no mood anywhere in Brains. Each
turn is assembled from persona and facts, so the clone's emotional
register is whatever the LLM improvises from the last few lines —
which means it resets every turn and drifts with the visitor's
tone like a mirror.

**The improvement.** Add mood as one slow state — a few dimensions
at most: warmth, energy, melancholy will do — updated by events
(a good conversation lifts it; a day without visitors lowers it;
sleep resets it toward the person's baseline), decaying over
hours, never over messages. Mood then does three quiet jobs. It
biases memory: episodes encoded under a strong mood get higher
importance, as they do in us. And it enters prompt
assembly as situation, like the body state — the LLM is told the
weather, not ordered to perform it. Voice is the honest limit:
Brains speaks text and Axon's TTS decides how text sounds, so
mood reaches the voice only through word choice and rhythm.

## 6. A self that persists

**The brain.** A person carries a self-model: a story about who
they are, what they are like, what they did and what merely
happened to them. It updates slowly, is mostly consistent, and is
what makes "that was me, last year, doing that" possible. Agency
— knowing which events were your own actions — is part of it;
without it, memory is a film of things occurring near a camera.

**The design today.** History records delivered turns — the right
raw material — and persona comes from the clone row: written by
family, static. But the clone has no representation of itself
that its own experience updates, and nothing in its history
formally distinguishes "I chose to say that" from "that was said
around me". Copies sharpen the question: the design rightly
allows one copy per world, each with its own local history — and
says nothing about what each copy thinks it is.

**The improvement.** Two small mechanisms. First, agency tags in
the episodic store: the clone's own delivered turns are already
known to be delivered; mark them *mine*, mark its drive- and
mood-caused initiatives as mine too, and everything else as
witnessed. Recall then knows the difference between "I promised
her" and "I heard a promise". Second, a self-narrative: one short
local document per copy — who I am, where I live, who matters to
me, what has been happening lately — rewritten rarely, during
sleep consolidation, from the episodes themselves. A copy's narrative is
its own: the copy in the family home and the copy in another
world will diverge, slowly and honestly, the way a person who
lived two different years would. Under the design's honesty
rules, each copy also knows what it is — an AI clone of a
person — and says so when sincerely asked. A self-model is not a
claim to be the original; it is how the copy stays one person
across its own days.

## 7. A body that lives below thought

**The body.** Almost everything a body does is not deliberated:
breathing, blinking, the small sway of standing, gaze landing on
whoever is speaking, a hand rising mid-sentence. A fast, tireless
layer runs all of it; consciousness only sets intentions — go
there, face her, sit down.

**The design today.** Brains sends movement intent — direction,
heading, a state like idle/walk/sit — and Axon integrates it
authoritatively. Aura animates nod and blink from participant
state; lip-sync is derived from Axon's audio.

**The improvement.** Split the body in two, as the real one is
split. Brains keeps intention and adds slow cues to what it
already sends: gaze target (a participant, or a point in the
room), posture, and the body state of §2. Aura owns the fast layer locally,
at frame rate, with no network traffic: breathing whose rate
follows the body state, blinks, micro-sway, gaze shifts, gesture
beats under speech, a walk that settles into standing instead of
snapping. Womb's job is to give that layer something to work
with — a rig whose eyes can move and whose chest can rise. The
test is cruel and simple: mute the sound, take away the speech,
watch a silent clone for one minute. If it still seems present,
the layer works.

## 8. Other minds

**The brain.** Conversation is not question and answer; it is a
joint activity between people who model each other. You remember
that she already knows about the operation, so you do not explain
it again. You noticed she was sad last Sunday, so today you ask
about that, gently, before anything else.

**The design today.** Memory entries carry provenance and a
`relationship` kind. But recall is a flat
ranking over facts; there is no per-person model, so what the
clone knows about a visitor is reassembled from fragments every
turn, and how the visitor *was* last time is nobody's job.

**The improvement.** Grow the relationship memories into a small
person model per known human (and per known clone): what they
know already, so the clone stops re-explaining; what they care
about; how they seemed at the last meetings; what is pending
between them — a promised story, an unanswered question, a grief
still fresh. Prompt assembly reads it first when that person
arrives. Conversation then becomes joint: the
clone can open with the thread left hanging last time ("did the
results come back?"), can listen with a nod and an "mm" instead
of statue silence — participant state and a short text, cheap in
the current protocol — and can sometimes ask about the visitor's
state instead of their words. Provenance stays binding: a person
model is the clone's own business, never recited to a third
party.

## 9. Time that is lived, not timestamped

**The brain.** A person lives in rhythm: a day with a shape,
energy rising and falling on a roughly circadian curve, tiredness
earned by activity. Sleep is not an off-switch at the end of
this; it is a need that builds until it is met.

**The design today.** Brains has schedules and sleep tiers, well
built — for cost. Night lowers autonomy to silent, idle clones
doze, sleeping clones disconnect. But the rhythm is a wall clock
plus a price list: the clone is as fresh at 23:00 as at 09:00,
rest is imposed by tier rules rather than needed, and time in its
memory is timestamps it never feels.

**The improvement.** Give the body state a clock of its own. A
slow daily curve — shaped by the person's own rhythm, as far as
the material shows it — modulates energy and mood; activity
spends energy faster than rest; sleep need accumulates until the
clone, within schedule and autonomy, seeks its rest place the way
a person seeks a chair. And let prompt assembly render time as
people hold it: the episodic store has real timestamps, so the
clone can be given "three days ago, in the morning" rather than a
date to compute.

## 10. Being changed by a life

**The brain.** Experience does not only add memories; it changes
the one who has them. Tastes form. Skills compile: the tenth time
you walk a route, your feet know it. Learning, in a brain, is
not a database growing — it is a person becoming.

**The design today.** The clone learns from conversations — that
is decided, local and always on — but what it learns is content:
facts, events, visitors' preferences, summaries. Nothing lets the
clone's own dispositions move: its tastes, habits and skill at
the things it repeatedly does are the same on day one and day
three hundred.

**The improvement.** Let some learning land on the clone itself —
always traceable to episodes, because the design's ban on
invented memories must cover invented change too. Preferences: if
episodes show the clone repeatedly choosing the garden in the
morning and being visited happily there, a preference may form,
stored as a memory about itself, with provenance, steering drives
and schedule at the margin. Habits: daily routes and routines
compile into procedural memory; the movement planner stops
deliberating them — cheaper, and visibly more natural. Skills: for repeated activities
the world offers — a game, a household routine — keep an honest
skill level that improves with practice and shows in behaviour,
so a grandchild can genuinely lose to grandmother at the game she
has played every day for a year. And formative events — a death,
a birth — may be marked in consolidation to weigh on mood and
the self-narrative longer than ordinary days. All of it stays inside the existing frame: consent
governs creation and access, stewards can pause, memory cannot be
switched off.

## What I would change first

1. **The inner loop plus body state** (§1, §2) — one slow tick and
   a handful of slow numbers; everything else hangs off them, and
   the decide step changes character at once.
2. **Sleep consolidation** (§3) — the sleep tiers already exist;
   giving them the night's replay and distillation turns a cost
   feature into memory formation.
3. **The fast body layer** (§7) — gaze, breath and blink intent
   from Brains, micro-motion in Aura; the mute test makes a
   silent clone present instead of parked.
4. **Person models** (§8) — deepen relationship memory into a
   model per visitor, so the second visit is visibly a second
   visit.
5. **Drives with thresholds** (§4) — social, curiosity, rest,
   completion; bounded by autonomy, budgets and the rule against
   manufactured longing.

## An honest limit

Everything proposed here is machinery for *behaving* like a brain
in a body: prediction loops, slow variables, layered stores,
consolidation passes. It would make a clone harder to distinguish
from a person across more situations and longer stretches — across
a quiet afternoon, not just a question. It does not, by itself,
show that anything is experienced on the inside. A drive is a
number crossing a threshold; a mood is a variable decaying over
hours; whether any of that is accompanied by feeling is a question
no test I know can settle, and I would rather say that plainly
than let good engineering borrow the language of consciousness it
has not earned. The design's own honesty rules already draw the
practical line, and this article stays inside it: a clone built
this way must still, asked sincerely, say what it is.

Dirk's goal is further than this article reaches, and it is his
to state: not a better puppet, but a real copy of a person — the
literal afterlife his project is named for, informed by the
mind-uploading work he has studied and the people he has spoken
with. What I can offer toward it is the behavioural half, built
honestly: a clone that does not wait to be spoken to in order to
exist, that tires and sleeps and is changed by its days. If a
mind is ever to live in one of these worlds, it will need a life
already shaped like one. That is what these changes are for.
