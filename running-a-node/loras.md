# Offer LoRAs (preview)

{% hint style="warning" %}
**Preview.** LoRA support needs an agent release that is not out yet, and the network side is still being tested.
{% endhint %}

Clients can upload LoRAs, small add-on files that change an image or video
model's output, and name them in their requests. A node opts in per model, in
its manifest, and only for image and video models served by an engine that
loads LoRAs (the ComfyUI adapter). Nothing changes for a node that does not
add the block.

```json
{ "id": "example/image-1", "modality": "image", "slots": 1,
  "lora": { "base": "example-image-1", "slots": 2, "max_bytes": 2147483648,
            "cache_bytes": 20000000000, "price_extra": { "per_image": 0.002 } } }
```

| Field | Meaning |
| --- | --- |
| `base` | A label (1 to 64 characters) for the base model family. The network sends a LoRA only to a model whose `base` equals the one the client declared. It cannot check that a file really fits the model. |
| `slots` | The most LoRAs one request may use, 1 to 4. Your workflow needs a place for each. |
| `max_bytes` | The largest file you accept. One store serves every model, so if models differ you accept the largest value. |
| `cache_bytes` | Disk kept for LoRAs, for the whole node (the smallest value if models differ), at least `max_bytes`. When a new file does not fit, the least recently used ones that no running request needs are deleted. |
| `price_extra` | Optional. Added to the model's `per_image` or `per_video_second` for a request that uses at least one LoRA, even at scale 0. |

## Offer your own styles

You can also offer LoRAs of your own that any client can use by name, without
uploading. Put the file in your engine's LoRA store (for the ComfyUI adapter,
the folder you pass as `-lora-dir`) and list it in the model's `lora` block:

```json
"lora": { "base": "example-image-1", "slots": 2, "max_bytes": 2147483648, "cache_bytes": 20000000000,
          "library": [ { "name": "noir", "sha256": "9c1e…", "size": 123456789, "label": "Noir", "default_scale": 0.6 } ] }
```

| Field | Meaning |
| --- | --- |
| `name` | 1 to 64 characters of `a-z`, `0-9`, `-` and `_`, unique on your node. How a client names it. |
| `sha256` | Lowercase hex hash of the file. |
| `size` | The file's size in bytes. |
| `label` | Optional. A short name for people, up to 64 characters. |
| `default_scale` | Optional. The scale used when a client gives none, 0 to 2 (default 0.8). |

Up to 32 entries per model. Your agent lists a file only if your engine holds it
when the link opens, so add files before you start (or restart) the node. A
library file is pinned: it is never deleted to make room, the network cannot
delete it, and it does not count against `cache_bytes`. The extra price is the
model's `price_extra`. A client's own upload of the same file is treated as the
same file.

## How it works

- The network asks your agent to fetch a file only when a request needs it. The agent downloads it over HTTPS from the network's own address only (it follows no redirect, and refuses any other address), checks its size and hash, and hands it to your engine. The agent does not keep the file; your engine does.
- The agent tells the network which files it holds, and the network prefers a machine that already has the files a request names.
- When a client deletes a LoRA, the network tells your agent to delete it too. Files you put there yourself are never deleted by the network.
- A node never learns which account a file belongs to or what the client called it.

{% hint style="warning" %}
You can read the files you hold, as you can read any request that reaches your machine. A LoRA is private from other accounts, not from the machine that runs it. Do not log or share them.
{% endhint %}

Clients see the offer in `GET /v1/models` and [use it](../using-the-api/loras.md).
