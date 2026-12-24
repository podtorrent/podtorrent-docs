# Add PodTorrent to your website

Put a **Continue with PodTorrent** button on your website. Your visitors sign
in and use AI models there, and each one pays for their own requests from
their own PodTorrent credit. You need no server, no API key and no payment
setup, and it costs you nothing.

{% hint style="info" %}
**Preview.** This is built and tested, and is being rolled out. Until it is,
your dashboard has no **My websites** tab.
{% endhint %}

## 1. Add your website

1. Sign in at [dashboard.podtorrent.com](https://dashboard.podtorrent.com/#websites) with your email and open **My websites**.
2. Enter a **name**, which visitors see when they connect, and the **address** the button will be on, such as `https://example.com`.
3. Click **Add website** and copy the two lines it shows. They contain your app id (`app_…`), which isn't a secret.

`https://example.com` and `https://www.example.com` are two addresses. If your
site answers on both, add both under **Name and addresses**. To try it on your
own computer first, add `http://localhost:5500` as well.

## 2. Paste the button

Put the two lines where the button should be. This is a complete page; replace
`app_YOUR_ID` with your app id:

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Ask a model</title>

<script src="https://dashboard.podtorrent.com/connect/v1.js" data-app="app_YOUR_ID"></script>
<podtorrent-button></podtorrent-button>

<form id="ask">
  <input id="question" value="Say hello" aria-label="Your question">
  <button>Ask</button>
</form>
<p id="answer" aria-live="polite"></p>

<script>
  document.querySelector("#ask").addEventListener("submit", async (event) => {
    event.preventDefault();
    const answer = document.querySelector("#answer");
    answer.textContent = "…";
    try {
      const response = await PodTorrent.fetch("/v1/chat/completions", {
        method: "POST",
        body: JSON.stringify({
          model: "auto",
          messages: [{ role: "user", content: document.querySelector("#question").value }],
        }),
      });
      const result = await response.json();
      answer.textContent = result.choices[0].message.content;
    } catch (error) {
      answer.textContent = error.message; // written for visitors, so you can show it
    }
  });
</script>
</html>
```

To try it on your own computer, save it as `index.html`, run
`python3 -m http.server 5500` in the same folder and open
`http://localhost:5500`. Opening the file directly doesn't work, because the
page then has no address.

## 3. Try it as a visitor

1. Click **Continue with PodTorrent**. A PodTorrent window opens.
2. Sign in, choose a monthly limit and click **Connect**.
3. The button now shows what you can still spend. Click **Ask**.

You are a visitor like any other here, so your requests are paid from your own
credit. The button's menu has **Add credits** and **Disconnect**.

## What your visitors see

- They sign in with an email code. Where it is offered, they can use an account key instead, without an email.
- They choose the most your website may spend per month, from $1 to $1,000. We suggest $10.
- They pay the normal PodTorrent price. You add nothing to it and earn nothing from it.
- They can change the limit or disconnect at any time under **Connected sites** on their dashboard.

You never learn who they are. Your page gets an id that is different on every
website, the limit, what was spent on your website and what can still be spent there.

## See usage, or switch it off

**My websites** shows, for each website, how many visitors are connected, how
many paid requests they made and what they spent in total. It never shows
single visitors.

**Switch off** stops every request from your website at once. Switch it on
again and your visitors carry on without connecting again.

If you run machines on PodTorrent with the same account, they answer your
visitors first, [private ones](../operators/own-clients.md) included.

## Keep your visitors' credit safe

{% hint style="warning" %}
Any script on your page can use a connected visitor's credit there, up to
their monthly limit. That includes ads, trackers and anything that gets in
through a security hole. Load only scripts you trust.
{% endhint %}

If your visitors will set high limits, use [your own server](server.md)
instead, where a script on the page can't do this.

## If it doesn't work

| What you see | What to do |
| --- | --- |
| "This link doesn't match a connected site" | The page's address isn't one of your page addresses, or the website is switched off. Compare it with **Name and addresses**, including `www` and the port |
| "This window lost its link to…" | Your site sends the header `Cross-Origin-Opener-Policy: same-origin`. Use `same-origin-allow-popups` |
| "Your browser blocked the PodTorrent window" | Call `PodTorrent.fetch` or `PodTorrent.connect` straight from a click |
| Nothing appears where the button should be | Look in the browser's console. If your site has a content security policy, allow `https://dashboard.podtorrent.com` in `script-src` and `https://api.podtorrent.com` in `connect-src` |

## Next

- [Script reference](script-reference.md): images, streaming, events and error codes.
- [Use your own server](server.md)
