# FertiBot improved version — deployment guide

## Files updated in this repository
- `index.html` — GitHub Pages frontend with the golden theme, multilingual UI, inorganic-fertilizer knowledge, photo preview and file upload.
- `api/worker.js` — Cloudflare Worker backend with fertilizer-specific instructions, Gemini requests and attachment handling.
- `wrangler.toml` — Worker configuration. The allowed website origin is `https://jebastin1107.github.io`.

## Cloudflare Worker
Your configured Worker URL is:

`https://frosty-glade-c23a.jebastin1107.workers.dev`

The frontend is configured to call this URL at `/api/chat`. Do not add `/api/chat` to the URL in `API_BASE_URL`.

The Gemini key must remain an encrypted Cloudflare Worker secret. From the repository root:

```bash
npx wrangler login
npx wrangler secret put GEMINI_API_KEY
npx wrangler deploy
```

The `GEMINI_API_KEY` secret must never be placed in `index.html`, `wrangler.toml` or the public GitHub repository.

## GitHub Pages
The updated `index.html` is in the repository root. GitHub Pages should publish the root folder from the `main` branch (or the branch selected in Settings → Pages). After the Pages build finishes, open:

`https://jebastin1107.github.io/fretiinfo/`

## Features
- Inorganic fertilizer information: Urea, DAP, SSP, MOP, ammonium sulphate and NPK grades.
- NPK nutrient roles and general crop/soil guidance.
- English, Tamil, Hindi and mixed-language support through the AI prompt.
- Photo preview and upload for JPG, PNG, WEBP and HEIC.
- Document upload for TXT, CSV, JSON and PDF.
- Offline fertilizer and agriculture answers if the AI service is unavailable.
- Fertilizer field rates are not guessed; use crop details, soil tests, local recommendations and product labels.

## Request and security flow
1. The browser sends the question, recent conversation and optional attachment to the Worker `POST /api/chat`.
2. The Worker checks the website origin, request size, message and attachment type.
3. The Worker reads `GEMINI_API_KEY` from Cloudflare's encrypted secret environment.
4. The Worker sends the request to Gemini using the `x-goog-api-key` header.
5. The Worker returns the generated answer to the browser.

This project does not implement end-user login, OAuth, access tokens, refresh tokens or user sessions. CORS is an origin restriction, not authentication. Configure Cloudflare rate limiting and usage alerts before sharing the public chatbot widely. Browser chat history is stored only in that browser and is not synced between devices.

A photo can suggest possible symptoms but cannot conclusively confirm a plant disease or nutrient deficiency. Confirm diagnoses and fertilizer application rates with local agricultural experts and soil-test results.