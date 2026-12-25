# Use your own server

The [script](quickstart.md) is the easy way. If your website has a server and
your visitors will set high limits, let the server send the requests: it holds
a secret, so a script on your page can't spend your visitors' credit by itself.

{% hint style="info" %}
**Preview.** This is built and tested, and is being rolled out.
{% endhint %}

It is the OAuth 2 authorization code flow with PKCE, so most OAuth libraries
work. Prices, limits and what you learn about visitors are the same as with
the script.

## Set it up

1. Add your website under **My websites**, as in [the quickstart](quickstart.md#_1-add-your-website).
2. Click **Server setup** and enter your **return address**, where visitors come back to, such as `https://example.com/podtorrent/callback`. Click **Save**. It must match exactly.
3. Open **Server setup** again and click **Make a new secret**. It is shown once. Keep it in your server's settings, never in a page or in your code.

## A complete example

For Node.js 20 or newer, with nothing to install. Save it as `server.mjs`:

```js
import { createHash, randomBytes } from "node:crypto";
import { createServer } from "node:http";

const { PODTORRENT_APP_ID, PODTORRENT_APP_SECRET } = process.env;
const DASHBOARD = "https://dashboard.podtorrent.com";
const API = "https://api.podtorrent.com";
const SITE = "http://localhost:3000"; // your website's address
const RETURN = `${SITE}/podtorrent/callback`;
const sessions = new Map(); // use your own sessions and database here

createServer(async (req, res) => {
  const url = new URL(req.url, SITE);
  let id = /(?:^|; )sid=([\w-]+)/.exec(req.headers.cookie ?? "")?.[1];
  if (!sessions.has(id)) {
    id = randomBytes(24).toString("base64url");
    sessions.set(id, {});
    res.setHeader("Set-Cookie", `sid=${id}; HttpOnly; SameSite=Lax; Path=/`); // add Secure on https
  }
  const session = sessions.get(id);
  const page = (html) => res.setHeader("Content-Type", "text/html; charset=utf-8").end(html);

  if (url.pathname === "/podtorrent/login") {
    session.state = randomBytes(24).toString("base64url");
    session.verifier = randomBytes(32).toString("base64url");
    const query = new URLSearchParams({
      client_id: PODTORRENT_APP_ID,
      redirect_uri: RETURN,
      response_type: "code",
      code_challenge: createHash("sha256").update(session.verifier).digest("base64url"),
      code_challenge_method: "S256",
      state: session.state,
    });
    return res.writeHead(302, { Location: `${DASHBOARD}/connect?${query}` }).end();
  }

  if (url.pathname === "/podtorrent/callback") {
    const { state, verifier } = session;
    delete session.state;
    if (!state || url.searchParams.get("state") !== state) return page("Please start again.");
    if (url.searchParams.has("error")) return page("You didn't connect PodTorrent.");
    const answer = await fetch(`${API}/v1/connect/token`, {
      method: "POST",
      body: new URLSearchParams({
        grant_type: "authorization_code",
        client_id: PODTORRENT_APP_ID,
        client_secret: PODTORRENT_APP_SECRET,
        redirect_uri: RETURN,
        code: url.searchParams.get("code"),
        code_verifier: verifier,
      }),
    });
    if (!answer.ok) return page("Signing in failed. Please try again.");
    session.token = (await answer.json()).access_token; // stays on the server
    return res.writeHead(302, { Location: "/" }).end();
  }

  if (url.pathname === "/ask" && req.method === "POST" && session.token) {
    const answer = await fetch(`${API}/v1/chat/completions`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${session.token}`,
        "x-podtorrent-app-secret": PODTORRENT_APP_SECRET,
      },
      body: JSON.stringify({ model: "auto", messages: [{ role: "user", content: "Say hello" }] }),
    });
    const result = await answer.json();
    res.setHeader("Content-Type", "text/plain; charset=utf-8");
    return res.end(answer.ok ? result.choices[0].message.content : result.error.message);
  }

  page(session.token
    ? `<form method="post" action="/ask"><button>Say hello</button></form>`
    : `<a href="/podtorrent/login">Continue with PodTorrent</a>`);
}).listen(3000);
```

Add `http://localhost:3000/podtorrent/callback` as a return address, start it
with your own values and open `http://localhost:3000`:

```bash
PODTORRENT_APP_ID=app_... PODTORRENT_APP_SECRET=pts_... node server.mjs
```

## The steps

1. **Send the visitor to** `https://dashboard.podtorrent.com/connect` with the parameters above. All of them are required.
2. **They come back** to your return address with `code` and `state`, or with `error=access_denied`. Check that `state` is the one you sent.
3. **Swap the code** within 60 seconds with `POST /v1/connect/token`. It works once. The answer has `access_token` and `visitor`.
4. **Send requests** with both headers, `Authorization` and `x-podtorrent-app-secret`. One without the other is refused.

The token lasts 30 days. After that the visitor signs in again; there is no
refresh token. Keep it on your server.

| Request | Does |
| --- | --- |
| `GET /v1/connect/visitor` | [The visitor](script-reference.md#methods): what they can still spend here, and why they are blocked, if they are |
| `POST /v1/connect/disconnect` | Disconnects your website |

You can send [the same requests](script-reference.md#which-requests-you-can-send) as with the script.

## Errors

| Status and `code` | Meaning |
| --- | --- |
| 401 `not_connected` | Wrong secret, or the token has expired, the visitor disconnected, or the website is switched off. Sign the visitor in again |
| 402 `insufficient_credit` | Not enough credit |
| 402 `site_limit_reached` | The request would pass the visitor's monthly limit |
| 503 `no_machine` | No machine can take it now. Try again |

The token request answers in OAuth's own form: `{ "error": "invalid_grant", "error_description": "…" }`.

## If the secret leaks

Click **Make a new secret**. The old one stops working at once, so put the new
one on your server right away. Your visitors stay connected.
