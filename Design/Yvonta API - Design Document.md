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

## 2. Auth: Api-Token + sessionid (the "api key + user key")

This is the biggest correction to the earlier Axon design guess. There
are **two different credentials**, used on different calls:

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

### 2.3 Security notes (see also §9)

- The client logs the session cookie and raw responses with
  `Debug.Log` (`[Avatar] Sending Cookie: ...`, `Raw Response: ...`).
  Fine for development, must be off in release builds.
- Passwords travel inside JSON-RPC params over HTTPS — acceptable,
  provided TLS is enforced server-side (client URLs are https/wss).
- Keys never in GitHub: server stays off GitHub until secrets move to
  environment variables and the repo can be private (§9).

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
sending (workaround for synthesis artifacts). **INFERRED:** proxies
Chatterbox (Cortex) or ElevenLabs depending on voice; `voice` is the
same identifier `presona` returns.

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
sessionid, no hello payload. That is the gap Axon integration must
close (§7).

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

**Design consequence:** the PHP `llm.php`/`tts.php`/STT endpoints are
almost certainly a **gateway** in front of Cortex (and possibly
Grok/ElevenLabs): they add Api-Token auth, balance metering and persona
injection, then proxy. Axon should call the same gateway or Cortex
directly — **[DECISION]** in §7.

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
2. **Credentials are `Api-Token` + `sessionid` cookie**, not a generic
   "api key + user key" pair invented by Axon. The client connecting
   to Axon should deliver both; Axon forwards them: Api-Token as
   header, sessionid as Cookie, exactly as EgoLink does.
3. **Axon socket currently has no auth at all** in EgoLink. Adding the
   hello with token+sessionid+persona name is new protocol work
   (buspackage text/JSON hello), and EgoLink + Aura both need it.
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
   available. Dedicated memory methods are a finishing task (§8).
7. **Avatar bodies** come from remote storage (`getdata body/avatar`)
   or Womb via the avatar endpoints — Axon itself probably never
   needs the GLB; clients (Aura/EgoLink) load it. Axon needs clone
   identity, voice, role/prompt path and world assignment only.
8. **Worlds** do not exist in the API yet (`usersplaying` is the only
   hint). World definitions/rules/presence remain to be designed —
   either as remote-storage items or new JSON-RPC methods.

Proposed Axon connection flow, on real API pieces:

```
client -> Axon hello {apiToken, sessionid, personaName, invars, world?}
Axon   -> API presona(personaName, invars)        [Api-Token]
Axon   -> API isloggedin / balance                [Api-Token + session?]
Axon   -> API getdata(memory items)               [as needed]
Axon runs session: STT/LLM/TTS via appapi gateway [Api-Token]
Axon   -> API putdata(transcript/memory)          [session end / batched]
```

Open point inside this flow: which calls need the session cookie for
the server to know the user (§2.2). Until Dirk confirms, Axon forwards
both credentials on every API call.

## 8. What remains to finish the API (proposed order)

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
5. **Axon-facing pieces**: hello auth contract, transcript write-back,
   balance check/debit semantics for realtime sessions, world
   definition storage.
6. **Consistency pass**: one auth story (token vs cookie per endpoint
   family, documented), error shapes (`code/message/data` everywhere),
   `presona`/`parrent_id` spelling kept or migrated with aliases,
   remove client-side secret logging in release builds.
7. **Versioning**: `appapi/v2` exists; decide what v3 changes and keep
   v2 working for shipped clients.

## 9. Security notes

- Server code contains passwords and stays off GitHub until secrets
  are environment variables; then a **private** repo. The zip-for-review
  route must exclude `.env`, dumps, logs, uploads and `.git` history.
- Api-Token in a shipped Unity client is extractable; treat it as
  app identification + rate-limit key, not as a user secret. The
  sessionid is the real user credential — expiry, rotation on login,
  and invalidation on logout matter.
- Balance/metering is the abuse brake for LLM/TTS/avatar costs; Axon
  sessions must check/debit it or realtime voice is free to abuse.
- Clone data (face GLB, voice, persona, memories in remote storage)
  is the most personal data in the system: `permission`/`group_id`
  defaults must be private, and `getdata` must enforce ownership
  server-side regardless of Api-Token.

## 10. Coding style observations (EgoLink C#)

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

## 11. Open questions for Dirk

1. Canonical host: `yvonta.net` or `yvonta.com`? Injected URLs for
   JSON-RPC, STT, voice clone, avatar endpoints?
2. How does the server know the user on JSON-RPC calls after login —
   cookie set automatically, Api-Token bound to session, or not yet?
3. `presona` result: is `role` the full system prompt or a role name?
   Is prompt assembly server-side via `invars`/`personaVars`?
4. Where are personas created/edited today — admin page, database by
   hand, another client?
5. `balance`: unit, what debits it, does Axon realtime need debiting?
6. Cortex: API key header name; does PHP gateway proxy to Cortex, and
   where do Grok/ElevenLabs plug in — same `llm.php`/`tts.php` by
   model/voice name?
7. Avatar endpoints: PHP proxy in front of Womb, or Womb directly?
   POST form shape vs Womb GET wearables — align which way?
8. Worlds: stored as remote-storage items, new tables/methods, or
   Axon-side config for now?
9. Memory: category convention on `putdata`, or dedicated methods?
10. Sessionid lifetime and logout invalidation; Api-Token per app or
    per developer/user?
