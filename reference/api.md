# API reference

Base URL: `https://api.podtorrent.com`. All `/v1/` endpoints need
`Authorization: Bearer <API key>`.

| Method | Path | Auth | Purpose | Guide |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/chat/completions` | key | Chat completion, streaming or not | [Chat completions](../using-the-api/chat-completions.md) |
| `GET` | `/v1/models` | key | Models a connected node serves, with names, families and precisions | [Models and offers](../using-the-api/models-and-offers.md) |
| `GET` | `/v1/network/offers` | key | Capacity and prices per model and tier | [Models and offers](../using-the-api/models-and-offers.md#network-offers) |
| `POST` | `/v1/videos` | key | Start a video job (also `GET /v1/videos`, `GET`/`DELETE /v1/videos/{id}`, `GET /v1/videos/{id}/content`, `POST /v1/videos/{id}/remix`) | [Video](../using-the-api/video.md) |
| `POST` | `/v1/videos/{id}/finalize` | key | Re-render a completed draft at a final size, on the same machine and seed | [Video](../using-the-api/video.md#drafts-and-finalize) |
| `POST` | `/v1/prompts` | key | Id of a conversation opening, for caching | [Cached prompts](../using-the-api/cached-prompts.md) |
| `GET` | `/v0/network/keys` | none | Network's public receipt-signing key | [Receipts and billing](../concepts/receipts-and-billing.md) |
| `GET` | `/healthz` | none | Returns `ok` | — |

## PodTorrent request options

For `POST /v1/chat/completions`, in a `podtorrent` body object or as headers:

| Body field | Header | Default | Values |
| --- | --- | --- | --- |
| `podtorrent.tier` | `X-PodTorrent-Tier` | `interactive` | `interactive` or `batch` |
| `podtorrent.max_price_per_mtok_out` | `X-PodTorrent-Max-Price-Per-Mtok-Out` | none | Number ≥ 0, USD per million output tokens |
| `podtorrent.trust` | `X-PodTorrent-Trust` | `open` | `open`, or `verified`: only nodes that keep passing the network's test requests for the model |
| `podtorrent.fallback` | `X-PodTorrent-Fallback` | `none` | `none` or `family`; see [Fall back to the same family](../using-the-api/models-and-offers.md#fall-back-to-the-same-family) |

`model` can also be [`auto`](../using-the-api/models-and-offers.md#ask-for-any-model-auto).

For `POST /v1/videos` and `POST /v1/videos/{id}/finalize`:

| Body field | Header | Default | Values |
| --- | --- | --- | --- |
| `podtorrent.max_price_per_video_second` | `X-PodTorrent-Max-Price-Per-Video-Second` | none | Number ≥ 0, USD per second, for the size you ask for |
| `podtorrent.allow_other_node` | none | `false` | `finalize` only: `true` lets the job run on another machine |

## Response headers

| Header | Values |
| --- | --- |
| `X-PodTorrent-Node` | Node id |
| `X-PodTorrent-Model` | Chat: id of the model that answered |
| `X-PodTorrent-Tier` | `interactive` or `batch` |
| `X-PodTorrent-Cache-Hit` | `true` or `false` |
| `X-PodTorrent-Free-Draft-Seconds-Remaining` | Video requests: free draft seconds left today, for a key with a free draft pool |
| `X-PodTorrent-Own-Node` | `true` or `false`; operators' own client keys only |

## `POST /v1/prompts`

Request: `{ "messages": [ ... ] }`, a non-empty array.
Response: `{ "object": "prompt", "sha256": "<hex>", "messages": <count> }`.

## `GET /v0/network/keys`

```json
{ "receipt_keys": [ { "alg": "Ed25519", "key": "<base64 public key>" } ] }
```

Errors are listed in [Errors and limits](../using-the-api/errors-and-limits.md).
