# Video

Video models make a clip from a prompt. The API is an asynchronous job API
shaped after OpenAI's: you start a job, poll it, then download the clip. Models
with `modality: "video"` in `GET /v1/models` serve it, and only it.

| Request | Does |
| --- | --- |
| `POST /v1/videos` | Starts a job and returns the job object. `id` is `video_<hex>`. |
| `GET /v1/videos` | Your own jobs, newest first (`limit`, `after`, `order`). |
| `GET /v1/videos/{id}` | The job's status: `queued`, `in_progress`, `completed` or `failed`. |
| `GET /v1/videos/{id}/content` | The clip. `?variant=thumbnail` or `?variant=spritesheet` ask for those; a machine that has none answers 404. |
| `DELETE /v1/videos/{id}` | Stops the job and deletes its clip. |
| `POST /v1/videos/{id}/remix` | A new job from a finished one with a new `prompt`, on the machine that made it. Engines that cannot do it answer 501. |
| `POST /v1/videos/{id}/finalize` | Re-renders a completed draft at a final size; see [Drafts and finalize](#drafts-and-finalize). |

```bash
curl https://api.podtorrent.com/v1/videos \
  -H "Authorization: Bearer $PODTORRENT_API_KEY" \
  -d '{ "model": "example/video-1", "prompt": "a lighthouse at dusk",
        "seconds": 5, "size": "832x480" }'
```

The standard fields are `model`, `prompt`, `seconds`, `size`, `quality`, `seed`,
`input_reference` and `user`, plus whatever the model declares as `params` in
`GET /v1/models`. A field that is neither standard nor declared is a 400 that
names it. The tier, trust and price options work as for
[chat completions](tiers-and-prices.md); the price cap for video is
`podtorrent.max_price_per_video_second` (header
`X-PodTorrent-Max-Price-Per-Video-Second`).

`input_reference` is a picture the clip starts from (PNG, JPEG or WebP, up to
20 MB): a `data:` URL, an `https` link, or a file in a multipart upload. Only
models that list `"inputs": ["image"]` in `GET /v1/models` take one; others
answer 400 `unsupported_input`. Node operators: see
[Accept images in video models](../running-a-node/image-to-video.md).

While a job runs, the job object may carry `expected_seconds`: how long it
should take from `created_at`, based on that machine's recent clips of the
model. It is absent until there are enough. Prefer `progress` when it moves.
The field is temporary and will go away once machines report live progress.

## When you're charged

**You pay only for videos that complete.** A job is charged when it is
accepted. The charge is given back if the job fails, or if you delete it before
it completes. Free draft seconds go back to your daily pool, and a finalize's
draft credit goes back to the draft. The seconds of a failed or deleted job
still count toward your key's daily video quota, if it has one.

A job that won't finish shows `failed` within minutes: when the machine reports a failure or times it out (5 minutes
by default), when the machine has been offline for 2 minutes, or 10 minutes
after you submitted it at the latest. `failed` is final, whatever the
`error.code`: it can be the network's own `video_failed` or a code from the
machine.

## Sizes and machine limits

Machines serving one model can be set up differently. If a machine refuses
your `size`, the network may ask it again for its own size of the same shape
(a close aspect ratio). The job's `size` shows what you get. If a machine
refuses your `seconds`, `quality` or `size` outright, the network tries another
one. If that one refuses too, you get its `400`. A remix always runs on the
original machine. A finalize does too, unless you set `allow_other_node`.

## Price by size

A model's price per second of video can depend on the output `size`. Look
before you send:

* `GET /v1/models` lists `sizes` for a model whose machines price by size.
* `GET /v1/network/offers` adds `price_per_video_second_by_size`, for example
  `{ "832x480": { "min": 0.04, "median": 0.04, "max": 0.05 } }`, next to
  `price_per_video_second`. That one is the rate for a request with no `size`.
  See [Models and offers](models-and-offers.md).

How a request is priced:

* It costs `seconds × the rate for its size` on the machine that serves it.
* A machine that prices by size and does not list your `size` is not used. If no
  machine lists it, you get 503 `capacity_error` naming the size.
* A request with no `size` is priced at the machine's rate for a request with no
  size.
* `max_price_per_video_second` is compared with the rate for the size you
  asked for.
* The rate is fixed when the machine is picked. If the engine delivers a
  different size than you asked for, you pay the lower of the quoted rate and
  the rate for the delivered size. You never pay more than the quote.
* A LoRA's extra per-second price is added at every size.

## Seeds

Every new video has a `seed` (a whole number from 0 to 2^53). Send your own, or
leave it out and the network picks a random one. The job object returns it as
`seed`, so you can reproduce a clip you like.

## Drafts and finalize

Try prompts cheaply, then pay full price only for the clip you keep. A draft
is an ordinary job at a small size, usually with a short `seconds`. When you
like one, finalize it: `POST /v1/videos/{id}/finalize` renders it again at a
final size, on the machine that made the draft and with the draft's seed.

The network never keeps prompts, so you send the `prompt` again, and any
`params`, `quality`, `input_reference` or `loras` you used. It adds the `model`.

```bash
curl https://api.podtorrent.com/v1/videos/video_8f3a.../finalize \
  -H "Authorization: Bearer $PODTORRENT_API_KEY" \
  -d '{ "prompt": "a lighthouse at dusk", "size": "1280x720" }'
```

| Field | Rule |
| --- | --- |
| `prompt`, `size` | Required. `size` is priced like any other size. |
| `seconds` | Optional. Defaults to the draft's. |
| `seed` | Not accepted: it is the draft's. Use `POST /v1/videos` to choose one. |
| `podtorrent.allow_other_node` | `true` lets the job run on another machine if the draft's cannot take it. The job then has `"seed_reproducible": false`, because a different machine may not match. Default is `false`. |

The new job has `finalized_from` (the draft's id), `seed` and
`seed_reproducible`. It is billed as a normal video at the final size's rate.

Only the key that made the draft can finalize it (404 for any other). A draft
that needs a different answer gets one of these:

| Status | `code` | Meaning |
| --- | --- | --- |
| 400 | `seed_not_accepted` | You sent a `seed`. |
| 409 | `draft_not_complete` | The draft is not `completed` yet. |
| 409 | `draft_seed_unknown` | The draft was made before seeds were recorded. Start a new job instead. |
| 503 | `draft_node_unavailable` | The draft's machine is offline, busy or does not offer that size. Retry, or send `allow_other_node`. |

A different size changes the shape the model works in. The final usually keeps
the draft's composition, but it is not guaranteed to match.

### Draft credit

Finalizing a completed draft within 24 hours credits what the draft cost you
against the final's cost. The credit is at most the final's cost, applies once
per draft, and only to your own draft. The job object shows it as `credit_usd`.
A free draft cost nothing, so it earns no credit.

### Free drafts

There are no free drafts at the moment: drafts are charged like any other
video. The PodTorrent team can give a key its own daily pool of free video
seconds, reset at 00:00 UTC. A draft is then a job at or under 832x480 pixels
(width times height). For a key with a pool:

* The job object has `free_draft_seconds` (how many of its seconds were free)
  and `free_draft_seconds_remaining`.
* The responses that start a job (create and finalize) carry
  `X-PodTorrent-Free-Draft-Seconds-Remaining`. Free seconds apply to priced
  machines only.
* Free seconds still count toward your daily video seconds limit.
* The machine that serves the job is paid its full price either way.
* Free seconds apply first, then the draft credit on the rest.
