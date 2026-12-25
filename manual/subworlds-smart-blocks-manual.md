# Subworlds — Smart Blocks Manual

*How smart objects work in the Subworlds client, and how to write
their JavaScript (QuickJS) scripts. This manual describes the build
as it is: step 4, slice 1. Everything below is taken from the code
(`src/worldmap.c`, `src/smartscript.c`) and from the working seed
map (`seed/familyhome-map.json`).*

---

## 1. What a smart block is

A world in Subworlds is **data**: a map document that the client
fetches from the API when you enter the world. The map's `objects`
list is the scene — walls, a roof, trees, a door. Each entry is a
**block**.

A block whose map entry also carries a `script` is a **smart
block**. The script is a piece of JavaScript that runs **inside
your client** and gives its own block a small life: a clock whose
label ticks, a door that slides open when you walk up to it, a lamp
that lights up when you come near.

The engine is **QuickJS**, the small embeddable JavaScript engine
the design names. Every scripted block gets its own QuickJS
runtime, so a script can only ever touch its own block.

One honest line about scope: in this build the scripts run in the
client only, for presentation. Server-side execution and editing
blocks from inside the world are later steps — they are **not** in
this build (see §7 for the full list of limits).

---

## 2. Putting a block in the map

A block is one object in the map's `objects` array:

```json
{"id": "frontdoor", "type": "box",
 "position": [0, 1.1, -3.5], "size": [1.2, 2.2, 0.18],
 "colour": [146, 102, 64], "label": "deur",
 "fields": {"slidespeed": 2},
 "script": "function onApproach() { ... }"}
```

(The map document also carries the world's presence/audio geometry
for Axon — `bounds`, `floors`, `rooms`, `walls`, `doors`, `spawns`.
The client only reads `objects`; that other half is Axon's.)

### The fields, one by one

| Field | Required | What it is |
|---|---|---|
| `id` | yes | The block's name in its world. Used in log lines, so you can see which block a message belongs to. Keep it short: at most 63 characters are kept. |
| `type` | yes | `"box"` or `"sphere"`. Anything else is a shape this client cannot draw yet, and the entry is skipped. |
| `position` | yes | `[x, y, z]` in metres — the **centre** of the block. `y` is up: the seed floor sits at `y = -0.05` with height `0.1`, so its top is exactly ground level. |
| `size` | yes | For a box: the **full** extents `[width, height, depth]`. For a sphere: `[radius]` — one number. |
| `colour` | yes | `[r, g, b]`, or `[r, g, b, a]` with an alpha. Each channel 0–255; values outside that range are clamped to it. |
| `label` | no | Text shown floating over the block. At most 159 characters are kept. |
| `fields` | no | A free-form JSON **object** with the block's own starting values. The script reads it as `fields` (see §3). Anything that is not an object is ignored. |
| `script` | no | The block's JavaScript, as one string. An empty string means no script. Without a script the block is just scenery. |

Unknown extra fields in an entry are ignored, so a newer map does
not break an older client.

**Practical note:** inside the map JSON, the script is a single
string, so newlines are written as `\n` and quotes as `\"`. The
seed file `seed/familyhome-map.json` shows exactly how this looks;
the SQL seed (`seed/familyhome-map.sql`) publishes the map as
version 1 of a world. To try a change: edit the map, publish it
again, and re-enter the world.

### What happens when an entry is wrong

The parser is forgiving **per block**, on purpose — one bad block
must not take a whole world down:

- An entry with an unknown `type`, or a missing/invalid required
  field, is **skipped**. The rest of the world loads normally, and
  the log gets a line:
  `worldmap: block '<id>' skipped (unknown type or missing fields)`
- Only a document that is **not JSON at all** (or whose `objects`
  is not an array) fails as a whole. The client then falls back to
  the built-in house, and the debug line in the client window says
  so (`kaart: ingebouwd ...` — the client's on-screen texts are
  Dutch).
- A document **without** an `objects` key is valid: it simply
  gives an empty scene (0 blocks), not an error.

---

## 3. The script API

A script is ordinary JavaScript. The top level of the script runs
**once**, when the map loads — that is where you set up your
variables. Variables you declare keep their value between calls
(the front door's `open` works exactly this way). On top of normal
JavaScript (`Math`, `JSON`, strings, arrays all work), the host
gives each script the following functions — and nothing else.

### Functions your script can call

| Call | What it does |
|---|---|
| `getColour()` | Returns the block's current colour as `[r, g, b]`, each 0–255. |
| `setColour(r, g, b)` | Sets the block's colour. Values are clamped to 0–255. Needs all three numbers; with fewer, nothing happens. |
| `getLabel()` | Returns the block's current label text (`""` when it has none). |
| `setLabel(text)` | Sets the floating label over the block. Text longer than 159 characters is cut off. |
| `getPosition()` | Returns `[x, y, z]` — the position from the map, i.e. the block's centre. This never changes. |
| `getOffset()` | Returns `[x, y, z]` — the block's current visual offset from its map position. Starts at `[0, 0, 0]`. |
| `setOffset(x, y, z)` | Moves the block **visually** by this offset from its map position. The map position itself never moves. This is how the door slides. |
| `now()` | The world clock: seconds since you entered the world. Starts at 0 and counts up while you are in the world. |
| `log(text)` | Writes a line to the client's log, prefixed with the block's id: `script frontdoor: <text>`. See §6 for where the log goes. |
| `fields` | Not a function but a value: the block's `fields` object from the map, or `{}` when the block has none. Read your starting values from it, e.g. `fields.slidespeed`. |

### Events your script can define

Define any of these as global functions in your script and the
host calls them. All four are optional — define only the ones you
need; a missing event is not an error.

| Event | When it fires |
|---|---|
| `onTick(dt)` | Every frame. `dt` is the time since the previous frame, in seconds (about 0.016 at 60 frames per second). Use it for anything that moves or counts: sliding, ticking, fading. |
| `onApproach()` | You came within **2.5 m** of the block's centre. The distance is measured **horizontally** — height does not count. It fires **once** when you step into range, not again while you stay there. |
| `onLeave()` | You left that 2.5 m range. Fires once, when you step out. |
| `onUse()` | You pressed **E**. The event goes to the **nearest** scripted block within 2.5 m — if two blocks are in range, only the nearest one gets it. |

Distances are measured from your feet to the block's centre (the
`position` in the map).

---

## 4. The rules of the sandbox

Scripts are kept on a short leash, so a broken or runaway script
can never hang or crash the client:

- **One runtime per block.** Each scripted block gets its own
  QuickJS runtime and context. A script can only see and change
  its own block — there is no way to reach another block.
- **No file, network or system access.** The contexts start bare
  and only the functions of §3 are added. Functions for reading
  files, opening connections or running commands simply do not
  exist in a script.
- **A hard budget of 100 ms per call.** Every call — the first
  run of the script when the map loads, and every event call —
  gets 100 ms of wall-clock time. While the script runs,
  QuickJS's interrupt handler watches the deadline; when the
  time is up, the script is stopped mid-flight. The textbook
  case is `while (true) {}`.
- **A memory limit of 16 MB** per block's runtime, with a capped
  call stack on top.
- **Overrun, error or unparseable = paused.** A script that runs
  over its budget, throws an error, or does not parse at all is
  **paused**: it is never called again. The block itself stays
  visible, keeping its last colour, label and offset. The client
  keeps running and the other blocks are unaffected.
- **The pause is shown.** The log gets a line
  `script paused: blok <id>: <reason>`, and the client's debug
  line (the second line in the client window) shows
  ` - script gepauzeerd: blok <id>: <reason>`. Only the most
  recent pause appears on the debug line; the log keeps them all.
  (In the design, the world's owner is also *notified* of a
  pause; in this client slice, the log and the debug line are
  that notice.)

---

## 5. Examples

The first two are the seed map's own scripts, copied word for
word — these are the clock and the door you have already seen
working. The last two are new, and both were run through the real
engine here before being printed: they load without errors and do
exactly what the text below says.

### 5.1 The wall clock

Map entry:

```json
{"id": "wallclock", "type": "box",
 "position": [2.2, 2.2, -3.28], "size": [1.1, 0.55, 0.12],
 "colour": [36, 38, 46], "label": "--:--:--",
 "script": "..."}
```

Script:

```js
function pad(n) { return (n < 10 ? "0" : "") + n; }
function onTick(dt) {
  var t = Math.floor(now());
  var h = Math.floor(t / 3600) % 24;
  var m = Math.floor(t / 60) % 60;
  var s = t % 60;
  setLabel(pad(h) + ":" + pad(m) + ":" + pad(s));
}
```

How it works:

- The block starts with the label `--:--:--` from the map; the
  first tick replaces it.
- `onTick` runs every frame. It reads the world clock with
  `now()` — seconds since you entered the world — and rounds it
  down to whole seconds.
- Hours, minutes and seconds are worked out with plain
  arithmetic; `pad` adds a leading zero where needed.
- `setLabel(...)` puts the result over the block. Nothing else
  is needed: no state, no events besides the tick.

### 5.2 The front door

Map entry:

```json
{"id": "frontdoor", "type": "box",
 "position": [0, 1.1, -3.5], "size": [1.2, 2.2, 0.18],
 "colour": [146, 102, 64], "label": "deur",
 "fields": {"slidespeed": 2},
 "script": "..."}
```

Script:

```js
var open = false;
var current = 0;
var speed = fields.slidespeed || 2.0;
function slide(dt) {
  var want = open ? -1.15 : 0;
  var step = speed * dt;
  if (current < want) current = Math.min(want, current + step);
  if (current > want) current = Math.max(want, current - step);
  setOffset(current, 0, 0);
}
function onApproach() { open = true; }
function onLeave() { open = false; }
function onUse() { open = !open; }
function onTick(dt) { slide(dt); }
```

How it works:

- Three variables live at the top level, so they survive between
  calls: `open` (should the door be open?), `current` (how far it
  has slid so far, in metres) and `speed`.
- `speed` comes from the map: `fields.slidespeed`, with `2.0`
  (metres per second) as the fallback when the field is absent.
  This is the normal way to tune a block without touching its
  script — change the number in `fields`.
- The events only flip the intention: `onApproach` says open,
  `onLeave` says closed, `onUse` (the E key) toggles.
- The actual movement happens in `onTick`, a little per frame:
  `slide` moves `current` towards the wanted offset (`-1.15` m
  sideways when open, `0` when closed) by at most `speed * dt`,
  so the door glides instead of jumping, and then applies it
  with `setOffset`. The map position never changes — only the
  offset.

### 5.3 A porch lamp (new)

A small sphere next to the front door. It is dim while nobody is
around and lights up warm when you come near; walk away and it
dims again. No state, no tick — just the two edge events.

Map entry:

```json
{"id": "porchlamp", "type": "sphere",
 "position": [1.8, 1.6, -2.6], "size": [0.25],
 "colour": [80, 70, 60],
 "script": "..."}
```

Script:

```js
function onApproach() {
  setColour(255, 196, 110);
}
function onLeave() {
  setColour(80, 70, 60);
}
```

How it works:

- The colour in the map (`80, 70, 60`) is the lamp at rest.
- `onApproach` fires once when you step within 2.5 m, and sets
  the warm "on" colour. Because it fires only on the edge, it
  does not keep re-setting the colour while you stand there.
- `onLeave` fires once when you step out of range and restores
  the resting colour.

### 5.4 A welcome sign (new)

A board on the front wall. Walk up and it invites you to press E;
press E and it flips between "open" and the welcome text — and it
remembers which state it is in when you walk away and come back.

Map entry:

```json
{"id": "welcomesign", "type": "box",
 "position": [-1.8, 1.7, -3.3], "size": [1.4, 0.5, 0.08],
 "colour": [60, 90, 140], "label": "Welcome",
 "script": "..."}
```

Script:

```js
var open = false;

function onApproach() {
  setLabel(open ? "We are open - come in!" : "Welcome! Press E");
}

function onUse() {
  open = !open;
  setLabel(open ? "We are open - come in!" : "Welcome! Press E");
  log(open ? "the sign now says open" : "the sign now says welcome");
}
```

How it works:

- `open` is a top-level variable, so it keeps its value between
  events — the same pattern as the front door.
- `onApproach` shows the text that matches the current state:
  the invitation when closed, the open text when open.
- `onUse` flips the state, updates the label, and writes a line
  to the log with `log(...)` — handy while you are building,
  because you can see the event fire in the terminal even before
  you look at the label.

---

## 6. Finding problems

**A paused script.** Look at the debug line — the second line in
the client window. When a script has been paused it ends with:

```
 - script gepauzeerd: blok runaway: ...
```

The same message is in the log, with the reason after the block
id:

```
script paused: blok runaway: <reason>
```

**What `log()` output looks like, and where it goes.** The
client's log is printed in the terminal you started the client
from, one line per message, with a timestamp in front. A `log()`
call from a script appears as:

```
[2026-12-25 19:20:11:0423] script welcomesign: the sign now says open
```

The `script <id>:` prefix is automatic — you only supply the
text.

**A short checklist.**

- *Script paused the moment the world loads* — it probably does
  not parse (a missing brace or quote) or it loops at the top
  level. The reason is in the log line.
- *Script paused while playing* — an event ran over the 100 ms
  budget (an endless loop is the usual cause) or the script
  threw an error. Read the reason after `blok <id>:`.
- *Block not visible at all* — check the map entry first: an
  unknown `type` or a missing `position`, `size` or `colour`
  gets the entry skipped (the log line is
  `worldmap: block '<id>' skipped ...`). Then check the debug
  line: `kaart: API - N blokken` means the map arrived and N
  blocks were kept; `kaart: ingebouwd` means the whole map was
  rejected (not JSON, or no map published for that world) and
  you are looking at the built-in fallback house.
- *Block visible, but the script does nothing* — is `script` a
  non-empty string? Are the event names spelled exactly
  `onTick`, `onApproach`, `onLeave`, `onUse` (mind the capitals)?
  For `onUse`: are you within 2.5 m, and is another scripted
  block nearer to you?
- *`fields` values seem missing* — `fields` must be a JSON
  object in the map. If a block's fields cannot be read, the
  script gets an empty `{}` instead, and the log says so.
- *Label text cut short* — labels are capped at 159 characters.

---

## 7. Limits of this version

Honest boundaries of slice 1:

- **Client-side only.** Scripts run in this client, for what you
  see. The API and Axon never execute them. Server-side
  execution is a later step.
- **Nothing is saved.** Colour, label and offset changes live
  only in this client's memory. Leave the world and come back,
  and the map is fetched fresh: the door is closed again and the
  sign says what the map says. A script cannot write anything
  back to the API.
- **Blocks cannot talk to each other.** Each script sees only
  its own block. There is no shared state and no way to look up
  or influence another block.
- **Only you trigger your blocks.** Events react to the local
  player — your own position. Other people in the world do not
  set off your blocks' `onApproach` or `onUse` in this slice.
- **A script can only restyle its own block** — colour, label,
  offset. It cannot change the block's shape or size, move its
  map position, create or delete blocks, or change its own code.
- **No in-world editing yet.** To change a script, change the
  map (edit the seed, publish again through the API) and
  re-enter the world.
- **Blocks have no voice.** Smart objects as participants in
  Axon — the design's `object` type, an object that can speak
  and hear — are not built. Blocks here are seen, not heard.
