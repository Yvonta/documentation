# Yvonta API — Design Document (reverse-engineered from EgoLink)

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

> **Revision 2026-12-12 (later) — Dirk's corrections.** Three facts from Dirk
> himself, now designed in: (1) the Yvonta API is a **proxy** to Cortex, with
> Grok and ElevenLabs as **backup depending on server load** (§5.1 routing
> policy); (2) **clone data is added to the API request** server-side before
> it reaches a provider (§5.2); (3) the missing piece is **buying credits**
> for developers who want to build an app on the Unity/Yvonta API (§8,
> new). What was INFERRED about the gateway is now CONFIRMED by Dirk;
> the routing thresholds, credit pricing and payment provider are
> **[DECISION]** items for him.
>
> **Revision 2026-12-12 (evening) — `creatureid` semantics (Dirk).**
> The Axon socket hello (Aura `BUSPACKAGEHELLO`, type 5) carries
> `apikey[128] + creatureid[128]` and nothing else — no
> `sessionid` field is added. **`creatureid` is not a session id**:
> it is a token identifying the user *within the Api-Token
> holder's app*. Axon forwards `apikey + creatureid` to this API
> to resolve user/clone/session context (§2.3, §4.6, §7). Bye is
> buspackage type 6, empty payload. Audio is PCM 16000 everywhere;
> this API does not support it yet and must implement it (§4.2,
> §4.3). Cortex is currently offline (Dirk is setting it up in
> the cloud); Axon builds against a mock gateway meanwhile.
>
> **Revision 2026-12-12 (night) — creatureid security + latency
> (Dirk).** Two sections Dirk asked to have designed in:
> **creatureid security** (§2.4) — unguessable, hashed at rest,
> scoped to its Api-Token, revocable, never logged, rate-limited,
> optional short-lived session-token exchange; this must be in
> **before outside developers** build on the API, because issued
> creatureids cannot be taken back afterwards. And **latency**
> (§5.3 gateway side, `axon-design.md` §7.4 Axon side) — target
> under ~1 s from user stops speaking to clone starts answering,
> instrument first, stream everything, warm connections,
> co-location.

---

## 1. What the Yvonta API actually is

The Yvonta API is a **PHP backend** ("Calls the PHP backend 'presona'
JSON-RPC method", `EgoLinkPresona.cs`; "PHP expects $_FILES['sample']",
`EgoLinkVoiceCloning.cs`) served under an `appapi/v2/` path, with three
different interface styles living side by side:

1. **JSON-RPC 2.0 over HTTP POST** — accounts, sessions, persona, remote
   storage. One endpoint URL (injected into `EgoLinkJsonRpcClient`, not
   hardcoded in the repo), method name in the body.
2. **Plain PHP form endpoints** — `llm.php`, `tts.php`, and by injection
   STT, voice cloning, avatar generation/clothing/hair. Multipart form
   posts, streaming or binary responses.
3. **Axon WebSocket** — `wss://yvonta.net:8079/`, subprotocol
   `persona-protocol`, binary buspackage frames. This is Axon, not the
   PHP API, but EgoLink already speaks to it.

**EXISTS — base URLs found hardcoded in the client:**

| Purpose | URL | File |
|---|---|---|
| LLM streaming | `https://yvonta.net/appapi/v2/llm.php` | `EgoLinkLLMStreaming.cs` |
| TTS | `https://yvonta.com/appapi/v2/tts.php` | `EgoLinkTTS.cs` |
| Axon socket | `wss://yvonta.net:8079/` | `EgoLinkSocketSteam.cs` |

Note the inconsistency: `yvonta.net` vs `yvonta.com`. **INFERRED:** both
resolve to the same backend; one of them is legacy. **MISSING:** the
JSON-RPC endpoint URL, STT URL, voice-clone URL and the three avatar
URLs are constructor/Initialize parameters — the Unity app supplies them,
so the repo does not reveal them. Likely shape by analogy:
`https://yvonta.net/appapi/v2/<something>.php`. **[DECISION]** Dirk:
confirm the canonical host and the injected URLs.

## 2. Auth: Api-Token, sessionid, creatureid

There are **three different credentials**, used on different
surfaces — do not conflate them:

### 2.1 `Api-Token` header — the API key

**EXISTS:** every JSON-RPC call, LLM, TTS, STT and voice-clone request
carries header `Api-Token: <token>`. The token is handed to each client
class via constructor/`Initialize(apiToken)`; where the app gets it is
not in this repo. **INFERRED:** this is the application/developer key —
it identifies the app or developer account, not the end user. It is the
"api key" in Dirk's description.

### 2.2 `sessionid` — the user key

**EXISTS:** `login` and `register` return `data.sessionid`. The client
stores it (`EgoLinkSession.StoredCookie`) and sends it as a **`Cookie`
header** (raw session id value, no `name=value` pair visible in client
code) on avatar generation, clothing fit, hair fit, and in a commented-
out older STT variant. **INFERRED:** server-side PHP session; the
sessionid is the per-user credential — Dirk's "user key".

**MISSING / UNKNOWN:**
- Does the JSON-RPC endpoint also need the session cookie after login?
  The client does **not** send it there — `balance`, `logout`,
  `isloggedin`, `presona`, storage calls send only `Api-Token`. Either
  the server ties the session to the Api-Token, or those methods are
  not actually user-scoped yet, or the cookie is set by UnityWebRequest
  automatically from a `Set-Cookie` response. **[DECISION]** Dirk:
  how does the server know *which user* calls `balance`/`presona`?
- Token issuance/rotation, expiry of sessionid, password hashing —
  server-side, invisible.
- No `Authorization: Bearer` anywhere; do not design for it.

### 2.3 `creatureid` — user token within the Api-Token holder's app

**CONFIRMED by Dirk (2026-12-12):** `creatureid` is **not** the
session id. It is a token identifying the user *within the
Api-Token holder's app* — the developer's own user numbering,
scoped by the `apikey` it arrives with. It travels in the Axon
socket hello (`BUSPACKAGEHELLO`: `apikey[128] + creatureid[128]`,
buspackage type 5, as prepared in Aura; `axon-design.md` §5.1,
§10). The hello struct does not grow a `sessionid` field.

Consequences for this API:

- Axon forwards `apikey + creatureid` here to **resolve
  user/clone/session context** (which user, which clone/persona,
  which world). **MISSING:** no proven method takes `creatureid`
  today — `presona` takes a persona name. A creature-resolve
  method (or `presona` extended) is API finishing work; Axon's
  mock gateway implements the shape meanwhile.
- `creatureid` only has meaning together with its `apikey`: the
  same creatureid under two Api-Tokens is two different users.
  Resolution must always scope by token holder first.
- `creatureid` authorizes presence and, via Axon sessions,
  spending the holder's credits (§8), so it is a credential,
  not just an identifier. Its security design is §2.4 —
  unguessable, hashed, scoped, revocable, never logged. That
  design must be in **before outside developers** build on the
  API: once creatureids are issued to real apps, they cannot
  be taken back.
- `sessionid` (§2.2) remains the app/API login credential. The
  two never substitute for each other: Axon never sees
  `sessionid`, app calls never need `creatureid`.

### 2.4 `creatureid` security (designed 2026-12-12)

`creatureid` is a bearer token: whoever presents
`apikey + creatureid` in the Axon hello *is* that user inside
that app, and can spend the Api-Token holder's credits. Treat
it with the same care as a password. The recipe — random,
hashed, scoped, revocable, unlogged, rate-limited:

- **Unguessable, API-generated.** At least **128 bits of
  randomness**, generated by the Yvonta API when the creature
  is created. Never chosen by the developer, never derived
  from a user id, email address or counter. Sequential or
  predictable creatureids let anyone holding an Api-Token walk
  through another app's users.
- **Hashed at rest, shown once.** The API stores only a
  **SHA-256 hash** of the creatureid, like a password. The
  real value is shown once at creation; the developer's app
  stores it on the user's device. A leaked database then
  contains hashes that cannot be used to connect as those
  users.
- **Scoped strictly to the issuing Api-Token.** A creatureid
  is valid only together with the Api-Token it was issued
  under. Axon forwards the pair; the API checks the pair; a
  creatureid from app A means nothing in app B (§2.3).
- **Revocable and rotatable.** Lost device or leaked token:
  developer or user revokes that creatureid and receives a
  new one **without losing the clone** — the creature/clone
  record is separate from the token that reaches it. Keep an
  expiry and/or last-used timestamp so forgotten creatures do
  not stay valid forever. **[DECISION]** expiry length and
  who may revoke (developer, user, both).
- **Never logged, anywhere.** Not in Axon, EgoLink, Aura or
  PHP logs — log an internal numeric id instead. Same for the
  Api-Token. EgoLink currently logs session data client-side
  (§2.5); that must be off in release builds. Finishing step:
  **grep the whole codebase for credential logging** (Axon,
  EgoLink, Aura, PHP gateway) and remove every hit.
- **Transit and guessing protection.** TLS everywhere — the
  socket is already `wss://`, API calls https. **Rate
  limiting and lockout on failed hello attempts**, per
  connection and per Api-Token, so brute force is slow and
  visible. Compare hashes **in constant time** server-side.
- **Optional exchange (recommended).** The client sends
  `apikey + creatureid` once, in the hello; Axon forwards
  them; the API returns a **short-lived session token for
  that connection only**. After that the long-lived creatureid
  never travels again during the session, and a stolen session
  token dies with the connection. **[DECISION]** adopt the
  exchange in v1 or add it when the creature-resolve method
  (§2.3) is built — building resolve *as* the exchange is the
  cleanest moment.

**Gate:** this section is a precondition for opening the API
to outside developers (§8 credits, §9 step 5). Retrofitting
creatureid security after apps ship means invalidating every
issued creatureid.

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
| `presona` | `name, invars{location,clothing,datetime,conversationpartner}` | `{code,message,data:{owner,name,role,voice}}` | Presona |
| `getcats` | `name` | `{code,message,data:DataItem}` | RemoteStorage |
| `putcat` | `name` | same | RemoteStorage |
| `putdata` | `name, catname, subtype, data, length` | same | RemoteStorage |
| `getdata` | `name, catname` | same | RemoteStorage |

Observations:

- **`presona` is misspelled in the protocol itself** (method name, file
  name `EgoLinkPresona.cs`, class `EgoLinkPersona` spelled right). Like
  `apperence` in Aura: consistent, therefore load-bearing. Renaming
  requires a server+client coordinated change; design keeps `presona`
  until then.
- `presona(name, invars)` is the clone lookup: given a persona name and
  context variables (location, clothing, datetime, conversation
  partner), it returns `owner, name, role, voice`. **INFERRED:** `role`
  is the system-prompt/persona text (or a role name), `voice` the TTS
  voice id. The `invars` are prompt-template variables — the server
  probably renders the persona prompt with them. Note the client
  computes `datetime` locally and sends it as a long date string.
- `balance` (long) + `userstats` (`usersplaying`) prove metering and a
  game/world notion already exist server-side. **INFERRED:** balance is
  credits for LLM/TTS/avatar generation.
- No clone CRUD, no world methods, no memory methods in the client.
  **MISSING:** how a persona is created/edited, how memories are
  stored/recalled, world definitions. Either other clients do that,
  or it is part of "almost finished".

### 3.2 Remote storage: categories + data items (EXISTS)

A generic per-user key/value store with categories:

- `CategoryItem {id, name, parrent_id, weight}` — note `parrent_id`
  spelling; categories form a tree, ordered by `weight`.
- `DataItem {id, name, cat_id, weight, user_id, group_id, permission,
  created, changed, expire, type, subtype, value}` — `value` is a
  string; binary (GLB) travels **Base64-encoded** in `putdata.data`
  with `length` = original byte count.
- Proven usage: category `avatar`, items `body` / `clothing` / `hair`,
  subtype `glb`. The avatar GLBs the client generates are stored back
  into the user's remote storage and reloaded from there
  (`TryLoadFromCache` actually reads remote storage; the local-file
  cache is commented out).
- `group_id` + `permission` + `expire` exist in the schema — sharing
  and expiry are designed server-side, unused by this client.
  **INFERRED:** this store is where clone data, memories and world
  state are meant to live, as named items in categories, until/unless
  dedicated tables/methods replace it.

**Design consequence:** the Yvonta API today is *not* a clone/session
REST API. It is accounts + balance + persona lookup + generic storage +
AI form endpoints. Axon integration (§7) must build on that reality.

## 4. AI form endpoints (EXISTS)

All POST multipart/form, `Api-Token` header unless noted.

### 4.1 LLM — `POST /appapi/v2/llm.php` (streaming)

Request JSON body (not form): OpenAI/Ollama-chat-shaped, plus Yvonta
extensions:

```json
{"personaName":"...","personaVars":{"k":"v"},"model":"gemma2:2b",
 "stream":true,"messages":[{"role":"system|user|assistant","content":"..."}]}
```

- Response: streamed chunks; client regex-extracts `"content":"..."` or
  `"response":"..."` (Ollama chat and generate shapes both accepted),
  splits into sentences, keeps history client-side.
- **INFERRED:** server proxies to Ollama (default model `gemma2:2b`),
  and `personaName`/`personaVars` let the server inject the persona
  prompt server-side — the same `invars` idea as `presona`. So persona
  prompt assembly can happen on the server; the client may also send
  its own system prompt.
- **MISSING:** whether Grok is behind this endpoint too (model name
  switch?), error shape mid-stream, token metering against `balance`.

### 4.2 TTS — `POST /appapi/v2/tts.php`

Form: `text, format=mp3, language_id, voice` (default voice `Kees`).
Response: MP3 audio bytes. Client strips `.` and `?` from text before
sending (workaround for synthesis artifacts). **CONFIRMED by Dirk:**
proxies Chatterbox (Cortex) with ElevenLabs as load-based backup
(§5.1); `voice` is the same identifier `presona` returns, and the
gateway maps it to whichever provider actually synthesizes (§5.2).

### 4.3 STT — injected URL (Whisper-shaped)

Form: `file` (WAV), `model`, `response_format=json`, optional
`language`. Response JSON `{text}` or `{transcription}`, or
`{error:{message}}` — OpenAI Whisper API shape. Timeout 280 s.
Older commented variant used the session cookie instead of Api-Token,
suggesting auth migrated cookie → token at some point.

### 4.4 Voice cloning — injected URL

Form: `sample` (audio file), `name`, `language`. Response: JSON string
(shape not parsed by client). **INFERRED:** creates a named voice usable
as `voice` in TTS/`presona`, stored against the account.

### 4.5 Avatar (Womb) — injected URLs, session cookie auth

- Generate: form `gender, age, weight, file` (face.jpg) → GLB bytes +
  **`X-Avatar-Id` response header**. This is exactly the Womb API shape
  built in December (macros + photo → GLB + id header), so EgoLink
  already targets Womb or a PHP proxy in front of it.
- Clothing: form `avatar_id, clothes_name` → GLB. Hair: form
  `avatar_id, hair_name` → GLB. (Womb's own API is GET wearables;
  EgoLink's POST form shape suggests a PHP proxy translating, or an
  older Womb interface. **[DECISION]** align on one shape.)
- Auth here is the **session cookie**, not Api-Token — avatar work is
  user-scoped, AI calls are app-scoped. That split is real and the
  design must respect it.
- Results are stored via `putdata` into remote storage (`avatar/body`
  etc.), so the API — not Womb — is the durable home of the body.

### 4.6 Axon socket (EXISTS, client side)

`wss://yvonta.net:8079/`, subprotocol `persona-protocol`, buspackage
frames: 16-byte header (`fixed=0xDEADBEEF, version, type, serial,
payloadlen`), max payload 4096, padded to fixed 4112 bytes. Types seen:
text, PCM16, end-of-stream. Client sends mic PCM + chat text, receives
PCM + chat text, estimates mouth vowel locally from RMS/peak, auto-
reconnects after 2 s. **No auth in the socket client** — no token, no
creatureid, no hello payload. That is the gap Axon integration must
close (§7): hello type 5 with `apikey + creatureid` (§2.3), bye
type 6 empty payload, movement type 4 (`axon-design.md` §7.2,
§10). **Audio format decided (Dirk): PCM 16000 everywhere** — PCM
s16le mono 16 kHz into STT and out of TTS. This API does not
support PCM 16000 yet (TTS returns MP3 to EgoLink today);
implementing it in `tts.php`/STT is API finishing work, and Axon
grows no MP3 decoder or resampler to work around it.

## 5. Cortex: the self-hosted AI stack (EXISTS, brief)

Cortex is a FastAPI service (Docker, GPU) bundling Chatterbox TTS,
Whisper STT and Ollama LLM — Dirk's own stack, already built:

- Auth: API key header (`APIKeyHeader`, `verify_api_key` dependency on
  the whole app). **MISSING:** exact header name — check `cortex.py`
  line ~55 before integrating; do not assume `Api-Token`.
- `POST /api/v1/tts/stream` and `/api/v1/tts/stream/upload` — streaming
  TTS.
- `POST /api/generate`, `/api/chat`, `/v1/chat/completions` — Ollama
  proxy, streaming. Note the OpenAI-compatible `/v1/chat/completions`.
- `POST /transcribe`, `/v1/audio/transcriptions` — Whisper,
  OpenAI-shaped.
- Runs on port 80 in container; generates its own API secret
  (`generate_api_secret`, public-IP lookup via `ip.php` — **INFERRED:**
  self-registration with the Yvonta API so the PHP backend can find
  and call the Cortex box).

**CONFIRMED by Dirk (2026-12-12):** the PHP `llm.php`/`tts.php`/STT
endpoints are a **proxy/gateway**: Cortex (Whisper/Chatterbox/Ollama) is
the primary backend, **Grok and ElevenLabs are backup depending on
server load**. The gateway adds Api-Token auth, balance metering and
clone-data injection (§5.2), then proxies. Axon calls the same gateway,
never providers directly (§7) — so Axon needs no provider keys and no
routing logic of its own.

### 5.1 Load-based routing policy (proposed)

Per stage (STT / LLM / TTS independently — a busy GPU can spill TTS to
ElevenLabs while LLM stays on Ollama):

| Stage | Primary (own) | Backup (cloud) | Spill signal |
|---|---|---|---|
| STT | Whisper (Cortex) | Grok STT | queue wait / realtime factor |
| LLM | Ollama (Cortex) | Grok LLM | tokens/sec, queue depth, context size |
| TTS | Chatterbox (Cortex) | ElevenLabs | synthesis latency vs audio length |

- **Signals:** Cortex health endpoint (GPU util, queue depth, active
  requests, p95 latency per stage) polled by the gateway every few
  seconds, plus per-request timeout: if Cortex does not start answering
  within a budget, retry on backup instead of queueing the user.
  **[DECISION]** thresholds per stage — start conservative (spill early,
  latency is the product) and tune from logs.
- **Cost vs latency:** Cortex is fixed cost (own hardware), cloud is
  per-use. Routing therefore prefers Cortex until predicted wait exceeds
  a latency budget (§5.3: under ~1 s end-to-end, spill when Cortex
  queueing would break it); credits (§8) are charged the same to the developer
  regardless of route, Yvonta absorbs/absorbs-not the difference —
  **[DECISION]** whether cloud-routed requests cost more credits.
- **Stickiness:** within one conversation/session keep the same provider
  per stage where possible (voice consistency for TTS above all: a clone
  must not change voice mid-sentence; switch only between turns).
- **Failure = spill:** Cortex down, model missing, or 5xx → backup
  immediately; backup down → queue/error with honest client message.
  Circuit breaker so a dead Cortex is not retried every request.
- **Invisible outside:** same request/response shape, same streaming,
  same errors. Client and Axon see nothing; only gateway logs/metrics
  record route, latency and cost per request (needed for §8 metering
  and for tuning thresholds).
- **Privacy interaction:** spilling sends clone data to Grok/ElevenLabs
  (§5.2) — routing must respect a per-clone/per-developer
  "own-hardware only" flag, even if that means queueing.

### 5.2 Clone data added to the API request (CONFIRMED + design)

Dirk: "the clone data is added to the api request." The gateway, not the
client, enriches provider requests with clone context:

```
client/Axon -> llm.php {personaName, personaVars, messages}
gateway:  lookup clone (presona data + storage) by name+owner
          render system prompt: personality/role + invars
            (location, clothing, datetime, conversationpartner)
          + selected memories / relationship notes
          -> Cortex Ollama  OR  Grok        (routing §5.1)
client/Axon -> tts.php {text, voice}
gateway:  map voice -> Chatterbox voice file / ElevenLabs voice id
          -> Cortex Chatterbox  OR  ElevenLabs
```

- **Where clone data lives:** persona record behind `presona`
  (`owner, name, role, voice`) plus remote-storage items (§3.2) for
  avatar/memory. The gateway is the only component that assembles the
  full prompt; clients send `personaName` + `personaVars`/`invars` and
  conversation messages only. That keeps personality/memory server-side
  (not extractable from a shipped Unity build) and identical across
  EgoLink, Aura/Axon and future clients.
- **Memory selection** (proposed): gateway picks memories relevant to
  partner/location/topic within a token budget; client never uploads
  the whole memory store. Write-back via transcript/`putdata` (§7),
  extraction server-side.
- **Privacy/consent:** when routing spills to Grok/ElevenLabs, the
  assembled prompt — personality, memories, conversation — leaves
  Yvonta hardware. Design requirements: per-clone cloud-routing consent
  (default **[DECISION]**: opt-in or opt-out), developer-visible setting
  in EgoLink/dashboard, "own-hardware only" clones never spill (§5.1),
  and no clone data in gateway logs beyond ids/counts.
- **Voice identity:** one clone = one `voice` id in the API; gateway
  holds both mappings (Chatterbox sample file, ElevenLabs voice id) so
  backup routing does not change who the clone sounds like more than
  unavoidable; voice cloning (§4.4) should create both when consent
  allows.

### 5.3 Latency: the gateway's share (designed 2026-12-12)

Voice conversation dies above roughly a second of delay:
**target under ~1 s** from the user stopping speaking to the
clone starting to answer; over ~2 s feels broken. The full
budget and the Axon-side measures live in `axon-design.md`
§7.4; the gateway owns these parts:

- **Instrument first.** Timestamp every boundary and log the
  milliseconds per stage (request received, provider request
  sent, first token, first audio chunk, response complete),
  per route (Cortex vs cloud). Measure before optimizing —
  fix the biggest number, not the guessed one. Expected big
  spenders: LLM time-to-first-token and TTS synthesis;
  network hops are small if co-located (below).
- **Stream everything, never wait for complete results.**
  STT partial transcripts while the user still talks (when
  Whisper/Cortex supports them), LLM token streaming
  (`llm.php` already streams, §4.1), and **sentence-by-sentence
  TTS pipelining**: TTS starts on the first complete sentence
  while the LLM is still generating the rest. The clone
  starts speaking while it is still thinking; this is the
  single biggest perceived-latency win. The gateway must not
  buffer a stream into a complete response anywhere.
- **Warm connections.** Persistent keep-alive connections
  Axon → gateway → Cortex; no new TLS handshake per request.
  A handshake costs 100–300 ms — up to a third of the budget
  spent on nothing.
- **Co-locate.** Axon, the PHP gateway and Cortex in the same
  datacenter or region. A server on another continent adds
  80–150 ms per round trip, and the pipeline has several.
  Cloud backup (Grok/ElevenLabs) region choice counts too.
- **Latency-aware routing.** Load-based spill (§5.1) also
  considers predicted latency: if Cortex is queued and the
  cloud would answer faster, spill — with session stickiness
  so the voice never changes mid-conversation (§5.1).
- **Order of work:** instrument → sentence pipelining → warm
  connections / co-location. Latency numbers per stage belong
  in the same gateway logs as route and cost (§5.1), so
  routing thresholds and credit pricing tune from real data.

## 6. Documentation vault (brief)

`Yvonta/documentation` is an Obsidian vault: a conceptual vision /
system architecture document (persona cloning, Womb, "Brains" memory
RAG, streaming audio, metering, a proposed PostgreSQL model with
`persona_profiles`, 16-week roadmap) and an Axon design document.
It describes intent, not the live PHP API — no `appapi`, `Api-Token` or
method names. Treat it as vision input, not API truth. Where it
conflicts with EgoLink, EgoLink wins.

## 7. How Axon integrates with the REAL API

Corrections to the guessed contract in `axon-design.md` §5:

1. **No `POST /axon/session-start` exists.** Nothing like it is in the
   client. Session context must be assembled from what exists:
   `presona(name, invars)` for the clone, remote storage
   (`getdata`) for avatar/memory items, `balance` for quota.
2. **Socket credentials are `apikey + creatureid`** (Dirk,
   2026-12-12 evening): hello `BUSPACKAGEHELLO` exactly as Aura
   prepared it, no `sessionid` field added. `creatureid` is a
   user token within the Api-Token holder's app, **not** a session
   id (§2.3). Axon forwards the pair here to resolve
   user/clone/session context; `apikey` forwards as the
   `Api-Token` header on gateway calls. `sessionid` stays on the
   app/API surface only.
3. **Axon socket currently has no auth at all** in EgoLink, and
   Aura's prepared hello is never sent (ordering bug, empty
   credentials). Hello type 5 + bye type 6 (empty payload) +
   movement type 4 are the protocol work; EgoLink + Aura + Axon
   move together (`axon-design.md` §10, §15 step 1).
4. **Persona prompt assembly may already be server-side**
   (`personaName`/`personaVars` in `llm.php`, `invars` in `presona`).
   Axon may not need the raw system prompt; it can pass persona name +
   vars and let the API/Cortex gateway build the prompt. **[DECISION]**
5. **Provider keys are not handed to Axon.** The gateway model means
   Grok/ElevenLabs/Cortex keys stay behind the PHP API; Axon calls
   `llm.php`/`tts.php`/STT with the user's Api-Token, and metering
   against `balance` happens server-side. Simpler and safer than the
   earlier per-session key handout — that part of the guess is dropped.
6. **Transcripts/memory write-back** has no dedicated method; the
   available mechanism is `putdata` into a category (e.g.
   `memory/<clone>`), Base64 or plain text, with `permission`/`expire`
   available. Dedicated memory methods are a finishing task (§9).
7. **Avatar bodies** come from remote storage (`getdata body/avatar`)
   or Womb via the avatar endpoints — Axon itself probably never
   needs the GLB; clients (Aura/EgoLink) load it. Axon needs clone
   identity, voice, role/prompt path and world assignment only.
8. **Worlds** do not exist in the API yet (`usersplaying` is the only
   hint), and there is **no map API yet** (Dirk adds the map
   later). World definitions/rules remain to be designed — either
   as remote-storage items or new JSON-RPC methods. Live movement
   state, rooms as audio-isolation boundaries and distance-volume
   spatial audio are Axon's runtime work (`axon-design.md` §7.2,
   §7.3); this API owns the definitions they enforce.

Proposed Axon connection flow, on real API pieces:

```
client -> Axon hello type 5 {apikey[128], creatureid[128]}
Axon   -> API resolve creature (apikey+creatureid) [MISSING method, §2.3]
Axon   -> API presona(personaName, invars)        [Api-Token = apikey]
Axon   -> API balance                             [Api-Token]
Axon   -> API getdata(memory/world items)         [as needed]
Axon runs session: STT/LLM/TTS via appapi gateway [Api-Token, PCM 16000]
client -> Axon bye type 6 (empty payload)
Axon   -> API putdata(transcript/memory)          [batched + at bye]
```

Open point inside this flow: the creature-resolve method does not
exist yet (§2.3) — API finishing work; Axon's mock gateway
implements its shape while Cortex is offline. No `sessionid`
crosses the socket at any point.

## 8. Credits: developers buying usage (MISSING — the piece to build)

Dirk: "The thing that is missing is buying credits for usage for
developers that wanting to build an app for Unity/Yvonta API." The
metering half exists (`balance` returns a `long`, §3.1); the buying
half does not. Design:

### 8.1 Accounts and tokens

- **Developer account** = registered user (§3.1 `register`/`login`)
  with a developer flag/role; the same account can also be an end user.
- **Api-Token issuance:** dashboard (web page behind login) creates /
  lists / revokes Api-Tokens per app; token shown once, stored hashed
  server-side, scoped to the developer account. Every gateway request
  with that token debits that developer's balance. **[DECISION]**
  token per app vs per developer (recommend per app: revoke one app
  without killing others; usage split per app).
- End-user `sessionid` stays as is for user-scoped calls (avatar,
  storage); AI usage always debits the token owner's balance, whoever
  the end user is. That is the Unity-developer model: developer pays,
  players play.

### 8.2 Buying credits

- **Payment provider [DECISION]:** recommend **Mollie** (Dutch, iDEAL
  + cards + SEPA, easy PHP integration, EU VAT handling tools) or
  **Stripe** (best developer tooling, Stripe Tax for EU VAT). Either
  way: hosted checkout, webhook confirms payment, gateway credits the
  balance only on verified webhook — never on client say-so.
- **Credit packs:** fixed bundles (e.g. €10 / €25 / €100) plus optional
  auto-top-up at low balance **[DECISION]**. Credits are prepaid
  usage, not a subscription; expiry **[DECISION]** (recommend none or
  ≥12 months, stated upfront).
- **Invoicing/VAT:** EU B2C/B2B rules — invoice per purchase with VAT
  number support for developers, reverse-charge for EU businesses;
  let Mollie/Stripe generate invoices, store invoice id with the
  purchase. Bookkeeping export (CSV) for Dirk.
- **Sandbox:** new developer accounts get free test credits
  **[DECISION: amount]**, rate-limited, maybe watermarked/limited
  voices; test tokens separate from live tokens.

### 8.3 Metering and debiting

Charge per request type, same price regardless of Cortex/cloud route
unless Dirk decides otherwise (§5.1):

| Usage | Unit | Credits (placeholder — Dirk fills) |
|---|---|---|
| STT | per audio minute (rounded up to 6 s?) | ___ |
| LLM | per 1k tokens in+out (model-dependent?) | ___ |
| TTS | per 1k characters | ___ |
| Voice cloning | per created voice | ___ |
| Avatar generate | per generation | ___ |
| Clothing/hair fit | per fit (or free) | ___ |
| Storage | per MB-month (or free under quota) | ___ |

**[DECISION]** credit unit: 1 credit = €0.01 is readable; or abstract
credits with pack pricing. Pricing must cover cloud-backup cost at
worst-case routing, not just Cortex cost.

- **Reserve → settle:** before a request, check balance ≥ estimated
  cost (reserve for streaming LLM/TTS); settle actual usage after;
  refund/release on provider failure — a failed request never debits.
- **Ledger:** append-only transactions table (purchase, debit, refund,
  grant) with request id, token, stage, route (Cortex/cloud), units,
  credits. `balance` = sum of ledger (cached). This is also the
  developer's usage history and Dirk's cost insight per provider.
- **Low balance:** warning thresholds (dashboard + optional email /
  webhook), then hard stop with a clear error code the Unity SDK can
  surface ("insufficient credits", distinct from auth errors);
  in-flight session finishes its current turn, no mid-sentence cutoff.
- **Abuse/rate limits:** per-token requests/minute and concurrency
  caps by tier; balance check is the cost brake, rate limit is the
  load brake (protects Cortex from one developer spilling everyone
  to paid cloud).

### 8.4 Developer surface

- Dashboard: balance, buy credits, tokens (create/revoke), usage
  graphs per app/stage/day, invoices, low-balance alerts.
- API: `balance` exists; add JSON-RPC or REST for usage history and
  token management only if dashboard needs it — dashboard-first is
  enough to launch.
- **EgoLink (Unity SDK) integration:** surface balance + low-credit
  error in SDK callbacks; sample scene shows token setup; docs page:
  get token → buy credits → set token in EgoLink → ship. Never ship
  Dirk's own token in samples.
- Axon sessions debit through the same gateway path (§7): realtime
  voice is metered STT+LLM+TTS like any other request; no free lane.

---

## 9. What remains to finish the API (proposed order)

1. **Confirm/document the real surface**: canonical host
   (`.net` vs `.com`), injected endpoint URLs, session scoping of
   JSON-RPC methods, Cortex header name. Half a day of Dirk answers
   removes most UNKNOWNs in this document.
2. **Secrets out of code**: config via environment variables, then
   private GitHub repo. Until then server code stays off GitHub.
3. **Clone/persona management**: create/edit/list personas (today only
   `presona` fetch is proven), voice + avatar binding per persona.
4. **Memory methods**: dedicated recall/store instead of raw `putdata`,
   or a documented category convention on top of remote storage.
5. **Credits system (§8) + creatureid security (§2.4)**:
   developer tokens in dashboard, Mollie/Stripe checkout +
   webhook, ledger + reserve/settle debiting in the gateway,
   low-balance errors in EgoLink; creatureid issuance/resolve
   built to §2.4 (128-bit random, hashed, scoped, revocable,
   unlogged, rate-limited, optional session-token exchange),
   including the codebase-wide grep for credential logging.
   Credits are the named missing piece; together with
   creatureid security they are the gate to outside
   developers — neither can be retrofitted after apps ship.
6. **Routing policy (§5.1) + latency (§5.3)**: Cortex health
   signals, spill thresholds (load- and latency-aware),
   circuit breaker, per-clone cloud consent flag; boundary
   timestamp instrumentation first, then sentence-by-sentence
   TTS pipelining, warm keep-alive connections and
   co-location of gateway/Cortex/Axon.
7. **Axon-facing pieces**: hello auth contract, transcript write-back,
   balance check/debit semantics for realtime sessions, world
   definition storage.
8. **Consistency pass**: one auth story (token vs cookie per endpoint
   family, documented), error shapes (`code/message/data` everywhere),
   `presona`/`parrent_id` spelling kept or migrated with aliases,
   remove client-side secret logging in release builds.
9. **Versioning**: `appapi/v2` exists; decide what v3 changes and keep
   v2 working for shipped clients.

## 10. Security notes

- Server code contains passwords and stays off GitHub until secrets
  are environment variables; then a **private** repo. The zip-for-review
  route must exclude `.env`, dumps, logs, uploads and `.git` history.
- Api-Token in a shipped Unity client is extractable; treat it as
  app identification + rate-limit key, not as a user secret. The
  sessionid is the real user credential — expiry, rotation on login,
  and invalidation on logout matter.
- Balance/metering is the abuse brake for LLM/TTS/avatar costs; Axon
  sessions must check/debit it or realtime voice is free to abuse.
- `creatureid` is a bearer credential (§2.4): 128-bit random,
  SHA-256 hash at rest, scoped to its Api-Token, revocable/
  rotatable, expiry/last-used, never logged anywhere,
  rate-limited hello with lockout, constant-time compare,
  optional short-lived session-token exchange. Must be in
  before outside developers; grep all codebases for
  credential logging as a finishing step.
- Clone data (face GLB, voice, persona, memories in remote storage)
  is the most personal data in the system: `permission`/`group_id`
  defaults must be private, and `getdata` must enforce ownership
  server-side regardless of Api-Token.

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
- Consistent misspellings are protocol: `presona`, `parrent_id`,
  `EgoLinkSocketSteam` (Stream). Preserve exactly; rename only with a
  coordinated migration.
- Mixed indentation in places (tabs/spaces, one unindented method in
  STT) — match the file you are in, don't reformat untouched files.

## 12. Open questions for Dirk

1. Canonical host: `yvonta.net` or `yvonta.com`? Injected URLs for
   JSON-RPC, STT, voice clone, avatar endpoints?
2. How does the server know the user on JSON-RPC calls after login —
   cookie set automatically, Api-Token bound to session, or not yet?
3. `presona` result: is `role` the full system prompt or a role name?
   Is prompt assembly server-side via `invars`/`personaVars`?
4. Where are personas created/edited today — admin page, database by
   hand, another client?
5. Credits (§8): payment provider Mollie or Stripe? Credit unit and
   price table? Free test credits amount? Cloud-routed requests same
   price or more? Credit expiry?
6. Routing (§5.1) + latency (§5.3): spill thresholds per
   stage; cloud-routing consent default opt-in or opt-out per
   clone? Latency budget per stage under the ~1 s end-to-end
   target, once instrumentation gives real numbers?
7. Cortex: API key header name (gateway-to-Cortex credential).
8. Avatar endpoints: PHP proxy in front of Womb, or Womb directly?
   POST form shape vs Womb GET wearables — align which way?
9. Worlds: stored as remote-storage items, new tables/methods, or
   Axon-side config for now?
10. Memory: category convention on `putdata`, or dedicated methods?
11. Sessionid lifetime and logout invalidation; Api-Token per app or
    per developer/user?
12. Creature resolve (§2.3, §2.4): new method or `presona`
    extended? What exactly does resolve return (user,
    clone/persona, world, invars)? Creatureid security itself
    is designed (§2.4: unguessable, hashed, scoped, revocable,
    unlogged, rate-limited) — remaining choices: expiry
    length, who may revoke, and adopt the short-lived
    session-token exchange in v1 or later?
13. PCM 16000 in `tts.php`/STT: format parameter value and
    streaming chunking, so Axon and the mock agree (§4.6)?
