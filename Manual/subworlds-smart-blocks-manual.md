# Subworlds — Smart Blocks Manual

*How smart objects work in the Subworlds client, and how to write
their JavaScript (QuickJS) scripts. This manual describes the build
as it is: the step 3 map document, publishing flow and client fetch
(§2); step 4, slice 1 scripts; plus the step 5 additions (mesh
shapes, rotation, built-in textures and materials — §7). Everything
below is taken from the code (the API's `src/map.c` and
`src/httpserver.c`; the client's `src/worldmap.c`,
`src/smartscript.c`, `src/apiclient.c` and `src/app.c`) and from
the working seed maps (`seed/familyhome-map.json`,
`seed/newyork-mesh-demo.json`, and the prepared New York document
`new-york-map-full.json`).*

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
this build (see §9 for the full list of limits).

---

## 2. The map itself: one document, two halves

Everything before and after this chapter is about blocks and
their scripts. This chapter is about the document that carries
them: where it lives, what its other half means, how it is
published, and how the client fetches it.

### 2.1 One document, two halves

A world's map is **one JSON document**. In the API's code and
database it is called the world's `geometry` and is stored in
the `geometry` column of a `mapversions` row. That name is
narrower than the document: the document contains the geometry
half *and* the `objects` array, and the version and
`geometryhash` (§2.6) cover both.

| Half | Fields | Who uses it | What it decides |
|---|---|---|---|
| Geometry | `bounds`, `floors`, `rooms`, `walls`, `doors`, `spawns` (and optional `zones`) | Axon, through the API | Where the world ends, which room a participant is in, what blocks movement or sound, and where participants start. |
| Objects | `objects` | The Subworlds client | The visible scene: every block of §3, including meshes, textures, materials and scripts. |

Neither half substitutes for the other:

- A wall **block** in `objects` is something you see. It does
  not, by itself, stop movement or sound.
- A wall **segment** in `walls` can stop movement or sound. It
  is invisible unless an object draws something there.
- A scripted `frontdoor` block can slide open visually, but it
  does not change the separate geometry `doors` entry for the
  same opening.

The family-home map therefore describes its house outline
twice, once in each half: blocks to draw it, and rooms/walls to
make Axon treat it as a house. The New York map takes the other
extreme: many visible buildings, but no geometry walls at all.

All coordinates are metres, in one shared space, with `y` up.
The geometry half and the objects half must agree about where
things are; nothing aligns them for you.

### 2.2 The geometry half, field by field

| Field | Shape | What a map author needs to know |
|---|---|---|
| `bounds` | `{"min": [x, y, z], "max": [x, y, z]}` | The world's outer box. It is **required**, and every `min` value must be below the matching `max`. Publishing checks that rooms and spawns lie inside it (§2.5). |
| `floors` | `[{"key": "ground"}]` | Named floor/level keys. A room can name the floor it belongs to; that key must exist here. Every seed in this manual uses one floor, `ground`. Keys must be unique. |
| `rooms` | `[{"key": ..., "shape": ..., "floor": ..., "audio": ..., "priority": ...}]` | Spaces Axon uses for room membership and hearing. A `box` room has `min` and `max`; a `circle` room has `center` and `radius`; a `polygon` room has at least three `points`. If rooms overlap, the highest `priority` wins, then the smallest area. |
| `walls` | `[{"x1": ..., "z1": ..., "x2": ..., "z2": ..., "blocksmovement": ..., "blocksaudio": ...}]` | Straight wall segments in the x/z plane. The two flags say whether the segment blocks movement and whether it blocks audio; if a flag is absent, Axon treats it as true. |
| `doors` | `[{"rooma": ..., "roomb": ..., "audioleak": ..., "passable": ...}]` | A named connection between two room keys. `audioleak` runs from 0 to 1; `passable` says whether the opening is a passage. Both room keys must exist. This is geometry, separate from any visible door block. |
| `spawns` | `[{"kind": ..., "x": ..., "y": ..., "z": ...}]` | Starting positions; an optional `heading` can be added. The kinds are explained below. |
| `zones` | optional array | Special areas; Axon can use a zone's `hearingradiusm` to override the hearing radius at the listener. None of the seed maps uses zones. |

A room's `audio` value is one line of behaviour: **`hard`
isolates, `soft` attenuates across a connected boundary, and
`none` applies no isolation**. `hard` is Axon's default when
`audio` is absent. The API accepts exactly `hard`, `soft` or
`none`.

The spawn kinds in the seeds are:

- **`default`** — the fallback arrival point. The API's
  `userresolve` returns this spawn, and Axon falls back to it
  when a more specific kind is absent. A map cannot be
  published without one (§2.5).
- **`visitor`** — a separate arrival point for guests. The seed
  maps put it a few metres outside the `default` point.
- **`clone`** — the arrival point Axon seeks for a clone
  participant before falling back to `default`.
- **`user`** — also accepted by the API, although the seeds do
  not use it: Axon seeks this exact kind for an ordinary user
  participant before falling back to `default`.

### 2.3 Two shapes to copy: a house and an open city

**The family home** (`seed/familyhome-map.json`) is the small,
complete example. Its geometry is:

```json
{"bounds": {"min": [-40, 0, -40], "max": [40, 10, 40]},
 "floors": [{"key": "ground"}],
 "rooms": [
   {"key": "livingroom", "shape": "box", "floor": "ground",
    "min": [-5.5, 0, -12.5], "max": [5.5, 3, -3.5],
    "audio": "hard", "priority": 1},
   {"key": "garden", "shape": "box", "floor": "ground",
    "min": [-40, 0, -40], "max": [40, 10, 40],
    "audio": "soft", "priority": 0}],
 "walls": ["five segments: back, both sides, and the front in two pieces"],
 "doors": [{"rooma": "garden", "roomb": "livingroom",
            "audioleak": 0.3, "passable": true}],
 "spawns": [{"kind": "default", "x": 0, "y": 0, "z": 3},
            {"kind": "visitor", "x": 0, "y": 0, "z": 6},
            {"kind": "clone", "x": 0, "y": 0, "z": -8}],
 "objects": ["14 blocks: the same house, drawn"]}
```

The two rooms overlap: the garden covers the whole bounds, but
the living room's higher priority wins inside the house. The
front wall is two geometry segments, leaving the doorway gap;
the door entry connects `garden` and `livingroom` with a 0.3
audio leak. The `default` and `visitor` spawns are in the
garden, outside the house; the `clone` spawn is inside the
living room.

**The New York document** (`new-york-map-full.json`) is the
template for a big open scene:

```json
{"bounds": {"min": [-130, 0, -130], "max": [130, 100, 130]},
 "floors": [{"key": "ground"}],
 "rooms": [{"key": "city", "shape": "box", "floor": "ground",
            "min": [-130, 0, -130], "max": [130, 100, 130],
            "audio": "soft", "priority": 0}],
 "walls": [],
 "doors": [],
 "spawns": [{"kind": "default", "x": 0, "y": 0, "z": 3},
            {"kind": "visitor", "x": 0, "y": 0, "z": 6},
            {"kind": "clone", "x": 0, "y": 0, "z": -8}],
 "objects": ["129 blocks: the city, drawn"]}
```

That is deliberately minimal: one hearing space, no wall
segments, and the same spawn trio. Its towers are visible
objects, not geometry walls, so they do not divide the city
into rooms or block movement and sound as geometry. The mesh
demo seed (`seed/newyork-mesh-demo.json`) uses the same shape
at a smaller size: one soft `city` room, no walls or doors,
the spawn trio, and four objects.

### 2.4 Publishing through the API

First, a naming correction that matters when you look for the
methods: **there are no JSON-RPC draft or publish methods in
this build**. The only JSON-RPC map method is `mapget`, the
client's read (§2.8). Map editing is REST, under
`/v1/worlds/{id}/map`:

| Operation | Route | What it does |
|---|---|---|
| Map metadata | `GET /v1/worlds/{id}/map` | The latest published `version`, its `geometryhash`, and the world's `renderassetref`; version and hash are null when nothing is published. |
| Read a document | `GET /v1/worlds/{id}/map/geometry` | The stored document. Add `?version=N` for a specific non-draft version; without it, the latest published version. The `geometryhash` is returned as an ETag, and `If-None-Match` with that value gives `304`. |
| Read the draft | `GET /v1/worlds/{id}/map/draft` | The current draft document plus its `draftrevision`; `404` when the world has no draft yet. Owner or editor only. |
| Save the draft | `PUT /v1/worlds/{id}/map/draft` | Replaces the whole draft document. Requires `If-Match` with the current `draftrevision` (see the flow below). |
| Publish | `POST /v1/worlds/{id}/map/publish` | Fully validates and publishes the current draft. |
| Roll back | `POST /v1/worlds/{id}/map/rollback` | With body `{"version": N}`, republishes an older published document as a new highest version (§2.6). |

The normal flow is:

1. **Read the draft** and note its `draftrevision`. If there
   is no draft, the first save uses `If-Match: 0`.
2. **Save the whole document** with
   `PUT /v1/worlds/{id}/map/draft`, the document as the body
   and `If-Match` set to that revision. This is a replacement,
   not a patch: send the complete map, geometry and objects
   together. A successful save returns the new
   `draftrevision` and the document's `geometryhash`.
3. **Repeat step 2** for more edits, each time with the
   revision from the previous answer. A stale revision gives
   `409` — somebody (possibly you, in another window) saved
   first; read the draft again instead of forcing the write.
4. **Publish** with `POST /v1/worlds/{id}/map/publish`. The
   draft row becomes the published version, and the API opens
   a fresh draft copy for the next version in the same
   transaction.
5. **Read it back** through the geometry route above, or let
   a client fetch it with `mapget`.

Access follows the code, not the route's shape. Every map
route needs a valid Api-Token. Draft reading, draft saving,
publishing and rollback additionally need a login session
belonging to the world's owner or an editor member. Ordinary
reads allow a session user with a world role, the Api-Token's
maintainer with a world role, or anyone when the world is
public.

The draft body is capped at **2 MB**, scripts and all. The
main HTTP outcomes are `400` (missing `If-Match`, no body, or
body not JSON), `401` (missing or invalid Api-Token), `403`
(no access, or not owner/editor for a write), `404` (no draft
or no published map, as the route requires), `409` (stale
`If-Match`), `413` (body over 2 MB), `422` (validation — the
next section), and `500` (the save itself failed).

### 2.5 Validation: the rules that bite

Saving a draft calls the API's `validate_geometry` with
publishing off; publishing calls it again with publishing on.
Errors come back as HTTP `422` with the failing entries in one
shape:

```json
{"errors": [{"path": "bounds", "code": "missing",
             "message": "bounds is required"}]}
```

**Rules that already apply to a draft:**

| Path | Code | Rule, with the validator's message where it helps |
|---|---|---|
| *(root)* | `notanobject` | The document must be a JSON object: "geometry must be a JSON object". |
| `bounds` | `missing` | "bounds is required" — yes, already in a draft. |
| `bounds` | `badbounds` | `bounds.min` and `bounds.max` must be `[x, y, z]` numbers, with each min below its max. |
| `floors`, `rooms` | `missingkey`, `duplicatekey` | Every entry needs a string `key`, and keys may not repeat. |
| `rooms` | `badshape` | A room shape must be `box`, `circle` or `polygon`. |
| `rooms` | `badbox`, `badcircle`, `badpolygon` | The shape must carry the fields its kind needs (box min/max; circle centre and radius > 0; polygon at least 3 valid points, and its edges may not cross). |
| `rooms` | `unknownfloor` | A room's `floor` must be a key in `floors`. |
| `rooms` | `badaudio` | `audio` must be `hard`, `soft` or `none`. |
| `walls` | `badwall` | Every wall needs numeric `x1`, `z1`, `x2` and `z2`. |
| `doors` | `unknownroom` | `rooma` and `roomb` must name rooms that exist. |
| `doors` | `badleak` | `audioleak` must be a number between 0 and 1. |
| `spawns` | `badspawn` | Every spawn needs numeric `x`, `y` and `z`. |
| `spawns` | `badkind` | A spawn kind must be `default`, `user`, `clone` or `visitor`. |

There are also size caps: at most 512 rooms, 4096 walls,
1024 doors, 256 zones and 128 spawns (`toomany`).

**Extra rules that only apply at publish:**

| Path | Code | Rule |
|---|---|---|
| `spawns` | `nodefault` | "at least one default spawn is required to publish" |
| `rooms` | `outsidebounds` | A box room's min and max must lie inside `bounds`; a circle room's centre is checked on x and z. |
| `spawns` | `outsidebounds` | A spawn must lie inside `bounds` on x and z. (The y value is not bounds-checked.) |

Two honest edges in the current validator:

- Polygon room points are structurally checked, but their
  points are **not** bounds-checked at publish, unlike box
  rooms and circle centres.
- The validator does **not inspect `objects` at all**. It
  checks the geometry half and ignores unknown fields. A
  document with valid geometry and a broken block or script
  can therefore publish successfully; whether the client
  keeps, skips or rejects that block is governed by §3 and
  §8. A green publish is a geometry verdict, not a scene
  verdict.

### 2.6 Versions and the `geometryhash`

A map has two different counters, and confusing them causes
most publishing surprises:

- **`version`** is the document's version number in
  `mapversions`. The first draft for a world gets one more
  than the highest existing version (so, normally, 1).
  Publishing keeps that number. Old published versions stay
  stored and readable by number.
- **`draftrevision`** is only the edit counter of the current
  draft. It starts at 1 and rises by one on every successful
  draft save. It is the value `If-Match` guards; it is not a
  map version.

When a draft is published, the API immediately opens a fresh
draft copied from it, with the next version number and
`draftrevision` 1. "The current map" for readers is always
the **highest published version number**. Rollback does not
move a pointer backwards: it copies the chosen older document
into a brand-new highest published version and reports both
`version` (the new one) and `fromversion` (the one copied).

Before the API stores a draft, it rewrites the document in
**canonical form**: object keys sorted at every level, arrays
kept in their order, and numbers written in one fixed format.
The `geometryhash` is the SHA-256 of those exact bytes, shown
as lowercase hexadecimal. The same document therefore gets
the same hash regardless of the key order or spacing it was
sent with — and because canonicalisation covers the whole
document, changing one character in a block's script changes
the hash just as surely as moving a wall does.

The hash does two jobs. On the REST geometry route it is the
ETag (`If-None-Match` can answer `304`). And Axon recomputes
the canonical hash of a fetched document and refuses to load
the geometry when it does not match the hash the API
announced. The Subworlds client's own `mapget` parser does
not verify the hash — it reads `data.map` and `data.version`
— so do not treat a successful client fetch as hash
verification; that check is Axon's.

### 2.7 The seed-SQL route

The shipped seeds (`seed/familyhome-map.sql`,
`seed/newyork-mesh-demo.sql`, and the New York seed
`new-york-map.sql`) write a `mapversions` row directly:

```sh
mariadb yvontaapi < seed/familyhome-map.sql
```

Each script sets two variables at the top — set them before
running:

```sql
SET @worldid := 1;    -- the world this map belongs to
SET @createdby := 1;  -- an existing users.id, normally the owner
```

The family-home seed ships with `@worldid` 1, the mesh demo
with 3, and the New York seed with 1 as a placeholder; the
world must already exist. The script then inserts the
document as **version 1, status `published`**, with
`geometryhash` computed in SQL as `SHA2(@geometry, 256)`, and
sets the session to `NO_BACKSLASH_ESCAPES` so the JSON string
escapes inside scripts survive literally.

Re-running a seed **replaces version 1** — its document, hash,
status and publish time — through `ON DUPLICATE KEY UPDATE`.
It does not create a version 2. That has a sharp edge: if the
world already has a higher published version, readers keep
loading that higher version (§2.6), not your replaced
version 1.

Direct SQL bypasses the API route's protections. There is no
Api-Token, session or owner/editor check, no `If-Match`, no
`validate_geometry`, no canonicalisation, and no API audit
record. The shipped seed documents are therefore already
written in canonical form, so the SQL-computed hash is the
canonical hash Axon will recompute. If you edit a seed,
preserve that form — sorted keys and the API's number style.
A hand-edited, non-canonical seed can produce a stored hash
that does not match the document's canonical hash; `mapget`
may still hand the document to the client, but Axon's hash
check can refuse the geometry.

The New York scene is the worked lesson. Dirk's original
document contained **only `objects`**. Through the API it can
never publish: a draft save already fails with `422`, path
`bounds`, code `missing`. A direct SQL insert could make
`mapget` return it — `mapget` parses and returns the stored
document without validating it — but it would still not be a
complete world map: no bounds, no rooms and no spawns for
Axon. The full document therefore added the minimal geometry
of §2.3 and left the objects array unchanged.

### 2.8 How the client loads a map

The client fetches a map **twice in the worst case, once in
the normal case**, and never caches it between visits:

1. When you enter a world, before the Axon connection is
   made, the client prefetches the map for the world named
   by the `worldid` key in `subworlds.conf`. It calls the
   JSON-RPC method `mapget` on `/appapi/v2` with only
   `{"worldid": ...}` — no version — so the API returns the
   latest published version. After a login it uses that
   login's session; on the config fallback (both `apikey`
   and `userid` in the config) it uses the Api-Token alone,
   which the API accepts for the token maintainer's own
   worlds.
2. The answer's `data.map` goes to the client's own parser.
   The parser reads only `objects`; it ignores the geometry
   half. It then builds the block models and creates the
   script runtimes.
3. Axon's `WELCOME` names the world the account actually
   landed in. If that differs from the prefetched world, the
   receive code only sets a flag — a blocking HTTP call does
   not belong in the receive callback — and the frame loop
   fetches the landed world's map once, before drawing. The
   log says, in Dutch, that the map was fetched for one world
   but Axon placed you in another, and that it is fetching
   again for the landed world.
4. Leaving the world destroys the map, its models and its
   script runtimes. Entering again starts at step 1. A map
   published while you are inside a world therefore reaches
   you on your next entry, not mid-visit.

The second line in the client window — the debug line — says
which source you are looking at. The texts are Dutch:

| Debug text | Meaning |
|---|---|
| `kaart: ingebouwd (nog niet opgehaald)` | "Map: built-in (not fetched yet)" — the state before an entry's first fetch. |
| `kaart: API - N blokken (wereld X, versie Y)` | "Map: API — N blocks (world X, version Y)" — the API map was used, and the parser kept N blocks. |
| `kaart: ingebouwd (API gaf geen kaart voor wereld X)` | "Map: built-in (the API gave no map for world X)" — the fallback below. |

The **built-in fallback** is step 1's hardcoded house scene.
It is used when `mapget` fails (for example API code `1404`,
no published map for that world; `1403`, no access; or the
API unreachable) and when the returned document cannot be
read as a map at all. The terminal log distinguishes those:
it prints the `mapget` code and message, or says the world
gave a map that could not be read.

Two cases are **not** the fallback:

- A valid API document **without** an `objects` key is a
  successful fetch of an empty scene: the debug line reports
  the API as source with 0 blocks.
- A document whose individual entries are bad keeps the
  good entries; only the bad blocks are skipped (§3). The
  fallback is for a failed fetch or a wholly unreadable
  document, not for one bad block.

A failed fetch for a world is remembered for that entry —
the client does not retry `mapget` every frame. Leaving and
re-entering is what tries again.

### 2.9 Which route do I use?

- **Real map work: the API draft/publish route (§2.4).**
  It checks permissions, validates the geometry, guards
  against two editors overwriting each other, keeps old
  versions, writes an audit record, and can roll back. This
  is the route a map editor should use.
- **First loading and fixtures: seed SQL (§2.7).** It is
  the practical route for putting a prepared document into
  a database you own — the family home, the mesh demo, the
  New York scene — provided the document is already in
  canonical form and has been checked as carefully as the
  API would have checked it.
- **Either way, test in the client.** Neither route
  validates the `objects` half for you. Enter the world,
  read the debug line (§2.8), and check the log for skipped
  blocks and paused scripts before calling a map finished.

---

## 3. Putting a block in the map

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
The client only reads `objects`; §2 covers the whole document,
including that other half, publishing and loading.)

### The fields, one by one

| Field | Required | What it is |
|---|---|---|
| `id` | yes | The block's name in its world. Used in log lines, so you can see which block a message belongs to. Keep it short: at most 63 characters are kept. |
| `type` | yes | `"box"`, `"sphere"` or `"mesh"` (§7). Anything else is a shape this client cannot draw yet, and the entry is skipped. |
| `position` | yes | `[x, y, z]` in metres — the **centre** of the block. `y` is up: the seed floor sits at `y = -0.05` with height `0.1`, so its top is exactly ground level. |
| `size` | yes* | For a box: the **full** extents `[width, height, depth]`. For a sphere: `[radius]` — one number. *For a mesh it is optional and unused for drawing; without it the mesh's bounding box stands in. |
| `colour` | yes | `[r, g, b]`, or `[r, g, b, a]` with an alpha. Each channel 0–255; values outside that range are clamped to it. |
| `label` | no | Text shown floating over the block. At most 159 characters are kept. |
| `rotation` | no | `[rx, ry, rz]` in **degrees**, around the block's own centre (§7). A malformed one is ignored. |
| `texture` | no | The **name** of a built-in texture: `brick`, `wood`, `stone`, `asphalt`, `grass`, `glass`, `metal` (§7). An unknown name falls back to flat colour, with one log line. |
| `material` | no | The **name** of a built-in material: `matte`, `glass`, `metal`, `emissive`, `water` (§7). An unknown name falls back to `matte`, with one log line. |
| `vertices` | mesh only | The mesh's corners as one flat array of `[x, y, z]` triples, **relative to the block's position** (§7). At most 8192 vertices. |
| `indices` | mesh only | One flat array of vertex numbers, three per triangle. At most 24576. Every number must name an existing vertex. |
| `normals` | no | One `[x, y, z]` per vertex. When absent, the client computes flat normals from the indices. |
| `uvs` | no | One `[u, v]` per vertex, for textures. When absent, all zeros (a texture then shows as its corner colour). |
| `fields` | no | A free-form JSON **object** with the block's own starting values. The script reads it as `fields` (see §4). Anything that is not an object is ignored. |
| `script` | no | The block's JavaScript, as one string. An empty string means no script. Without a script the block is just scenery. |

Unknown extra fields in an entry are ignored, so a newer map does
not break an older client.

**Practical note:** inside the map JSON, the script is a single
string, so newlines are written as `\n` and quotes as `\"`. The
seed file `seed/familyhome-map.json` shows exactly how this looks;
the SQL seed (`seed/familyhome-map.sql`) loads the map as
version 1 of a world. §2.4 and §2.7 set out the two publishing
routes. To try a change: edit the map, publish or load it again,
and re-enter the world.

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

## 4. The script API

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
| `getRotation()` | Returns `[rx, ry, rz]` — the block's current rotation in degrees. Starts at the map's `rotation` (or `[0, 0, 0]`). |
| `setRotation(rx, ry, rz)` | Turns the block **visually** around its own centre, in degrees. Like the offset, it never moves the map position — and it never changes Axon's geometry (§7). |
| `now()` | The world clock: seconds since you entered the world. Starts at 0 and counts up while you are in the world. |
| `log(text)` | Writes a line to the client's log, prefixed with the block's id: `script frontdoor: <text>`. See §8 for where the log goes. |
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

## 5. The rules of the sandbox

Scripts are kept on a short leash, so a broken or runaway script
can never hang or crash the client:

- **One runtime per block.** Each scripted block gets its own
  QuickJS runtime and context. A script can only see and change
  its own block — there is no way to reach another block.
- **No file, network or system access.** The contexts start bare
  and only the functions of §4 are added. Functions for reading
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

## 6. Examples

The first two are the seed map's own scripts, copied word for
word — these are the clock and the door you have already seen
working. The last two are new, and both were run through the real
engine here before being printed: they load without errors and do
exactly what the text below says.

### 6.1 The wall clock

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

### 6.2 The front door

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

### 6.3 A porch lamp (new)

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

### 6.4 A welcome sign (new)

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

## 7. Meshes, rotation, textures and materials (step 5)

Step 5 widens what a block can *look* like. Everything in
this section is map data like the rest — names and numbers,
never files or code. The seed `seed/newyork-mesh-demo.sql`
puts every piece of it in one tiny world: a brick prism
that slowly turns, a water plane, a glass box and a glowing
sphere.

### Mesh blocks: a shape of your own

`"type": "mesh"` gives the block its own geometry instead
of a box or a ball:

```json
{"id": "ramp", "type": "mesh",
 "position": [0, 0.5, 0], "colour": [150, 150, 150],
 "vertices": [0,0,0,  2,0,0,  0,1,0],
 "indices": [0, 1, 2]}
```

- `vertices` are the corners, as one flat array of
  `[x, y, z]` triples, **relative to the block's
  position** — the position stays the block's centre,
  and the offset/rotation machinery works exactly as for
  a box.
- `indices` name the corners, three per triangle.
- `normals` are optional: leave them out and the client
  computes **flat** normals from the indices (each
  triangle gets its own face normal — the right look for
  most generated geometry). Give them and they are used
  as-is, one per vertex.
- `uvs` are optional too: without them every vertex sits
  at texture coordinate (0, 0), so a named texture shows
  as one flat colour. Models converted from a generator
  (below) normally carry real uvs.
- `size` is optional for a mesh and is **not** used to
  draw it; without it, the mesh's bounding box stands in
  as the size (it decides where the label floats).

The rules are hard, and a mesh that breaks one is skipped
like any bad block, with the usual log line:

- at most **8192 vertices** and **24576 indices**;
- the index count is a multiple of 3, and every index
  names an existing vertex;
- `normals`, when given, hold exactly one triple per
  vertex; `uvs` exactly one pair per vertex;
- every number is finite (no `NaN`, no infinities).

**Converting a generated model.** AI 3D generators export
Wavefront `.obj`. The converter in the client tree turns
one into a mesh object:

```sh
python3 tools/obj2mesh.py model.obj --size 6
```

It prints one JSON object — `{"type": "mesh", "vertices":
..., "indices": ..., "normals": ..., "uvs": ...}` — with
the vertices recentred on the model's bounding-box centre
(and, with `--size`, scaled so the largest dimension is
that many metres). Paste it into a map's `objects` array
and add `id`, `position` and `colour` there. Faces with
more than three corners are triangulated; normals and uvs
are carried over when the `.obj` has them, and safely
omitted when it does not. `tools/prism.obj` is a small
hand-written example (a triangular prism — the Flatiron
shape).

### Rotation

`"rotation": [rx, ry, rz]` turns **any** block — box,
sphere or mesh — around its own centre, in degrees:

```json
{"id": "flatiron", "type": "mesh", "rotation": [0, 30, 0], ...}
```

A script can turn its block live, with the same pair of
functions as the offset:

```js
var a = 30;
function onTick(dt) {
  a = (a + dt * 15) % 360;
  setRotation(0, a, 0);
}
```

(That is the demo prism's script: it starts from the
map's 30 degrees and turns 15 degrees per second.)

Rotation is **visual only**. Axon's rooms, walls and
hearing know nothing about it — a rotated wall still
blocks sound along its unrotated geometry line, and the
approach distance of §4 is still measured to the block's
centre. Rotation is for looks: a slanted roof, a turned
tower, a spinning sign.

### Textures: surfaces by name

`"texture": "brick"` wraps the block in one of the
client's built-in textures:

| Name | What it looks like |
|---|---|
| `brick` | Red-brown brick rows on mortar. |
| `wood` | Brown planks with grain streaks. |
| `stone` | Grey stone blocks with speckle. |
| `asphalt` | Dark asphalt with light grit. |
| `grass` | Green grass speckle and blades. |
| `glass` | Pale blue with diagonal light streaks. |
| `metal` | Brushed grey metal with panel seams. |

The client **generates** these procedurally when it
starts — the same pattern on every machine, no image
files, nothing downloaded. A map only ever *names* a
texture; image data never travels in a map. An unknown
name falls back to the block's flat colour, with one log
line (`worldmap: block '<id>': unknown texture ...`).

The block's `colour` tints the texture (a `[40, 110,
180]` water plane is the texture seen through blue).
Boxes and spheres use raylib's standard UVs — the
texture wraps each face once — and a mesh uses its own
`uvs`.

### Materials: how the surface behaves

`"material": "metal"` picks how the block is shaded:

| Name | What it does |
|---|---|
| `matte` | The default look of steps 1–4: flat colour or texture, nothing more. |
| `glass` | Transparent — the block draws at about 0.35 alpha, so you see through it. |
| `metal` | A built-in shader: one directional light with a diffuse term and a specular highlight that moves as you walk. |
| `emissive` | A built-in shader: unlit and brighter than matte — the block glows with its own colour. |
| `water` | A built-in shader: the texture coordinates drift and wobble with time, a soft glint walks over the surface, at about 0.8 alpha. |

The shaders behind `metal`, `emissive` and `water` are
small GLSL programs **compiled into the client**. A map
can only name a material — shader code never arrives as
map data, exactly as image data never does. An unknown
name falls back to `matte`, with one log line.

Texture and material combine freely: `texture: "metal"`
with `material: "metal"` is brushed metal that shines;
`texture: "glass"` with `material: "glass"` is the demo's
glass box. For `glass` and `water` the material sets the
alpha (about 0.35 / 0.8) over whatever alpha the colour
carried.

---

## 8. Finding problems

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
  you are looking at the built-in fallback house. (§2.8 explains
  the fetch and the fallback.)
- *Block visible, but the script does nothing* — is `script` a
  non-empty string? Are the event names spelled exactly
  `onTick`, `onApproach`, `onLeave`, `onUse` (mind the capitals)?
  For `onUse`: are you within 2.5 m, and is another scripted
  block nearer to you?
- *`fields` values seem missing* — `fields` must be a JSON
  object in the map. If a block's fields cannot be read, the
  script gets an empty `{}` instead, and the log says so.
- *Label text cut short* — labels are capped at 159 characters.
- *Mesh block missing* — it broke one of the §7 rules: an
  index past the last vertex, a normals/uvs array of the
  wrong length, an index count that is not a multiple of
  3, a non-finite number, or a mesh over the caps. The
  skip line in the log names the block.
- *Texture or material looks plain* — the name is probably
  misspelled. The log carries one line per block:
  `worldmap: block '<id>': unknown texture '<name>', flat
  colour used` (or `unknown material ... matte used`).

---

## 9. Limits of this version

Honest boundaries of this build:

- **Client-side only.** Scripts run in this client, for what you
  see. The API and Axon never execute them. Server-side
  execution is a later step.
- **Nothing is saved.** Colour, label, offset and rotation
  changes live only in this client's memory. Leave the world
  and come back, and the map is fetched fresh: the door is
  closed again and the sign says what the map says. A script
  cannot write anything back to the API.
- **Blocks cannot talk to each other.** Each script sees only
  its own block. There is no shared state and no way to look up
  or influence another block.
- **Only you trigger your blocks.** Events react to the local
  player — your own position. Other people in the world do not
  set off your blocks' `onApproach` or `onUse` in this slice.
- **A script can only restyle its own block** — colour, label,
  offset, rotation. It cannot change the block's shape or size,
  move its map position, create or delete blocks, or change
  its own code.
- **No in-world editing yet.** To change a script, change the
  map through one of the routes in §2 — API draft/publish for
  normal work, seed SQL only for a first load or fixture — and
  re-enter the world.
- **Blocks have no voice.** Smart objects as participants in
  Axon — the design's `object` type, an object that can speak
  and hear — are not built. Blocks here are seen, not heard.
- **Rotation is visual only.** It turns what you see, never
  Axon's geometry: sound and movement keep following the
  unrotated rooms and walls of the map's other half (§7).
- **Textures and materials are a fixed built-in set.** A map
  names them; it cannot bring its own images or shader code.
  Custom textures (an image of your own as a surface) would
  be a later step, with its own safety questions.
- **Transparency is simple.** `glass` and `water` draw with
  one alpha value; the client does not sort transparent
  blocks against each other, so two see-through blocks
  behind each other can draw in the wrong order. One glass
  box in a scene is fine.
