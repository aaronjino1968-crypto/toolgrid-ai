# ToolGrid Bot

A mobile-friendly AI chat frontend using a Cloudflare Worker as a secure Gemini API proxy.

## Files

- `index.html` — application UI and chat logic
- `manifest.json` — installable web app metadata
- `sw.js` — basic same-origin app-shell cache

## Deploy on GitHub Pages

1. Create a GitHub repository named `toolgrid-bot`.
2. Upload these three files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## AI backend configuration

The frontend sends a POST request to:

`https://toolgrid-bot-api.aaronjino1968.workers.dev/`

Request JSON:

```json
{"message":"Hello"}
```

Expected response JSON:

```json
{"reply":"Hello! How can I help?"}
```

The Cloudflare Worker must keep the Gemini API key in a Worker secret named `GEMINI_API_KEY`. Never put that key in `index.html`, GitHub, or any public repository.

The Worker must allow browser requests from the published GitHub Pages origin (CORS) and handle `OPTIONS` preflight requests. The model and Gemini API request format are configured in the Worker, not in this frontend.

## Image generation

The current Worker contract supports text chat (`{message}` → `{reply}`). Gemini image generation is not wired into this frontend yet; it requires a separate image-generation route and corresponding Worker implementation. Do not paste a Gemini key into the browser to enable it.

## Local testing

Open `index.html` in a local development server or use the Acode preview. Some browser features, including service workers, require HTTPS or localhost. Chat history is stored in the browser on the device.

## Privacy

Conversation history is saved in this browser's `localStorage`. Clearing browser site data removes it. Messages are sent to the configured Cloudflare Worker for AI responses.
