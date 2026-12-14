# Yvonta API — MariaDB Data Model

**Project:** Yvonta API rebuild as a standalone app in C (replacing PHP)
**Status:** Design for review — Dirk reads, fine-tunes, approves before building
**Date:** 2026-12-13
**Companion documents:** `yvonta-api-design.md` (API scope and behaviour),
`axon-design.md` (Axon voice server, Brains AI)

> **Revision 2026-12-14 (decisions applied — Dirk).** The
> `memories` and `transcripts` tables are **removed**: a clone's
> history lives in **Brains, locally** — the clone/Brains keeps
> its own history itself, remembers who it talked to and when,
> and learns from previous conversations, and that **cannot be
> turned off** (like people). There is no API memory storage, no
> transcript storage, no "don't remember this visit" option and
> no transcript retention period. The model is now **10 tables**
> (was 12). Also decided today and applied below: the account
> login session lasts **30 days**, and the login `sessionid`
> travels as a cookie alongside the `Api-Token` header (valid
> only when both match the same maintainer/app scope); the
> `userid` token is long-lived, revocable by owner/maintainer,
> stored only as a hash, **one per `users` row in v1**; user
> resolve is a separate API method that returns a `sessionid`
> to Axon valid for that one Axon connection only; consent and
> schedule are JSON on the clone row (no separate tables);
> credits — Mollie first (iDEAL), 1 credit = €0.01, packs, no
> expiry, free sandbox test credits, balance credited only on
> a verified payment webhook, balance never negative; usage
> reports are idempotent per `requestid`, accepted up to 24
> hours late, trusted machines only in v1; cloud consent
> default `ownhardwareonly`; avatar files served via signed
> URLs, Womb serves directly, the uploaded photo is not
> retained after generation unless the user chooses to keep it.

> **Revision 2026-12-13 (userid terminology — Dirk).** The
> placeholder name for the end user who uses the app is replaced
> throughout by `userid`: the hello packet is `apikey` +
> `userid`, where `userid` is the login token (`char[128]`)
> identifying the end user within the maintainer's api key. That
> token is not the numeric `users.id` and not the numeric
> `userid` foreign-key columns elsewhere in this model.
> Login-identity fields are now `userhash`, `userexpiresat` and
> `userrevokedat`. A clone row also has a `userid` token to log
> in to Axon as a participant; a maintainer has none. Aura's
> hello field rename to `userid` is a client change still to
> make.
>
> **Revision 2026-12-13 (one users table — Dirk).** `users`,
> `clones` and the separate participant table are combined into
> **one table, `users`**, with a `type`: `maintainer` (developer or app, holds
> the api key, paying customer based on usage), `clone`, or `user`
> (the users of the app). Login identity (`userid` token hash)
> is fields on the same row. **12 tables** then — **10** after the 2026-12-14 removal of `memories`/`transcripts` (top note).
>
> **Revision 2026-12-13 (simplified — Dirk).** The first version was
> too complicated. That version kept it simple: **14 tables**
> instead of 32, and **field and table names are all lowercase,
> no underscores, no camelCase** (`userid`, `apitokens`). Map
> geometry is one JSON
> document per version; the extracted map rows are gone, Axon
> compiles the JSON itself.

> Scope, per Dirk (2026-12-13): the Yvonta API is **user stuff and
> sessions only — no AI, no remote storage**. This model holds
> maintainers, users and clones in one `users` table, Api-Tokens,
> `userid` login tokens, sessions,
> worlds/maps, and credits. (Clone history/memories are **not**
> here — they live in Brains, 2026-12-14.) No provider
> keys, no GLB blobs, no generic key/value store. Brains does all
> AI; Axon does voice; Womb/file service serves avatar files.

---

## 1. Rules

1. **Naming: all lowercase, no underscores, no camelCase.**
   Table names and field names alike: `apitokens`, `userid`,
   `createdat`, `balancecredits`. Index and constraint names
   too (`uqemail`). Enum values too (`ownhardwareonly`). JSON
   keys inside geometry/rules too (`blocksmovement`).
2. **MariaDB, InnoDB, `utf8mb4`.** Every table has a primary key
   `id BIGINT UNSIGNED AUTO_INCREMENT`. Internal numeric ids are
   what gets logged — never credentials.
3. **Secrets are hashed, never stored.** Passwords with Argon2id,
   Api-Tokens, `userid` login tokens and sessionids with SHA-256 as
   `BINARY(32)`, shown once at creation.
4. **Credits are integers.** Money in euro cents. No floats.
5. **The ledger is the truth for credits.** `creditledger` is
   append-only; `balancecredits` on the maintainer row in
   `users` is a cache updated in the same transaction.
6. **Timestamps** are `DATETIME` in UTC. `createdat` everywhere,
   `updatedat` where rows change, `deletedat` for soft delete
   where history must survive (users, worlds).
7. **JSON only where shape is open:** clone persona variables,
   clone stewards, world rules, map geometry. Everything else is
   a real column.
8. **Few indexes:** primary keys, the unique keys named below, and
   one index per foreign key that is actually queried. Add more
   only when a slow query proves the need.

## 2. Tables (10)

```
users (type: maintainer / clone / user)
  │  ├──< sessions            (maintainer + user login)
  │  ├──< apitokens           (maintainer only; api keys)
  │  ├──< users (ownerid)     (clones owned by maintainer/user)
  │  ├──< worlds (ownerid) ──< worldmembers (userid, any type)
  │  │        └──< mapversions (geometry JSON)
  │  ├──< creditledger        (userid = maintainer, the payer)
  │  ├──< purchases           (userid = maintainer)
  │  └──< usagereports        (maintainerid pays, cloneid spends)
  └── login-identity fields on the row itself (userhash + apitokenid)

log (failed logins + audit)
```

| Table | Holds |
|---|---|
| `users` | maintainers, app users and clones in one table (`type`); login, balance, clone persona/avatar/voice/consent and login identity are fields on the row |
| `sessions` | login sessions (sessionid hash), maintainer/user only |
| `apitokens` | api keys of a maintainer, app name on the token |
| `worlds` | world definition and rules |
| `worldmembers` | who may enter / edit a world (any user type) |
| `mapversions` | map geometry JSON, draft and published versions |
| `creditledger` | append-only credit movements, per maintainer |
| `purchases` | credit purchases and payment webhooks, per maintainer |
| `usagereports` | usage reported by Brains (LLM) and Axon (STT/TTS), idempotent per `requestid` |
| `log` | failed logins (lockout) and audit, one table |

The three user types:

- **`maintainer`** — developer or app. Holds the api key
  (`apitokens.userid` points at the maintainer row) and is the
  **paying customer based on usage**: `balancecredits` lives on
  the maintainer row and all usage debits the maintainer. A
  maintainer has no `userid` login token — it is the app, not a
  participant.
- **`user`** — a user of the app. Logs in with email/password,
  logs in to Axon with a `userid` login token.
- **`clone`** — a clone. No email/password; authenticates to
  Axon (via Brains) with its `userid` login token. Persona,
  voice, avatar and consent are fields on its row; `ownerid` is the maintainer
  or user who owns it.

What was cut to get here: `clones` as a separate table and a
separate participant table (fields on `users` now), `apps`
(app name is a field on the token), avatar/voice reference tables (fields on the clone
row), steward/consent tables (flags + JSON on the clone row,
changes in `log`), credit accounts/packs/reservations/prices
(balance on the maintainer row, packs and prices in config/code,
plain balance check instead of reserve/settle), payment events
(webhook payload on `purchases`), the `maps` table and all extracted map rows (one
map per world, geometry JSON in `mapversions` only).

## 3. Table details

### 3.1 `users` — maintainer, user and clone in one table

One row per maintainer, app user or clone; `type` says which.
Fields that do not apply to a type stay NULL. Matches EgoLink
`register(email, password, name, gender, birthdate)` returning
`{userid, email, sessionid, role, name}` — `role` on the wire is
the `type` value (`maintainer` or `user`; a clone never
registers).

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | numeric id returned as `userid` by register/login; also the clone id when type is clone. Not the `userid` login token in the hello packet (see login-identity fields below) |
| `type` | ENUM('maintainer','clone','user') | |
| `name` | VARCHAR(128) | display name; persona name for a clone (`presona` lookup) |
| `email` | VARCHAR(254) NULL | UNIQUE, login name, lowercase; maintainer/user only, NULL for clone |
| `passwordhash` | VARCHAR(255) NULL | Argon2id; maintainer/user only, NULL for clone |
| `gender` | VARCHAR(32) NULL | free text, as sent by client |
| `birthdate` | DATE NULL | |
| `ownerid` | BIGINT UNSIGNED NULL FK → users | clone only: the maintainer or user who owns the clone |
| `balancecredits` | BIGINT | maintainer only: cache of ledger sum, the payer; never goes negative (decided 2026-12-14): a debit cannot take it below zero. Unused (0) for user/clone |
| `status` | ENUM('active','disabled') | disabled = cannot login, enter Axon or spend |
| `createdat`, `updatedat`, `deletedat` | DATETIME | soft delete |

Clone fields, on the same row (NULL/unused for maintainer/user).
`presona(name, invars)` is today's partial fetch of a clone row
(`owner, name, role, voice`); prompt assembly from it is Brains
work, never the API's. Avatar and voice are references only —
GLB files live at Womb/file service, voice samples at
Brains/Cortex.

| Field | Type | Notes |
|---|---|---|
| `roletext` | MEDIUMTEXT NULL | persona/role text, returned raw |
| `personavars` | JSON NULL | default invars values |
| `voiceid` | VARCHAR(128) NULL | Brains maps it to Chatterbox sample / ElevenLabs voice |
| `voicesampleref` | VARCHAR(512) NULL | path/URL at Brains/Cortex |
| `wombavatarid` | VARCHAR(64) NULL | the `X-Avatar-Id` from Womb |
| `avatarurl` | VARCHAR(512) NULL | body GLB at Womb/file service |
| `wearables` | JSON NULL | selected hair/clothing/shoes/glasses names |
| `consentcloud` | ENUM('allow','ownhardwareonly') | enforced by Brains routing |
| `stewards` | JSON NULL | who else may talk/embody/edit: `[{"userid":1,"permission":"edit"}]` |
| `schedule` | JSON NULL | when the clone is present/awake in its world; JSON on the row, no separate table (decided 2026-12-14) |
| `resident` | TINYINT(1) | lives in a world around the clock |
| `worldid` | BIGINT UNSIGNED NULL FK → worlds | home/default world (clone, and user default entry) |

Login-identity fields, on the same row. The `userid` token is
the login identity of a participant in Axon: both a `user` (the
end user who uses the app) and a `clone` log in to Axon with a
`userid` token, so a clone row also has one to log in as a
participant (a maintainer does not — it is the app, not a
participant, and has none). Here `userid` is that login token
(`char[128]` in the hello packet, alongside `apikey`),
identifying the participant within the maintainer's api key; it
is **not** the numeric `users.id` and not the numeric `userid`
foreign-key columns elsewhere in this model. The token is
≥128-bit random, generated by the API, stored only as SHA-256,
valid **only together with its issuing Api-Token** — user
resolve always scopes by token first. Rotate = write a new
`userhash` on the row (the old one stops working at once);
revoke = set `userrevokedat`. Decided 2026-12-14: the token is **long-lived**, revocable by the owner/maintainer, and there is **one per `users` row in v1** (multiple app identities per row is a later possibility only).

| Field | Type | Notes |
|---|---|---|
| `apitokenid` | BIGINT UNSIGNED NULL FK → apitokens | issuing token; the scope of the `userid` login token |
| `userhash` | BINARY(32) NULL | SHA-256 of the `userid` login token |
| `userexpiresat` | DATETIME NULL | |
| `userrevokedat` | DATETIME NULL | |
| `lastseenat` | DATETIME NULL | last successful Axon hello |

Unique key `(apitokenid, userhash)` — the hello resolve
key. Index `(type, ownerid)` for "clones of this owner".
**One login identity per row in v1** (decided 2026-12-14),
keep it simple: a user who later needs identities in several
apps (several tokens) needs either several rows or a separate
participant table again — a later possibility only.

Type rules are checked in the app, with simple MariaDB `CHECK`s
where they fit (see SQL): maintainer/user have email +
passwordhash, clone has neither and must have `ownerid`;
`userhash` and `apitokenid` are both NULL or both set;
only a maintainer row may hold api tokens, buy credits or be
debited; only a clone row may be `cloneid` in
`usagereports`/`creditledger`. Clone name unique per owner among
non-deleted clones: app-enforced in a transaction (MariaDB has
no partial unique index). Consent changes are written to `log`,
so the history of a flag survives without a consent table.
**Decided 2026-12-14:** cloud consent default is
`ownhardwareonly` — cloud use only by explicit opt-in, missing
consent means no cloud. **Decided 2026-12-14:** avatar files
are served via **signed URLs**; Womb serves directly (no PHP
proxy); the uploaded photo is not retained after generation
unless the user chooses to keep it.
**[DECISION]** admin access: no admin type in v1 — Dirk's own
maintainer row plus direct DB access, or an `admin` flag later.

### 3.2 `sessions`

The sessionid is a bearer credential: store only its SHA-256 hash,
shown once at login/register. Logout sets `revokedat`. Sessions
are for maintainer and user rows only (a clone has no password
and never logs in this way).

`id`, `userid` FK → users, `sessionhash` BINARY(32) UNIQUE,
`expiresat`, `revokedat` NULL, `createdat`. **Decided
2026-12-14:** the account login session lasts **30 days**; the
login `sessionid` travels as a **cookie**, alongside the
`Api-Token` header identifying the app, and a call is valid
only when both match the same maintainer/app scope.

### 3.3 `apitokens`

The api keys. They stay a table, not fields on the maintainer
row, so a maintainer can have several keys/apps and revoke one
without killing the others. `apitokens.userid` is always a
maintainer row — the maintainer pays for all usage under its
tokens.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | internal, loggable |
| `userid` | BIGINT UNSIGNED FK → users | the maintainer who owns the key and pays |
| `appname` | VARCHAR(128) | "Unity build", "Brains home", … |
| `tokenhash` | BINARY(32) | UNIQUE, SHA-256, shown once |
| `sandbox` | TINYINT(1) | test token, test credits |
| `ratelimitperminute` | INT UNSIGNED | simple per-token cap |
| `expiresat`, `revokedat`, `lastusedat` | DATETIME NULL | |
| `createdat` | DATETIME | |

### 3.4 `worlds` and `worldmembers`

`worlds`: `id`, `ownerid` FK → users (maintainer or user), `name`, `description`,
`rules` JSON (hearing radius, nearby radius, autonomy rules —
shape evolves, hence JSON), `renderassetref` VARCHAR(512) NULL
(scene/GLB for clients; never the map geometry), `public`
TINYINT(1), `createdat`, `updatedat`, `deletedat`.
See-but-not-hear across rooms is a value in `rules`, not a field.

`worldmembers`: who may enter and who may edit. `id`, `worldid`
FK, `userid` FK → users (**any type** — maintainer, user or
clone, one field now that they share a table), `role`
ENUM('editor','member','visitor','banned'), `createdat`. The
owner needs no row. Unique key `(worldid, userid)`.

### 3.5 `mapversions` — map storage

A **map** is the presence/audio geometry of a world: where
participants may stand and move, which room they are in, who can
hear whom. It is not the render asset (that is
`worlds.renderassetref`). **One map per world** in v1, stored as
versions directly under the world. Geometry is **2.5D**:
footprints in the XZ plane plus a Y range. Coordinates are
meters, shared with Axon movement packets: `x` east, `y` up,
`z` south, heading in radians, 0 = facing `-z`, positive
clockwise from above.

The geometry JSON contains: **bounds** (playable rectangle),
**floors** (named Y levels), **rooms** (stable `key`, name,
box/circle/polygon shape, `priority` for overlap, `audio`
hard/soft/none — hard is the isolation default), **walls**
(segments and obstacle footprints, `blocksmovement` and
`blocksaudio` separately), **doors** (room to room or outdoors,
`audioleak` 0–1, `passable`, floor change for stairs),
**zones** (hearing/nearby/gain/quiet overrides), **spawns**
(default/user/clone/visitor, at least one default required to
publish), and optional explicit **walkable** polygons (default:
bounds minus walls/obstacles). Field names inside the JSON are
all lowercase too. Room membership when rooms overlap: highest
`priority`, then smallest area — Axon always has one answer.

```json
{
  "format": 1,
  "bounds": {"min": [-40, 0, -30], "max": [40, 6, 30]},
  "floors": [{"key": "ground", "y": 0}],
  "rooms": [
    {"key": "living", "name": "Living room", "shape": "box",
     "min": [-12, 0, -8], "max": [-2, 3, 4], "floor": "ground",
     "priority": 0, "audio": "hard"}
  ],
  "walls": [
    {"key": "w1", "x1": -2, "z1": -8, "x2": -2, "z2": 4,
     "thickness": 0.2, "ymin": 0, "ymax": 3, "floor": "ground",
     "blocksmovement": true, "blocksaudio": true}
  ],
  "doors": [
    {"key": "d1", "rooma": "living", "roomb": null, "x": -2, "z": 0,
     "width": 1.0, "floor": "ground", "audioleak": 0.6,
     "passable": true, "defaultopen": true}
  ],
  "zones": [],
  "spawns": [
    {"key": "entry", "x": 0, "y": 0, "z": 12, "heading": 3.14159,
     "floor": "ground", "kind": "default"}
  ],
  "walkable": []
}
```

Storage is just the JSON document — no extracted rows. Axon
compiles the JSON into its own structures at load; if a dashboard
ever needs "rooms in world X", it reads the JSON. Limits enforced
at validation: geometry ≤ 2 MB, ≤ 512 rooms, ≤ 4096 walls,
≤ 256 zones, ≤ 128 spawns, ≤ 1024 doors, polygon ≤ 256 points.

`mapversions` fields: `id`, `worldid` FK, `version` INT UNSIGNED
(1, 2, 3… per world), `status` ENUM('draft','published',
'archived'), `geometry` JSON, `geometryhash` BINARY(32) (SHA-256
of the canonical JSON — ETag and Axon cache key),
`draftrevision` INT UNSIGNED (optimistic locking), `createdby`
FK → users, `publishedat` NULL, `createdat`, `updatedat`.
Unique key `(worldid, version)`. One draft per world at a time,
app-enforced. Published versions are immutable; rollback =
republish an older version as the active one (the active version
is the highest published; `worlds` needs no pointer field).

Canonical JSON: the API parses, validates and re-serializes the
geometry (sorted keys, fixed number formatting) before storing
and hashing, so the same map always hashes the same.

**Read flow.** User resolve returns `worldid`, map `version`
and `geometryhash`. Axon caches compiled maps by hash; on a miss
it fetches `GET /v1/worlds/{worldid}/map/geometry?version={n}`
with its service Api-Token, `If-None-Match` → 304 when unchanged,
verifies the hash, compiles (`map.c` in Axon), caches. A reality
pins its version at start; publishing never mutates a running
reality. Brains and clients fetch the same geometry under world
membership. No map or API down: Axon falls back to bounds-only
presence. JSON only in v1; a binary format later only if
profiling demands it.

**Write flow.** World owner and `editor` members only, user
session auth, every write in `log`.

- `GET /v1/worlds/{worldid}/map/draft` — draft geometry +
  `draftrevision`.
- `PUT /v1/worlds/{worldid}/map/draft` — save draft.
  `If-Match: {draftrevision}` required; mismatch = 409, editor
  reloads. Server validates structure, canonicalizes, hashes,
  increments `draftrevision`.
- `POST /v1/worlds/{worldid}/map/publish` — full validation;
  draft becomes the new published version; a fresh draft opens
  from it.
- `POST /v1/worlds/{worldid}/map/rollback` — make an older
  published version active again.

Validation is server-side, always: JSON parses, numbers finite,
keys unique, polygons closed and not self-intersecting, door
rooms exist, floors exist, counts within limits; on publish also
rooms/spawns inside bounds, spawns walkable, at least one default
spawn. Errors return `{path, code, message}` so the editor can
point at the problem. Reachability and equal-priority overlaps
warn, not reject **[DECISION]**. REST vs JSON-RPC for map editing
**[DECISION]** (recommendation: REST, geometry is a resource with
an ETag). Axon re-validates defensively at load and refuses a map
it cannot compile.

### 3.6 Credits: `creditledger`, `purchases`, `usagereports`

Packs and prices live in config/code, not the database. Spend is
a plain balance check before work, debit after — no reservations.
**The maintainer pays**: every debit lands on the maintainer who
owns the Api-Token the usage came in under.

`creditledger`: append-only truth. `id`, `userid` FK → users
(the maintainer, payer), `kind`
ENUM('purchase','grant','debit','refund','adjustment'),
`credits` BIGINT (signed: + in, − out), `balanceafter` BIGINT,
`apitokenid` NULL FK, `cloneid` NULL FK → users (type clone),
`stage`
ENUM('stt','llm','tts','voiceclone','avatar','hosting','other')
NULL, `route` ENUM('cortex','cloud') NULL, `units` BIGINT
UNSIGNED NULL, `requestid` VARCHAR(64) NULL UNIQUE (reporter
idempotency key; MariaDB allows many NULLs in a unique key),
`purchaseid` NULL FK, `note` VARCHAR(255) NULL, `createdat`.
Index `(userid, createdat)`. Corrections are `adjustment` rows;
ledger rows are never updated or deleted.

`purchases`: `id`, `userid` FK → users (the maintainer buying),
`provider` ENUM('mollie',
'stripe'), `providerpaymentid` VARCHAR(128), `status`
ENUM('pending','paid','failed','refunded','chargeback'),
`credits` BIGINT UNSIGNED, `amountcents` INT UNSIGNED,
`vatcents` INT UNSIGNED, `webhookpayload` JSON NULL (last raw
webhook, for audit), `createdat`, `paidat` NULL.
Unique key `(provider, providerpaymentid)` — a replayed webhook
finds the same row and credits nothing twice. Balance is credited
only on a verified webhook, in one transaction with the ledger
row. **Decided 2026-12-14:** payment provider **Mollie first
(iDEAL)**, Stripe later if ever; **1 credit = €0.01**; credit
packs; credits **do not expire**; free sandbox test credits;
family subscription first with Yvonta as maintainer, developer
credits later. (Pack sizes/prices themselves are still to fill
in.)

`usagereports`: one row per usage report (Brains reports LLM usage, Axon reports STT/TTS usage). `id`,
`requestid` VARCHAR(64) UNIQUE, `maintainerid` FK → users (the
payer, owner of the token), `apitokenid` FK, `cloneid` NULL
FK → users (the clone that spent), `stage`, `route`, `units`
BIGINT UNSIGNED, `creditscharged`
BIGINT, `reportedat` DATETIME (Brains clock), `createdat`
(server clock). The unique `requestid` is the idempotency gate:
a retry inserts nothing and debits nothing. **Decided
2026-12-14:** late reports are accepted up to **24 hours**;
the balance never goes negative; in v1 only **trusted
machines** may report usage (signed reports later).

### 3.7 `log`

One table for failed logins and audit. `id`, `kind`
ENUM('authfail','audit'), `userid` NULL FK → users (any type), `apitokenid` NULL FK,
`action` VARCHAR(64) (`login`, `hello`, `clonedelete`,
`tokenrevoke`, `consentchange`, `mappublish`, …), `scopekey`
VARCHAR(128) NULL (email hash / token id / IP for lockout counts —
never a raw credential), `target` VARCHAR(128) NULL (table and id
as text, e.g. `users:42`), `detail` JSON NULL, `createdat`.
Index `(kind, scopekey, createdat)`. Lockout = count of `authfail`
in a window. Nightly purge of `authfail` older than 7 days; audit
rows kept. Never log credential values in `detail`.

## 4. Hot-path queries

Prepared statements from C; hashes computed in the app, the
database never sees a raw credential.

### 4.1 Hello user resolve (Axon → API, every login)

The hello packet is `apikey` + `userid`, where `userid` is the
login token (`char[128]`) identifying the end user (or clone)
within the maintainer's api key — not the numeric `users.id`
and not a numeric `userid` foreign-key column.

```sql
SELECT u.id, u.type, u.name, u.worldid, u.ownerid,
       t.userid AS maintainerid
FROM apitokens t
JOIN users u ON u.apitokenid = t.id
WHERE t.tokenhash = ?            -- SHA-256(apikey)
  AND t.revokedat IS NULL
  AND (t.expiresat IS NULL OR t.expiresat > NOW())
  AND u.userhash = ?             -- SHA-256(userid token)
  AND u.type IN ('user','clone')
  AND u.status = 'active' AND u.deletedat IS NULL
  AND u.userrevokedat IS NULL
  AND (u.userexpiresat IS NULL OR u.userexpiresat > NOW());
```

No row = refuse hello, write an `authfail` row to `log`, count
for lockout. On success update `users.lastseenat`. The API
returns a **`sessionid` to Axon, valid for that one Axon
connection only** (decided 2026-12-14) — it is not a login
session and is not stored in `sessions`. The result
says who it is (`id`, `type`, `name`), which world it enters
(`worldid`, then map version + hash per §4.5) and which
maintainer pays (`maintainerid`).

### 4.2 Balance check (Brains before spending)

The maintainer's balance — Brains knows the maintainer from its
Api-Token (`apitokens.userid`):

```sql
SELECT balancecredits FROM users
WHERE id = ? AND type = 'maintainer';
```

### 4.3 Usage report (Brains after AI work, idempotent)

```sql
START TRANSACTION;
-- idempotency gate: duplicate requestid fails here, debit nothing
INSERT INTO usagereports
  (requestid, maintainerid, apitokenid, cloneid, stage, route,
   units, creditscharged, reportedat)
VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?);

-- debit the maintainer (payer)
UPDATE users SET balancecredits = balancecredits - ?
WHERE id = ? AND type = 'maintainer';
SELECT balancecredits FROM users WHERE id = ?;  -- for balanceafter

INSERT INTO creditledger
  (userid, kind, credits, balanceafter, apitokenid, cloneid,
   stage, route, units, requestid)
VALUES (?, 'debit', -?, ?, ?, ?, ?, ?, ?, ?);
COMMIT;
```

A retry after an outage hits the unique `requestid`, rolls
back, and the API answers "already recorded". Late reports are
accepted up to 24 hours and debit on arrival; the balance
**never goes negative** (decided 2026-12-14) — the debit cannot
take `balancecredits` below zero, and the balance check stops
new spend at zero.

### 4.4 `presona` fetch (compatibility)

```sql
SELECT o.name AS owner, cl.name, cl.roletext AS role,
       cl.voiceid AS voice
FROM users cl JOIN users o ON o.id = cl.ownerid
WHERE cl.type = 'clone' AND cl.ownerid = ? AND cl.name = ?
  AND cl.deletedat IS NULL;
```

Returns exactly `{owner, name, role, voice}` as EgoLink expects;
`invars` accepted and ignored server-side (Brains renders).

### 4.5 Map fetch (Axon reality start)

Active version for a world (resolve returns the same version +
hash):

```sql
SELECT version, geometryhash
FROM mapversions
WHERE worldid = ? AND status = 'published'
ORDER BY version DESC
LIMIT 1;
```

Geometry by version (ETag = hex of `geometryhash`; answer 304
when `If-None-Match` matches, before selecting the document):

```sql
SELECT geometry, geometryhash
FROM mapversions
WHERE worldid = ? AND version = ? AND status != 'draft';
```

Draft save: `UPDATE mapversions SET geometry = ?, geometryhash = ?,
draftrevision = draftrevision + 1 WHERE worldid = ? AND
status = 'draft' AND draftrevision = ?` — 0 rows updated = 409
conflict. Publish flips `status` and `publishedat` and opens the
next draft, in one transaction.

## 5. MariaDB specifics

- InnoDB, `utf8mb4` / `utf8mb4_unicode_ci`, strict `sql_mode`
  (`STRICT_TRANS_TABLES,NO_ZERO_DATE`) so bad data fails loudly.
  The C app sets time zone `+00:00` on every connection.
- JSON fields: `users.personavars`, `users.wearables`,
  `users.stewards` (clone rows), `worlds.rules`,
  `mapversions.geometry`,
  `purchases.webhookpayload`, `log.detail`. MariaDB stores JSON
  as LONGTEXT with a validity check. Query inside JSON only for
  dashboard convenience.
- Nightly job: purge old
  `authfail` log rows, check each maintainer's `users.balancecredits` equals the
  ledger sum and alert on drift.
- Backups: `mariadb-backup` or `mysqldump --single-transaction`
  while small; binary logs for point-in-time once credits are
  real money. Test a restore before outside developers.
- Least privilege: the C app connects as a dedicated DB user with
  SELECT/INSERT/UPDATE/DELETE on this schema only. Migrations run
  as a separate admin user. DB password from environment, never
  in code or Git.

## 6. Migration from the current PHP/EgoLink shapes

| Today (EgoLink-proven) | New model |
|---|---|
| `register(...)` → `{userid,email,sessionid,role,name}` | `users` row (type maintainer/user) + `sessions` row; same result shape, `role` = `type` |
| `login` / `logout` / `isloggedin` | session hash lookup / `revokedat` / expiry |
| `balance` → `long` | `balancecredits` of the maintainer who owns the token |
| `userstats` | COUNT(users) per type; online/playing are Axon-live state **[DECISION]** |
| `presona(name, invars)` → `{owner,name,role,voice}` | clone row fetch from `users` (§4.4), spelling kept |
| `Api-Token` header | `apitokens.tokenhash` lookup |
| `sessionid` cookie | `sessions.sessionhash` lookup |
| `getcats/putdata/getdata` remote storage | **gone** — proper records instead (clone rows in `users`, worlds, credits) |
| Avatar GLB Base64 in storage | fields on the clone row in `users`; file at Womb/file service |
| `llm.php` / `tts.php` / STT / voice cloning | **gone from API** — Brains; usage arrives as `usagereports` |

Stand the C app up beside PHP against this schema, import
maintainers/users/clones/balances into the one `users` table
(passwords: force reset or verify-and-rehash
on first login **[DECISION]**), point EgoLink's JSON-RPC URL at
the C app, keep PHP only for legacy AI endpoints until Brains
replaces them, then switch PHP off. JSON-RPC envelope stays
identical so shipped clients don't break.

## 7. The standalone C app — notes

Dirk's C style rules apply, same as Axon/Aura: function names in
capitals `FILENAME_FUNCTIONNAME` (underscore only after the
filename), one `typedef struct` per `.h`/`.c` group named as the
filename in capitals, `#pragma once`, properties variable always
lowercase `v`.

Modules, one class each: `database` (libmariadb pool, prepared
statements, transactions), `user` (the one `users` table:
register/login/sessions, clone records, consent, `presona`),
`token` (Api-Tokens, `userid` token issue and user resolve on
the user row),
`world` (worlds, members), `map` (draft/
publish, geometry validation + canonicalization + hash),
`credits`
(purchases, webhooks, ledger, usage reports), `jsonrpc`,
`httpserver` (libwebsockets or libmicrohttpd **[DECISION]** —
libwebsockets matches Axon/Aura), `config` (environment only, no
secrets in code).

There is no `memory` module: a clone's history lives in Brains
itself, not in this API (decided 2026-12-14).

Prepared statements for every query with user input, no
string-built SQL. Small connection pool (8–16). Transactions
exactly where §4 shows them, plus purchase crediting and
`userid` token rotation (one UPDATE on the user row). SHA-256
for api tokens, `userid` tokens and sessionids, Argon2id
for passwords, constant-time compare. Debug logging through
`E(...)`, internal numeric ids only.

## 8. Decisions for Dirk

Decided 2026-12-14 and applied above: credit unit and payment
provider (Mollie first, 1 credit = €0.01, no expiry, free
sandbox test credits, family subscription first), session
lifetime (30 days, sessionid as cookie next to the Api-Token
header), `userid` token rules (long-lived, revocable by
owner/maintainer, one per row in v1, connection-scoped
`sessionid` from user resolve), cloud consent default
(`ownhardwareonly`), avatar URLs (signed, Womb direct, photo
not retained), consent/schedule as JSON on the clone row, and
the removal of `memories`/`transcripts` (clone history lives
in Brains). Still open:

1. HTTP library for the C app; Argon2 library.
2. Password migration from PHP: forced reset vs verify-and-rehash.
3. `userstats` online/playing: Axon-reported, or dropped.
4. Admin access: no admin type in v1 — Dirk's own maintainer
   row plus direct DB access, or an `admin` flag later.
5. Maps: one map per world in v1 (this design); explicit
   walkable polygons or bounds-minus-obstacles only; editor
   role or owner-only editing; REST vs JSON-RPC for map
   editing; Axon service token for map reads; publish
   reachability warn vs reject.

## Appendix A — CREATE TABLE SQL

Ready to run on MariaDB 10.6+. Creates schema `yvontaapi`.
Reviewed, not executed — no MariaDB on this machine.

```sql
CREATE DATABASE IF NOT EXISTS yvontaapi
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE yvontaapi;

CREATE TABLE users (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  type ENUM('maintainer','clone','user') NOT NULL DEFAULT 'user',
  name VARCHAR(128) NOT NULL,
  email VARCHAR(254) NULL,
  passwordhash VARCHAR(255) NULL,
  gender VARCHAR(32) NULL,
  birthdate DATE NULL,
  ownerid BIGINT UNSIGNED NULL,
  balancecredits BIGINT NOT NULL DEFAULT 0,
  status ENUM('active','disabled') NOT NULL DEFAULT 'active',
  roletext MEDIUMTEXT NULL,
  personavars JSON NULL,
  voiceid VARCHAR(128) NULL,
  voicesampleref VARCHAR(512) NULL,
  wombavatarid VARCHAR(64) NULL,
  avatarurl VARCHAR(512) NULL,
  wearables JSON NULL,
  consentcloud ENUM('allow','ownhardwareonly')
    NOT NULL DEFAULT 'ownhardwareonly',
  stewards JSON NULL,
  schedule JSON NULL,
  resident TINYINT(1) NOT NULL DEFAULT 0,
  worldid BIGINT UNSIGNED NULL,
  apitokenid BIGINT UNSIGNED NULL,
  userhash BINARY(32) NULL,
  userexpiresat DATETIME NULL,
  userrevokedat DATETIME NULL,
  lastseenat DATETIME NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  deletedat DATETIME NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqemail (email),
  UNIQUE KEY uqtokenuser (apitokenid, userhash),
  KEY idxtypeowner (type, ownerid),
  KEY idxworldid (worldid),
  CONSTRAINT fkusersowner FOREIGN KEY (ownerid) REFERENCES users(id),
  CONSTRAINT chkuserlogin CHECK (
    (type = 'clone' AND email IS NULL AND passwordhash IS NULL
       AND ownerid IS NOT NULL)
    OR (type IN ('maintainer','user') AND email IS NOT NULL
       AND passwordhash IS NOT NULL AND ownerid IS NULL)),
  CONSTRAINT chkuserloginidentity CHECK (
    (apitokenid IS NULL AND userhash IS NULL)
    OR (apitokenid IS NOT NULL AND userhash IS NOT NULL
       AND type IN ('user','clone')))
) ENGINE=InnoDB;

CREATE TABLE sessions (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  userid BIGINT UNSIGNED NOT NULL,
  sessionhash BINARY(32) NOT NULL,
  expiresat DATETIME NOT NULL,
  revokedat DATETIME NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqsessionhash (sessionhash),
  KEY idxuserid (userid),
  CONSTRAINT fksessionsuser FOREIGN KEY (userid) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE apitokens (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  userid BIGINT UNSIGNED NOT NULL,
  appname VARCHAR(128) NOT NULL DEFAULT '',
  tokenhash BINARY(32) NOT NULL,
  sandbox TINYINT(1) NOT NULL DEFAULT 0,
  ratelimitperminute INT UNSIGNED NOT NULL DEFAULT 600,
  expiresat DATETIME NULL,
  revokedat DATETIME NULL,
  lastusedat DATETIME NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqtokenhash (tokenhash),
  KEY idxuserid (userid),
  CONSTRAINT fkapitokensuser FOREIGN KEY (userid) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE worlds (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  ownerid BIGINT UNSIGNED NOT NULL,
  name VARCHAR(128) NOT NULL,
  description VARCHAR(512) NULL,
  rules JSON NULL,
  renderassetref VARCHAR(512) NULL,
  public TINYINT(1) NOT NULL DEFAULT 0,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  deletedat DATETIME NULL,
  PRIMARY KEY (id),
  KEY idxownerid (ownerid),
  CONSTRAINT fkworldsowner FOREIGN KEY (ownerid) REFERENCES users(id)
) ENGINE=InnoDB;

-- users points at apitokens/worlds, which point back at users:
-- add those two foreign keys now that both tables exist
ALTER TABLE users
  ADD CONSTRAINT fkusersapitoken
    FOREIGN KEY (apitokenid) REFERENCES apitokens(id),
  ADD CONSTRAINT fkusersworld
    FOREIGN KEY (worldid) REFERENCES worlds(id);

CREATE TABLE worldmembers (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  worldid BIGINT UNSIGNED NOT NULL,
  userid BIGINT UNSIGNED NOT NULL,
  role ENUM('editor','member','visitor','banned')
    NOT NULL DEFAULT 'member',
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqworlduser (worldid, userid),
  CONSTRAINT fkworldmembersworld
    FOREIGN KEY (worldid) REFERENCES worlds(id),
  CONSTRAINT fkworldmembersuser
    FOREIGN KEY (userid) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE mapversions (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  worldid BIGINT UNSIGNED NOT NULL,
  version INT UNSIGNED NOT NULL,
  status ENUM('draft','published','archived')
    NOT NULL DEFAULT 'draft',
  geometry JSON NOT NULL,
  geometryhash BINARY(32) NOT NULL,
  draftrevision INT UNSIGNED NOT NULL DEFAULT 1,
  createdby BIGINT UNSIGNED NOT NULL,
  publishedat DATETIME NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqworldversion (worldid, version),
  KEY idxworldstatus (worldid, status),
  CONSTRAINT fkmapversionsworld
    FOREIGN KEY (worldid) REFERENCES worlds(id),
  CONSTRAINT fkmapversionscreatedby
    FOREIGN KEY (createdby) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE purchases (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  userid BIGINT UNSIGNED NOT NULL,
  provider ENUM('mollie','stripe') NOT NULL,
  providerpaymentid VARCHAR(128) NOT NULL,
  status ENUM('pending','paid','failed','refunded','chargeback')
    NOT NULL DEFAULT 'pending',
  credits BIGINT UNSIGNED NOT NULL,
  amountcents INT UNSIGNED NOT NULL,
  vatcents INT UNSIGNED NOT NULL DEFAULT 0,
  webhookpayload JSON NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  paidat DATETIME NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqproviderpayment (provider, providerpaymentid),
  KEY idxuserid (userid),
  CONSTRAINT fkpurchasesuser FOREIGN KEY (userid) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE creditledger (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  userid BIGINT UNSIGNED NOT NULL,
  kind ENUM('purchase','grant','debit','refund','adjustment')
    NOT NULL,
  credits BIGINT NOT NULL,
  balanceafter BIGINT NOT NULL,
  apitokenid BIGINT UNSIGNED NULL,
  cloneid BIGINT UNSIGNED NULL,
  stage ENUM('stt','llm','tts','voiceclone','avatar','hosting',
    'other') NULL,
  route ENUM('cortex','cloud') NULL,
  units BIGINT UNSIGNED NULL,
  requestid VARCHAR(64) NULL,
  purchaseid BIGINT UNSIGNED NULL,
  note VARCHAR(255) NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxusercreated (userid, createdat),
  CONSTRAINT fkcreditledgeruser
    FOREIGN KEY (userid) REFERENCES users(id),
  CONSTRAINT fkcreditledgertoken
    FOREIGN KEY (apitokenid) REFERENCES apitokens(id),
  CONSTRAINT fkcreditledgerclone
    FOREIGN KEY (cloneid) REFERENCES users(id),
  CONSTRAINT fkcreditledgerpurchase
    FOREIGN KEY (purchaseid) REFERENCES purchases(id)
) ENGINE=InnoDB;

CREATE TABLE usagereports (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NOT NULL,
  maintainerid BIGINT UNSIGNED NOT NULL,
  apitokenid BIGINT UNSIGNED NOT NULL,
  cloneid BIGINT UNSIGNED NULL,
  stage ENUM('stt','llm','tts','voiceclone','avatar','hosting',
    'other') NOT NULL,
  route ENUM('cortex','cloud') NOT NULL,
  units BIGINT UNSIGNED NOT NULL,
  creditscharged BIGINT NOT NULL,
  reportedat DATETIME NOT NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxmaintainerid (maintainerid),
  KEY idxapitokenid (apitokenid),
  CONSTRAINT fkusagereportsmaintainer
    FOREIGN KEY (maintainerid) REFERENCES users(id),
  CONSTRAINT fkusagereportstoken
    FOREIGN KEY (apitokenid) REFERENCES apitokens(id),
  CONSTRAINT fkusagereportsclone
    FOREIGN KEY (cloneid) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE log (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  kind ENUM('authfail','audit') NOT NULL,
  userid BIGINT UNSIGNED NULL,
  apitokenid BIGINT UNSIGNED NULL,
  action VARCHAR(64) NOT NULL,
  scopekey VARCHAR(128) NULL,
  target VARCHAR(128) NULL,
  detail JSON NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idxkindscopecreated (kind, scopekey, createdat),
  CONSTRAINT fkloguser FOREIGN KEY (userid) REFERENCES users(id),
  CONSTRAINT fklogtoken
    FOREIGN KEY (apitokenid) REFERENCES apitokens(id)
) ENGINE=InnoDB;
```
