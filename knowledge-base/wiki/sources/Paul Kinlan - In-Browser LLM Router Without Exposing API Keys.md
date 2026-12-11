---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-04-paul-kinlan-in-browser-ai-router
source_title: "in-browser LLM router without exposing API keys to every page"
source_author: "Paul Kinlan"
source_url: "https://aifoc.us/in-browser-ai-router/"
tags:
  - source/summary
  - web-platform
  - security
  - api-keys
  - routing
source_ids:
  - src-2026-12-04-paul-kinlan-in-browser-ai-router
status: active
---

# In-Browser LLM Router Without Exposing API Keys

## Summary

[[Paul Kinlan]] describes the **Port Authority AI Router**, a personal open-source project whose
live router origin is `llmchannel.dev`. It lets a website call an LLM using the *visitor's* own
provider key without the site ever seeing that key. He starts from two options he considers
unacceptable for client-side LLM apps. One is a backend proxy, which means "paying for every visitor's
inference calls, operating a server, and securing a new proxy surface". The other is asking users to paste
keys into the page through escape hatches like `dangerouslyAllowBrowser`, "at which point every script running on your origin can read the raw key string".

The user saves keys once on `llmchannel.dev`. When another site calls the router, a popup shows "that
site's browser-verified origin". The user picks an account and model and sets "a request count and day limit".
The host site then gets a `MessagePort` that streams completions "without ever touching the API
key". "There is no backend API server and no server-side grant database". A Cloudflare Worker serves
only static HTML and JavaScript. He then builds a browser-only coding agent (Pi) on the same
channel. This is a first-person prototype account; it reports a hostile-site test suite and a live
"Attack Lab", but no independent audit.

## Key claims

### What the host gets

- `connect()` embeds a hidden `llmchannel.dev/frame.html` iframe. The host receives an
  OpenAI-shaped `ai.chat.completions.create()` proxied over the port through Hawser, a single-file
  `MessagePort` RPC library, with `{ only: ["chat.completions.create"] }`. Because `expose()` "blocks
  prototype walks, the host cannot widen the surface or inspect worker state".
- Authority stays on the router side. `chat.js` "ignores whatever `model` field the host passes".
  Hard request and token limits are enforced in `frame-worker.js`. Unsupported options are rejected
  explicitly. The router "never executes tools itself", returning `tool_calls` to the host "and
  counting each round-trip against the grant".
- "the key is plaintext in JavaScript in only two places, the input field on `llmchannel.dev/#add`
  when you first save an account and the call worker while a request is in flight."

### Why the handoff is complicated, and how it resists a hostile host

- Client-Side Storage Partitioning ("shipped in Chrome 115+, Firefox, and Safari") keys an embedded
  frame's storage by the top-level site too, so the iframe cannot read keys saved on
  `llmchannel.dev` directly. `postMessage` "is not partitioned", so the popup hands the grant to the
  iframe.
- Two typed channels: **Site ↔ Iframe** (host-created, untrusted, carrying prompts and streamed
  replies) and **Popup ↔ Iframe** (verified host origin, ephemeral public key, grant, encrypted key
  copy, `stop`). "Credentials, grants, encrypted key blobs, and control commands never cross a
  host-created port."
- The popup creates its `MessageChannel` in its own realm, where the host's monkey-patches do not exist.
  It posts to each `opener[i]` with `targetOrigin` pinned to `https://llmchannel.dev`, so the browser drops the
  message and port for decoy frames: `srcdoc`, `data:`, or sandboxed frames with an opaque `"null"`
  origin. Port transfer moves ownership, so the port never passes through the host.
- There are three further checks. The frame accepts "only one handshake from its parent" and ignores
  other origins. Control messages are separated from site ports. Both iframe and popup refuse nested
  frames and sandboxed or opaque origins. "If you find a bypass that slips past these checks, I want
  to know about it."

### Key custody and network confinement

- Keys are stored encrypted in IndexedDB under "a per-account, non-extractable 256-bit `AES-GCM`
  `CryptoKey`". On **Allow**, an ephemeral `ECDH` `P-256` key pair and `wrapKey`/`unwrapKey`
  (carrying key bytes "through an `HMAC` key") re-encrypt the key to the iframe without a plaintext
  string in the popup. Stated limit: "it does not stop XSS on `llmchannel.dev` itself because
  `wrapKey()` requires `extractable: true` on the transient handle."
- `frame.html`, `pick.html`, and `frame-worker.js` are served with `connect-src 'none'`. Decryption
  and outbound requests happen in a Dedicated Worker per provider. That worker carries its own CSP
  naming one endpoint, with five routes: Anthropic, OpenAI, OpenRouter, Gemini, and local Ollama. It also emits
  Chrome's draft WICG `Connection-Allowlist` header to cover preload, DNS-prefetch, WebRTC, and
  WebTransport gaps.
- Because "Worker CSP enforcement has varied across browser engines", the worker self-checks its
  policy and falls back to a locked-down hidden iframe if CSP is skipped. Safari lacks worker CSP,
  so "it's barely tested there".

### Agents on the same channel

- The demo grants are scoped to `https://aifoc.us`: "Chat gets 10 req and Pi gets 20 req".
- Pi uses the `pi` harness (`earendil-works/pi`). LLM execution and tool execution run on two different
  origins. The seven tools (`ls`, `read`, `edit`, `write`, `grep`, `delete`, `run_js`) and storage
  live in the host. `run_js` runs in `<iframe sandbox="allow-scripts">` without `allow-same-origin`
  and with CSP `default-src 'none'`, "denying network access, cookies, DOM access, and OPFS".
- Kinlan concedes that "The simplest and likely more secure option is to just always keep the
  `llmchannel.dev` window open". He chose the iframe because "I don't think people want a window just
  hanging around all the time" and adds "I might move back to that model".

## Why it matters

The design moves a vault pattern onto the open web. [[Agent Security and Governance]] already records an always-on
agent's credential proxy, which "injects real credentials into outgoing requests, so the agent
never holds them". Port Authority does the same between origins, using a browser-enforced origin
check instead of a server. The model choice, quota, and tool-call accounting sit with the key holder rather than the caller. That
also makes the router a natural place for the cost or latency routing Kinlan proposes as future
work, though he has built none of it. For [[Paul Kinlan]]'s earlier posts, it answers his own warning
that people "build their own bridges to the platform" by routing every site through one trusted origin.

## Tensions / open questions

- The threat model protects the key from the *host page*, not the key holder's origin: XSS on
  `llmchannel.dev` defeats it, and the whole scheme trusts one site ("trust me…").
- Per-request limits bound spend, not misuse. A host can send any prompt within the quota, and
  tool calls are executed by the host, so prompt injection against the host's agent is out of scope.
- Safari, the CSP fallback path, and the draft `Connection-Allowlist` header leave cross-browser
  guarantees uneven. The author's own "likely more secure" alternative suggests the iframe design
  trades safety for convenience.

## Affected pages

- [[Agent Security and Governance]]
- [[Paul Kinlan]]
- [[OpenRouter]]

## Raw capture

- [[knowledge-base/raw/sources/in-browser LLM router without exposing API keys to every page]]

## Citations

- Canonical URL: <https://aifoc.us/in-browser-ai-router/>
- By Paul Kinlan on aifoc.us, published December 4, 2026; captured December 5, 2026 (the captured
  link carried a `utm_source` tracking parameter, removed here). Source code is linked from the post
  (`PaulKinlan/port-authority`) and was not reviewed here.

## Related pages

- [[Paul Kinlan - My Voice Harness Is My New Operating System]]
- [[Paul Kinlan - My Chrome Extensions Are Just Prompts]]
- [[LLM-Native Extensible Software]]
- [[Model Routing]]
- [[Coding Agent Harness]]
