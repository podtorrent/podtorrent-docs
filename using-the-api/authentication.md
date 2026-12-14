# Authentication

Send your API key as a bearer token on every `/v1/` request:

```http
Authorization: Bearer pt_...
```

* Keys start with `pt_`. Make one yourself in the
  [dashboard](https://dashboard.podtorrent.com/#keys) under **API keys**:
  sign in with your email, and your first sign-in creates your account.
* We store only a hash of your key, so it's shown once and we can't show it
  to you again. If you lose it, revoke it in the dashboard and make a new one.
* An operator can also give you a key for its own nodes. See
  [Your own clients](../operators/own-clients.md).
* A key can have limits on requests per minute and tokens per day. See
  [Errors and limits](errors-and-limits.md#quotas).

A missing, unknown or disabled key gets a `401` with type
`authentication_error`.

{% hint style="warning" %}
Treat the key like a password. Keep it on your server and out of browser or
mobile app code.
{% endhint %}
