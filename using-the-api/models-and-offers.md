# Models and offers

## List models

`GET /v1/models` returns every model at least one connected node serves.

```json
{ "object": "list", "data": [
  { "id": "mock/echo-1", "object": "model", "owned_by": "podtorrent" }
] }
```

A video model also lists `modality: "video"` and, when its machines price by
size, `sizes`: the output sizes you can ask for, such as `["832x480",
"1280x720"]`. See [Video](video.md#price-by-size).

Model ids are whatever operators' engines call them, so use them exactly as
listed. A model disappears from the list when no node serving it is online.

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
