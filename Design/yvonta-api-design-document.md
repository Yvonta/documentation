# Yvonta API — Design Document (reverse-engineered from EgoLink)

> **Revision 2026-12-14 (decisions applied — Dirk).** Dirk
> answered the consolidated decisions (items 1–33 and 45–48 in
> `yvonta-decisions-all.md`); the decided points are applied
> throughout this document and §12 is narrowed to what is still
> open. In short: the canonical API host is
> **https://yvonta.net** (VPS; the port-80 HTTP redirect only
> redirects website visitors); **user resolve is a separate
> method** (`persona` is NOT extended) — Axon presents
> `apikey + userid`, the API answers whether the participant
> has permission and returns a `sessionid` valid for that one
> Axon connection only, plus id/type/name/world, reality, spawn
> and speak/move permissions (for a clone also
> `voiceid`/`voicesampleref` + `consentcloud`; **no persona, no
> memories, no balance to Axon**); the `userid` token is
> long-lived, revocable by owner/maintainer, stored only as a
> hash, one per `users` row in v1; maintainer signup is manual
> or approved in v1, one Api-Token **per app**, the account
> login session lasts 30 days, and the login `sessionid`
> travels as a **cookie** alongside the `Api-Token` header (a
> call is valid only when both match the same maintainer/app
> scope); credits are decided in §8 (Mollie first, 1 credit =
> €0.01, no expiry, idempotent usage reports, 24-hour late
> window, balance never negative, trusted machines only in
> v1); cloud consent defaults to `ownhardwareonly`, and
> Grok/ElevenLabs are only for testing or a machine without a
> GPU — never load-based spill; avatar files go via signed
> URLs with Womb serving directly. **The big change: clone
> memory lives in Brains, not in this API** — the memory
> recall/append and transcript append endpoints are removed,
> Brains writes nothing back, and a clone's remembering cannot
> be turned off (§3.2). Items 34–44 in the decisions document
> remain open and are not decided here.

> **Revision 2026-12-14 (speech amendment — Dirk).** Only human
> users need audio; clones have enough with text. **Axon owns
> shared STT/TTS; Brains is text-first** (LLM/persona/memory/
> autonomy only — no Whisper/Chatterbox for normal Axon
> conversations, no PCM normally). Consequences in this document
> only, no redesign: (1) user resolve for Axon returns, for a
> clone participant, `voiceid`/`voicesampleref` and
> `consentcloud` so Axon can TTS in that clone's voice — still no
> persona prompt or memories to Axon; (2) metering has two
> reporters — **Axon reports speech usage, Brains reports LLM
> usage**, the maintainer pays both, no stage is counted twice;
> (3) the legacy TTS/STT endpoints' successor is Axon's speech
> conversion, not Brains. This API still stores records only: no
> AI endpoints, no change to that. Where a 2026-12-13 statement
> below gives Brains STT/TTS or a clone PCM path, this note wins
> and the affected sections are rewritten.

> **Revision 2026-12-13 (userid terminology — Dirk).** The
> login token was renamed to **`userid`**: it is actually the
> end user / user that uses the app, identified within the
> maintainer's api key. The hello packet is now
> `apikey + userid`; the database fields are `userhash`,
> `userexpiresat` and `userrevokedat`; resolve is **user
> resolve**; the identity on the `users` row is the **login
> identity**; and a participant (user or clone) is just a
> **participant**. The `userid` here is the login token
> (`char[128]`) — **not** the numeric `users.id` and not the
> numeric `userid` foreign-key columns elsewhere (§2.3). A
> clone row also has a `userid` token to log in to Axon as a
> participant; a maintainer row has none. Renaming Aura's
> hello field to `userid` is a client change still to make.
> Terminology below is updated throughout.

> **Revision 2026-12-13 (one `users` table, three types — Dirk).**
> Maintainers, clones and users are combined into **one MariaDB
> table `users`** with `type` enum `maintainer` / `clone` /
> `user` — there are no separate clone or participant tables,
> and the model was then **12 tables** (was 14) — **10 since 2026-12-14**, when `memories`/`transcripts` were removed (top note). A **maintainer**
> row is the developer/app: it holds the api key (`apitokens`
> stays its own table, `apitokens.userid` → the maintainer row)
> and is the paying customer — `balancecredits` lives on the
> maintainer row and usage debits the maintainer. A **clone**
> row carries `ownerid` plus its persona/voice/avatar/consent
> fields on the same row, `passwordhash` null, and authenticates
> via `userid`. A **user** row is an app user logging in
> with email/password. Login identity lives on the `users`
> row itself: `userhash`, `apitokenid` (the issuing token
> scope), `userexpiresat`, `lastseenat`, unique
> (`apitokenid`, `userhash`); **one login identity per
> row in v1** (decided 2026-12-14) — multiple app identities
> per row is a later possibility only. Consequences threaded through below:
> `sessions` reference `users.id` (maintainer/user);
> `worlds.ownerid`, and `worldmembers.userid`
> may be any type (no separate `cloneid` there);
> `creditledger.userid` and `purchases.userid` are the
> maintainer; `usagereports` carries `maintainerid` (payer)
> plus `cloneid`. User resolve returns the row's
> `id`/`type`/`name` and its world. Datamodel sections
> renumbered accordingly (worlds §3.4, mapversions §3.5,
> credits §3.6, log §3.7 in `yvonta-api-datamodel.md`; the
> old memories/transcripts §3.4 was removed 2026-12-14). Where an older note or section
> below implies separate users/clones/participant tables or a
> developer flag/role, this note wins.

> **Revision 2026-12-13 (data model simplified — Dirk).** The
> MariaDB data model was too complicated; it is now simple:
> **14 tables then, 12 after the merge above, 10 after the
> 2026-12-14 removal of `memories`/`transcripts`, all names
> lowercase, no underscores, no
> camelCase** (`apitokens`, `userid`, `balancecredits`). Map
> geometry is one JSON document per version in `mapversions` —
> no extracted map
> rows. Full design in `yvonta-api-datamodel.md`.
>
> **Revision 2026-12-13 (maps — Dirk).** Map storage and
> read/write are designed: a map is a world's presence/audio
> geometry (bounds, floors, rooms, walls/obstacles, doors,
> zones, spawns), stored as versioned canonical JSON geometry
> in MariaDB, with draft → publish editing, optimistic locking,
> server-side validation, and ETag geometry fetch for
> Axon/Brains/clients. Full design in
> `yvonta-api-datamodel.md` §3.6; endpoints and flow in §3.2
> below; Axon loading/compiling in `axon-design.md` §7.6.
> "No map API yet" statements below are superseded as design
> (still true as code).
>
> **Revision 2026-12-13 (MariaDB data model + C rebuild — Dirk).**
> Dirk wants the Yvonta API rebuilt as a **standalone app in C**
> (replacing PHP), on a **MariaDB data model** designed in the
> companion document **`yvonta-api-datamodel.md`** (simplified
> same day, see above): one `users` table (`type`
> maintainer/clone/user; login identity fields and clone
> consent/avatar/voice fields on the row), sessions,
> apitokens, worlds, worldmembers,
> mapversions, credits (purchases,
> append-only creditledger, idempotent usagereports from
> Brains) and one log table — with full CREATE TABLE SQL,
> hot-path queries (hello user resolve, balance, usage
> report), migration mapping from the
> PHP/EgoLink shapes, and C module notes in Dirk's style.
> Scope unchanged: user stuff and sessions only, no AI, no
> remote storage.

**Status:** Design for review — read, fine-tune, approve before building
**Source of truth for this document:** the EgoLink Unity client
(https://github.com/Yvonta/egolink, `Runtime/Scripts/*.cs`, read 2026-12-12),
plus a brief look at Cortex (https://github.com/Yvonta/cortex) and the
documentation vault (https://github.com/Yvonta/documentation).
**Server code:** not read — it is online, not on GitHub, and contains
passwords. Everything below is what the *client* proves, infers, or cannot
see. That separation is marked throughout:

- **EXISTS (client-proven)** — the client sends/expects exactly this.
- **INFERRED** — strongly implied by client code, not directly visible.
- **MISSING / UNKNOWN** — not in the client; Dirk to confirm or decide.

> **Revision 2026-12-13 (remote storage removed — Dirk).** The
> generic remote-storage system (`getcats` / `putcat` /
> `putdata` / `getdata`, categories + `DataItem`, GLBs as Base64
> blobs) is **removed from this design**. The Yvonta API is user
> stuff and sessions only, with proper records instead of a
> generic key/value store: clone records, avatar references
> (the GLB itself is served by Womb or a separate file-storage
> service; this API stores the reference, ownership and
> metadata), world/rules records (§3.2, §5, §7). (Memory and
> transcript endpoints for Brains were designed here on
> 2026-12-13 and **removed on 2026-12-14**: a clone's history
> lives in Brains itself, §3.2.) The current
> EgoLink client still calls the storage methods — that is
> factual about today's code and is kept only as a legacy note
> (§3.1, §3.3); nothing new is designed on it, and migrating
> EgoLink off it is finishing work (§9). Where an older note or
> section below conflicts with this one, this note wins.
>
> **Revision 2026-12-13 (later) — the Yvonta API also has NO AI;
> all AI is in Brains (Dirk).** This supersedes every earlier
> statement below that made this API an AI gateway/proxy. **The
> Yvonta API is user stuff and sessions only:** accounts/users,
> Api-Tokens, `userid` issuance/resolve, sessions, clone
> records, worlds/rules definitions, credits
> buying/balance/billing, and permissions/consent. It is **not an
> AI proxy**: no Cortex/Grok/ElevenLabs proxying, no clone-data
> injection into AI requests, and no STT/LLM/TTS endpoints in the
> API design going forward. The existing PHP `llm.php` / `tts.php`
> / STT / voice-cloning endpoints **EXIST today but are legacy**
> (§4) and are moving to **Brains**, where all AI lives:
> provider routing (Cortex primary; Grok/ElevenLabs only for
> testing or a machine without a GPU — never load-based spill,
> corrected 2026-12-14),
> clone-data/prompt assembly (Brains fetches the clone
> record from this API via the clone-record endpoint, §3.2;
> its memory/history is its own, kept locally in Brains,
> 2026-12-14), and
> provider keys held by Brains directly — not by Axon, not by
> this API. Brains reports AI usage to this API, which debits
> the credits balance; Brains checks the balance (via this API)
> before it spends. Clone data leaves to cloud providers **from
> Brains**; the consent flag is stored in this API and enforced
> in Brains' routing. The latency gateway design (§5) moves to
> Brains; only a short pointer remains here. **Deployment
> (Dirk): Brains runs on top of Cortex on a local machine
> co-located with Cortex**, logs in to Axon outbound as clone
> participant(s), and calls this API outbound over HTTPS for
> clone data and credits metering — **no inbound ports for
> Brains**; Grok/ElevenLabs are used only for testing or on a
> machine without a GPU, never as load-based spill
> (2026-12-14); multiple Brains machines can host clones into the
> same Axon reality (clone placement is a **[DECISION]**, §5).
> This API must therefore accept Brains connections originating
> from local machines, outbound-only, authenticated by
> Api-Token + `userid`, including usage reporting. Axon
> remains voice-communication only (previous revision). Where an older
> revision note or section conflicts with this one, this note
> wins; older notes are kept as history.
>
> **Revision 2026-12-13 — Axon is voice communication only; all AI
> moves to Brains (Dirk).** **Axon becomes a voice-communication
> server only, with no AI in Axon.** Users and clones log in to
> Axon to communicate with each other; Axon relays voice (and
> presence / movement / hearing rules) between participants and
> does nothing else. **All AI moves to a separate project,
> Brains**: a clone's brain is a participant in Axon like a
> user, hears what Axon relays to it, and does the
> thinking/speaking itself in Brains. (As then written this API
> stayed the AI gateway Brains called; **superseded later the
> same day** by the revision above — this API has no AI either,
> Brains calls providers directly and uses this API only for
> clone data, balance check and usage reporting, §5.)
> Insufficient-credits handling lives in Brains (decided
> 2026-12-14, §8.3). There is **no transcript or memory
> write-back to this API**: Brains keeps the clone's history
> locally itself (2026-12-14, §3.2).
> Axon's only contact with this API is **auth-forwarding**: the
> hello `apikey + userid` is forwarded for user
> resolve / context (user or clone, world, rules) — **no AI
> calls, no credits and no transcripts come from Axon** (§7). A
> `userid` token is issued **per user and per clone brain**,
> so a
> brain logs in to Axon as its clone. Human voice in Axon
> reaches AI only through a clone brain in the hearing set
> (§7.2); the consent/recording policy for that is an API-side
> policy item. Brains is a new separate project (Dirk,
> 2026-12-13): nothing about it is client-proven in EgoLink, so
> Brains-facing items below are design / MISSING, not EXISTS.
>
> **Revision 2026-12-12 (later) — Dirk's corrections (partly
> superseded 2026-12-13 later).** As then designed: (1) the
> Yvonta API proxied to Cortex with Grok/ElevenLabs backup and
> (2) clone data was added to the API request server-side —
> **both now move to Brains** (routing and clone-data/prompt
> assembly are Brains work, §5); the facts about Cortex primary
> / cloud backup and clone-data enrichment still hold, only
> their home changed. (3) The missing piece is **buying
> credits** for developers building on the Unity/Yvonta API
> (§8) — still current. Credit pricing and payment provider
> were **[DECISION]** items for Dirk — **decided 2026-12-14**
> (Mollie first, 1 credit = €0.01, §8).
>
> **Revision 2026-12-12 (evening) — `userid` semantics (Dirk).**
> The Axon socket hello (Aura `BUSPACKAGEHELLO`, type 5) carries
> `apikey[128] + userid[128]` and nothing else — no
> `sessionid` field is added. **`userid` is not a session id**:
> it is a token identifying the user *within the Api-Token
> holder's app*. Axon forwards `apikey + userid` to this API
> to resolve user/clone/session context (§2.3, §4.6, §7). Bye is
> buspackage type 6, empty payload. Audio is PCM 16000 everywhere on the Axon socket and in
> Brains; this API carries no audio and implements no PCM
> support (superseded 2026-12-13 later, §4.6). Cortex is
> currently offline (Dirk is setting it up in the cloud); Axon
> builds against a mock meanwhile — the mock Axon needs is
> user resolve only.
>
> **Revision 2026-12-12 (night) — userid security + latency
> (Dirk).** **`userid` security** (§2.4) — unguessable,
> hashed at rest, scoped to its Api-Token, revocable, never
> logged, rate-limited; user resolve returns a `sessionid`
> valid for that one Axon connection only (decided
> 2026-12-14); must be in **before outside developers**, because
> issued userids cannot be taken back afterwards — still
> current. **Latency** design (under ~1 s end to end,
> instrument first, stream everything, warm connections,
> co-location) now lives in **Brains** with the rest of the AI
> (§5 pointer); only the Axon relay hops remain outside it.

---

## 1. What the Yvonta API is — user stuff and sessions, no AI

**Design (Dirk, 2026-12-13 later): the Yvonta API has NO AI.**
It owns user stuff and sessions only:

- one `users` table, three types — `maintainer`
  (developer/app, holds the api key, pays), `clone` and
  `user` (app user, email/password login) — and login
  sessions (`sessionid`, §2.2; sessions reference `users.id`
  for maintainer/user rows);
- Api-Tokens (§2.1; `apitokens.userid` → maintainer row) and
  `userid` issuance/resolve (§2.3, §2.4; login identity
  fields on the `users` row);
- clone rows — a clone is a `users` row with `type=clone`:
  persona lookup (`persona`) and the clone row proper
  (§3.2): `ownerid`, name, role/persona, voice, avatar
  reference, consent flags, all on that row. A clone's
  **memory/history is not here**: Brains keeps it locally
  itself and it cannot be turned off (§3.2, 2026-12-14);
- avatar references — which body/wearables belong to which
  `users` row (user or clone). The GLB files themselves are served by Womb or a
  separate file-storage service; this API stores the reference
  (avatar id / URL), ownership and metadata, never the blob;
- worlds/rules definitions (MISSING today, §7) that Axon enforces;
- credits: buying, balance, billing/ledger (§8) — the
  maintainer is the paying customer (`balancecredits` on the
  maintainer row), including debiting usage that **Brains
  reports (LLM)** and **Axon reports (speech: STT/TTS)** to it;
- permissions/consent, including the cloud-routing consent flag
  that Brains enforces for LLM routing and Axon enforces for
  speech conversion (§7.2).

It is **not an AI proxy**: no Cortex/Grok/ElevenLabs proxying, no
clone-data injection into AI requests, no STT/LLM/TTS endpoints
going forward. The clone intelligence is in the separate
**Brains** project (LLM provider routing, prompt assembly, LLM
provider keys, §5), and Axon is voice communication plus its own
shared speech conversion (STT/TTS, §5, §7). The three projects
meet this API only as follows: Axon forwards hello credentials
for user resolve (including the clone voice fields it needs for
TTS) and reports speech usage; Brains fetches the clone
row, checks the maintainer balance and reports LLM usage;
apps/EgoLink manage users, clones and credits.

The API as it exists today is a **PHP backend** ("Calls the PHP
backend 'persona' JSON-RPC method", `EgoLinkPersona.cs`; "PHP
expects $_FILES['sample']", `EgoLinkVoiceCloning.cs`) served
under an `appapi/v2/` path, with interface styles side by side:

1. **JSON-RPC 2.0 over HTTP POST** — accounts, sessions, persona
   and clone records, worlds, credits. One endpoint URL (injected into
   `EgoLinkJsonRpcClient`, not hardcoded in the repo), method
   name in the body. This is the API going forward (§3).
2. **Plain PHP form endpoints** — `llm.php`, `tts.php`, and by
   injection STT and voice cloning: **EXISTS today, legacy —
   `llm.php` moves to Brains; `tts.php`/STT move to Axon's speech
   conversion** (§4). Avatar generation/clothing/hair form
   endpoints also exist; Womb is its own project and serves the
   body files — the API keeps only the avatar reference (§4.5).
3. **Axon WebSocket** — `wss://yvonta.net:8079/`, subprotocol
   `persona-protocol`, binary buspackage frames. This is Axon,
   not the PHP API, but EgoLink already speaks to it. Axon is
   **voice communication + shared speech conversion — no LLM in
   Axon**: users and clones log in to communicate, Axon relays
   voice/presence between human participants, transcribes human
   speech once per speaker for the clones present and speaks
   clone text replies in the clone's voice, and a clone's brain
   (Brains) joins as a **text** participant and does its LLM work
   in Brains, never via this API's endpoints (§7).

**EXISTS — base URLs found hardcoded in the client:**

| Purpose | URL | File |
|---|---|---|
| LLM streaming (legacy, §4) | `https://yvonta.net/appapi/v2/llm.php` | `EgoLinkLLMStreaming.cs` |
| TTS (legacy, §4) | `https://yvonta.com/appapi/v2/tts.php` | `EgoLinkTTS.cs` |
| Axon socket | `wss://yvonta.net:8079/` | `EgoLinkSocketSteam.cs` |

**Canonical host — DECIDED (Dirk, 2026-12-14):
`https://yvonta.net`**, pointing to a VPS. The port-80 HTTP
redirect exists only to redirect website visitors. The
`yvonta.com` TTS URL above is a **historical fact about
EgoLink's code** (one legacy URL in the client), not an open
question or an inconsistency to resolve. **MISSING:** the
JSON-RPC endpoint URL, STT URL, voice-clone URL and the three
avatar URLs are constructor/Initialize parameters — the Unity
app supplies them, so the repo does not reveal them. Likely
shape by analogy: `https://yvonta.net/appapi/v2/<something>.php`.
The migration/deprecation path for the legacy AI URLs is
§9/§12.

## 2. Auth: Api-Token, sessionid, userid

There are **three different credentials**, used on different
surfaces — do not conflate them:

### 2.1 `Api-Token` header — the API key

**EXISTS:** every JSON-RPC call and (legacy) LLM, TTS, STT and
voice-clone request carries header `Api-Token: <token>`. The
token is handed to each client class via
constructor/`Initialize(apiToken)`; where the app gets it is not
in this repo. **INFERRED:** this is the application/developer
key — it identifies the app or developer account, not the end
user. It is the "api key" in Dirk's description. **Design
(2026-12-13):** that developer/app is a `users` row with
`type=maintainer`; `apitokens` stays its own table and
`apitokens.userid` points at the maintainer row, which also
holds `balancecredits`. Brains also holds an Api-Token
(server-side, per maintainer/app) and presents it on its
**Brains-facing API calls** — clone-row fetch, balance
check, usage report (§5, §7) — never on AI calls, because AI
calls do not go through this API; the maintainer behind that
token is whose credits Brains' reported usage debits (§8). Axon never uses an
Api-Token for AI — it only forwards the `apikey` from a
participant's hello for user resolve (§2.3, §7) and must not
retain or log it.

### 2.2 `sessionid` — the user key

**EXISTS:** `login` and `register` return `data.sessionid`. The client
stores it (`EgoLinkSession.StoredCookie`) and sends it as a **`Cookie`
header** (raw session id value, no `name=value` pair visible in client
code) on avatar generation, clothing fit, hair fit, and in a commented-
out older STT variant. **INFERRED:** server-side PHP session; the
sessionid is the per-user credential — Dirk's "user key".
**Design (2026-12-13):** `sessions` reference `users.id`, and
only `maintainer` and `user` rows log in (email/password);
a `clone` row has `passwordhash` null, gets no session, and
authenticates via `userid` (§2.3) instead.

**MISSING / UNKNOWN:**
- **How the server knows the user — DECIDED (Dirk,
  2026-12-14):** the login `sessionid` travels as a **cookie**,
  alongside the `Api-Token` header that identifies the app; a
  call is valid only when both match the same maintainer/app
  scope. (Today's client does **not** send the cookie on
  JSON-RPC calls — `balance`, `logout`, `isloggedin`,
  `persona` send only `Api-Token` — so this is the design the
  rebuild implements.) The account login session lasts **30
  days** (decided 2026-12-14).
- Token issuance/rotation, expiry of sessionid, password hashing —
  server-side, invisible.
- No `Authorization: Bearer` anywhere; do not design for it.

### 2.3 `userid` — login token within the Api-Token holder's app

**CONFIRMED by Dirk (2026-12-12; renamed 2026-12-13):**
`userid` is **not** the session id. It is the login token
(`char[128]`) identifying the end user — the user that uses
the app — *within the maintainer's api key*, scoped by the
`apikey` it arrives with. **This `userid` token is not the
numeric `users.id`, and not the numeric `userid` foreign-key
columns elsewhere** (e.g. `apitokens.userid`,
`worldmembers.userid`, `creditledger.userid`, which hold a
`users.id`); where the token is meant, this document says so
or the hello/auth context makes it plain. It travels in the
Axon socket hello (`BUSPACKAGEHELLO`:
`apikey[128] + userid[128]`, buspackage type 5, as prepared
in Aura; `axon-design.md` §5.1, §10) — renaming Aura's hello
field to `userid` is a client change still to make. The hello
struct does not grow a `sessionid` field.

**Design (2026-12-13): a `userid` token is issued per
`user` row *and* per `clone` row** — a clone row also has a
`userid` token, so it can log in to Axon as a participant;
a maintainer row has none. Both kinds of participant log in to
Axon the same way: a human user with their userid, and a
clone brain (Brains) with the clone's own userid, so the
clone is present in Axon as itself. There is no separate
participant table: login identity is fields on the `users`
row — `userhash` (SHA-256 of the userid, §2.4),
`apitokenid` (the issuing token scope), `userexpiresat`,
`userrevokedat` and `lastseenat` — with unique (`apitokenid`,
`userhash`). **One login identity per row in v1**
(decided 2026-12-14); multiple app identities per row is a
later possibility only. The two types differ in what resolve
returns and in what happens after login — a user just talks;
a brain additionally fetches its clone row from this
API (its history/memory is its own, kept locally in Brains)
and does its AI work in Brains (§7) — not in how Axon
authenticates them.

Consequences for this API:

- Axon forwards `apikey + userid` here to **resolve user
  context**: the matching `users` row's `id`, `type`
  (`user` or `clone`) and `name`, which world it belongs in,
  and the rules that apply to it there (hearing/room rules,
  §7), plus a `sessionid` valid for that Axon connection only
  (decided 2026-12-14, see the resolve bullet below). Lookup is by (`apitokenid`, `userhash`) — the
  token the presented `apikey` resolves to, plus the hash of
  the presented userid.
  That forwarding is Axon's *only* API contact — no AI calls, no
  credits, no transcripts come from Axon. **DECIDED (Dirk,
  2026-12-14): user resolve is a SEPARATE method — `persona`
  is NOT extended.** Axon presents `apikey + userid`; the API
  answers whether the participant has permission and returns a
  **`sessionid` valid for that one Axon connection only**, plus
  `id`/`type`/`name`/world and reality, spawn and speak/move
  permissions; for a clone also `voiceid`/`voicesampleref` +
  `consentcloud` (so Axon can TTS in its voice). **No persona,
  no memories, no balance go to Axon.** No proven method takes
  `userid` today — `persona` takes a persona name — so the
  resolve method is API finishing work, needed for human users
  and clone brains alike; Axon's mock implements the shape
  meanwhile.
- `userid` only has meaning together with its `apikey`: the
  same userid under two Api-Tokens is two different rows
  (the unique key is (`apitokenid`, `userhash`), not the
  hash alone). Resolution must always scope by token first.
- `userid` authorizes presence in Axon as that user or that
  clone, so it is a credential, not just an identifier. (Spending
  credits is a separate act: only AI usage **reported by
  Brains** debits, under the Api-Token Brains presents, §8 —
  Axon presence itself triggers no debit.) Its security design is §2.4 — unguessable,
  hashed, scoped, revocable, never logged. That design must be in
  **before outside developers** build on the API: once
  userids are issued to real apps and resident clones, they
  cannot be taken back.
- `sessionid` (§2.2) remains the app/API login credential. The
  two never substitute for each other: Axon never sees the
  *login* `sessionid` (the only sessionid it receives is the
  separate connection-scoped one that user resolve returns to
  it, §2.3), and app calls never need `userid`.

### 2.4 `userid` security (designed 2026-12-12)

`userid` is a bearer token: whoever presents
`apikey + userid` in the Axon hello *is* that participant inside
that app — that user, or that clone (a stolen clone-brain
userid lets someone log in to Axon *as the clone* and speak
with its identity; it does not by itself spend credits — usage
debits only via Brains' authenticated usage reports, §8). Treat
it with the same care as a password. The recipe — random, hashed, scoped,
revocable, unlogged, rate-limited:

- **Unguessable, API-generated.** At least **128 bits of
  randomness**, generated by the Yvonta API when the login
  identity is issued — for a `user` row and for a `clone`
  row alike. Never chosen by the maintainer, never derived
  from a user id, email address or counter. Sequential or
  predictable userids let anyone holding an Api-Token walk
  through another app's users.
- **Hashed at rest, shown once.** The API stores only a
  **SHA-256 hash** of the userid, like a password, in
  `userhash` on the `users` row, next to `apitokenid`
  (issuing scope), `userexpiresat` and `lastseenat`. The
  real value is shown once at creation; the maintainer's app
  stores it on the user's device, and Brains stores a clone's
  userid on the local Brains machine with the clone's brain configuration.
  A leaked database then contains hashes that cannot be used
  to connect as those users or clones.
- **Scoped strictly to the issuing Api-Token.** A userid
  is valid only together with the Api-Token it was issued
  under. Axon forwards the pair; the API checks the pair; a
  userid from app A means nothing in app B (§2.3).
- **Revocable and rotatable.** Lost device, leaked token or a
  compromised brain: maintainer or user revokes that
  userid and receives a new one **without losing the user
  or the clone** — revoking clears/rotates the login
  fields (`userhash`, `apitokenid`, `userexpiresat`)
  on the same `users` row; the row itself stays. Revoking a
  clone brain's userid disconnects that brain from Axon;
  it does not delete the clone row or its persona. (The clone's
  memory/history lives in Brains, not here, §3.2.)
  `userexpiresat` / `lastseenat` keep forgotten
  login identities from staying valid forever.
  **Decided 2026-12-14:** the `userid` token is **long-lived**
  and revocable by the **owner/maintainer**.
- **Never logged, anywhere.** Not in Axon, EgoLink, Aura or
  PHP logs — log the `users.id` instead. Same for the
  Api-Token. EgoLink currently logs session data client-side
  (§2.5); that must be off in release builds. Finishing step:
  **grep the whole codebase for credential logging** (Axon,
  EgoLink, Aura, PHP API, Brains) and remove every hit.
- **Transit and guessing protection.** TLS everywhere — the
  socket is already `wss://`, API calls https. **Rate
  limiting and lockout on failed hello attempts**, per
  connection and per Api-Token, so brute force is slow and
  visible. Compare hashes **in constant time** server-side.
- **Connection session token (decided 2026-12-14).** The
  participant (user client or clone brain) sends
  `apikey + userid` once, in the hello; Axon forwards them;
  the API returns a **`sessionid` valid for that one Axon
  connection only**. After that the long-lived userid never
  travels again during the session, and a stolen session token
  dies with the connection. User resolve (§2.3) is built as
  this exchange.

**Gate:** this section is a precondition for opening the API
to outside developers (§8 credits, §9 step 5). Retrofitting
userid security after apps ship means invalidating every
issued userid.

### 2.5 Security notes (see also §10)

- The client logs the session cookie and raw responses with
  `Debug.Log` (`[Avatar] Sending Cookie: ...`, `Raw Response: ...`).
  Fine for development, must be off in release builds.
- Passwords travel inside JSON-RPC params over HTTPS — acceptable,
  provided TLS is enforced server-side (client URLs are https/wss).
- Keys never in GitHub: server stays off GitHub until secrets move to
  environment variables and the repo can be private (§10).

## 3. JSON-RPC interface (EXISTS)

Envelope (`EgoLinkJsonRpcClient.cs`):

```json
// request
{"jsonrpc":"2.0","method":"login","params":{"email":"...","password":"..."},"id":1}
// response
{"jsonrpc":"2.0","result":{ ... },"error":null,"id":1}
```

- POST, `Content-Type: application/json`, `Api-Token` header, 10 s
  default timeout, incrementing integer id.
- Two error layers: transport/HTTP error → exception with response
  body; JSON-RPC `error {code, message, data}` with `code != 0` →
  `JsonRpcException`. Note `error.data` is typed `string` in the client.
- **Quirk:** most results *also* carry their own `{code, message, data}`
  wrapper inside `result` (see below), so success is `code == 0` at two
  levels. Any new method must follow the same double convention or the
  client breaks.

### 3.1 Methods proven by the client

| Method | Params | Result (`result` field) | File |
|---|---|---|---|
| `register` | `email, password, name, gender, birthdate` | `{code,message,data:{userid,email,sessionid,role,name}}` | Session |
| `login` | `email, password` | same as register | Session |
| `logout` | `{}` | `{code,message}` | Session |
| `isloggedin` | `{}` | `{code,message}` | Session |
| `balance` | `{}` | `{code,message,data:{balance:long}}` | Session |
| `userstats` | `{}` | `{code,message,data:{userstotal,usersonline,usersplaying}}` | Session |
| `persona` | `name, invars{location,clothing,datetime,conversationpartner}` | `{code,message,data:{owner,name,role,voice}}` | Presona |
| `getcats` / `putcat` / `putdata` / `getdata` | — | — | RemoteStorage — **legacy, removed from the design (§3.3)** |

Observations:

- **`role` in the `register`/`login` result is the row's
  `type`** (design, 2026-12-13): `maintainer` or `user` — the
  wire name `role` stays, its value is the `users.type` of
  the account that logged in. A `clone` row never registers
  or logs in (`passwordhash` null, userid auth, §2.3), so
  `clone` does not appear there. (The `userid` in that
  result is the numeric `users.id`, not the §2.3 login
  token.) Likewise `persona`'s wire
  `owner` is the clone row's `ownerid`, and `balance` reads
  the maintainer row's `balancecredits` (§8).

- **`persona` was misspelled as `presona` in the protocol itself**
  (method name and file name `EgoLinkPresona.cs`; the class
  `EgoLinkPersona` was spelled right). Dirk decided on 2026-12-20
  that the misspelling is corrected: EgoLink was never really in
  use, so no backward compatibility is kept — the method is
  `persona`, the file `EgoLinkPersona.cs`, and the old spelling
  answers method-not-found. (`apperence` in Aura stays as it is
  until its own coordinated rename.)
- `persona(name, invars)` is the clone lookup: given a persona name and
  context variables (location, clothing, datetime, conversation
  partner), it returns `owner, name, role, voice`. **INFERRED:** `role`
  is the system-prompt/persona text (or a role name), `voice` the TTS
  voice id. The `invars` are prompt-template variables. Note the
  client computes `datetime` locally and sends it as a long date
  string. **Design (2026-12-13 later):** `persona` is a
  **clone-record fetch**, nothing more — this API stores and
  returns the record; **prompt assembly from `role` + `invars`
  happens in Brains**, which is the caller that needs it for a
  talking clone (or via user resolve, §2.3), not Axon —
  Axon needs only the resolved row's id/type/name, world and
  rules, never role/voice/prompt. Whether the server renders anything into
  `role` today is **[DECISION]**/to confirm (§12); going forward
  it must not — rendering is Brains work.
- `balance` (long) + `userstats` (`usersplaying`) prove metering and a
  game/world notion already exist server-side. **INFERRED:** balance is
  credits. **Design:** it is the maintainer row's
  `balancecredits`, debited by usage Brains reports (§8),
  not by AI calls through this API.
- No clone CRUD and no world methods in the client.
  **MISSING:** how a persona is created/edited, world
  definitions. Either other clients do that, or it is part of
  "almost finished". (How memories are stored/recalled is
  **not** an API question since 2026-12-14: Brains keeps a
  clone's history locally itself, §3.2.)

### 3.2 Clone, avatar and world records (design)

**Design (Dirk, 2026-12-13): no generic remote storage.**
What used to be squeezed into categories and data items gets
proper records and endpoints instead. None of these exist in
the client yet except `persona` (§3.1); names below are design
proposals, to be confirmed when built (§9, §12):

- **Clone record** — a clone is not its own table: it is a
  `users` row with `type=clone`, carrying `ownerid` (the
  owning maintainer/user row), name, role/persona text,
  voice id, avatar reference (below), consent flags (cloud
  routing, §7.2; consent and schedule are JSON on the clone
  row — datamodel §3.1) and the login identity
  fields for its brain (`userhash`, `apitokenid`,
  `userexpiresat`, `lastseenat`, §2.3), created/changed —
  all on that one row, with `passwordhash` null.
  `persona(name, invars)` is today's partial fetch of this
  row (`owner` = `ownerid`, `name, role, voice`); finishing
  work is clone create/edit/list (insert/update/list
  `users` rows of `type=clone`) plus a fetch Brains can call
  with Api-Token + `userid` that returns the clone row +
  consent flags (§5, §9). This API stores and returns the
  row; prompt assembly from it is Brains work.
  **Axon-facing subset (2026-12-14):** the user resolve Axon
  calls at hello (§2.3, §7) returns for a `type=clone`
  participant — in addition to `id`/`type`/`name`/world — the
  clone's **`voiceid`, `voicesampleref` and `consentcloud`**,
  so Axon can synthesise that clone's voice under its cloud
  consent. Axon gets nothing else of the row: no persona/role
  text, no memories, no prompt material (§7.1).
- **Avatar reference** — the `users` row (clone or user)
  points at its
  body and wearables by avatar id / URL. The GLB files are
  served by **Womb or a separate file-storage service**, not
  by this API and never as Base64 blobs in a record. This API
  stores only the reference, ownership and metadata (which
  wearable names are selected, when generated). Clients
  (Aura/EgoLink) fetch the GLB from Womb/file service.
  **Decided 2026-12-14:** avatar files are served via
  **signed URLs** and **Womb serves directly** (no PHP proxy);
  the uploaded photo is **not retained after generation**
  unless the user chooses to keep it; avatar generation is
  included in v1 (no per-generation price yet). Neither
  Axon nor Brains needs the GLB.
- **World/rules record** — world definition as an API record:
  id, `ownerid` (a `users.id`), name, rules (hearing/nearby
  radii, autonomy/conversation rules,
  membership/permissions), `renderassetref`. Membership is
  `worldmembers` with `userid` referencing `users.id` of
  **any type** — maintainer, clone and user are all members
  the same way; there is no separate `cloneid` there. Axon
  fetches the presence/audio subset plus
  the map (below) when a reality starts (§7); definitions are
  edited through the API/dashboard, never invented by Axon.
- **Map record + geometry (designed 2026-12-13)** — a map is
  the world's presence/audio geometry, not the render asset:
  bounds, floors, rooms (box/circle/polygon, hard audio
  isolation by default), walls/obstacles (collision), doors
  (audio leak, passable, stairs), zones (radius/gain/quiet
  overrides), spawns; meters, 2.5D, coordinate system shared
  with Axon movement packets. Storage is simple (datamodel
  §3.5): one map per world, immutable published versions in
  `mapversions` holding canonical JSON geometry + SHA-256
  `geometryhash`; no extracted rows, Axon compiles the JSON.
  Read: `GET /v1/worlds/{worldid}/map` (metadata: version,
  hash, renderassetref) and
  `GET /v1/worlds/{worldid}/map/geometry?version={n}`
  (canonical JSON, `ETag` = geometry hash, `If-None-Match` →
  304, `Cache-Control: private`). User resolve returns
  worldid/version/hash so Axon loads/pins exactly that version
  per reality and caches by hash; Brains/clients fetch the
  same geometry under world membership. Axon authenticates map
  reads with its own service Api-Token **[DECISION]**;
  private-world geometry is not public.
  Write: world owner (`worlds.ownerid`) + `editor` members
  only, user-session auth (maintainer/user session, §2.2).
  `PUT /v1/worlds/{worldid}/map/draft` with
  `If-Match: {draftrevision}` (optimistic locking, 409 on
  conflict), `POST /v1/worlds/{worldid}/map/publish` (full
  validation: closed polygons, rooms/spawns inside bounds,
  spawns walkable, door references exist, size/count limits;
  errors as `{path, code, message}` list),
  `POST /v1/worlds/{worldid}/map/rollback` (older published
  version active again). Published versions immutable;
  publishing never mutates a running reality (Axon pins per
  reality, forced hot reload is an audited owner action).
  Every map write goes to `log`. REST vs JSON-RPC for map
  editing **[DECISION]** (recommendation: REST, geometry
  documents are resources with ETags).
- **No memory or transcript records in this API (decided
  2026-12-14).** A clone's history lives in **Brains, locally**:
  the clone/Brains keeps its own history itself, remembers who
  it talked to and when, and learns from previous
  conversations — and that **cannot be turned off**, just as
  it cannot with people. So there are **no memory recall/append
  endpoints and no transcript append endpoints** here, and
  Brains writes no memories or transcripts back to this API.
  There is no "don't remember this visit" option, no 90-day
  transcript retention default and no quiet-room transcript-off
  rule. The only related idempotency is a local `requestid`
  duplicate protection **inside Brains** for its own local
  history (against crash/restart doubles) — Brains-internal,
  not an API feature. Axon still produces transcript *text* as
  STT output and delivers it to Brains (§7); it is simply never
  stored in this API. **Usage reports do stay** (§5, §8.3):
  Brains reports LLM usage, Axon reports STT/TTS usage.

**Design consequence:** the Yvonta API is one `users` table
(maintainer/clone/user), sessions, apitokens/login identity
fields, world records, credits and consent — user stuff and
sessions only (§1). Brains integration (clone-record fetch,
balance check, usage report) and Axon's auth-forwarding (§7)
build on those records, not on a generic store. Clone history
is not a record here at all — it lives in Brains.

### 3.3 Legacy: remote storage in the current EgoLink client

Factual note about today's code, **not design**: the current
EgoLink client uses a generic remote-storage system —
JSON-RPC `getcats` / `putcat` / `putdata` / `getdata`,
categories forming a tree (`CategoryItem`, with the
load-bearing `parrent_id` spelling) and `DataItem` values,
with avatar GLBs travelling Base64-encoded and stored under
category `avatar`, items `body` / `clothing` / `hair`.
Dirk removed this from the design (2026-12-13): nothing new
is built on it, and migrating EgoLink to the records of §3.2
(clone row in `users`, avatar reference served by Womb/file service)
is finishing work (§9). Until that migration, shipped clients
may still call the storage methods; the server keeping them
alive for compatibility is a deprecation-schedule decision
(§12), not a design surface.

## 4. Legacy AI form endpoints (EXISTS today — moving to Brains)

**Status (Dirk, 2026-12-13 later; speech amended 2026-12-14):
legacy.** The PHP AI endpoints below exist today and EgoLink
calls them directly (client-proven), but they are **not part of
the API design going forward**: the LLM moves to **Brains**
(text-first, §5); **STT/TTS move to Axon's shared speech
conversion**, which talks to its speech providers itself;
voice cloning (one-off creation, not conversation) stays
provider work with only the resulting `voiceid` stored here. This section
documents what exists so the migration can retire it without
breaking shipped clients; nothing new should be built on these
endpoints, and no new AI capability (e.g. PCM 16000 support)
should be added to them — that work belongs in Brains (LLM) or
Axon's speech conversion (STT/TTS).
**Axon calls none of these endpoints, ever** — its speech
conversion is its own, not this API's legacy PHP — and after
migration neither does anyone else via this API.

All POST multipart/form, `Api-Token` header unless noted.

### 4.1 LLM — `POST /appapi/v2/llm.php` (streaming, legacy)

Request JSON body (not form): OpenAI/Ollama-chat-shaped, plus Yvonta
extensions:

```json
{"personaName":"...","personaVars":{"k":"v"},"model":"gemma2:2b",
 "stream":true,"messages":[{"role":"system|user|assistant","content":"..."}]}
```

- Response: streamed chunks; client regex-extracts `"content":"..."` or
  `"response":"..."` (Ollama chat and generate shapes both accepted),
  splits into sentences, keeps history client-side.
- **INFERRED (today):** server proxies to Ollama (default model
  `gemma2:2b`), and `personaName`/`personaVars` let the server
  inject the persona prompt server-side. **Going forward:** that
  proxying and prompt assembly are Brains work (§5); Brains
  fetches the clone row (§3.2) and assembles
  the prompt itself.
- **MISSING:** whether Grok is behind this endpoint too (model name
  switch?), error shape mid-stream, token metering against
  `balance` today. Migration must answer what shipped EgoLink
  builds do when this endpoint goes away (§12).

### 4.2 TTS — `POST /appapi/v2/tts.php` (legacy)

Form: `text, format=mp3, language_id, voice` (default voice `Kees`).
Response: MP3 audio bytes. Client strips `.` and `?` from text before
sending (workaround for synthesis artifacts). **CONFIRMED by Dirk
(today):** proxies Chatterbox (Cortex); `voice` is the same
identifier `persona` returns. (An earlier note here called
ElevenLabs a load-based backup — **corrected 2026-12-14:**
Grok/ElevenLabs are only for testing, or for a machine
deployed without a GPU, never as load-based spill.) **Going forward (2026-12-14):** TTS, voice mapping and
PCM 16000 output for speaking into Axon are **Axon's shared
speech conversion** (the clone's `voiceid`/`voicesampleref`
reach Axon via user resolve, §3.2) — do not add
PCM support here.

### 4.3 STT — injected URL (Whisper-shaped, legacy)

Form: `file` (WAV), `model`, `response_format=json`, optional
`language`. Response JSON `{text}` or `{transcription}`, or
`{error:{message}}` — OpenAI Whisper API shape. Timeout 280 s.
Older commented variant used the session cookie instead of Api-Token,
suggesting auth migrated cookie → token at some point.
**Going forward (2026-12-14):** STT — transcribing the PCM 16000
a human sends to Axon, once per speaker — is **Axon's speech
conversion** (§5); do not add PCM
support here.

### 4.4 Voice cloning — injected URL (legacy)

Form: `sample` (audio file), `name`, `language`. Response: JSON string
(shape not parsed by client). **INFERRED:** creates a named voice usable
as `voice` in TTS/`persona`, stored against the account.
**Going forward:** voice creation is one-off provider work (not
normal conversation, so the Brains text-first rule does not move
it); this API keeps only the clone row's `voice` identifier (and the
consent/permission around it, §7.2).

### 4.5 Avatar (Womb) — injected URLs, session cookie auth

Not AI and not moving to Brains: Womb is its own project and
serves the resulting bodies; this API stores only the avatar
reference per `users` row (§3.2).

- Generate: form `gender, age, weight, file` (face.jpg) → GLB bytes +
  **`X-Avatar-Id` response header**. This is exactly the Womb API shape
  built in December (macros + photo → GLB + id header), so EgoLink
  already targets Womb or a PHP proxy in front of it.
- Clothing: form `avatar_id, clothes_name` → GLB. Hair: form
  `avatar_id, hair_name` → GLB. (Womb's own API is GET wearables;
  EgoLink's POST form shape suggests a PHP proxy translating, or an
  older Womb interface; aligning the shape is still open,
  §12. **Decided 2026-12-14:** Womb serves directly — no PHP
  proxy — and avatar files are served via signed URLs; the
  uploaded photo is not retained after generation unless the
  user chooses to keep it; generation is included in v1.)
- Auth here is the **session cookie**, not Api-Token — avatar work is
  user-scoped. That split is real and the design must respect it.
- The result is registered in the API as an **avatar
  reference** on the `users` row (§3.2); the GLB itself
  stays served by Womb or a separate file-storage service.
  (Today's EgoLink instead stores it via the legacy remote
  storage, §3.3 — that path is being removed.)
  Neither Axon nor Brains needs the GLB: clients (Aura/EgoLink)
  load and render bodies; Axon relays voice/presence, Brains
  thinks and speaks (§7).

### 4.6 Axon socket (EXISTS, client side) — voice communication only

`wss://yvonta.net:8079/`, subprotocol `persona-protocol`, buspackage
frames: 16-byte header (`fixed=0xDEADBEEF, version, type, serial,
payloadlen`), max payload 4096, padded to fixed 4112 bytes. Types seen:
text, PCM16, end-of-stream. Client sends mic PCM + chat text, receives
PCM + chat text, estimates mouth vowel locally from RMS/peak, auto-
reconnects after 2 s. **No auth in the socket client** — no token, no
userid, no hello payload. That is the gap Axon integration must
close (§7): hello type 5 with `apikey + userid` (§2.3), bye
type 6 empty payload, movement type 4 (`axon-design.md` §7.2,
§10).

**Design (Dirk, 2026-12-13; speech amended 2026-12-14): Axon is
a voice-communication server plus shared speech conversion — no
LLM in Axon.** Users and clones log in to Axon to
communicate; the PCM a human client receives is other human
participants' voices relayed by Axon, plus Axon's TTS of clone
replies in each clone's voice. Axon transcribes human speech
once per speaker and synthesises clone utterances when a human
needs audio; it never thinks (no LLM), debits no credits itself
(it reports its speech usage, §8.3) and writes no transcript
records. Its contact with this API is forwarding the hello
`apikey + userid` for user resolve / context (§7) and reporting
speech usage.

**Audio format decided (Dirk; path amended 2026-12-14): PCM
16000 on the human audio path** — PCM s16le mono 16 kHz on the
Axon socket between human clients and Axon, into Axon's STT and
out of Axon's TTS. Brains is not in the audio path: it receives
transcripts and sends replies as text. This API carries no audio
at all and implements no PCM support; PCM handling is Axon work
(§5). Axon grows no MP3 decoder or resampler.

## 5. AI split — Brains (LLM, text-first) and Axon (speech) — pointer, and the Brains-facing API

**Design (Dirk, 2026-12-13 later; speech amended 2026-12-14):
no AI lives in this API.** The intelligence lives in Brains,
**text-first**: LLM provider routing (Cortex/Ollama primary;
Grok/ElevenLabs only for testing or a GPU-less machine,
never load-based spill, §5 deployment),
clone-data/prompt assembly (persona + invars + the clone's
own local history in Brains) and the LLM half of the latency
design. **Speech
conversion lives in Axon**: shared STT (human speech transcribed
once per speaker, text delivered to the clones in the hearing
set) and shared TTS (each clone utterance synthesised once in
its voice, only when a human needs audio), the PCM 16000 edges,
sentence-by-sentence TTS pipelining, and the voice mapping from
the clone row's `voiceid`/`voicesampleref` (§3.2). Brains does
not run Whisper/Chatterbox for normal Axon conversations and
does not send PCM normally. This document keeps only this
pointer so the API design does not grow any of it back. Cortex
itself (FastAPI, Docker, GPU; Chatterbox/Whisper/Ollama;
API-key auth) **EXISTS** as Dirk's self-hosted stack: Ollama is
Brains' backend; Whisper/Chatterbox sit with Axon's speech
conversion (module inside Axon vs shared Cortex service is an
open Axon decision, `axon-decisions.md` S1). **LLM provider keys
are held by Brains directly; speech provider credentials, if a
cloud speech service is used, are held by Axon's speech
conversion** — neither is held by this API.

What this API owes Brains is a small **Brains-facing surface**
(all MISSING/design unless noted; §7, §9):

1. **Clone-data fetch** — the clone's `users` row
   (`type=clone`) for prompt assembly in Brains:
   `persona(name, invars)` **EXISTS** (§3.1); the full
   clone-row fetch is the dedicated endpoint of §3.2 (to
   build). There is **no memory fetch**: the clone's history
   is Brains' own local data (2026-12-14), never stored here. User resolve (§2.3)
   identifies which clone row a brain is (`id`/`type`/`name`
   + world). Brains fetches; this API never assembles a
   prompt or injects clone data into a provider request.
2. **Balance check before spending** — `balance` **EXISTS**
   (§3.1); Brains checks the maintainer's `balancecredits`
   (§8.3) before provider spend, so a brain does not burn
   cloud cost the maintainer cannot pay for.
   Insufficient-credits handling (clone goes quiet / says it
   cannot talk / leaves) is in Brains (§7).
3. **Usage report** — **MISSING**: usage is reported by whoever
   did the work — **Brains reports LLM usage, Axon reports
   speech usage (STT/TTS)** — (stage, units, route, clone,
   request id) and this API debits the maintainer behind the
   reporter's Api-Token (`usagereports.maintainerid` = payer,
   `cloneid` = the clone row) and writes the ledger (§8.3).
   Authenticated by the reporter's Api-Token, idempotent per
   request id, so retries never double-debit and no stage is
   ever reported by both.
4. **Consent/permissions read** — the cloud-routing consent
   flag (§7.2) is stored here on the clone row (and/or its
   maintainer row); Brains reads it and enforces it in LLM
   routing, and Axon receives it at user resolve (§3.2) and
   enforces it in speech conversion. This API never
   routes, so it cannot enforce it itself.
5. **No memory/transcript write-back (2026-12-14).** Brains
   keeps the clone's history locally itself; nothing is
   written back to this API. What Brains *does* report is
   **usage** (item 3): LLM usage from Brains, STT/TTS usage
   from Axon.

Nothing else crosses between Brains and this API: no audio, no
prompts, no provider traffic, no keys. Axon's crossings with
this API stay just as narrow: user resolve (with the clone
voice subset, §3.2), map/world fetch, and its speech usage
reports.

### Deployment: Brains is local, co-located with Cortex, outbound-only

**Design (Dirk, 2026-12-13 later):**

- **Brains runs on top of Cortex on a local machine**,
  co-located with Cortex (Ollama, for its LLM) — the brain and
  its primary LLM stack are on the same local box, so the
  primary path has no wide-area hop. (Whisper/Chatterbox belong
  to Axon's speech conversion since 2026-12-14, wherever that
  module runs — `axon-decisions.md` S1.)
- **Outbound only, no inbound ports for Brains.** Brains logs
  in to Axon outbound as clone participant(s) (hello
  `apikey + userid`, §2.3) and makes HTTPS calls out to
  this API for clone data (§3.2), balance check
  and usage reporting. Nothing connects *into* a Brains
  machine: no listening port, no port forwarding, NAT-friendly.
- **Cloud use is narrow (corrected 2026-12-14).** Grok and
  ElevenLabs are **not** load-based spill: they are used only
  for testing, or when a machine without a GPU is deployed,
  subject to the consent flag stored in this API (§7.2 —
  default `ownhardwareonly`, cloud only by explicit opt-in).
  This API sees none of that traffic; it learns about it only
  from the usage report (route included, §8.3).
- **Multiple Brains machines, one reality.** Several local
  Brains machines can each host clones into the **same Axon
  reality**; clones from different machines hear and talk to
  each other through Axon like any participants. **Clone
  placement — which machine hosts which clone — is a
  [DECISION]** (manual assignment, capacity-based, affinity to
  a machine holding the clone's voice/memory cache, failover
  when a machine goes offline, and preventing the same clone
  being hosted twice at once). Whether placement assignment is
  stored in this API (on the clone row) or kept Brains-side is
  part of that decision (§12).
- **Consequences for this API:** it must accept Brains
  connections **originating from local machines** —
  outbound-only from Brains' side means this API is always the
  server, never the caller: no webhooks/callbacks into Brains,
  no reliance on a fixed Brains IP address (local machines sit
  behind NAT with dynamic addresses), authentication by
  **Api-Token + `userid`** on every Brains-facing call
  (clone-row fetch, balance check, usage report), and
  tolerance for Brains machines disconnecting/reconnecting
  (usage reports must be idempotent and safely retryable after
  an outage, §8.3). Anything Brains must learn from this API
  (consent flag changes, revocation, balance) is pulled by
  Brains on its own outbound calls.

## 6. Documentation vault (brief)

`Yvonta/documentation` is an Obsidian vault: a conceptual vision /
system architecture document (persona cloning, Womb, "Brains" memory
RAG, streaming audio, metering, a proposed PostgreSQL model with
`persona_profiles`, 16-week roadmap) and an Axon design document.
It describes intent, not the live PHP API — no `appapi`, `Api-Token` or
method names. Treat it as vision input, not API truth. Where it
conflicts with EgoLink, EgoLink wins. Note: the vault's "Brains"
memory-RAG concept and Dirk's 2026-12-13 decisions to make
**Brains** the separate AI project (speech conversion moved to
Axon 2026-12-14, §5, §7)
point the same way, but the vault does not prove any Brains
interface — Brains-facing API items in this document are
design/MISSING until built.

## 7. How Axon and Brains integrate with the REAL API

**Design (Dirk, 2026-12-13, completed later that day; speech
amended 2026-12-14): Axon is voice communication plus shared
speech conversion, Brains holds the clone intelligence
(text-first), and this API is
user stuff and sessions only.** Users and clones log in to Axon
to communicate. A clone's brain (Brains, running locally on top
of Cortex, outbound-only, §5) is a **text** participant in Axon
like a user: it logs in outbound, receives as text what Axon
transcribed from the humans in its hearing set, does its LLM in
Brains against its co-located Cortex (Grok only for testing
or a GPU-less machine), and replies as text — Axon's TTS speaks the
reply in the clone's voice when a human needs audio. Multiple
Brains machines can host clones into the same reality. This API is the system of record
(one `users` table — maintainer/clone/user rows — sessions,
apitokens, worlds, credits, consent); it proxies no AI for
anyone.

Corrections to the guessed contract in `axon-design.md` §5,
updated for the Axon/Brains/API split:

1. **No `POST /axon/session-start` exists.** Nothing like it is in the
   client. Context is assembled from what exists: user resolve
   (MISSING, point 2) for Axon login, `persona` + the
   clone-row endpoint (§3.2) fetched by Brains,
   `balance` for the pre-spend check (by Brains, §8).
2. **Socket credentials are `apikey + userid`** (Dirk,
   2026-12-12 evening): hello `BUSPACKAGEHELLO` exactly as Aura
   prepared it, no `sessionid` field added. `userid` is a
   login token within the Api-Token holder's app, **not** a
   session id (§2.3), and is **issued per `user` row and per
   `clone` row** (login identity fields on the row, §2.3)
   — a brain logs in to Axon as its clone with the clone's
   own userid. Axon forwards the pair here for **user
   resolve / context**, which returns the row's `id`, `type`
   and `name` plus which world and which rules; that
   forwarding is all Axon ever asks this API.
   The login `sessionid` (§2.2) stays on the app/API surface
   only; the only sessionid Axon receives is the
   connection-scoped one its own resolve call returns (§2.3).
3. **Axon socket currently has no auth at all** in EgoLink, and
   Aura's prepared hello is never sent (ordering bug, empty
   credentials). Hello type 5 + bye type 6 (empty payload) +
   movement type 4 are the protocol work; EgoLink + Aura + Axon
   (+ Brains as a participant client) move together
   (`axon-design.md` §10, §15 step 1).
4. **Brains does the LLM itself; this API is its record keeper.**
   A brain fetches its clone row here (`persona`
   plus the §3.2 endpoint), assembles the prompt in Brains
   (its history is its own local data), and calls
   Cortex/Grok from Brains with LLM provider keys Brains
   holds. Audio is PCM 16000 between human clients and Axon only
   (§4.6); Brains exchanges text with Axon — transcripts in,
   replies out — and Axon's speech conversion handles the STT/TTS
   edges and sentence pipelining. The legacy PHP
   AI endpoints (§4) are not the path for brains.
5. **LLM provider keys live in Brains only; speech provider
   keys/endpoints live in Axon's speech layer only.** This API
   holds no provider keys. Brains presents its
   Api-Token to this API only for clone-row fetch, balance
   check and usage report (§5); Axon forwards the hello `apikey`
   transiently for resolve and must not retain, log or reuse
   it. The earlier per-session key handout guess stays dropped.
6. **Credits: Brains checks, two reporters report, this API debits.**
   Before spending, Brains checks the balance here (§8.3);
   after the work, the worker reports it — Brains reports LLM
   usage, Axon reports speech usage (STT/TTS) — and this API
   debits the maintainer behind the token
   (`usagereports.maintainerid` payer, `cloneid` the clone row).
   Axon presence/relay itself triggers no debit, and
   human-only voice conversation in Axon (no clone in the
   hearing set, so no transcription) costs no AI credits.
   On insufficient credits **Brains handles it** (decided
   2026-12-14): the clone finishes its turn, says one neutral
   line, then goes quiet / rests per maintainer/world policy —
   **never a sales line to visitors** — while Axon and the
   humans present are unaffected. Resident clones therefore
   cost credits only when they actually listen/think/speak
   (§8, §12).
7. **No transcripts or memories are written back (decided
   2026-12-14).** The clone/Brains keeps its own history
   **itself, locally in Brains** — who it talked to, when, and
   what was said — and learns from it; that **cannot be turned
   off**. **Axon produces the transcript text as STT output
   and delivers it to Brains, but stores/writes no transcript
   records**, and this API stores no transcripts or memories
   and assembles no prompts from them.
8. **Avatar bodies** are served by Womb or a separate
   file-storage service; this API holds only the avatar
   reference on the `users` row (§3.2). Neither Axon
   nor Brains needs the GLB; clients (Aura/EgoLink) load it. Axon needs
   login identity, world assignment and hearing rules only;
   Brains needs clone identity and the persona/voice record
   (its memory is its own).
9. **Worlds** do not exist in the API yet (`usersplaying` is the only
   hint), and the map API is **designed** (JSON geometry in
   `mapversions`,
   draft/publish, §3.2; datamodel §3.5) but not built.
   World/rules/map definitions are API-owned records (§3.2).
   Live movement state, rooms as audio-isolation boundaries and
   distance-volume spatial audio are Axon's runtime work
   (`axon-design.md` §7.2, §7.3); this API owns the definitions
   they enforce. A clone brain is subject to the same hearing
   rules as a user: it hears exactly what a participant at the
   clone's position would hear.

Proposed connection flow, on real API pieces — Axon as voice
relay, Brains as AI participant, this API as record + credits:

```
human client -> Axon hello type 5 {apikey[128], userid[128]}   [users row, type=user]
clone brain  -> Axon hello type 5 {apikey[128], userid[128]}   [users row, type=clone, Brains]
Axon   -> API resolve user (apikey+userid) -> id, type, name, world, rules
                                                              [MISSING method, §2.3]
Axon relays PCM 16000 voice between participants in each other's
hearing set (rooms/distance rules); no AI, no credits, no transcripts
Axon transcribes human PCM once per speaker (clones hear text)
brain  -> API clone row fetch (clone row, consent)
                        [HTTPS out from local Brains machine,
                         Api-Token + userid, §3, §5]
brain  -> API balance check                      [Api-Token, §8.3]
brain  -> co-located Cortex locally (Grok only for testing
          or a GPU-less machine — never load spill; LLM only, prompt
          assembled in Brains, LLM provider keys in Brains)  [§5]
Axon   -> brain: transcript text (speaker identified, once per speaker)
brain  -> Axon clone reply as text; Axon TTS speaks it in the
          clone's voice if a human is in the hearing set
Axon   -> API speech usage report (STT/TTS) -> debit  [MISSING, §8.3]
brain  -> API LLM usage report -> API debits maintainer [MISSING, §8.3]
human/brain -> Axon bye type 6 (empty payload)
```

Open point inside this flow: the user-resolve method does
not exist yet (§2.3) — API finishing work, needed for human
users and clone brains alike. The only sessionid in this flow
is the connection-scoped one user resolve returns to Axon
(§2.3); no audio and no
provider traffic crosses this API at any point.

### 7.1 What Axon and this API do not do (explicit)

Axon:

- No LLM calls and no prompt assembly; **STT/TTS are its own
  shared speech conversion** (2026-12-14), with speech provider
  credentials held there if a cloud speech service is used —
  no LLM provider keys.
- No credit checks or debits of its own; presence and relay are
  not metered, but its speech work (STT/TTS) is reported to this
  API for debit (§8.3).
- No transcript records, no memory write-back, no conversation
  content stored for AI — transcript text goes to the clones in
  the hearing set and is gone.
- No persona/avatar data, and no voice data beyond the resolved
  clone row's `voiceid`/`voicesampleref` + `consentcloud`
  (§3.2), world and rules from user resolve.

This API:

- No AI proxying to Cortex/Grok/ElevenLabs; no STT/LLM/TTS
  endpoints going forward (legacy ones retire, §4).
- No clone-data injection or prompt assembly; clone rows are
  stored and fetched, Brains assembles.
- No provider keys; no audio handling (no PCM support).
- No routing decisions; it stores the consent flag Brains
  enforces (§7.2).

Everything intelligent on those lists is Brains' job; speech
conversion is Axon's. If a future feature seems to need an LLM
inside Axon or this API, it belongs in Brains as a participant
instead.

### 7.2 Privacy: when human voice reaches AI, and where clone data goes

Because clones only ever receive text, **a human's voice in
Axon reaches a clone only through Axon's shared STT, and only
if a clone is in the hearing set**: if no clone can hear you
(no clone present, different room, out of range), no STT, no
transcript and no memory write-back happens — Axon merely
relayed voice to the humans who could hear it. If a clone *can*
hear you, Axon transcribes you **once** (never per clone),
preserving who spoke, and delivers the text to the clones in
the hearing set; a brain may then answer and remember it —
in its own local history in Brains, which cannot be turned
off (§3.2, §7 point 7).

And because this API has no AI, **clone data leaves to cloud
providers from Brains, not from here**: when Brains routes to
Grok instead of Cortex, the assembled prompt —
personality, memories, conversation, heard voice — leaves
Yvonta hardware from Brains. The split of responsibility:

- **Consent flag stored in this API** on the clone row
  (per-clone/per-maintainer cloud-routing consent; **decided
  2026-12-14: default `ownhardwareonly`** — cloud use only by
  explicit opt-in, and missing consent means no cloud), set
  via dashboard/app, maintainer-visible.
- **Enforced in Brains' routing**: Brains reads the flag with
  the clone row (§5) and must not send a no-cloud clone's
  data to Grok at all (cloud is never load-based spill,
  2026-12-14). This API cannot
  enforce it — it never sees the provider traffic — so the
  flag read must be part of Brains' clone-data fetch, cached
  no longer than **[DECISION]**.
- Worlds/maintainers must disclose that resident clones are AI
  brains that can hear (via Axon's STT) and remember
  conversation in their hearing set. **Decided 2026-12-14:**
  visitors get one short notice that the clones here remember
  conversations, like people do. There is **no opt-out from
  being remembered** — no "don't remember this visit", no
  brain-free-room memory rule; a clone's remembering cannot be
  switched off.
- There is **no API-side transcript/memory retention** to
  design: this API stores neither transcripts nor memories
  (§3.2). A clone's history lives in Brains, under Brains'
  own local duplicate protection (`requestid`) only.
- Axon-side: relay only, no recording for AI purposes; any
  operational logging excludes voice content and credentials
  (§2.4). Brains-side: no clone data in logs beyond ids/counts.

## 8. Credits: maintainers buying usage (MISSING — the piece to build)

Dirk: "The thing that is missing is buying credits for usage for
developers that wanting to build an app for Unity/Yvonta API." The
metering half exists (`balance` returns a `long`, §3.1); the buying
half does not. Design below; note who pays: the **maintainer**
(the developer/app, a `users` row with `type=maintainer`) is
the paying customer, and **usage reported by Brains (LLM) and
by Axon (speech: STT/TTS) debits that maintainer's
`balancecredits`** (§5, §7) — this API meters nothing itself,
it only checks balance beforehand and debits on the reporters'
reports — while Axon presence/relay debits nothing.

### 8.1 Accounts and tokens

- **Maintainer account** = a `users` row with
  `type=maintainer` (§3.1 `register`/`login`, result `role`
  = `type`); there is no developer flag/role on a user row —
  being the developer/app *is* the type. A person who also
  plays does so as a separate `type=user` row.
- **Api-Token issuance:** dashboard (web page behind login) creates /
  lists / revokes Api-Tokens per app; token shown once, stored hashed
  server-side in `apitokens`, with `apitokens.userid` → the
  maintainer row. Usage reported by Brains under that token
  debits that maintainer's `balancecredits`.
  **Decided 2026-12-14:** one Api-Token **per app** (not per
  maintainer) — revoke one app without killing others, usage
  split per app. Maintainer signup is **manual or approved in
  v1** (self-service later).
- End-user `sessionid` stays as is for user-scoped calls (avatar,
  clone rows); AI usage always debits the maintainer's
  balance, whoever the end user is. That is the
  Unity-developer model: maintainer pays, players play.
- **Where the money rows point:** `purchases.userid` and
  `creditledger.userid` are the maintainer row;
  `usagereports` carries `maintainerid` (payer) plus
  `cloneid` (the clone row that spent it).
- **Brains holds the Api-Token for resident clones**, on the
  local Brains machine (§5), and presents it with the clone's
  `userid` on clone-data fetch, balance check and usage
  report. A clone brain logged in to Axon around the clock
  spends credits only when work is actually done for it —
  LLM work in Brains (thinks) and speech work in Axon (a human
  in its hearing set is transcribed; its reply is synthesised
  when a human hears it); idle presence in Axon is free of AI
  credits. The token Brains presents determines which
  maintainer's balance a resident clone drains — normally
  the maintainer/world owner who deployed the clone
  **[DECISION: can a clone ever spend a
  visiting user's credits, and if so how is that
  consented/capped?]** (§12). With multiple Brains machines,
  the same token may report from several local machines at
  once; reports must carry clone + request id so spend stays
  attributable (§8.3).

### 8.2 Buying credits

- **Payment provider — DECIDED (Dirk, 2026-12-14): Mollie
  first** (Dutch, iDEAL + cards + SEPA, EU VAT handling tools);
  **Stripe later, if ever**. Hosted checkout, webhook confirms
  payment, this API credits the balance only on a **verified
  webhook** — never on client say-so. **Family subscription
  first, with Yvonta as maintainer; developer credits later.**
- **Credit packs — DECIDED (2026-12-14):** fixed bundles
  (sizes/prices still to fill in); **1 credit = €0.01**;
  credits **do not expire**. (Auto-top-up at low balance is
  not decided.)
- **Invoicing/VAT:** EU B2C/B2B rules — invoice per purchase with VAT
  number support for maintainers, reverse-charge for EU businesses;
  let Mollie/Stripe generate invoices, store invoice id with the
  purchase (`purchases.userid` = maintainer). Bookkeeping
  export (CSV) for Dirk.
- **Sandbox — DECIDED (2026-12-14):** free sandbox test
  credits for new maintainer rows (amount still to set),
  rate-limited; test tokens separate from live tokens.

### 8.3 Metering and debiting

Charge per usage type as **reported by whoever did the work —
Brains for LLM, Axon for STT/TTS** — same price
regardless of Cortex/cloud route unless Dirk decides otherwise
(the route is in the usage report, so route-dependent pricing
stays possible). Units follow the existing datamodel style
(`stage` + `units` in `usagereports`): `stt` units are seconds
(sttseconds), `tts` units are characters (ttscharacters):

| Usage | Unit | Credits (placeholder — Dirk fills) |
|---|---|---|
| STT | per audio minute (rounded up to 6 s?) | ___ |
| LLM | per 1k tokens in+out (model-dependent?) | ___ |
| TTS | per 1k characters | ___ |
| Voice cloning | per created voice | ___ |
| Avatar generate | per generation | included in v1 — no per-generation price yet (decided 2026-12-14) |
| Clothing/hair fit | per fit (or free) | ___ |
| Avatar/file hosting | per stored avatar-month, Womb/file service (or free under quota) | ___ |

**Credit unit — DECIDED (2026-12-14): 1 credit = €0.01.**
Per-usage prices in the table above are still placeholders.
Pricing must cover cloud cost (testing/GPU-less routes) at
worst case, not just Cortex cost.

- **Check before spending, report after (§5):**
  Brains checks the balance via this API before LLM spend
  — plain `balance` read, no reservations (simplified data
  model, datamodel §3.6). After the work, the worker reports
  actual usage (Brains: LLM; Axon: speech it performed for a
  conversation Brains is driving); this API debits. A failed
  provider request is simply not reported (or reported as
  zero) — it never debits.
- **Usage report (MISSING, to build):** authenticated by
  Api-Token + `userid`, originating outbound from a local
  Brains machine (§5) or from Axon for its speech reports;
  stored in `usagereports` with
  `maintainerid` (payer, from the token) and `cloneid` (the
  clone row);   request id, stage
  (STT/LLM/TTS/voice-clone), units, route (Cortex/cloud) and
  timestamp. **Every report carries a `requestid` and is
  idempotent, one reporter per stage** — a retry after an
  outage must never double-debit, and LLM and speech reports
  for the same turn are separate rows, never the same stage
  twice. **Decided 2026-12-14:** late reports (machine was
  offline) are accepted **up to 24 hours** and debited when
  they arrive; the **balance never goes negative**.
- **Trust boundary:** this API cannot see provider traffic, so
  it debits what Brains reports. That is acceptable while
  Brains machines are Dirk's/developers' own, but the report
  endpoint is a billing surface: authenticate strictly, sanity-
  cap units per report, and log anomalies (§10). **Decided
  2026-12-14:** in v1 only **trusted machines** may report
  usage; signed reports come later if outsiders ever run
  their own Brains/Axon machines.
- **Ledger:** append-only `creditledger` (purchase, debit,
  refund, grant) with `userid` = maintainer, request id,
  token, clone, stage, route (Cortex/cloud), units, credits.
  `balancecredits` on the maintainer row is its cached sum.
  This is also the maintainer's usage history and Dirk's
  cost insight per provider.
- **Low balance:** warning thresholds (dashboard + optional email /
  webhook), then hard stop with a clear error code callers can
  surface ("insufficient credits", distinct from auth errors);
  in-flight turn finishes, no mid-sentence cutoff. **Handling is in
  Brains (decided 2026-12-14)**: the clone finishes its turn,
  says one neutral line, then goes quiet / rests per
  maintainer/world policy — **never a sales line to visitors**
  (§7 point 6) — Axon is not involved and human conversation
  in Axon continues unaffected.
- **Abuse/rate limits:** per-token caps on Brains-facing calls
  (clone-data fetch, balance check, usage report) by tier;
  the balance check is the cost brake. Protecting a local
  Cortex from overload is Brains' own business (§5), not this
  API's; cloud is never load-based spill (2026-12-14).

### 8.4 Maintainer surface

- Dashboard: balance, buy credits, tokens (create/revoke), usage
  graphs per app/stage/day, invoices, low-balance alerts.
- API: `balance` exists; Brains-facing balance check + usage
  report (§5, §8.3) are required API work, not dashboard
  extras. Add JSON-RPC or REST for usage history and token
  management only if dashboard needs it — dashboard-first is
  enough to launch.
- **EgoLink (Unity SDK) integration:** surface balance + low-credit
  state in SDK callbacks; sample scene shows token setup; docs page:
  get token → buy credits → set token in EgoLink → ship. Never ship
  Dirk's own token in samples. EgoLink's direct calls to the
  legacy AI endpoints (§4) retire with the Brains migration;
  the SDK going forward talks users (all three types)/credits
  to this API
  and voice to Axon.
- **Brains/Axon integration:** a clone conversation is metered
  in two reports — LLM via Brains, STT/TTS via Axon (§8.3); no
  free lane for resident clones, and no debit for Axon
  presence/relay itself — human-only voice in Axon (no clone
  in the hearing set), clone-to-clone text, and a clone merely
  being present, cost no speech credits. Dashboard usage should split out
  per-clone/per-brain (and per Brains machine) spend so a
  maintainer can see what each resident clone costs
  **[DECISION: granularity]**.

---

## 9. What remains to finish the API (proposed order)

API finishing is **user/session/credits/user-resolve/worlds
work, plus migrating the AI endpoints out** — no AI is built
here. Brains-facing API work is exactly: clone-data fetch,
balance check, usage report (§5).

1. **Confirm/document the real surface**: canonical host is
   **decided — `https://yvonta.net`** (2026-12-14). Remaining:
   injected endpoint URLs, session scoping of JSON-RPC methods
   (decided design: sessionid cookie + Api-Token, §2.2), and
   which legacy AI endpoints (§4) shipped clients still depend
   on.
2. **Secrets out of code**: config via environment variables, then
   private GitHub repo. Until then server code stays off GitHub.
   (Provider keys are not API secrets anymore — they live in
   Brains, §5; what must leave this codebase is DB/payment/
   session secrets.)
   **Note 2026-12-15:** "config via environment variables"
   above is the pre-build shorthand. As built, the API loads
   config through its `CONFIG` module — defaults → a
   `key=value` config file via `--config` → `YVONTA_*`
   environment override — and Dirk decided on 2026-12-15 that
   this is the **reference pattern for all C applications**
   in the ecosystem (Axon, Brains, Aura load config the same
   way; ecosystem design §15, consolidated decision 51).
3. **Users/sessions/tokens**: one `users` table
   (maintainer/clone/user), account lifecycle for
   maintainer/user rows, sessionid
   expiry/rotation/invalidation (`sessions` → `users.id`),
   Api-Token issuance/revocation in the dashboard (§8.1,
   `apitokens.userid` → maintainer), one documented auth
   story (token vs cookie per endpoint family).
4. **Clone/persona management**: create/edit/list clone rows
   (`users` where `type=clone`, `ownerid` set; today only
   `persona` fetch is proven), voice + avatar binding per
   clone row, consent flag on the clone row (§7.2).
   Clone-row fetch for Brains (`persona` + §3.2 endpoint, §5) must
   return the row + consent flag under Api-Token +
   `userid` auth, from local Brains machines outbound. (No
   memory fetch — Brains keeps clone history locally,
   2026-12-14.)
5. **Remove remote storage** (no memory/transcript endpoints
   are built — Brains keeps clone history locally, §3.2):
   migrate EgoLink off the legacy `getcats`/`putdata`/`getdata`
   storage (§3.3) onto clone rows and avatar references;
   then retire the storage methods on a deprecation schedule.
6. **Credits system (§8) + userid security (§2.4)**:
   maintainer tokens in dashboard, Mollie checkout (decided
   2026-12-14; Stripe later if ever) +
   webhook, ledger, **Brains-facing balance check and
   idempotent usage-report debiting** (§8.3), low-balance
   handling in Brains; userid issuance/resolve built to
   §2.4 (128-bit random, hashed, scoped, revocable, unlogged,
   rate-limited, connection-scoped sessionid from resolve) **for
   `user` and `clone` rows alike** (login fields on the
   row, unique (`apitokenid`, `userhash`)), including
   the codebase-wide grep
   for credential logging. Credits are the named missing
   piece; together with userid security they are the gate
   to outside developers — neither can be retrofitted after
   apps ship.
7. **User resolve + worlds/rules/maps + Axon
   auth-forwarding** (§7): user-resolve method for human
   users **and clone brains** (row `id`/`type`/`name`,
   world, rules, map version/hash, plus the connection-scoped
   `sessionid` — the only things Axon asks this API; separate
   method, `persona` not extended, decided 2026-12-14); world records (`ownerid`,
   `worldmembers.userid` any type) and map
   storage/endpoints (§3.2,
   datamodel §3.5: JSON geometry, draft/publish, validation,
   ETag fetch) for Axon's presence/hearing enforcement;
   consent policy data for
   voice reaching a clone (§7.2), plus the clone voice subset
   in user resolve (§3.2). No Axon-LLM pieces exist in this API:
   Axon gets no LLM endpoints, no credit path of its own, no
   transcript path — only resolve and its speech usage-report
   endpoint.
8. **Migrate the AI endpoints out** (§4): `llm.php` moves to
   Brains (local, on Cortex, §5); `tts.php`/STT move to Axon's
   speech conversion; voice cloning stays one-off provider work.
   Deprecate the PHP endpoints on a schedule shipped
   EgoLink builds can survive, then remove them. Until removal
   they are legacy: bugfix only, no new capability (no PCM
   16000, no new providers) — that work goes in Brains (LLM) or
   Axon (speech).
   Routing/latency/prompt-assembly design likewise lives in
   Brains now (§5 pointer); nothing of it is API finishing
   work except storing the consent flag Brains (LLM) and Axon
   (speech) enforce.
9. **Consistency pass**: error shapes (`code/message/data`
   everywhere), `persona` spelling migrated to `persona`
   without aliases (Dirk, 2026-12-20), legacy remote-storage
   methods removed (§3.3),
   remove client-side secret logging in
   release builds.
10. **Versioning**: `appapi/v2` exists; decide what v3 changes and keep
    v2 working for shipped clients — including a stated end
    date for the legacy AI endpoints under v2.

## 10. Security notes

- Server code contains passwords and stays off GitHub until secrets
  are environment variables; then a **private** repo. The zip-for-review
  route must exclude `.env`, dumps, logs, uploads and `.git` history.
  (As built, secrets live in the config file / `YVONTA_*`
  environment override — the shared config pattern, §9 item 2
  note — never in the code itself.)
- Api-Token in a shipped Unity client is extractable; treat it as
  app identification + rate-limit key, not as a user secret. The
  sessionid is the real user credential — expiry, rotation on login,
  and invalidation on logout matter.
- Balance is the abuse brake for AI costs, but this API never
  sees the AI traffic: Brains must check balance before
  spending and report usage after (§8.3), or a resident
  clone's realtime voice is free to abuse. The usage-report
  endpoint is therefore a billing surface — strict Api-Token +
  `userid` auth, idempotency, unit sanity caps, anomaly
  logging; under-reporting by an untrusted Brains machine is
  the known residual risk (§8.3). Axon has no AI path to abuse
  for credits — its abuse surface is impersonation (hello auth,
  §2.4) and voice-relay flooding, handled Axon-side.
- Brains holds Api-Tokens and provider keys on the local
  Brains machine (§5); a brain's `userid` (§2.3) is stored
  with the clone's brain configuration there, never shipped in
  a client build and never sent to this API except as
  Brains-facing auth. No inbound ports on Brains machines
  (§5) keeps that credential store off the open internet;
  this API must not depend on Brains' source IP (NAT/dynamic
  addresses) — authenticate the Api-Token + `userid`, not the
  address. Revoking a brain's userid (clearing/rotating
  the login fields on its clone row) disconnects it from
  Axon and cuts its Brains-facing API access without deleting
  the clone row (§2.4); Brains learns of revocation on its next
  outbound call, since this API cannot call into Brains.
- `userid` is a bearer credential (§2.4): 128-bit random,
  SHA-256 hash at rest in `userhash` on the `users` row,
  scoped via `apitokenid` to its issuing Api-Token (unique
  (`apitokenid`, `userhash`)), revocable/rotatable,
  `userexpiresat`/`lastseenat`, never logged anywhere,
  rate-limited hello with lockout, constant-time compare,
  connection-scoped sessionid from user resolve (2026-12-14). Must be in
  before outside developers; grep all codebases for
  credential logging as a finishing step.
- Clone data (avatar reference and face GLB at Womb/file
  service, voice, persona record) is the
  most personal data in the system: record permissions default
  private, and every clone-record fetch must
  enforce ownership (`ownerid`) server-side
  regardless of Api-Token;
  avatar files are served via signed URLs, never guessable
  public links to someone's face (§3.2). (A clone's memories
  are not in this API at all — they live in Brains,
  2026-12-14.)
- Human voice reaches AI only via a clone brain in the hearing
  set (§7.2); clone data leaves to cloud providers from
  Brains, under the consent flag stored here and enforced in
  Brains' routing — this API cannot enforce it, so flag
  freshness on Brains' clone-data fetch matters. There is no
  API-side transcript/memory retention or deletion policy:
  Brains writes nothing back, and a clone's remembering cannot
  be turned off (2026-12-14). Axon records no voice for AI
  and logs no credentials (§2.4).

## 11. Coding style observations (EgoLink C#)

For future C# work in Dirk's projects, match EgoLink:

- Namespace `Yvonta`, one class per file, file named after class
  (`EgoLinkSession.cs`); DTOs above the service class in the same file,
  grouped under `// --- ... ---` banner comments.
- DTOs: `[Serializable]`, public fields, lowercase field names matching
  JSON exactly (`sessionid`, `userid`), result wrapper
  `{code, message, data}`.
- Services take dependencies in constructor (`EgoLinkSession(rpcClient)`),
  private readonly fields with `_` prefix; MonoBehaviours use
  `Initialize(...)` + `[SerializeField]` config with defaults in code.
- Async/await with `Task<T>` for RPC; coroutines for streaming/media;
  `UnityWebRequest` with `using`, poll `operation.isDone` with
  `Task.Yield()`.
- Errors: exceptions with descriptive messages including HTTP code and
  response body; `Debug.Log/LogError` with `[ClassName]` prefix.
- XML doc comments on public API methods, plain comments elsewhere;
  commented-out older implementations are kept in place during
  transitions (local cache, cookie STT) — do not delete Dirk's
  commented code without asking.
- Consistent misspellings were protocol until Dirk's rename of
  2026-12-20: `presona` is now `persona`, `EgoLinkSocketSteam`
  is now `EgoLinkSocketStream`, and `parrent_id` in the legacy
  remote-storage client (§3.3, being removed) is now `parentid`.
  No compatibility aliases were kept — EgoLink was never really
  in use. A future misspelling that turns out load-bearing is
  renamed the same way: one coordinated step, all clients at
  once.
- Mixed indentation in places (tabs/spaces, one unindented method in
  STT) — match the file you are in, don't reformat untouched files.

## 12. Open questions for Dirk

Decided 2026-12-14 and applied above (see the top revision
note): canonical host (`https://yvonta.net`); how the server
knows the user (login `sessionid` as cookie + `Api-Token`
header, same maintainer/app scope); session lifetime (30
days); Api-Token per app; user resolve as a separate method
returning a connection-scoped `sessionid` (not `persona`
extended); `userid` rules (long-lived, revocable by
owner/maintainer, one per row in v1); credits (Mollie first,
1 credit = €0.01, no expiry, free sandbox test credits,
family subscription first); usage-report rules (`requestid`
idempotency, 24-hour late window, balance never negative,
trusted machines only in v1); insufficient-credits behaviour;
cloud consent default (`ownhardwareonly`); avatar files
(signed URLs, Womb direct, photo not retained); and clone
memory (Brains keeps history locally, cannot be turned off —
no API memory/transcript endpoints, no retention defaults).
Still open:

1. Injected endpoint URLs for JSON-RPC and the avatar
   endpoints (canonical host is decided; legacy AI URLs: see
   9 below).
2. `persona` result: is `role` the full system prompt or a role name?
   Does the server render `invars` into it today? (Going forward
   prompt assembly is Brains work, §5 — the API should return the
   raw clone row.)
3. Where are personas created/edited today — admin page, database by
   hand, another client?
4. Credits (§8): the per-usage price table (unit and provider
   are decided)? Cloud-routed usage (as reported by Brains for
   LLM, by Axon for speech) same price or more? Free sandbox
   test credits amount?
5. Metering (§5, §8.3): the usage-report schema itself (two
   reporters since 2026-12-14: Brains = LLM, Axon = STT/TTS,
   one reporter per stage) — the report rules are decided
   (see above).
6. Cloud-routing consent (§7.2): default is decided
   (`ownhardwareonly`, opt-in only). Remaining: how fresh must
   the consent flag be in Brains (cache TTL on clone-data
   fetch) before a revoked consent must stop cloud routing?
7. Avatar endpoints: POST form shape vs Womb GET wearables —
   align which way? (Womb serving directly and signed URLs are
   decided, §4.5.)
8. Worlds/maps: world/rules record shape (§3.2) and map
   decisions (datamodel §8 item 5) — one map per world v1,
   explicit walkable polygons, editor role vs owner-only,
   REST vs JSON-RPC map editing, Axon service token,
   JSON-only geometry v1, publish validation warn-vs-reject?
9. Legacy AI endpoint migration (§4, §9 step 8): deprecation
   schedule for `llm.php`/`tts.php`/STT/voice-cloning, and what
   shipped EgoLink builds do when they go away — SDK update
   pointing at Brains (LLM) / Axon speech (TTS/STT), hard cutoff,
   or a thin compatibility shim (and if a shim, where does it
   live — not in this API)? Also: how long must the server keep
   the legacy remote-storage methods (§3.3,
   `getcats`/`putdata`/`getdata`) alive for shipped EgoLink
   builds?
10. Credits for resident clones (§7, §8): spend happens only
    when a clone thinks (LLM, Brains) or speech work is done
    for it (STT/TTS, Axon; clone-to-clone text costs LLM
    only) — is idle presence really free, or is there a
    separate hosting/presence charge outside AI credits?
    Which maintainer does a resident clone spend (its
    `ownerid`/world owner only, or ever a visiting user's
    maintainer, with what consent/cap)? Per-clone/per-machine
    spend visibility granularity in the dashboard?
    (Insufficient-credits behaviour is decided, §8.3.)
11. Brains' Api-Token custody: one token per maintainer/app held
    by Brains, or per-clone tokens so one clone can be cut off
    without touching the rest (§8.1)? Per Brains machine?
12. Clone placement (§5): which Brains machine hosts which
    clone — manual assignment, capacity-based, affinity
    (voice/cache), failover when a local machine goes
    offline, and how double-hosting the same clone is
    prevented? Is placement stored on this API's clone row
    or kept Brains-side? (Decided 2026-12-14: one clone per
    Brains process; a clone may have copies in different
    worlds/realities.)
