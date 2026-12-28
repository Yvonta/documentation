# Model Commons — design v1

*Side project, designed 28 December 2026. Working title "Model Commons"; name proposals in §9.*
*One line: an API where a 3D model is generated once — paid — and from that moment belongs to the commons: free for everyone, forever.*

---

## 1. The idea

Generation APIs (fal, Meshy, Tripo) charge per generation and keep every result private. Model libraries (Sketchfab, Poly Pizza) offer downloads but generate nothing. This service joins the two halves with one rule:

- **Generate** a model from an image → costs credits, because GPU time costs money.
- The finished model **enters the commons** → anyone may search and download it, free, under CC0.
- **The same input never gets generated twice.** If the model already exists, it is free and instant.

Every paid generation makes the free library bigger. The service's own first customer is Yvonta Subworlds: its density step (trees, benches, cars, props) consumes this library, and everything generated for Subworlds joins the commons too.

### The deal, in the one sentence that stands above the button

> "What you generate here becomes everyone's: you pay for the generation, the model is CC0 forever."

No take-backs afterwards — the same hardness as the clone rules in the Subworlds design, and for the same reason: trust is the product.

## 2. Hardware (Dirk's allocation, 28 December 2026)

- **The 16 GB GPU machine becomes the generation machine.** It runs the worker (TRELLIS) as a batch queue — not a resident service, one job at a time.
- **Cortex moves to a different machine** (Dirk's step; the API/worker below do not depend on Cortex).
- Consequence for the model choice: **TRELLIS v1 fits in 16 GB; TRELLIS.2 (24 GB) does not.** Version 1 therefore generates with TRELLIS v1. A TRELLIS.2 quality tier is a later step and needs a rented GPU or a bigger card; the API shape below already allows a `tier` field so that step needs no redesign.
- A second, cheaper tier is possible on the same machine later: TripoSG (8 GB, geometry only, no textures) as the budget option. Not in v1.

## 3. Shape of the service

Two parts, matching how Dirk's stack is already built:

1. **The API** — a C service in the Yvonta API's way: same config loading (defaults → `key=value` file via `--config` → env override), same JSON-RPC 2.0 envelope (`{code, message, data}`, success `code == 0`), `Api-Token` header, MariaDB behind it, Mollie for credits. One deliberate deviation to decide: a public developer API is usually REST. Recommendation: keep JSON-RPC anyway — it is the house mechanism, every client Dirk owns already speaks it, and the audience for v1 is his own applications first.
2. **The worker** — a Python program on the generation machine. It polls the `jobs` table, runs TRELLIS on the job's image, renders thumbnails, stores the GLB, and marks the job done. The API never touches the GPU; the worker never faces the internet.

Files (GLB + thumbnails) live on disk next to the API, served as plain downloads. No cloud storage in v1.

## 4. API methods

All names lowercase, no underscores, no camelCase — the house schema rule.

| Method | Auth | What it does |
|---|---|---|
| `modelsearch` | token | Full-text/tag search over the commons. Returns id, name, tags, thumbnail URLs, download count, file size. Free. |
| `modelget` | token | Metadata for one model, incl. the download URL. Free. |
| `modeldownload` | token | Serves the GLB (or redirects to the file). Free; rate-limited per token. Counts the download. |
| `modelgenerate` | token + credits | Upload an image (or pass an image URL). First checks the input hash: **exists → returns the existing model, charges nothing.** New → creates a job, reserves the credit price, returns a job id. |
| `jobstatus` | token | `queued / running / done / failed` + the model id when done. A failed job refunds the reservation in full. |
| `balance` / `buycredits` | token | Same pattern as the Yvonta API: Mollie checkout, webhook verifies server-side, then credits land. 1 credit = €0.01. |

Generation input in v1: **one image** (PNG/JPG, max size enforced). Text-to-model is not a v1 feature — TRELLIS is image-to-3D. A later tier can chain prompt → image → model.

## 5. Datamodel

Same conventions as the Yvonta API. Five tables:

- `users` — id, email, passwordhash, balancecredits, createdat. (Maintainer flag as in the Yvonta API.)
- `apitokens` — id, userid, tokenhash, name, createdat, lastusedat.
- `models` — id, inputhash (unique), name, tags, glbpath, glbsize, thumbpaths (3 renders), sourceimage path, createdby (userid), tier, downloads, status (`ready / hidden / taken down`), createdat.
- `jobs` — id, userid, modelid (nullable until done), inputhash, imagepath, state, pricecredits, error, createdat, finishedat.
- `creditledger` — id, userid, delta, reason (`generate`, `purchase`, `refund`), refid, createdat. Every credit movement is a ledger row; the balance is never edited without one.

`inputhash` is the SHA-256 of the normalised input image (decoded and re-encoded to a canonical PNG first, so the same photo with different metadata or JPEG quality still hits the cache).

## 6. The generation pipeline (worker)

1. Claim the oldest `queued` job (row lock; one at a time — the GPU is shared with nothing else on that machine now).
2. Normalise the image, compute `inputhash`; if a race produced the model meanwhile, attach it and refund.
3. Background removal (the RMBG step TRELLIS expects) → TRELLIS v1 → mesh export to **GLB** with PBR textures.
4. Sanity gates, all automatic: file exists, size within bounds, triangle count within bounds, opens cleanly in the loader. A failed gate = failed job = full refund.
5. Thumbnails: three headless renders (front three-quarter, side, top) at 512×512 on a neutral background.
6. Auto-tags from the uploader's title plus a small fixed vocabulary; the uploader may add tags at generate time. (No AI tagging in v1.)
7. Mark `ready`; the model is searchable and downloadable immediately.

## 7. Money

- Generation price: set from measured cost, not guessed. On Dirk's own hardware a TRELLIS v1 job is minutes of GPU time — the real cost is electricity plus wear, well under €0.10. A price of **€0.25–€0.50 per generation** (25–50 credits) is in the same band as fal's per-model prices and leaves margin; the exact number is Dirk's decision once the worker has timed real jobs.
- Downloads are free; the cost they cause is bandwidth. Per-token rate limits and a daily free cap per account keep abuse boring. Heavy downloaders can be offered a paid "pipeline" tier later — not in v1.
- Repeat inputs are always free (that is the point of the commons), so the price only ever buys *new* models.

## 8. Rights, licence, moderation

- **Output licence: CC0.** The uploader agrees at generate time (the sentence in §1, logged with the job). CC0 is what makes "free for everyone" legally simple — no attribution bookkeeping for users.
- **Input rights:** the uploader declares the image is theirs to use. The service does not verify; the declaration plus takedown is the v1 mechanism.
- **The Hunyuan lesson applies:** only MIT-licensed generators (TRELLIS, TripoSG) may feed the commons. A generator whose licence restricts territory or output use would poison every model it made. New generator = licence check first, always.
- **Moderation:** a report route + maintainer takedown (`status = taken down` stops downloads; the row stays for the ledger trail). A short blocklist of obvious IP traps (living brand mascots, named copyrighted characters) is checked against tags/titles at generate time. This is a fence, not a guarantee — the takedown is the real instrument.
- **People:** generating a recognisable real person as a "prop" is refused by the same blocklist logic; this service is for *things*. Persons belong to the clone rules of Subworlds, not to a public commons.

## 9. Name proposals

Dirk's family of names is one word, evocative, body/space-flavoured: Yvonta, Cortex, Axon, Brains, Womb, Aura, Birth, Upworld.

1. **Forma** — Latin for shape/form. Sits naturally next to Cortex and Axon; "Forma" is what the service makes: forms. *Recommendation.*
2. **Mint** — you mint a model once, then it is everyone's. Playful, very memorable, the whole business model in one word.
3. **Loom** — weaves an image into a model. Warm, craft-flavoured.
4. **Model Commons** — the descriptive working title; honest, but long and plain next to the family.

Dirk chooses; the design is name-neutral until he does.

## 10. Version 1 scope

**In:** accounts + tokens, credits via Mollie, `modelgenerate` (image → TRELLIS v1 → GLB), hash dedup, thumbnails, tags, `modelsearch` / `modelget` / `modeldownload`, rate limits, takedown, the worker on the 16 GB machine.

**Out (named, later):** TRELLIS.2 tier (needs 24 GB), TripoSG budget tier, text-to-model, ratings/collections, AI tagging, a public web front-end (v1 is API-only; a simple browse page can follow), Subworlds client integration (that is the GLB step in the client, which consumes this API).

## 11. Open decisions for Dirk

1. The name (§9).
2. JSON-RPC (house style) vs REST for the public surface — recommendation: JSON-RPC (§3).
3. CC0 as the commons licence — recommendation: yes (§8).
4. Generation price, after the worker has timed real jobs (§7).
5. Launch order: first only for his own applications (dogfood via Subworlds), then open registration — recommendation: that order.
