# Errors and limits

Errors look like OpenAI's:

```json
{ "error": { "message": "invalid API key", "type": "authentication_error" } }
```

## Error codes

| Status | `type` | What happened | What to do |
| --- | --- | --- | --- |
| 400 | `invalid_request_error` | Body isn't JSON, `model` is missing, or a PodTorrent option is invalid | Fix the request |
| 401 | `authentication_error` | Key is missing, unknown or disabled | Check the key |
| 402 | `insufficient_quota` | Your balance is empty and no free node could take the request, or you've used a node's free daily limit | Add funds in the dashboard, or pick a model that's free right now |
| 404 | `invalid_request_error` | Unknown path | Check the URL |
| 404 | `invalid_request_error` | Chat only, code `model_not_found`: no machine serves the model, and none did in the last 10 minutes | Don't retry. Pick a model from `available_models`, or use [`auto`](models-and-offers.md#ask-for-any-model-auto) |
| 429 | `rate_limit_error` | Your key hit a quota | Slow down, or wait for the reset |
| 503 | `capacity_error` | No node serves the model at that tier and price (or `trust` setting), none had a free slot in time, or the nodes tried failed | Check `/v1/models`, raise your price ceiling, use `batch`, or retry later |

A `model_not_found` error names up to five chat models you could use now with
the same tier and price ceiling, the same family first. The list can be empty:

```json
{ "error": { "message": "the model example/old-model is not available. Online now: meta-llama/llama-3.3-70b. Or use \"auto\" to get a model that is online",
  "type": "invalid_request_error", "param": "model", "code": "model_not_found",
  "available_models": ["meta-llama/llama-3.3-70b"] } }
```

Two `503` codes on chat tell you more:

| `code` | Meaning |
| --- | --- |
| `model_offline` | The model's machines went offline in the last 10 minutes. Try again soon |
| `no_model_online` | You sent `auto`, and no chat model you can use (at your tier, price ceiling and `trust` setting) is available |

Image and video requests for a model nobody serves get a `503`, not a `404`.
Operators' client keys with network fallback off get
[`operator_no_capacity`](../operators/own-clients.md) instead.

Video has more specific errors, listed under
[Drafts and finalize](video.md#drafts-and-finalize): `seed_not_accepted` (400),
`draft_not_complete` and `draft_seed_unknown` (409), and
`draft_node_unavailable` (503). A `size` no machine offers is a 503
`capacity_error` that names the size.

Errors from the engine itself, for example a `400` for a parameter it doesn't
support, are passed through with the engine's status and body.

## Quotas

A key can have two limits. Ask the PodTorrent team if you need them changed.

* **Requests per minute**, over the last 60 seconds.
* **Tokens per day**, input plus output, reset at 00:00 UTC.

Quotas count requests once they finish. A burst of requests sent at the same
moment can go a little over the limit before the `429`s start.

## Retrying

* `503` after waiting: the network is full for that model. Back off and try
  again, or switch to the `batch` tier, which waits longer.
* `503` `model_offline`: wait a little and retry.
* `404` `model_not_found`: retrying won't help. Change the model.
* `429`: wait. The message says which limit you hit.
