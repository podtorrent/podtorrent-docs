# Set prices and tiers

You decide what you charge and which kinds of work you accept.

## Prices

Prices are in US dollars per million tokens, set in your manifest:

```json
"price": {
  "per_mtok_in": 0.05,
  "per_mtok_in_cached": 0.01,
  "per_mtok_out": 0.40,
  "batch": { "per_mtok_in": 0.03, "per_mtok_out": 0.25 }
}
```

* `per_mtok_in`, `per_mtok_out`: input and output tokens.
* `per_mtok_in_cached`: input tokens your engine served from its cache.
  Defaults to `per_mtok_in`.
* `batch`: separate prices for batch work. Defaults to your main prices.

To price one model differently, add a `price` object inside that model. It
replaces the node-wide price for that model.

Clients can set a maximum output price per request. If yours is higher, you
won't get that request. Clients also see the min, median and max price per
model on the network's offers list, so you can see where you stand.

A node with no price is free: its requests cost nothing.

## Price video by size

{% hint style="info" %}
Needs agent v0.9.0 or newer.
{% endhint %}

A video model costs `per_video_second` for every clip by default. A bigger clip
takes you much more compute, so you can set a price per output size instead:

```json
"price": {
  "per_video_second": 0.08,
  "per_video_second_by_size": { "832x480": 0.04, "1280x720": 0.08, "2560x1440": 0.13 }
}
```

* Keys are `WIDTHxHEIGHT`: whole numbers and a lowercase `x`, written as a
  client writes `size`. Values are USD per second, 0 or more. The manifest check
  rejects anything else.
* The keys are the sizes you accept. A request for a size that is not listed is
  not sent to you. Keep them equal to the sizes your engine allows (for the
  ComfyUI adapter, its `-sizes` flag).
* `per_video_second` is then required (above 0). It is the rate for a request that names
  no size.
* A `batch` price may have its own map. Without one it uses the main map.
* A LoRA's `price_extra.per_video_second` is added at every size.
* Your receipt reports the size you actually rendered. If that size has a lower
  rate than the one quoted, the client is billed the lower rate. It is never
  billed more than the quote.

Clients use small sizes for cheap drafts, then
[finalize](../using-the-api/video.md#drafts-and-finalize) the ones they keep, on
your machine with the same seed. You are paid your full price for both jobs.

{% hint style="info" %}
A node without the map is unaffected. Upgrade the agent to v0.9.0 or newer
before you add it.
{% endhint %}

## Tiers

| Tier | What it is | How it's routed to you |
| --- | --- | --- |
| `interactive` | Someone is waiting | Nodes with the most free slots first, for speed |
| `batch` | Background work | Nodes with the fewest free slots first, to fill batches |

By default you accept both. To accept only one, set
`"tiers": ["interactive"]` or `"tiers": ["batch"]`.

## Keeping room for interactive work

If you accept batch work but want space left for people who are waiting,
set `interactive_reserve` on the model. Batch requests never take those
slots:

```json
{ "id": "meta-llama/llama-3.3-70b", "slots": 32, "interactive_reserve": 4 }
```

The full routing order is in [Routing and queueing](../concepts/routing.md).
