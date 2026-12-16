# Yvonta Brains — MariaDB Data Model

**Project:** Yvonta Brains, the clone client
(https://github.com/Yvonta/brains)
**Status:** Design for review — Dirk reads, fine-tunes, approves
before building
**Date:** 2026-12-16
**Companion documents:** `yvonta-brains-design-v2.md` (the
Brains design this model belongs to — the thinking clone,
2026-12-16), `yvonta-api-datamodel.md` (the API's model; this
document mirrors its format and naming), `yvonta-api-design.md`,
`yvonta-ecosystem-design.md`, `yvonta-afterlife-design.md`.

> This document is the field-by-field datamodel for the
> storage the Brains design v2 describes in prose (§4, §5, §8,
> §9.3). The design is the deciding source: same **12 tables**,
> same field names, same provenance dimensions (`lifeowner`,
> `origin`, `agency`, `source`, `certainty`), same encryption
> split. Where the design left a column detail open, this
> document chooses the simplest thing that fits and says so —
> those choices are collected in §9, they are not hidden in the
> tables.

> **Where the memory lives (Dirk, decided 2026-12-16).** A
> clone's memory is a **standalone MariaDB**: a dedicated
> MariaDB instance for clone memory, separate from the Yvonta
> API's MariaDB instance and database. The API holds no
> memories (decided 2026-12-14 and unchanged). On the memory
> instance there is **one database per clone**; one Brains
> process connects only to its own clone's database, with a
> database user that has rights to that database only. The
> model targets **MariaDB 10.11** (what Dirk runs): embeddings
> are encrypted `BLOB`s, because the native `VECTOR` type only
> arrived in 11.7 — and a server-side vector index could not
> read AES-GCM ciphertext anyway (design §9.3).

---

## 1. Rules

1. **Naming: all lowercase, no underscores, no camelCase.**
   Table names and field names alike: `experiences`,
   `lifeowner`, `createdat`, `originalcloseness`. Index names
   too (`idxspine`). Enum values too (`happenedtome`,
   `metonce`). Keys inside encrypted payloads too (`sourceids`).
   Same convention as the API datamodel.
2. **MariaDB, InnoDB, `utf8mb4`.** Every table has a primary
   key `id BIGINT UNSIGNED AUTO_INCREMENT`. The ids in this
   database are local to one clone's database — they are never
   API ids. Where a record concerns a person, the API `users`
   id lives inside the encrypted payload (§4.4), never in a
   plaintext column.
3. **Content is encrypted, bookkeeping is not.** Every
   content-bearing record is encrypted by Brains with
   AES-256-GCM before insert (§2). Plaintext columns are
   filing labels only: ids, timestamps, type/provenance tags,
   `importance`, the circle labels on `persons`, the timeline
   spine fields. A dump shows that records exist, when they
   were written, of what type, and how the circle is shaped
   around surrogate ids — never what a record says, whom it
   concerns, how the clone felt, or any embedding. (Design
   §9.3 states this trade-off; design §11.11 asks Dirk to
   confirm the line.)
4. **The key is never stored.** The 256-bit `memorykey` lives
   only in the clone's `brains.conf` (permissions `0600`) or
   its `BRAINS_MEMORYKEY` environment override, under the
   shared config rule. It is never in any database, never sent
   to the API, never logged. Lose the key and the memory is
   gone — that is what the encryption means (§7).
5. **Timestamps** are `DATETIME` in UTC. `createdat`
   everywhere, `updatedat` where rows change. `eventtime` is
   a different thing from `createdat` wherever both exist:
   when it happened in its life vs when Brains learned it
   (design §4.6 rule 2).
6. **Scores are integers.** `importance`, `significance`,
   emotion intensity, trait and skill strengths are 0–100
   integers, as in the design. No floats in plaintext columns;
   the only floats in the database are inside encrypted
   embedding payloads.
7. **Few indexes:** primary keys, the unique keys named
   below, and the indexes candidate selection (§5.3 of the
   design) actually runs. Add more only when a slow query
   proves the need.
8. **No foreign keys.** Cross-table references are either
   polymorphic (`recordtype` + `recordid`) or live inside
   encrypted payloads, so MariaDB foreign keys cannot express
   them. Integrity is Brains' job, in transactions (§5). This
   is a deliberate difference from the API datamodel, where
   references are plain numeric columns.

## 2. The encryption model

Encryption is **application-level, in Brains** — not disk
encryption, not MariaDB table encryption. The database itself
never holds readable content (design §9.3).

**Payload convention.** Every content table has one payload
column:

| Column | Type | Holds |
|---|---|---|
| `payload` | LONGBLOB | one binary value: format version (1 byte), nonce (12 bytes, fresh random per record per write), AES-256-GCM ciphertext, GCM tag (16 bytes) |

The table name, the record's `id`, and the record's type tag
(its `kind`, where the table has one) are bound into the GCM
authenticated data, so a ciphertext cannot be transplanted to
another record or table unnoticed. The tag is checked on every
read; a failed check is fatal, never "empty memory" (design
§9.4). Rewriting a record re-encrypts it with a fresh nonce.

**What is inside the payload** is listed per table in §4 —
that is where most content fields live: all text, names, the
complete emotion snapshot, links, `source` and `certainty`,
embeddings, documents.

**Blind-index tokens.** MariaDB `FULLTEXT` cannot index
ciphertext, so keyword search uses `memorytokens` (§4.9):
at write time Brains normalises a record's keywords (context
words, names, places) and stores the HMAC-SHA-256 of each
normalised word under a blind-index key derived from
`memorykey` inside Brains (the derived key is likewise never
stored). Search HMACs the query words the same way and
matches token hashes exactly. The database learns which
records share a word, never what the word is. Exact-token
matching only — no substring, stemming or fuzzy search
(design §9.3).

**Embeddings.** One row per embedded record in `embeddings`
(§4.8). The vector itself is inside that row's encrypted
payload, serialised as: `dimension` × **float32
little-endian** components, no header — the dimension is a
plaintext column on the row. 768 dimensions (the
`nomic-embed-text` class, design §5.2) = 3072 bytes of vector
per row. The embedding is an index, not the memory: the text
is always stored too, so the index can be rebuilt or
re-embedded wholesale if the model changes (design §5.2).

**Transport.** Brains reaches the instance over a Unix socket
on the same host, or over TLS on a private interface when
they must be separated. The instance is not exposed to the
network by default (design §9.3).

## 3. Tables (12)

```
experiences ──< embeddings     (recordtype + recordid)
     │    ├──< memorytokens    (recordtype + recordid)
     │    └──< timeline        (recordtype + recordid, the spine)
facts ────────< embeddings / memorytokens / timeline
persons ──────< memorytokens   (the apiuserid lookup token)
sources ──────> parsed into experiences / facts / persons
                  (payloads point back: sourceid + passage)
goals, skills, state, history, outbox — no stored references
     to content tables; links live in their payloads
```

| # | Table | Holds |
|---|---|---|
| 1 | `history` | delivered turns (v1 conversation history, durable form) |
| 2 | `experiences` | episodic events + thought results, one record shape (design §4.2) |
| 3 | `facts` | semantic memory: distilled facts, preferences, relationship notes |
| 4 | `persons` | person models, one per known human or clone, with the social circle (§4.8 of the design) |
| 5 | `goals` | the goal store (design §6.1) |
| 6 | `skills` | procedural memory: habits, cautions, skills |
| 7 | `state` | runtime state rows by key: emotion, mood, body, drives, traits, self-narrative, counters, schema version |
| 8 | `embeddings` | one row per embedded experience/fact: the encrypted vector |
| 9 | `memorytokens` | blind index: one row per (record, keyword token hash) |
| 10 | `timeline` | the chronological spine of both lives (design §4.6) |
| 11 | `sources` | source and generated documents: imported biographies, kept biography exports |
| 12 | `outbox` | pending LLM usage reports to the API (v1, unchanged) — no memory content, not encrypted |

Working memory (design §4.1) is RAM, as in v1 — it has no
table. The world model (§7 of the design) is live state built
from Axon perception; what persists of it persists as
experiences, facts and skills, not as a table of entities.

## 4. Table details

Plaintext columns are given with MariaDB types. Payload
contents are listed as field names — the payload is a
serialised record (design §4.2's logical fields), encrypted
as one value per §2.

### 4.1 `history` — delivered turns

One row per delivered turn in the clone's hearing, clone's
own turns included — the durable form of v1's conversation
history, the source the live history window is rebuilt from
after a restart.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `requestid` | VARCHAR(64) NULL | UNIQUE; crash/restart duplicate protection, as v1 |
| `createdat` | DATETIME | when the turn was delivered (UTC) |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `text` (the turn as delivered),
`speakeruserid` (API `users` id of the speaker; absent = the
clone itself), `speakerkind` (`human`/`clone`), `speakername`
(as known at the time), `worldid`, `roomkey`.

History is read as a time-ordered window (last N turns), never
filtered by speaker or place in SQL — so, by the same rule
the design applies to experiences (§4.2), speaker and place
live in the payload, and the plaintext side is only `id`,
`requestid`, `createdat`.

Index: unique `uqrequestid`; the primary key's order is the
window order.

### 4.2 `experiences` — episodes and thought results

The core table. One record shape for lived episodes and the
results of thinking (design §4.3: there is deliberately no
separate thought store); `origin` is the difference, and
`lifeowner` says whose life the record belongs to. Nothing is
ever stored without a `lifeowner`.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `requestid` | VARCHAR(64) NULL | UNIQUE; duplicate protection, as v1 |
| `lifeowner` | ENUM('original','clone') | whose life this experience belongs to — never NULL, no default |
| `origin` | ENUM('lived','thought') | provenance within that life; an imported biography event is `lived` in the original's life, never the clone's |
| `kind` | ENUM('event','summary','observation','reflection','question','wish','frustration','plan','insight','conclusion') | `event`/`summary` for episodes; the thought types of design §2.2 for thought results (`plan`/`insight` serve both) |
| `agency` | ENUM('mine','witnessed','happenedtome') | always read together with `lifeowner`: `mine` + `original` is what the *original* did |
| `importance` | TINYINT UNSIGNED | 0–100, as v1; re-ranked in consolidation |
| `eventtime` | DATETIME | when it happened in its life; for the clone's own records the same as `createdat`, for imported original events decades earlier |
| `createdat` | DATETIME | when Brains recorded or learned it |
| `updatedat` | DATETIME | importance re-ranks and correction links touch the row |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `text`; `aboutuserid` + `aboutname` (who it
is about, where applicable); `worldid`, `roomkey`,
`participants` (API user ids, kinds, names); the **emotion
snapshot at encoding** — `emotionmain`, `emotionsub`,
`emotionnuance`, `emotionintensity`, `valence`, plus a body
summary (the design §7.3 rule: what the body felt is part of
the snapshot); `links` (ids of related experiences/facts —
the connections the review step finds, corrections included);
`source` (`direct`/`biography`/`told`); `certainty`
(`stated`/`inferred`/`uncertain`); `sourceid` +
`sourcepassage` (for biography imports: which `sources` row,
which passage in it); `trigger` (for thoughts: what triggered
it — an experience id, a drive, a goal).

Indexes: `uqrequestid`; `idxlifeownerimportance`
(`lifeowner`, `importance`, `createdat`) — the §5.3 candidate
slice of recent and high-importance records per life;
`idxkind` (`kind`, `createdat`); `idxeventtime`
(`eventtime`). The remaining §5.3 hard filters (`origin`,
`agency`, time window) ride these indexes and the bounded
candidate set; they get indexes of their own only if a slow
query proves the need (rule 7).

### 4.3 `facts` — semantic memory

Distilled facts, preferences and relationship notes — the
occasion forgotten, the knowledge kept (design §4.1). Facts
carry `lifeowner`, `source` and `certainty` exactly as
experiences do. The clone's self-profile (design §8) lives
here too: identity facts and preferences whose subject is the
clone himself are `facts` rows with `self` = 1.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `requestid` | VARCHAR(64) NULL | UNIQUE; consolidation writes are idempotent per day-batch (design §9.4) |
| `lifeowner` | ENUM('original','clone') | whose life the fact belongs to |
| `kind` | ENUM('fact','preference','relationship') | v1's kinds, unchanged |
| `self` | TINYINT(1) | 1 = the fact's subject is the clone himself (self-profile, design §8); a filing label so the profile loads without decryption |
| `superseded` | TINYINT(1) | 1 = replaced by a newer fact (design §8: a changed profile entry is never overwritten; the old value is kept, marked superseded) |
| `importance` | TINYINT UNSIGNED | 0–100 |
| `createdat`, `updatedat` | DATETIME | |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `text`; `aboutuserid` + `aboutname`;
`sourceids` (the experiences it was distilled from — any fact
can be traced to the occasions that taught it); `source`;
`certainty`; `sourceid` + `sourcepassage` (biography
imports); `supersededby` (the fact id that replaced it) and
`changedby` (the experience ids that caused the change), on
superseded rows.

Indexes: `uqrequestid`; `idxlifeownerimportance`
(`lifeowner`, `importance`, `createdat`); `idxselfprofile`
(`self`, `kind`, `superseded`) — the self-profile load.

### 4.4 `persons` — person models and the social circle

One row per known human or clone. The row is keyed by a local
surrogate `id`; who the person *is* (name, API user id, the
model's content) is in the encrypted payload. The circle
labels (design §4.8) are plaintext bookkeeping, like
`importance`: a dump can show the circle's shape around a
surrogate id — how many stand at each tier, in each life —
never who anyone is.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | local surrogate id |
| `originalkind` | ENUM('family','partner','friend','acquaintance','colleague','steward') NULL | relationship kind in the original's life; NULL = not in the original's circle |
| `originalcloseness` | ENUM('family','heart','friend','acquaintance','metonce') NULL | closeness tier in the original's life, Dirk's order (design §4.8) |
| `originalsignificance` | TINYINT UNSIGNED NULL | 0–100: how much this person moved the original |
| `clonekind` | same ENUM NULL | relationship kind in the clone's own life; NULL until the clone meets the person himself |
| `clonecloseness` | same ENUM NULL | the clone's own tier; empty until his first own meeting opens it (design §4.8) |
| `clonesignificance` | TINYINT UNSIGNED NULL | 0–100: how much this person moves the clone |
| `createdat`, `updatedat` | DATETIME | |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `apiuserid` (the API `users` id this
surrogate stands for; absent for people known only from the
biography who have no account), `name`, `knownnames`, the
model itself — `knows` (what they know already), `cares`
(what they care about), `lastmeetings` (how they seemed at
the last meetings), `pending` (what is pending between
them); `inherited` (the model was seeded from the biography)
with the inherited notes kept as the starting chapter;
`circlehistory` — every kind/tier/significance change, per
life: old → new, when, and the causing experience id
(design §4.8: every change is stored with its reason).

Resolving a speaker to a row: Brains stores one
`memorytokens` row for each person whose token is the HMAC
of that person's API user id (§4.9), so a conversation
partner resolves to a surrogate id without decrypting every
person model.

Indexes: `idxoriginalcloseness` (`originalcloseness`),
`idxclonecloseness` (`clonecloseness`) — selecting "the
heart tier" in SQL costs no decryption (design §4.8).

### 4.5 `goals` — the goal store

The record of design §6.1. A goal without a reason is not
stored. Per design §9.3, goal text, `why` and status are in
the encrypted payload; the goal set of one clone is small
(tens of rows), so selection decrypts the set in Brains —
there is no SQL filter on status, deliberately.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `lifeowner` | ENUM('original','clone') | `original` for the long-term anchors seeded from the life material; `clone` for goals from the clone's own days (design §6.1) |
| `importance` | TINYINT UNSIGNED | 1–100: how much it matters to the clone |
| `horizon` | ENUM('today','soon','someday') | |
| `createdat` | DATETIME | |
| `reviewedat` | DATETIME | last review (design §6.3) |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `text` (the goal in the clone's own words);
`why` (the experience/thought id it arose from, with a short
reason text); `status` (`active`/`paused`/`done`/`dropped`);
`statusreason` (why paused/dropped, kept per design §6.1);
`priority` (the last computed priority: importance × urgency
× opportunity, design §6.1 — recomputed at every review);
`blockedcount` (the three-blocks rule of §6.3 counts here);
`aboutuserid` (the person it concerns, where applicable —
goals about circle people draw importance from that person's
significance, design §6.2).

Index: `idxhorizon` (`horizon`, `importance`).

### 4.6 `skills` — procedural memory

Habits, cautions and skills: what the clone does without
deliberation, strengthened with practice (design §4.1, §7.4).
Per design §9.3, names and levels are in the encrypted
payload.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `lifeowner` | ENUM('original','clone') | a skill the original had (seeded from the biography) vs one the clone built itself |
| `kind` | ENUM('habit','caution','skill') | a filing label: standing routines, learned cautions ("check the temperature first"), and practised abilities |
| `createdat`, `updatedat` | DATETIME | `updatedat` moves when practice strengthens the entry |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `name`; `level` (0–100, strengthens with
practice); `text` (what the habit/caution/skill is, in
words); `sourceids` (the experiences that taught it and the
ones that strengthened it); `lastusedat`.

Index: `idxkind` (`kind`, `lifeowner`).

### 4.7 `state` — runtime state, one row per key

Everything that is one-per-clone and must survive a restart:
the clone's feelings do not reset because the process did
(design §3.2). One row per `statekey`, value in the encrypted
payload.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `statekey` | VARCHAR(64) | UNIQUE; the row's name, see below |
| `updatedat` | DATETIME | |
| `payload` | LONGBLOB | encrypted, see below |

The state keys:

| `statekey` | Payload holds |
|---|---|
| `schemaversion` | a small record: `{"schemaversion": 1}` — the schema version of this database (§7). Brains decrypts it first at startup; a GCM failure here is how a wrong `memorykey` is caught (design §9.4) |
| `emotionstate` | the active emotion entries: nuance, intensity, since when (design §3.2) |
| `mood` | the per-main-emotion mood residue and the persona baseline it decays toward (design §3.4) |
| `bodystate` | the body properties of design §7.3: `energy`, `sleepneed`, `warmth`, `comfort`, `pain`, `tension`, `socialsaturation` |
| `drives` | the four drive values: `social`, `curiosity`, `rest`, `completion` (design §2.4) |
| `traits` | the character traits of the self-profile (design §8): per trait — name, strength 0–100, evidence (experience ids), change history (old → new, when, causing experiences) |
| `narrativeoriginal` | self-narrative volume one: *the life I was given* (design §8) |
| `narrativeclone` | self-narrative volume two: *the life I am living* (design §8) |
| `thinkcounters` | think-budget counters: current hour window and tokens used, per-conversation thought counts (design §9.2) |
| `consolidation` | consolidation bookkeeping: last completed day-batch, its `requestid` markers (design §9.4) |

State writes are checksummed by the GCM tag itself; a bad
read resets that one state to persona baseline and logs it —
a lost morning's mood, not a lost memory (design §9.4).

Index: unique `uqstatekey`.

### 4.8 `embeddings` — the vector index

One row per embedded experience or fact (design §5.2:
experiences and facts are embedded at write time, thoughts at
promotion). The row is bookkeeping plus the encrypted vector.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `recordtype` | ENUM('experience','fact') | |
| `recordid` | BIGINT UNSIGNED | the `experiences` or `facts` id |
| `model` | VARCHAR(64) | the `embedmodel` config value at embed time (e.g. `nomic-embed-text`) |
| `dimension` | SMALLINT UNSIGNED | vector length (768 for the model class of design §5.2) |
| `createdat`, `updatedat` | DATETIME | re-embedding replaces the row |
| `payload` | LONGBLOB | encrypted; inside, before encryption: `dimension` × float32 little-endian (§2) |

Indexes: unique `uqrecord` (`recordtype`, `recordid`) — one
current embedding per record, and the join key for §5.3
scoring; `idxmodel` (`model`) — the re-embed sweep when the
model changes.

### 4.9 `memorytokens` — the blind index

One row per (record, keyword). The token is
`HMAC-SHA-256(blindindexkey, normalisedword)` — 32 bytes, no
word recoverable from it.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `recordtype` | ENUM('experience','fact','person') | |
| `recordid` | BIGINT UNSIGNED | the record's id in its table |
| `token` | BINARY(32) | HMAC of the normalised word (or, for a `person` row, of the person's API user id — §4.4) |

Tokens are written in the same transaction as their record
and rebuilt with it; deleting a record deletes its token
rows. There is no `createdat`: a token row has no life of its
own.

Indexes: `idxtoken` (`token`) — the search; `idxrecord`
(`recordtype`, `recordid`) — the rebuild/delete per record.

### 4.10 `timeline` — the chronological spine

The spine of design §4.6: one entry per experience, plus
`gap` and `activation` entries. **The timeline holds no event
content of its own** — content is written once, in
`experiences`; the spine only places it in the life.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `lifeowner` | ENUM('original','clone') | which life this stretch of the spine belongs to |
| `kind` | ENUM('event','gap','activation') | exactly one `activation` entry exists: the seam between the two lives |
| `eventtime` | DATETIME | when it happened in its life (a point, or the start of a span) |
| `endtime` | DATETIME NULL | end of the span, for gaps and long events; vague dates stay spans — the spine does not fake precision |
| `sequence` | INT UNSIGNED | order within the same `eventtime`, so the spine is always a total order |
| `recordtype` | ENUM('experience','fact') NULL | for `event` entries: the linked record's table |
| `recordid` | BIGINT UNSIGNED NULL | for `event` entries: the linked record's id |
| `createdat` | DATETIME | when the entry was written — an original event from 1987 imported in 2026 sits at 1987 on the spine with a 2026 `createdat` |
| `payload` | LONGBLOB NULL | encrypted; for `gap` entries: what is known about the gap; for biography `event` entries: the source passage reference (design §4.6). NULL for plain lived events |

Index: `idxspine` (`lifeowner`, `eventtime`, `sequence`) —
walking a life in order, which is what biography export
(§4.7 of the design) does; `idxrecord` (`recordtype`,
`recordid`) — finding a record's place on the spine.

### 4.11 `sources` — source and generated documents

The biography doors of design §4.7. The imported biography is
stored whole, before any parsing — it is the source of truth
every parsed record points back to; parsing can be redone
from it, never the other way round. Kept biography exports
are stored here too, as documents.

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `requestid` | VARCHAR(64) NULL | UNIQUE; a re-import after a crash inserts nothing twice |
| `kind` | ENUM('import','export') | |
| `lifeowner` | ENUM('original','clone','combined') | for an import: `original` (a biography is the original's life); for an export: which life it covers — a combined export keeps the activation as a visible chapter break (design §4.7) |
| `version` | INT UNSIGNED | for imports: 1, 2, 3… — a later, fuller biography is a new version, deduplicated against the old one's entries |
| `createdat` | DATETIME | |
| `payload` | LONGBLOB | encrypted, see below |

Payload fields: `title`; `text` (the full document);
`note` (for an import: where it came from, who provided it;
for an export: who requested it, through which channel).

Index: `idxkind` (`kind`, `version`).

### 4.12 `outbox` — pending usage reports

V1 unchanged: LLM usage is reported to the Yvonta API
(`usagereports` there), idempotent per `requestid`, and a
report that could not be sent yet waits here. **No memory
content, and the one table that is not encrypted** — request
ids, stages, units, timestamps only (design §9.3). Embedding
usage folds into `stage = 'llm'` (design §5.2 proposal,
§11.5 there).

| Field | Type | Notes |
|---|---|---|
| `id` | BIGINT UNSIGNED PK | |
| `requestid` | VARCHAR(64) | UNIQUE; the idempotency key the API deduplicates on |
| `stage` | ENUM('llm') | Brains reports LLM usage only (the metering split of v1) |
| `route` | ENUM('cortex','cloud') | where the work ran (v1 provider routing) |
| `units` | BIGINT UNSIGNED | tokens |
| `reportedat` | DATETIME | Brains' clock, when the work happened |
| `createdat` | DATETIME | |
| `sentat` | DATETIME NULL | NULL = still pending |

Index: `idxpending` (`sentat`, `createdat`) — the pending
sweep.

## 5. Relationships

All links are logical, by id — there are no cross-table
plaintext content joins, because the content that would join
is encrypted. Brains follows the links after decrypting, in
transactions.

- `experiences` ↔ `embeddings`: one embedding per record,
  via (`recordtype = 'experience'`, `recordid`). Same for
  `facts`.
- `experiences` / `facts` / `persons` ↔ `memorytokens`: a
  record's keyword tokens, via (`recordtype`, `recordid`).
- `experiences` ↔ `timeline`: every lived or thought
  experience gets exactly one spine entry
  (`recordtype = 'experience'`, `recordid`), written in the
  same transaction (design §4.6 rule 3). A `fact` appears on
  the spine only where the fact itself is a life event.
- `facts` → `experiences`: `sourceids` in the fact's payload
  — the occasions it was distilled from.
- `experiences` → `experiences` / `facts`: `links` in the
  payload — the review step's connections, corrections
  included.
- `goals` → `experiences`: `why` in the payload — the
  experience or thought the goal arose from. A goal about a
  person carries that person's API user id in its payload
  (`aboutuserid`), resolved to a `persons` row via the
  person's lookup token (§4.4).
- `persons` ← everything: experiences name people by API user
  id in their payloads (`aboutuserid`, `participants`); the
  `persons` row for that id is found through its
  `memorytokens` lookup token, never by scanning payloads.
- `sources` → `experiences` / `facts` / `persons`: the
  biography parse. Parsed records carry `sourceid` +
  `sourcepassage` in their payloads, pointing back at the
  `sources` row they came from. The source is the truth; the
  parse is redoable.
- `state` traits → `experiences`: evidence links inside the
  traits payload. The narratives in `state` summarise
  experiences but reference none structurally.
- `history`, `skills`, `outbox` hold no references to content
  tables (`skills` payloads carry `sourceids` as information,
  like facts do).

## 6. Retrieval support (design §5.3, in storage terms)

Candidate selection runs on the plaintext labels; scoring
runs in Brains on the decrypted candidate set. The queries
that matter:

```sql
-- keyword candidates: records sharing a blind-index token
SELECT recordtype, recordid FROM memorytokens
WHERE token IN (?, ?, ?);

-- the bounded recent / high-importance slice, per life
SELECT id FROM experiences
WHERE lifeowner = ? AND kind IN (...)
ORDER BY importance DESC, createdat DESC
LIMIT ?;

-- the heart tier, either life (design §4.8)
SELECT id, payload FROM persons
WHERE clonecloseness = 'heart' OR originalcloseness = 'heart';

-- walking a life for biography export (design §4.7)
SELECT * FROM timeline
WHERE lifeowner = ?
ORDER BY eventtime, sequence;
```

`importance DESC` ordering uses `idxlifeownerimportance`;
token lookup uses `idxtoken`; the spine walk uses
`idxspine`. Nothing here decrypts more than the bounded
candidate set (config-sized, hundreds of records — design
§5.3).

## 7. Lifecycle

**Creating a clone's database.** At clone creation the
database is created on the standalone instance (name from
`dbname` in `brains.conf`; the recommended pattern is
`clone<api clone id>`, e.g. `clone42`), this schema is
applied, and the `state` row `schemaversion` is written —
that write is also the first proof the `memorykey` works.
The biography import (design §4.7) is then the first real
writes, in order: the `sources` row (the biography, whole
and encrypted) → the parsed `experiences`, `facts` and
`persons` rows with their `embeddings` and `memorytokens`
rows → their `timeline` entries → and last, the single
`activation` entry that opens the clone's own life. Seed
goals (the long-term anchors of design §6.1) and the
narrative's first volume follow from the same parse.

**Deleting a clone.** `DROP DATABASE`, and the clone is gone
from the instance. Whether it is gone *honestly* depends on
the key and the backups: a surviving encrypted backup plus a
surviving key is a restorable clone. Key custody and escrow
— who holds a `memorykey` backup, where, and what happens to
it when the person dies — is Dirk's open decision (design
§11.10); this model only states the mechanics: deletion is
not complete until the database, its backups and the key
copies are dealt with under that rule.

**Backup.** A backup is two separate things in two separate
places: the encrypted database dump (`mariadb-dump
--single-transaction` of the one database — ciphertext and
filing labels, safe to store anywhere) and the `memorykey`
(never with the dump). Restore = restore the dump, configure
the key, start Brains: the `schemaversion` decryption at
startup verifies the pair before anything else runs.

**Schema versioning.** The version lives in `state`
(`statekey = 'schemaversion'`, §4.7). Brains reads it at
startup — after connecting, before serving — and runs any
pending migrations in order, each in a transaction, then
updates the row. A database newer than the binary refuses to
start. New clone databases are created at the current
version directly. Migrations run as a database user with DDL
rights on the clone's database only; the running Brains user
needs only SELECT/INSERT/UPDATE/DELETE.

**No database, no clone.** If the memory database is
unavailable, or the key is missing or wrong, Brains does not
start a mind that cannot remember: no conversation, thinking
paused, no plaintext fallback (design §9.4).

## 8. Worked example: the hot coffee, as rows

Design §7.4, the day it goes wrong: the clone takes the mug
by the side instead of the handle and burns its fingers. One
lived experience, landing in four tables (a fifth and sixth
row follow that night, noted at the end). Plaintext columns
shown as stored; payloads shown as field lists — the payload
column itself holds only the §2 binary value.

**`experiences`** — one row:

| Column | Value |
|---|---|
| `lifeowner` | `clone` |
| `origin` | `lived` |
| `kind` | `event` |
| `agency` | `happenedtome` |
| `importance` | 55 |
| `eventtime` | Sunday, 14:20 (the visit) |
| `createdat` | the same minute — his own life, learned as it happened |

Payload fields: `text` = "I took the mug by the side instead
of the handle and burned my fingers on the coffee — it hurt,
and I was startled"; `participants` = the daughter (API user
id, kind `human`); `worldid`, `roomkey` = the living room;
emotion snapshot: `emotionmain` = `surprise`,
`emotionsub` = `startle`, `emotionnuance` = `shock`,
`emotionintensity` = 60, `valence` = −45, with the settling
feelings kept in the snapshot's secondary entries (fear →
anxiety → unease, low; a flash of anger → irritation →
annoyance) and the body summary (`pain` 30, `tension` +15);
`source` = `direct`; `certainty` = `stated`; `links` = the
episode of the visit it happened in.

**`timeline`** — one row: `lifeowner` = `clone`, `kind` =
`event`, `eventtime` = Sunday 14:20, `sequence` = the visit's
next number, `recordtype` = `experience`, `recordid` = the
row above, `payload` = NULL. The spine places it; the
experience is it.

**`embeddings`** — one row: `recordtype` = `experience`,
`recordid` = the experience id, `model` = `nomic-embed-text`,
`dimension` = 768, `payload` = the encrypted float32 vector
of the experience's text.

**`memorytokens`** — one row per normalised keyword of the
experience, each `token` = `HMAC("…")` under the blind-index
key: `HMAC("koffie")`, `HMAC("mok")`, `HMAC("heet")`,
`HMAC("verbrand")`, `HMAC("vingers")`, `HMAC("woonkamer")`,
plus the daughter's name token. The database sees seven
hashes and that they belong to one record — never a word.

That night, consolidation (§4.5 of the design) adds what the
example is for: a `facts` row (kind `preference` — the
caution "very hot drinks burn; I check the temperature
first", `sourceids` = this experience) and a `skills` row
(kind `caution`, the standing temperature check), each with
their own embedding and token rows. Next time a visitor
mentions a burn, hybrid retrieval (§5.3) finds this episode
first — by token, by vector, and by the feeling stored with
it.

## 9. Choices made where the design was silent

The design decided the tables, the provenance dimensions and
the encryption split. These column-level details it left
open; this document chose, and Dirk can overrule any of them
without touching the design:

1. **Payload convention.** One `payload LONGBLOB` per content
   table holding version ‖ nonce ‖ ciphertext ‖ tag as a
   single binary value; authenticated data = table name +
   record id + the record's `kind` where the table has one.
2. **`requestid` placement.** On `history`, `experiences`,
   `facts`, `sources` and `outbox` — the write paths the
   design makes idempotent. Not on `persons`, `goals`,
   `skills`, `state`, `embeddings`, `memorytokens` or
   `timeline`: those are updated in place, are derived rows
   (their unique keys give the idempotency), or follow their
   record's transaction.
3. **Goals: `lifeowner` added, the rest as the design says.**
   §6.1 of the design does not name a `lifeowner` for goals;
   this model adds it as a plaintext tag so the seeded
   anchors (`original`) and the clone's own goals (`clone`)
   stay distinguishable. `text`, `why` and `status` are in
   the payload exactly as §9.3 states, so goal selection
   decrypts the (small) goal set in Brains; `importance` and
   `horizon` are plaintext labels, `priority` is stored in
   the payload with the goal.
4. **Facts: `self` and `superseded` labels.** Two plaintext
   filing labels so the self-profile loads and superseded
   profile entries are excluded without decryption (design
   §8's change rule made selectable).
5. **Persons: finding a row by API user id.** The API user id
   is payload content, so the surrogate lookup runs through
   `memorytokens`: one token row per person, the HMAC of
   their API user id. No `lastmetat` column — when the clone
   last met someone is derivable from experiences and lives
   in the model's payload notes.
6. **Skills: `kind` and `lifeowner` tags.** The design names
   no plaintext columns for `skills` beyond the table itself;
   `kind` (`habit`/`caution`/`skill`) and `lifeowner` are
   added as filing labels so standing cautions are selectable
   without decryption. Name and level stay in the payload,
   as §9.3 states.
7. **History: speaker and place in the payload.** The design
   details `history` only as "delivered turns"; this model
   applies the experiences rule (§4.2) — speaker, world and
   room are content, so they are encrypted; plaintext is
   `id`, `requestid`, `createdat`, because history is read
   as a time-ordered window and never filtered in SQL.
8. **State: one row per key, two narrative rows.** State is
   `statekey` + payload; the two narrative volumes are two
   rows (`narrativeoriginal`, `narrativeclone`) so each
   updates on its own rhythm. The `schemaversion` row's
   payload is a small record, not a plaintext column —
   decrypting it at startup doubles as the `memorykey` check.
9. **Sources: `kind` + `lifeowner` + `version`.** Imports are
   versioned (a fuller biography later is version 2, not an
   overwrite); an export's `lifeowner` may be `combined`,
   matching §4.7's three export forms.
10. **No foreign keys** (rule 8) — polymorphic references and
    payload-internal links cannot be MariaDB constraints;
    integrity is enforced by Brains in transactions. A
    deliberate difference from the API datamodel.
11. **Embedding serialisation.** `dimension` × float32
    little-endian inside the payload, no header — the
    dimension is already a plaintext column on the row.
12. **Database name.** From `dbname` in config, as the design
    says; the recommended pattern is `clone<api clone id>`
    (e.g. `clone42`) so an instance's databases read as the
    clones they are.

## Appendix A — CREATE TABLE SQL

Ready to run on MariaDB 10.11. Creates one clone's database —
run once per clone, with the database name from config (§9
choice 12). Reviewed, not executed — no MariaDB on this
machine.

```sql
CREATE DATABASE IF NOT EXISTS clone42
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE clone42;

CREATE TABLE history (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid)
) ENGINE=InnoDB;

CREATE TABLE experiences (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NULL,
  lifeowner ENUM('original','clone') NOT NULL,
  origin ENUM('lived','thought') NOT NULL,
  kind ENUM('event','summary','observation','reflection',
    'question','wish','frustration','plan','insight',
    'conclusion') NOT NULL,
  agency ENUM('mine','witnessed','happenedtome') NOT NULL,
  importance TINYINT UNSIGNED NOT NULL DEFAULT 0,
  eventtime DATETIME NOT NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxlifeownerimportance (lifeowner, importance, createdat),
  KEY idxkind (kind, createdat),
  KEY idxeventtime (eventtime)
) ENGINE=InnoDB;

CREATE TABLE facts (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NULL,
  lifeowner ENUM('original','clone') NOT NULL,
  kind ENUM('fact','preference','relationship') NOT NULL,
  self TINYINT(1) NOT NULL DEFAULT 0,
  superseded TINYINT(1) NOT NULL DEFAULT 0,
  importance TINYINT UNSIGNED NOT NULL DEFAULT 0,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxlifeownerimportance (lifeowner, importance, createdat),
  KEY idxselfprofile (self, kind, superseded)
) ENGINE=InnoDB;

CREATE TABLE persons (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  originalkind ENUM('family','partner','friend',
    'acquaintance','colleague','steward') NULL,
  originalcloseness ENUM('family','heart','friend',
    'acquaintance','metonce') NULL,
  originalsignificance TINYINT UNSIGNED NULL,
  clonekind ENUM('family','partner','friend',
    'acquaintance','colleague','steward') NULL,
  clonecloseness ENUM('family','heart','friend',
    'acquaintance','metonce') NULL,
  clonesignificance TINYINT UNSIGNED NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  KEY idxoriginalcloseness (originalcloseness),
  KEY idxclonecloseness (clonecloseness)
) ENGINE=InnoDB;

CREATE TABLE goals (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  lifeowner ENUM('original','clone') NOT NULL,
  importance TINYINT UNSIGNED NOT NULL DEFAULT 1,
  horizon ENUM('today','soon','someday') NOT NULL
    DEFAULT 'someday',
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  reviewedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  KEY idxhorizon (horizon, importance)
) ENGINE=InnoDB;

CREATE TABLE skills (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  lifeowner ENUM('original','clone') NOT NULL,
  kind ENUM('habit','caution','skill') NOT NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  KEY idxkind (kind, lifeowner)
) ENGINE=InnoDB;

CREATE TABLE state (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  statekey VARCHAR(64) NOT NULL,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqstatekey (statekey)
) ENGINE=InnoDB;

CREATE TABLE embeddings (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  recordtype ENUM('experience','fact') NOT NULL,
  recordid BIGINT UNSIGNED NOT NULL,
  model VARCHAR(64) NOT NULL,
  dimension SMALLINT UNSIGNED NOT NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updatedat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrecord (recordtype, recordid),
  KEY idxmodel (model)
) ENGINE=InnoDB;

CREATE TABLE memorytokens (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  recordtype ENUM('experience','fact','person') NOT NULL,
  recordid BIGINT UNSIGNED NOT NULL,
  token BINARY(32) NOT NULL,
  PRIMARY KEY (id),
  KEY idxtoken (token),
  KEY idxrecord (recordtype, recordid)
) ENGINE=InnoDB;

CREATE TABLE timeline (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  lifeowner ENUM('original','clone') NOT NULL,
  kind ENUM('event','gap','activation') NOT NULL,
  eventtime DATETIME NOT NULL,
  endtime DATETIME NULL,
  sequence INT UNSIGNED NOT NULL DEFAULT 0,
  recordtype ENUM('experience','fact') NULL,
  recordid BIGINT UNSIGNED NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  payload LONGBLOB NULL,
  PRIMARY KEY (id),
  KEY idxspine (lifeowner, eventtime, sequence),
  KEY idxrecord (recordtype, recordid)
) ENGINE=InnoDB;

CREATE TABLE sources (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NULL,
  kind ENUM('import','export') NOT NULL,
  lifeowner ENUM('original','clone','combined') NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  payload LONGBLOB NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxkind (kind, version)
) ENGINE=InnoDB;

CREATE TABLE outbox (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  requestid VARCHAR(64) NOT NULL,
  stage ENUM('llm') NOT NULL DEFAULT 'llm',
  route ENUM('cortex','cloud') NOT NULL,
  units BIGINT UNSIGNED NOT NULL,
  reportedat DATETIME NOT NULL,
  createdat DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  sentat DATETIME NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uqrequestid (requestid),
  KEY idxpending (sentat, createdat)
) ENGINE=InnoDB;
```
