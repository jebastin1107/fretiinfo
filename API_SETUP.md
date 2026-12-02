# FertiBot secure AI backend

## Current architecture

The GitHub Pages site is a static frontend. It must never contain a Gemini API key.
The Cloudflare Worker is the private server-side boundary:

1. Browser sends a question, recent chat context and optional attachment to `POST /api/chat`.
2. Worker checks the request, allowed website origin, message size and attachment type.
3. Worker reads `GEMINI_API_KEY` from its encrypted secret environment.
4. Worker calls Gemini and returns only the answer to the browser.
5. The browser stores chat history locally. No Google API key or Google access token is sent to the browser.

## Authentication and credentials

This first backend version uses a server-side API key, not end-user login.
There is no OAuth flow, user access token, refresh token, or session token in the current implementation. CORS restricts browser origins but is not authentication. Because a public website can be called by anyone, configure Cloudflare rate limiting and usage alerts before sharing widely. Add a proper user sign-in layer only if private accounts or cross-device history are required.

The Gemini key is sent from the Worker to Google in the `x-goog-api-key` request header. It is stored as a Cloudflare Worker secret. Never put it in `index.html`, GitHub Actions logs, `wrangler.toml`, or a public repository.

## Deploy the Worker

1. Create/sign in to a Cloudflare account and install Wrangler.
2. From the repository root run `npx wrangler login`.
3. Set the secret: `npx wrangler secret put GEMINI_API_KEY`.
4. Deploy: `npx wrangler deploy`.
5. Copy the deployed Worker URL, for example `https://fertibot-api.<your-subdomain>.workers.dev`.
6. Set that URL in the FertiBot frontend configuration as `API_BASE_URL`.
7. Keep `ALLOWED_ORIGIN` set to `https://jebastin1107.github.io` (or your exact custom domain).

## Request body

```json
{
  "message": "Why are my tomato leaves turning yellow?",
  "history": [
    { "role": "user", "text": "I grow tomato." },
    { "role": "model", "text": "Which growth stage?" }
  ],
  "attachment": {
    "mimeType": "image/jpeg",
    "data": "BASE64_WITHOUT_DATA_URL_PREFIX"
  }
}
```

The optional attachment supports JPG, PNG, WEBP, HEIC, TXT, CSV and JSON. Images are sent to the model for visual assessment; text files are supplied as reference content. A photo can suggest symptoms but cannot conclusively verify a plant disease or nutrient deficiency.

## GitHub Pages deployment

The frontend remains on GitHub Pages. After the backend URL is configured:
1. Commit the frontend changes to the deployment branch.
2. Confirm repository Settings → Pages points to the intended branch/folder.
3. Wait for the Pages deployment action to complete.
4. Open the live site and test text, image, file, multilingual and mobile flows.
5. Check Worker logs and quota/rate-limit behaviour without logging secrets or private file contents.

## Important limits

- Chat history is stored in the current browser only; it is not synced between devices.
- This backend does not implement user accounts.
- The browser file picker should restrict file types and size; the Worker independently validates them.
- The app must show an offline/error message if the Worker URL is missing or the AI service is unavailable.
