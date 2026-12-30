---
title: "How to Call an MCP Server From Your Backend With fetch"
source: "https://benenewton.com/blog/call-mcp-server-from-server-code?utm_source=tldrai"
author:
  - "[[Ben Newton]]"
published: 2026-12-25
created: 2026-12-30
description: "Call an MCP tool from server code with one fetch and a bearer token, no SDK or agent. Plus which servers it won't work on and what to lock down first."
tags:
  - "clippings"
---
## I Never Thought to Call an MCP Server From My Own Code

It takes a plain POST, so your backend can use it too. Here's the fetch call, the servers it won't work on, and what to lock down first.

![I Never Thought to Call an MCP Server From My Own Code](https://benenewton.com/api/display-image?src=https%3A%2F%2Fiizonjzcppyrrwfitwxj.supabase.co%2Fstorage%2Fv1%2Fobject%2Fpublic%2Fsite-assets%2Fec149738-d388-44e3-bcd0-cbe2440807ac%2Fgenerated%2Fd20bedf6-c063-40fa-8efd-fd6856c898ae%2Fhero-call-mcp-server-from-server-code-1798083306329.webp&s=hero)

I was looking at a code sample for [VitalWall](https://vitalwall.com/), my live wall product, and one line stopped me. It showed a server posting a cleared payment to a wall, and the URL in the `fetch` was the MCP endpoint.

Using the MCP URL in the code itself is just something I never considered. I have MCP servers on [BlackOps](https://benenewton.com/blog/i-published-an-mcp-for-blackops-center-heres-what-you-can-do-with-it) and on VitalWall, and in my head those URLs belonged to agents. You give one to Claude, Claude gets some tools, and that's the end of it.

An MCP server on the web takes a plain POST with some JSON in it. Any backend can send that, with no SDK and no model involved.

## What the call looks like

Start by asking the server what it can do. This is the test from [VitalWall's MCP docs](https://vitalwall.com/docs/mcp):

```bash
curl -s https://vitalwall.com/mcp \
  -H "Authorization: Bearer YOUR_VITALWALL_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

You get back every tool with its name, a description and a schema for its inputs. So the reference comes straight from the server you're about to call.

Calling a tool is the same POST with a different method. Here's a small helper in TypeScript, on Node 18 or newer:

```ts
async function callTool(name: string, args: Record<string, unknown>) {
  const res = await fetch('https://vitalwall.com/mcp', {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.VITALWALL_TOKEN}`,
      'Content-Type': 'application/json',
      Accept: 'application/json, text/event-stream',
    },
    body: JSON.stringify({
      jsonrpc: '2.0',
      id: 1,
      method: 'tools/call',
      params: { name, arguments: args },
    }),
    signal: AbortSignal.timeout(5000),
  });
  if (!res.ok) throw new Error(`MCP call failed: HTTP ${res.status}`);
  const { result, error } = await res.json();
  if (error) throw new Error(error.message);
  if (result.isError) throw new Error(result.content[0].text);
  return result;
}
```

And this is the payment:

```ts
await callTool('post_item', {
  wall_id: process.env.WALL_ID,
  content: 'Payment cleared: $129.00',
});
```

`post_item` is the tool, and `wall_id` and `content` are the two arguments it requires. The token stays in the server's environment and never gets near the page.

The `isError` line is easy to miss. A tool can fail and still hand you an HTTP 200. Send a wrong wall ID, or a token without the right scope, and you get a normal response with `isError: true` inside it. MCP does that on purpose so a model can read the message and try again. If your code only checks `res.ok`, the post fails and your logs say it went fine.

## When I'd use it

I'd use it when there's nothing to decide. A payment cleared, so post it. Put an agent in the middle and you've added a model call, a wait and a chance it picks the wrong tool, all to run a line you already knew you wanted.

The agent still gets the same tool. Ask Claude to put a note on the wall and it goes through `post_item`. Your payment webhook goes through that same `post_item`.

<svg viewBox="0 0 420 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="An agent and your server code both send a POST to the same MCP endpoint. The endpoint checks the token and the inputs, runs post_item, and the card shows on the wall." style="display:block;width:100%;height:auto;max-width:520px;margin:0 auto;font-family:Inter,system-ui,sans-serif"><rect x="0" y="0" width="420" height="430" rx="14" fill="#0f1b2d"></rect><g fill="none" stroke="#5f7694" stroke-width="2"><path d="M108 112 V140 H190 V164"></path><path d="M312 112 V140 H230 V164"></path><path d="M210 248 V276"></path><path d="M210 336 V364"></path></g><g fill="#5f7694"><path d="M184 162 h12 l-6 9 z"></path><path d="M224 162 h12 l-6 9 z"></path><path d="M204 274 h12 l-6 9 z"></path><path d="M204 362 h12 l-6 9 z"></path></g><rect x="20" y="28" width="176" height="84" rx="10" fill="#1b2c45" stroke="#3b5376"></rect><rect x="224" y="28" width="176" height="84" rx="10" fill="#2b2118" stroke="#f97316" stroke-width="2"></rect><rect x="60" y="172" width="300" height="76" rx="10" fill="#1b2c45" stroke="#3b5376"></rect><rect x="110" y="284" width="200" height="52" rx="10" fill="#1b2c45" stroke="#3b5376"></rect><rect x="110" y="372" width="200" height="40" rx="10" fill="#1b2c45" stroke="#3b5376"></rect><g text-anchor="middle" fill="#ffffff" font-size="16" font-weight="600"><text x="108" y="64">An agent</text> <text x="312" y="64">Your server code</text> <text x="210" y="203">POST /mcp</text> <text x="210" y="315" font-family="ui-monospace,Menlo,monospace">post_item</text> <text x="210" y="397">Card on the wall</text></g> <g text-anchor="middle" fill="#b9c7da" font-size="13"><text x="108" y="88">the model picks the tool</text> <text x="312" y="88">you name the tool</text> <text x="210" y="228">same token rules, same input checks</text></g></svg>

*Same endpoint and same tool, whether an agent or your own code makes the call.*

If a product has a real REST API that does what you need, use that. This is for when the MCP server exists and the REST API doesn't, or it's missing the one thing you want.

It works from the other side too. If you built an MCP server for agents, you've probably already done the sign-in, the input checks and the list of everything it can do. That's most of an API, and it's sitting there.

## One POST won't work on every server

VitalWall's server keeps no sessions and answers in plain JSON, so that function covers it. Other servers are pickier, and it depends on which version of the MCP spec they follow.

- **[2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) and older:** The spec wants an `initialize` request first, then an `initialized` notification. The server can give you a session ID during that handshake and turn away any call that doesn't send it back.
- **[2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http):** The handshake and the sessions are gone, and every call stands on its own. That's great for server code, but each call has to carry `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name` headers, plus the version and client capabilities in a `_meta` block in the body. VitalWall is still on the older versions, so leave those off there.

On both, the server picks whether to answer in JSON or as an event stream, which is why the `Accept` header lists the two. The function above only reads JSON. If `res.json()` chokes on something that starts with `data:`, the server sent a stream.

Once you're dealing with sessions or streams, use the [official TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) and let it handle them.

Check the sign-in before any of this. Some MCP servers only take OAuth, and a cron job can't click Allow. You want one that gives you an API token.

## What to lock down first

The next thing I asked was what I wasn't thinking of on security. This is the list I'd go through before it runs in production, whether you're calling someone else's server or running your own.

- **An agent might read what you post.** Text your server sends through a tool today can land in some agent's context tomorrow, and text can carry instructions. Build the message from fields you control, like the amount and an order number, and leave out anything a customer typed. If you run the server, tell the agent which parts came from outside.
- **Give each job its own token.** Pick the smallest scope that works, so you can kill one token without breaking everything else. VitalWall splits scopes into Read Walls, Write Items and Manage Walls. A payment server needs Write Items and nothing else.
- **Check permission on every call.** This one is for the server side. Look at the scope and at who owns the wall (or the record, or whatever it is) each time a tool runs. Checking once when a client connects won't cover you, and on the newest spec there's no session to hang that check on.
- **Retries can run the tool twice.** If the call worked and the response got lost, your retry does it again. The `id` in the JSON won't save you, because all it does is match a response to its request. The tool needs its own argument for a unique ID, and it has to ignore repeats. If it doesn't have one, leave the automatic retry off.
- **Tool names can't change quietly anymore.** An agent reads the tool list and works with whatever is there. Code with a tool name typed into it breaks the day somebody renames it.

## Try it on a tool you already use

Take an MCP server you already have a token for and run `tools/list` against it. Then look for a tool you keep asking an agent to run with the same arguments every time. That one can be a function call.

If you want to see the payment version, VitalWall has a [backend events demo](https://vitalwall.com/demos/backend-events) where you press a button and a server posts to a wall, and a [walkthrough](https://blog.vitalwall.com/blog/how-to-post-to-a-live-wall-from-your-backend) that covers making the write-only token.

For the agent side of the same idea, here's how I use a [GA4 MCP server in Claude](https://www.benenewton.com/blog/google-analytics-in-claude-ga4-mcp) to ask about my site's traffic without leaving the chat.

### Give ChatGPT, Claude and your other agents one memory they all read

BlackOps gives every agent you run one knowledge base: the same brains, kept as plain Markdown notes you own.

[One knowledge base for every agent](https://www.blackopscenter.com/for/ai-agents?utm_source=benenewton.com&utm_medium=blog&utm_campaign=agent-posts&utm_content=call-mcp-server-from-server-code)

Follow on X: [@BlackOpsTools](https://x.com/intent/follow?screen_name=BlackOpsTools) and [@BenENewton](https://x.com/intent/follow?screen_name=BenENewton)