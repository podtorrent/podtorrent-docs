# Script reference

What the script from [Add PodTorrent to your website](quickstart.md) gives
your page.

{% hint style="info" %}
**Preview.** This is built and tested, and is being rolled out.
{% endhint %}

## The button

`<podtorrent-button></podtorrent-button>` shows **Continue with PodTorrent**,
then what the visitor can still spend, with a menu. It follows the visitor's
light or dark setting; `theme="light"` or `theme="dark"` fixes it.

You can leave the button out and use your own with `PodTorrent.connect()`.

## Methods

| | Does |
| --- | --- |
| `PodTorrent.fetch(path, options)` | Sends an API request, paid by the visitor. Takes the same options as the browser's `fetch` and returns a normal `Response`. Opens the window first if the visitor isn't connected |
| `PodTorrent.connect()` | Opens the window and resolves with the visitor |
| `PodTorrent.addCredit()` | Opens the window to add credit |
| `PodTorrent.disconnect()` | Disconnects your website, in all of the visitor's browsers |
| `PodTorrent.visitor` | The visitor, or `null` |
| `PodTorrent.on("change", callback)` | Calls you with the visitor, or `null`, whenever that changes |

Call `fetch`, `connect` and `addCredit` from a click. Otherwise browsers block
the window.

The visitor:

| Field | Meaning |
| --- | --- |
| `id` | The same person has the same id on your website, and another id elsewhere |
| `spendable_usd` | What they can still spend here now: the lower of the limit left and their credit |
| `limit_usd`, `spent_usd` | Their monthly limit for your website, and what was spent this month |
| `limit_resets_at` | When the month ends (UTC), in seconds since 1970 |
| `blocked` | `null`, or why they can't pay: `insufficient_credit` or `site_limit_reached` |

## Which requests you can send

[Chat completions](../using-the-api/chat-completions.md), images,
[video](../using-the-api/video.md), `/v1/models` and `/v1/network/offers`,
as with an API key. Everything else, such as uploading LoRAs, is a 404.

An image:

```js
const response = await PodTorrent.fetch("/v1/images/generations", {
  method: "POST",
  body: JSON.stringify({ model: "example/image-1", prompt: "a lighthouse at dusk", response_format: "b64_json" }),
});
const { data } = await response.json();
document.querySelector("img").src = `data:image/png;base64,${data[0].b64_json}`;
```

For streaming, send `"stream": true` and read `response.body` as usual.

A video needs `seconds`, so we can check that the visitor can pay before it
starts. [Free drafts](../using-the-api/video.md#drafts-and-finalize) aren't
available on websites.

## Errors

Every method throws a `PodTorrentError` with a `code`, a `message` you can
show to visitors, and the HTTP `status` (0 if there was no answer).

| `code` | What happened | What to do |
| --- | --- | --- |
| `not_connected` | The sign-in ended | Show the button |
| `popup_blocked` | The browser blocked the window | Call it straight from a click |
| `closed`, `access_denied` | The visitor closed the window or pressed Cancel | Nothing |
| `insufficient_credit` | Not enough credit | Offer `PodTorrent.addCredit()` |
| `site_limit_reached` | The request would pass the monthly limit | The visitor can raise it under **Connected sites** |
| `no_machine` | No machine can take it now | Try again later |
| `unreachable` | No answer from PodTorrent | Try again |

Any other code comes from the API: see [Errors and limits](../using-the-api/errors-and-limits.md).

## How the sign-in is kept

The browser keeps it in your page's `localStorage`, for up to 30 days after
the last use. The access token lasts an hour, works only from your registered
addresses and renews itself. If a used renewal token turns up again, that
browser's sign-in ends, because someone may have copied it.
