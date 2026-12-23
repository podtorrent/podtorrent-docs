# Operator dashboard

The operator console is a private web page for operators, at
[dashboard.podtorrent.com/operator](https://dashboard.podtorrent.com/operator). You sign in with your email, and you only ever see your own
data. It shows counts, timings and money, never prompts or answers.

It's kept apart from the client dashboard (`/`), where you can also spend
prepaid credits like any client. Switch between the two with **Operator
console** and **Client dashboard** at the top of the page.

## First sign-in

If you sign in with an email that has no node yet, the console shows **Set up
your node**: pick a node id (2 to 63 lower-case letters, digits and dashes; clients see it), click **Create node and get token**, and copy the
token (shown once). The same token view, with steps for the PodTorrent app or
the agent, appears after **Add node** and **New token**. See
[Get a node id and token](../getting-started/node-quickstart.md#first-get-a-node-id-and-token).

## What's on it

| Section (tab) | Shows |
| --- | --- |
| **Nodes** (Nodes) | Each node live: connected or not, agent version, tiers, and per model the precision, slots and free slots. Get or replace a node's token, [choose which clients it serves](#choose-which-clients-a-node-serves), and **Add node** to link another machine (self-serve operators: up to 5 nodes) |
| **Speed** (Nodes) | Per node and model: time to first token (median and 95th percentile), tokens per second per request, peak tokens per second, and peak tokens per second per watt |
| **Tokens and earnings** (Earnings) | Per day, node and model: requests, tokens, earnings from matched requests, and the value of unmatched ones |
| **Your earnings** (Accounts) | What your nodes earned and where the money came from: client payments, free credits or other sources, with a table per node. It doesn't change what you're owed |
| **Your clients** (Clients) | [Your clients' keys](own-clients.md): make and revoke them; per key, requests, tokens, billed amount and how much ran on your own nodes |

You can look back up to 90 days.

## Choose which clients a node serves

Some networks run on PodTorrent under their own name and domain, with their
own clients and model list. When the console offers one, you can choose, per
node, whose clients it serves. Nobody has to set this up for you.

- **When you create a node**, it serves PodTorrent unless you change it with
  the **Serves PodTorrent ▾** button next to the node id (in first sign-in
  and in **Add a node**). Type in the filter to narrow a long list; **Back to
  PodTorrent** undoes a pick.
- **For a node you already have**, click **Change** in the node's **Serves**
  column on the Nodes tab. It applies from the next request. The node keeps
  running with the same token, so you don't restart it or change its
  settings.

The machine needs nothing extra: the same token, manifest and agent or app.
It can connect to the default network address. A node serves one network at a
time, and its usage and earnings show on this console whichever one it serves.
Only nodes that serve PodTorrent can be [private](own-clients.md), because your
client keys are PodTorrent keys.

If the console shows no **Serves** button, PodTorrent is the only network on
offer and every node serves it.

## Tokens per watt

To see tokens per watt, declare your power draw at full load in the
manifest, node-wide or per model:

```json
{ "node": "example-node-01", "power_watts": 1400, "models": [ ... ] }
```

It's only used for this figure. Support for `power_watts` arrives in the
next agent release.
