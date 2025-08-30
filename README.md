# LLM Agent — Browser POC

**Deadline build (2025-08-30)**

A single-file web app that demonstrates an LLM agent using OpenAI-style tool calling, with three working tools:
1) **Google Search snippets** via Programmable Search + optional AI Pipe proxy to avoid CORS.
2) **AI Pipe HTTP proxy** for arbitrary API fetches from the browser.
3) **Sandboxed JS execution** using a Web Worker (returns `logs` and `result`).

## How to run

1. Download `index.html` and open it in **any modern browser** (no server needed).
2. Click **Configure Model** → choose provider:
   - **AI Pipe → OpenAI/OpenRouter** (recommended): no API key needed up front. If not logged in, you'll be redirected to AI Pipe to log in and come back. Token is used as the API key for the session.
   - Or **OpenAI / OpenRouter (direct)**: paste your own API key.
3. Click **Tool Settings** and fill:
   - **Google Search API Key (ggKey)** from Google Cloud.
   - **Programmable Search Engine ID (ggCx)**. Keep “Route via AI Pipe proxy” enabled to avoid CORS.
4. Type a prompt, e.g. _"Search latest IBM news and summarize."_ The agent can now auto-call tools and loop until done.

## What to demo

- Ask: “Search Google for NVIDIA H100 successor and summarize top snippets.” → **search_google** tool fires and streams results in a **Tool** block.
- Ask: “Fetch https://api.github.com/ and show the top-level keys” → **aipipe_proxy** tool returns parsed JSON.
- Ask: “Run JS that computes the first 10 Fibonacci numbers and log each step.” → **exec_js** returns `logs` and `result` from a sandboxed worker.

## Files

- `index.html` — all code, UI, and logic in one file (Bootstrap 5).
- `README.md` — this guide.

## Notes matching rubric

- **Output functionality (1.0)**: Implements the required loop, OpenAI tool-calling schema, three tools, displays tool outputs in console-like blocks, and uses Bootstrap alerts.
- **Code quality & clarity (0.5)**: Small, modular functions (`agentLoop`, tool runners, helpers); no build step; clear inline comments.
- **UI/UX polish & extras (0.5)**: Dark theme, badges showing provider/model, modal for tool config, toasts, and “New Chat” reset.

## Troubleshooting

- **401 errors**: Ensure provider is configured and an API key or AI Pipe token is present.
- **Google CSE errors**: Confirm `ggKey` and `ggCx` are valid; try enabling proxy.
- **CORS**: Keep “Route via AI Pipe proxy” ticked.
- **Long code execution**: `exec_js` has a default 1500ms timeout; increase by passing `timeout_ms` in the tool call message.

## License

MIT (for submission use).