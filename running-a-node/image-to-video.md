# Accept images in video models

{% hint style="info" %}
Needs agent v0.7.0 or newer and a video model served through the ComfyUI
adapter (`podtorrent-comfy-video`).
{% endhint %}

Clients can send a picture with a video request (`input_reference` on
`POST /v1/videos`) and the clip starts from it. A model takes pictures only
when its node says so: until then the network refuses such requests with a
400 (`unsupported_input`), and apps built on the network hide their image
button for that model.

Turning it on takes three things on your machine:

1. a ComfyUI workflow that starts from a picture,
2. that workflow added to the adapter next to your text workflow,
3. `"inputs": ["image"]` on the model in your manifest.

## Which models can do it

Check that your model takes a start image at all before you build a workflow.

| Model | Text to video | From a picture |
| --- | --- | --- |
| MiniMax-H3 | yes | **Yes, with the same weights.** The FL2VA checkpoint does both. ComfyUI's `MiniMaxH3ImageToVideo` node has an optional `first_frame` input: connect your picture there. |
| Wan 2.2 T2V-A14B | yes | **No.** This checkpoint is text only. For pictures, add the **I2V-A14B** checkpoint (separate weights) and use ComfyUI's `WanImageToVideo` node with its `start_image` input. |
| Wan 2.2 TI2V-5B | yes | **Yes, with the same weights.** One checkpoint does both; use ComfyUI's Wan 2.2 5B image-to-video template. |

For other models, look for an image-to-video node or template in ComfyUI.
A model with no such node can't start from a picture.

{% hint style="info" %}
The network sends one picture per request, and it becomes the **first
frame**. Some models also accept a last frame (MiniMax-H3's `last_frame`,
Wan's `WanFirstLastFrameToVideo`), but the API has no field for it yet.
Leave those inputs unconnected.
{% endhint %}

## 1. Make the image workflow

1. In ComfyUI, open the workflow you already serve for text to video.
2. Add a **Load Image** node and connect its `IMAGE` output to the model's
   start-image input (`first_frame` for MiniMax-H3, `start_image` for Wan).
   For Wan I2V-A14B, also switch the model loaders to the I2V weights.
3. Render one clip in ComfyUI with any picture to check it works.
4. Export it with **Export (API)**, next to the text workflow, for example
   `h3-best.json` → `h3-best-image.json`.
5. In the exported JSON, set the Load Image node's `image` to the
   placeholder, quotes included:

```json
"inputs": { "image": "{{image}}" }
```

Keep `{{prompt}}`, `{{width}}`, `{{height}}`, `{{frames}}` and `{{seed}}` where
they are in the text workflow. The adapter uploads each request's picture to
ComfyUI and puts its file name in place of `{{image}}`.

Make one image workflow for **every quality mode** you serve (`best`, `fast`,
…). A request with a picture and a mode that has no image workflow gets a 400.
Apps often make a quick draft first and then the full clip, so both modes
need one.

## 2. Add it to the adapter

Name each image workflow like its text workflow plus `-image`, in the same
`-workflow` flag:

```bash
podtorrent-comfy-video ... \
  -workflow best=h3-best.json,best-image=h3-best-image.json,fast=h3-fast.json,fast-image=h3-fast-image.json \
  -input-dir /path/to/ComfyUI/input
```

A request with a picture runs the `-image` workflow of its mode; one without
runs the text workflow, as before. The `-image` names are not quality modes of
their own, so clients still choose `best` or `fast`.

Set `-input-dir` to ComfyUI's `input` folder so uploaded pictures are deleted
when their job ends. Without it, ComfyUI keeps every picture.

## 3. Declare it in your manifest

Add `inputs` to the model:

```json
{ "id": "example/video-1", "modality": "video", "slots": 1,
  "inputs": ["image"] }
```

Restart the adapter and the agent.

## Check it

`GET /v1/models` lists the model with `"inputs": ["image"]` once your node is
connected. Then send a request with a small picture as a `data:` URL:

```bash
IMG=$(base64 < start.png | tr -d '\n')
curl https://api.podtorrent.com/v1/videos \
  -H "Authorization: Bearer $PODTORRENT_API_KEY" \
  -d '{ "model": "example/video-1", "prompt": "the waves start to move",
        "seconds": 5, "input_reference": "data:image/png;base64,'"$IMG"'" }'
```

Also send one without a picture, to check that text to video still works.

| You see | Cause |
| --- | --- |
| 400 `unsupported_input` from the network | The manifest has no `"inputs": ["image"]`, or the agent didn't reload it. |
| 400 `this model takes no input_reference` | The mode's `-image` workflow is missing, or its Load Image node lacks `"{{image}}"`. |
| 400 `quality must be one of …` | The client asked for a `-image` name as a mode. Use the plain mode name. |
| The clip ignores the picture | The Load Image node isn't connected to the start-image input. |

The picture can be PNG, JPEG or WebP, up to 20 MB. See
[Video](../using-the-api/video.md) for the client side.
