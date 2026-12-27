# EgoLink — User Guide and Login Guide

*For Marlon. Last updated 2026-12-27.*

This document has two parts:

- **Part 1 — Using EgoLink.** What EgoLink is, what you need, and how to talk with a clone.
- **Part 2 — Building the login.** The exact login flow, step by step, with the hard rules.

All names of files, classes and methods in this document come from the real EgoLink code.
Where a step is not yet proven in a live Unity test, this document says so in one line.

---

# Part 1 — Using EgoLink

## 1.1 What EgoLink is

EgoLink is a Unity package (`com.yvonta.egolink`). It is your client route to talk with clones on the Yvonta stack.

The stack has separate parts, each with its own job:

| Part | Job |
|---|---|
| **Yvonta API** | Accounts, logins, sessions, clone records, worlds, credits. No AI. |
| **Axon** | The live voice connection. Presence, movement, and speech in a world. No AI. |
| **Cortex** | The heavy services: speech-to-text (Whisper), text-to-speech, and the language models. |
| **Brains** | The AI of one clone. One Brains process per clone. It joins Axon as a participant, like you. |
| **EgoLink** | Your Unity client. It logs in at the API and connects to Axon for the conversation. |

So the flow of a conversation is simple:

1. You log in at the API.
2. You connect to Axon and say hello.
3. You speak. Axon sends your speech to Cortex for transcription.
4. The clone's Brains reads the text, thinks, and answers in text.
5. Axon turns the answer into voice (only when a human is in hearing range) and sends it back to you.

## 1.2 What you need

1. **The stack running.** Start order: API → Cortex → Axon → the clone's Brains.
   Local ports on Dirk's setup: API `17901`, Cortex `17902`, Axon `17903`.
2. **An application Api-Token.** Every API call needs it. Without a valid Api-Token, the API refuses every call, login included (error `1401`). Dirk gives you this token. It is a secret: never put it in a public place, never commit it to git.
3. **A human user account** (email + password) for yourself. See the hard rules in Part 2 — you speak as a human user, never as a clone.
4. **A userid token for your account**, issued for you (see Part 2, step 3). This is the token Axon knows you by.
5. **A clone to talk with**, with its Brains process running. For the demo, the clone is Gandhi.
6. **Your account must be a member of the clone's world**, and your account's `worldid` must point at that world. Today this is set up for you on the server side (see §2.5).

## 1.3 Installing the package

1. Open your Unity project (the package targets Unity `6000.0`).
2. Add the EgoLink package. The package folder contains `package.json`, `Runtime/` (with `Runtime/Scripts/` and the assembly definition `Com.Yvonta.Egolink.asmdef`) and `Editor/`.
3. The package depends on NativeWebSocket: `com.endel.nativewebsocket` (from `https://github.com/endel/NativeWebSocket.git#upm-2`, declared in `package.json`). Make sure it is installed.
4. The demo scene script `EgoLinkGandhiDemo.cs` is included in `Runtime/Scripts/`. There is also a standalone copy you can drop into `Assets/` — both are the same script.

Note: the package scripts were compiled and protocol-tested outside Unity. The first real import into Unity is still the real test for Unity's own `JsonUtility` and `UnityWebRequest` behaviour.

## 1.4 The main classes

| File / class | What it does |
|---|---|
| `EgoLinkJsonRpcClient.cs` | The transport. Sends JSON-RPC calls to the API. Holds the Api-Token and the session id. |
| `EgoLinkSession.cs` | Login, register, logout, `isloggedin`, balance, user stats. |
| `EgoLinkPersona.cs` | Looks up a clone's persona by name (`GetPersonaAsync`). |
| `EgoLinkClone.cs` | Clone records: `CloneListAsync`, `CloneGetAsync`, `CloneGetByUseridAsync`, `CloneCreateAsync`, `CloneUpdateAsync`, `CloneDeleteAsync`. |
| `EgoLinkSocketStream.cs` | The Axon connection: hello, microphone, audio, chat, presence. |
| `EgoLinkGandhiDemo.cs` | The demo scene script. It wires everything together (see §1.5). |
| `EgoLinkAvatar.cs` | Avatar creation via Womb (not an API call; works as before). |

Good to know — things the new API does **not** have, by design:

- **Remote storage** (`EgoLinkRemoteStorageApiClient`: `getcats` / `putcat` / `putdata` / `getdata`) has no counterpart in the new API. Those calls answer `-32601 "method not found"`. Clone records (`EgoLinkClone`) plus Womb avatar files are the replacement.
- **LLM, TTS and STT endpoints on the API** do not exist. Thinking is Brains work on Cortex; speech conversion is Axon/Cortex work. `EgoLinkLLMStreaming`, `EgoLinkTTS`, `EgoLinkSTT` and `EgoLinkVoiceCloning` keep pointing where they already point.

## 1.5 The demo scene: talk with Gandhi

The demo script is `EgoLinkGandhiDemo`. It logs in as a normal user and voice-talks with Gandhi.

**Set up the scene:**

1. Create an empty GameObject in your scene.
2. Add the `EgoLinkGandhiDemo` component to it. The script adds an `EgoLinkSocketStream` component by itself if there is none.
3. Fill in the Inspector fields:

   | Field | Value |
   |---|---|
   | `endpoint` | The API endpoint, e.g. `http://127.0.0.1:17901/appapi/v2` (local) |
   | `apiToken` | `<API_TOKEN>` — the application Api-Token |
   | `email` | `<YOUR_EMAIL>` — your human user account |
   | `password` | `<YOUR_PASSWORD>` |
   | `personaName` | `Gandhi` |
   | `axonUrl` | The Axon address, e.g. `ws://127.0.0.1:17903` (local) |
   | `userId` | `<YOUR_USERID_TOKEN>` — the userid token issued for your account (Part 2, step 3) |

4. Optional: connect the scene fields — `statusText` and `subtitleText` (TextMeshPro labels), and `connectButton`, `disconnectButton`, `talkButton` (UI buttons).

**Run it:**

1. Make sure the stack is running and Gandhi's Brains is running.
2. Press Play.
3. Click **Connect**. The demo now does, in order:
   - API login with `EgoLinkSession.LoginAsync`. If the login fails, everything stops and the status line shows the API's code and message.
   - Persona lookup with `EgoLinkPersona.GetPersonaAsync`. A wrong name or a wrong Api-Token surfaces here, before any voice work.
   - Axon connect with `EgoLinkSocketStream.Connect()`. The socket sends the hello first (see Part 2, step 4). Axon answers with WELCOME, and the status line shows your participant number and world.
4. **Hold** the talk button (or hold **Space**) and speak. Release to stop. Releasing sends the end-of-stream package, so Axon finishes your sentence and the clone can answer.
5. The clone's answer arrives as voice through the socket's audio path, and as text in the subtitle label.
6. Click **Disconnect** to leave. The demo sends BYE to Axon and logs out at the API.

Honest status: the hello/WELCOME/chat flow was proven byte-for-byte against the real Axon binary, but microphone capture, audio playback and the live speech path (Axon + Cortex) inside real Unity are not yet proven — that is your first live test.

Small warning from the demo code itself: do not click Connect twice. A second connect while the first session is still in Axon gives you error `409` (see §2.6). The demo guards against this; keep that guard if you copy the pattern.

## 1.6 The conversation flow in short

1. Hold push-to-talk → `EgoLinkSocketStream.StartMicrophone()`.
2. Your microphone audio goes to Axon as PCM packages.
3. Release → `EgoLinkSocketStream.StopMicrophone()` sends the end-of-stream package.
4. Axon + Cortex transcribe your speech. The clone's Brains receives text.
5. The clone answers. Axon synthesises the voice and streams it back.
6. Incoming chat text also arrives on the socket (`OnChatMessageReceived`); server messages arrive as `OnWelcomeReceived` and `OnServerErrorReceived`.

---

# Part 2 — Building the login in EgoLink

Login is three separate things. Do not mix them up:

1. **The application Api-Token** — identifies the application. Sent as a header on every API call.
2. **The API login session** — email + password. Gives you a `sessionid` cookie.
3. **The userid token** — your speaking identity in Axon. Axon only knows this token, not your email.

## 2.1 Step 1 — Know the API rules

- The API is JSON-RPC 2.0 at `POST /appapi/v2` on the API host. Local example: `http://127.0.0.1:17901/appapi/v2`.
- **Every call** carries the header `Api-Token: <API_TOKEN>`.
- **Every call without a valid Api-Token is refused**, login included. The answer is `result.code == 1401`.
- The answer envelope is always `result {code, message, data}`. Success is `code == 0`.
- A login session travels as a **cookie**: `Cookie: sessionid=<SESSION_ID>`, sent next to the Api-Token header.
- An unknown method answers `result.code == -32601`, message `"method not found"`.

## 2.2 Step 2 — Log in and keep the session

Use `EgoLinkSession.LoginAsync(email, password)`. In code:

```csharp
var rpc = new EgoLinkJsonRpcClient(endpoint, apiToken);
var session = new EgoLinkSession(rpc);

var login = await session.LoginAsync(email, password);
if (login.code != 0)
{
    // Stop here. Show login.code and login.message.
}
```

What happens inside:

1. `LoginAsync` calls the API method `login` with params `email` and `password`.
2. On success, `data` contains `userid`, `email`, `sessionid`, `role` and `name`.
3. The session id is also set as a cookie by the server. `EgoLinkJsonRpcClient` stores it (the `SessionId` property) and sends it as `Cookie: sessionid=<value>` on every later call. It also refreshes the stored id from any `Set-Cookie` response header.
4. Calls that need the session — `LogoutAsync`, `IsLoggedInAsync` — only work with that cookie. Without it, they answer `1401 "not logged in"`.

Rules for the session:

- Never log the session id or credentials. The client does not log them; keep it that way.
- `LogoutAsync` clears the local session after the call. A dead session id is never kept.
- `EgoLinkJsonRpcClient.ClearSession()` clears the stored session id in the transport.
- `RegisterAsync` (params `email`, `password`, `name`, `gender`, `birthdate`) returns a session just like login, if you ever need self-registration.
- `BalanceAsync` needs only the Api-Token. The balance it returns is the Api-Token maintainer's `balancecredits`.

Platform note: the client sets a `Cookie` header itself. Some platforms (notably WebGL) restrict or manage cookie headers themselves. If you hit that, the API also accepts the older pattern: the raw session id as the whole `Cookie` header — `EgoLinkSession.StoredCookie` still holds it.

## 2.3 Step 3 — Get the userid token (`useridissue`)

The `sessionid` cookie is **not** what Axon wants. Axon wants a **userid token**. You get one with the API method `useridissue`.

Facts about `useridissue`:

- It is **not** wrapped by an EgoLink session method. Call it through the transport (`EgoLinkJsonRpcClient`) directly, or have it issued for you on the server side (see §2.5).
- It is issued under a **maintainer session**, for a target account: params `{targetid: <NUMERIC_USER_ID>}`. The answer is `result.data.userid` — that string is the token.
- **A new issue invalidates the previous token for that account.** The old token stops working at once. This is the most important rule in this document:
  - Never re-issue a userid for an account that is in use somewhere else. You will break that login.
  - Use a **dedicated demo account** for EgoLink. Never issue a new userid for Dirk's own speaking account — that would break his Aura login.
- The maintainer account itself **cannot** receive a userid. `useridissue` for the maintainer answers error `1403`. That is by design (see §2.5).

## 2.4 Step 4 — Say hello to Axon

Class: `EgoLinkSocketStream`.

1. Set the three properties: `ServerUrl` (the Axon address), `ApiToken`, `UserId` (the userid token from step 3).
2. Call `Connect()`. `Start()` auto-connects only when both credentials are already filled in the Inspector; otherwise the component waits for your `Connect()` call. Never send a hello with empty credentials.
3. On socket open, the socket sends the **hello first**, before any audio or text:
   - Package type `5` (HELLO).
   - Payload is exactly 256 bytes: the apikey in bytes 0–127, the userid in bytes 128–255, NUL-padded, max 127 bytes per field.
   - The frame is the full 4112-byte package, because Axon's receiver reads whole packages.
   - The WebSocket subprotocol is `persona-protocol`, which matches Axon's listener.
   - In code, the payload is built by `EgoLinkSocketStreamPackage.CreateHelloPayload`.
4. Axon checks the hello: it asks the API to resolve your userid (`userresolve` — an Axon-facing method; EgoLink never calls it).
5. Axon answers:
   - **WELCOME** (package type `7`): a JSON payload, parsed into the `AxonWelcome` DTO and surfaced via `OnWelcomeReceived`. You are in the world now.
   - **ERROR** (package type `8`): a JSON payload, parsed into `AxonServerError` and surfaced via `OnServerErrorReceived`. A refused hello blocks auto-reconnect until your next explicit `Connect()`.
6. The microphone stays off until you call `StartMicrophone()` (push-to-talk, §1.6).
7. `Disconnect()` sends BYE (package type `6`). A best-effort BYE is also sent when the component is destroyed.

Receive-side details you need when you build your own UI on the socket:

- Server CHAT (type `1`) and PCM (type `2`) payloads start with an 8-byte speaker header (participant id + sequence). The socket strips it before your text/audio code sees the payload. The speaker's participant id of the last chat message is in `LastChatSpeakerParticipant`.
- PRESENCE (type `9`) and SPEAKING (type `10`) are logged by the socket.

## 2.5 The hard rules — read this before you debug anything

**Rule 1: Log in with a human user account. Never with a clone's userid.**
Axon refuses a second connection when the same identity is already connected in the same world: error `409 "already connected"`.
Reason: a clone's Brains is already in the world under the clone's own userid. If your Inspector also holds the clone's userid (this exact mistake stopped the first demo run), your hello is a duplicate and Axon refuses it. Your `userId` field must hold **your own** account's userid token.

**Rule 2: The maintainer account cannot speak.**
`useridissue` for the maintainer account answers `1403`. The maintainer owns the clones and the worlds, but it gets no userid token and cannot join a world as a speaker.
Consequence: **clone management and speaking are separate logins.**
- Clone management (creating clones, issuing userids) happens under the maintainer session.
- Speaking (your EgoLink login + Axon hello) happens under your own human user account.

**Rule 3: Speaking identity and API login are separate concerns.**
- The API login (email + password → `sessionid` cookie) proves who you are **to the API**.
- The userid token proves who you are **to Axon**.
- One does not replace the other. The demo does both: API login first (step 2), then the Axon hello with `apiToken` + `userId` (step 4).

**Rule 4: Your account must belong to the world.**
To land in the clone's world, your account needs two server-side things: a world membership (`worldmemberadd`) and `users.worldid` set to that world. There is no API method yet for setting a human user's `worldid`; today it is one SQL update on the server, done by Dirk or by the setup script. If your WELCOME puts you in the wrong world (or world 0, which means "no world"), this is the first thing to check — on the server side, not in your Unity code.

**How a demo account is prepared (server side, for reference):**
A setup script (`egolink-demo-user.py`, run by Dirk) does it in one run: maintainer login → register the demo user → `useridissue` for that user → `worldmemberadd` → the `worldid` SQL update → print the Inspector values once (endpoint, email, personaName, userId, apiToken, axonUrl). The userid token is shown only once, at issue time. If you lose it, a new one must be issued — and that invalidates the old one (Rule in §2.3).

## 2.6 Troubleshooting

| Symptom | Code | What it means | What to do |
|---|---|---|---|
| Every API call fails, even login | `1401` | No valid Api-Token header, or (for session calls) no/expired `sessionid` cookie. Also: wrong password gives `1401` in the result wrapper. | Check the `apiToken` field. Check that you logged in first and that the client still holds the session. Check the password. |
| `logout` / `isloggedin` say "not logged in" | `1401` | The session cookie was not sent. | Log in again in the same client instance; do not create a fresh `EgoLinkJsonRpcClient` between login and the session calls. |
| `useridissue` for the maintainer fails | `1403` | The maintainer account cannot receive a userid — by design. | Issue the userid for a human user account instead. Keep maintainer login (management) and user login (speaking) separate. |
| Axon refuses the hello: "already connected" | `409` | The same identity is already connected in that world. Most common cause: the Inspector `userId` holds a **clone's** userid, and the clone's Brains is already in the world. Other cause: your own earlier session is still open. | Put your **own** account's userid token in `userId`. If it is your own stale session, disconnect the old one (or restart Axon) and connect again. |
| Axon refuses the hello with a resolve code, e.g. `1404` | `1404` | Axon could not resolve your userid at the API ("user resolve refused"). The token is unknown — wrong token, or it was invalidated by a newer issue. | Check that `userId` is the most recently issued token for your account. If a new token was issued since, use the new one. |
| Hello rejected | `400` | Hello rejected, e.g. credentials too short/empty. | Fill both `apiToken` and `userId`; never connect with empty credentials. |
| `clonelist` returns 0 clones | — (code `0`) | **This is correct behaviour.** `clonelist` returns the clones owned by the logged-in account. A normal user account owns no clones. | Nothing is broken. Clone records live under the maintainer account. Log in as the maintainer for management tasks; speak as your user account. |
| A method answers "method not found" | `-32601` | The method does not exist in the new API. Known cases: the old spelling `presona` (use `persona`), and the remote-storage methods `getcats` / `putcat` / `putdata` / `getdata`. | Use the current method names. For storage, see §1.4 — there is no replacement endpoint; clone records are the new surface. |
| Persona lookup fails | `1404` | Persona not found under this Api-Token. | Check the name, and check that the Api-Token belongs to the maintainer who owns that clone. The persona comes from the clone record of the Api-Token's maintainer. |
| You land in world 0 or the wrong world | — | Your account's `worldid` / world membership is not set (Rule 4). | Ask Dirk to check `worldmemberadd` and `users.worldid` for your account. This is server-side; no Unity change fixes it. |

## 2.7 The whole flow, on one page

1. Create `EgoLinkJsonRpcClient(endpoint, apiToken)` — every call now carries the `Api-Token` header.
2. `EgoLinkSession.LoginAsync(email, password)` with your **human user account** → the client stores the `sessionid` and sends it as a cookie from now on.
3. Make sure a `useridissue` was done for your account (maintainer session, §2.3) and put the returned token in the socket's `UserId`. Remember: re-issuing kills the old token.
4. `EgoLinkSocketStream.Connect()` → hello (apikey + userid) → WELCOME.
5. Hold push-to-talk and speak. Release to let the clone answer.
6. `Disconnect()` → BYE. `LogoutAsync()` → session closed.

---

*Questions or a step that does not work as written here: send Dirk the exact status line or error code. The code is the reference — if this document and the code ever disagree, the code wins and the document gets fixed.*
