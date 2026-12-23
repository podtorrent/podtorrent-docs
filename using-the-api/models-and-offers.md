# Models and offers

## List models

`GET /v1/models` returns every model at least one connected node serves.

```json
{ "object": "list", "data": [
  { "id": "meta-llama/llama-3.3-70b", "object": "model", "owned_by": "podtorrent", "modality": "text",
    "display_name": "Llama 3.3 70B", "aliases": [], "quants": ["fp8"] }
] }
```

| Field | Meaning |
| --- | --- |
| `id` | The id to send as `model` |
| `modality` | `text`, `image` or `video` |
| `display_name` | A name to show people |
| `family`, `variant` | Present for some models. Use them to group variants of one model |
| `aliases` | Other ids that reach this model |
| `quants` | Precisions its machines declare; may be empty |

A video model whose machines price by
size also lists `sizes`: the output sizes you can ask for, such as `["832x480",
"1280x720"]`. See [Video](video.md#price-by-size).

A model disappears from the list when no node serving it is online.

## Model ids

The network writes each id one way, so the same model on different machines is
listed once. Matching ignores case and treats spaces and `_` like `-`:
`Qwen3-8B` and `qwen3_8b` are the same model. A precision suffix asks for it:
`qwen3-8b-fp8` goes only to machines running `fp8`, and gets a `503` if the
model is online but not in `fp8`. Variants such as
`instruct` stay separate models.

## Ask for any model: `auto`

Send `"model": "auto"` to a chat completion and the network picks a chat model
that is online, so your client keeps working when models come and go.

* It picks only among models your key can use at your tier, price ceiling and
  `trust` setting. It prefers one with a free slot, then the one on the most
  machines, then the cheapest. Models failing the network's test requests come
  last. If the pick can't take the request, it tries another.
  An operator's client key prefers the operator's own machines to other
  operators' when both have a free slot.
* Models differ in quality and price, and the choice can change between
  requests. Set a [price ceiling](tiers-and-prices.md#price-ceiling) to limit
  the price, or name a model to keep one.
* `auto` works for chat only, and is not listed in `/v1/models`.

The `X-PodTorrent-Model` response header names the model that answered. You pay
that model's price.

## Fall back to the same family

By default you only get the model you name. Set `fallback` to `family` to
accept another model of its family (`family` in `/v1/models`) when no machine
online has yours:

```python
client.chat.completions.create(
    model="<model id>",
    messages=[...],
    extra_body={"podtorrent": {"fallback": "family"}},
)
```

Or send the header `X-PodTorrent-Fallback: family`. The default is `none`. It
applies to chat completions only.

* It needs a family the network knows for the model you asked for. Without one,
  nothing is replaced.
* It also applies when the only machine with your model fails before answering.
* It is not used when your model is online but busy, or when your price
  ceiling, `trust` setting or tier rules it out.
* The replacement must meet your tier, price ceiling and `trust` setting. You
  pay its price, and `X-PodTorrent-Model` names it.

This is not the [network fallback](../operators/own-clients.md) for operators'
client keys, which decides whose machines serve a request.

## Network offers

`GET /v1/network/offers` shows what's available per model and tier, so you
can compare prices and capacity.

```json
{ "object": "list", "data": [
  { "model": "mock/echo-1", "tier": "batch", "nodes": 2, "slots": 8, "free_slots": 6,
    "price_per_mtok_out": { "min": 0.2, "median": 0.2, "max": 0.4 },
    "cached_prompts": ["9c1e…"] }
] }
```

| Field | Meaning |
| --- | --- |
| `nodes` | Connected nodes serving this model at this tier |
| `slots`, `free_slots` | Total and currently free request slots across those nodes |
| `price_per_mtok_out` | Output price range in USD per million tokens; `null` if no node set a price |
| `price_per_video_second` | Video models: price range in USD per second for a request with no `size` |
| `price_per_video_second_by_size` | Video models that price by size: the same range per size, for example `{ "832x480": { "min": 0.04, "median": 0.04, "max": 0.05 } }` |
| `cached_prompts` | Ids of [cached prompts](cached-prompts.md) nodes advertise |

Both endpoints need an API key.
