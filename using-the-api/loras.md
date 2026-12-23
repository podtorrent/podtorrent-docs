# LoRAs

A LoRA is a small add-on file that changes an image or video model's output
(a style, a character) without a new copy of the model. You upload yours once
and name it in requests. Only image and video models take them: a model that
does lists a `lora` block in `GET /v1/models`:

```json
{ "id": "example/image-1", "modality": "image",
  "lora": { "base": "example-image-1", "slots": 2, "price_extra": { "per_image": 0.002 } } }
```

`base` is a label for the base model family. A LoRA is sent only to a machine
whose model has the same `base` as the one you declared for it. The network
cannot check that the file was really made for that base; a mismatch gives bad
pictures, and the request is still billed.

{% hint style="info" %}
**Privacy.** A LoRA is private to your account: no other account can list,
read or use it. The machine that serves your request can read the file, because it
has to load it. This is privacy from other accounts, not from the machine.
{% endhint %}

## Upload

The file must be a `.safetensors` file of at most 2 GiB. You send it in parts.

1. **Declare it.** `POST /v1/loras` with `name`, `base`, `size` (bytes) and the file's `sha256` (lowercase hex).

   ```bash
   curl https://api.podtorrent.com/v1/loras \
     -H "Authorization: Bearer $PODTORRENT_API_KEY" \
     -d '{ "name": "ink style", "base": "example-image-1", "size": 143851520, "sha256": "9c1e…" }'
   ```

   The answer has an `id` (`lora_…`), `part_size` (52428800 bytes) and the number of `parts`. If you declare a file you already uploaded, you get the existing LoRA back, so nothing is sent twice; one that was interrupted is resumed (`parts_received` lists what arrived).

2. **Send each part.** `PUT /v1/loras/{id}/parts/{n}` (`n` from 1) with the raw bytes and a `Content-Length`. Every part is exactly `part_size` bytes except the last, which is the rest. Sending a part again replaces it.

   ```bash
   split -b 52428800 ink.safetensors part.
   curl -X PUT https://api.podtorrent.com/v1/loras/$ID/parts/1 \
     -H "Authorization: Bearer $PODTORRENT_API_KEY" --data-binary @part.aa
   ```

3. **Complete it.** `POST /v1/loras/{id}/complete`. The network checks the size, that the file is a valid safetensors file, and its `sha256`. A bad file is deleted and the LoRA is marked `failed` (a 422 names `size`, `sha256` or `not_safetensors`). The network also refuses a file that is not a LoRA, or that clearly belongs to another model family than the `base` you declared, with 422 `lora_incompatible` (`param` is `base`); upload a LoRA made for that base model. The check reads only the file's tensor names and shapes, so a file it accepts can still be a poor fit. Otherwise `status` is `ready`.

Browsers can upload with `PUT` from an allowed site.

## Manage

| Request | Does |
| --- | --- |
| `GET /v1/loras` | Your LoRAs, newest first (`limit`, `after`, `order`) |
| `GET /v1/loras/{id}` | One LoRA: `id`, `name`, `base`, `size`, `sha256`, `status` (`uploading`, `ready`, `failed`), `created_at`, and `expires_at` once `ready` |
| `DELETE /v1/loras/{id}` | Unusable at once; the file is deleted and machines holding it are told to delete it. A request already running keeps it until it ends. |

All keys of one account share the account's LoRAs. A key with no account has
its own. Another account's id is a 404.

Limits: 2 GiB per file, 5 GiB and 20 LoRAs per account, 5 uploads at a time.
An upload you never complete is dropped after 24 hours. Storage is free for now.

A ready LoRA is deleted after **180 days** without use. Naming it in a request,
or declaring the same file again with `POST /v1/loras`, restarts the clock;
`expires_at` (Unix seconds) is when it will be deleted if unused. After it is deleted you can
upload the file again. Machines drop their copy after 30 days without use, or
sooner if they need the disk, so the first request after a long pause waits for
the file to be sent again.

## Use a LoRA

Add a `loras` list to the `podtorrent` options of an image or video request:

```json
{ "model": "example/image-1", "prompt": "a lighthouse at dusk",
  "podtorrent": { "loras": [ { "id": "lora_8f3a…", "scale": 0.8 } ] } }
```

- One to four LoRAs, all with the same `base`, applied in the order you list them.
- `scale` is a number from 0 to 2. It defaults to **1** when you leave it out.
- An id that is not yours, is deleted, or has not finished uploading is a 404 (`lora_not_found`).
- Send `loras` only inside `podtorrent`; a top-level `loras` field is rejected as an unknown parameter.

If the machine that takes your request does not hold the file yet, the network
has it fetch the file first. That takes seconds to minutes for a large file, and
your request waits for it.

## Styles from machine operators

Some operators provide LoRAs of their own. A model that offers them lists
`library` in its `lora` block (only while a machine holds the file now):

```json
"lora": { "base": "example-image-1", "slots": 2, "library": [ { "name": "noir", "label": "Noir", "default_scale": 0.6 } ] }
```

Name one with `library` instead of `id`. There is nothing to upload and no storage:

```json
{ "model": "example/image-1", "prompt": "a lighthouse at dusk",
  "podtorrent": { "loras": [ { "library": "noir" }, { "id": "lora_8f3a…", "scale": 0.8 } ] } }
```

- An entry has `id` or `library`, never both. A style counts against the model's `slots`.
- `scale` defaults to the style's `default_scale` (0.8 if it lists none).
- The request goes only to a machine that holds that file. A name no machine holds is a 404 (`lora_not_found`); if none is free, 503 `no_lora_capacity`.
- The price rules below apply as for any LoRA.

## Price

A model's `price_extra` is added to its price for every request that uses at
least one LoRA, **including at scale 0**. Price ceilings such as
`max_price_per_image` count it. Usage and receipts record how many LoRAs a
request used.

## Errors

| Status | Code | When |
| --- | --- | --- |
| 400 | `invalid_value`, `unknown_parameter`, `lora_base_mismatch` | A bad `loras` list, or LoRAs of different bases |
| 404 | `lora_not_found` | The LoRA is not yours, is deleted, or is not ready |
| 413 | `file_too_large` | Over 2 GiB |
| 403 | `lora_limit_reached`, `lora_storage_full` | Too many LoRAs, or too much stored |
| 409 | `parts_missing`, `lora_exists` | Completing before every part arrived, or the same file already uploaded with a different base |
| 422 | `size_mismatch`, `sha256_mismatch`, `not_safetensors` | The finished file is not what you declared |
| 422 | `lora_incompatible` | Not a LoRA file, or clearly made for another model family than `base` (`param`: `base`) |
| 400 | (the machine's refusal) | A machine checked the LoRA a request names against its model and refused it. The message names the LoRA's `sha256`. Use a LoRA made for that model |
| 503 | `no_lora_capacity` | No machine serving the model takes LoRAs of this base, this many, or files this large |
| 503 | `lora_unavailable` | The machine could not load the file; try again |
