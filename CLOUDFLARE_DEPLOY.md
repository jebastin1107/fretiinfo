# FertiBot — Cloudflare Worker deployment

This project has two separate deployments:

- **Frontend:** GitHub Pages — https://jebastin1107.github.io/fretiinfo/
- **AI backend:** Cloudflare Worker — configured in `wrangler.toml`

The browser must call the Worker. The Gemini API key must stay in Cloudflare and must never be added to HTML, JavaScript, GitHub Actions logs, or a committed config file.

## 1. Requirements

- A Cloudflare account
- A Gemini API key
- Node.js and npm installed on your computer
- This repository cloned locally

## 2. Open the project folder

```bash
git clone https://github.com/jebastin1107/fretiinfo.git
cd fretiinfo
```

If you already have the repository, open its folder and pull the latest changes:

```bash
git pull origin main
```

## 3. Sign in to Cloudflare

```bash
npx wrangler login
```

A browser window opens. Sign in and authorize Wrangler.

## 4. Add the Gemini API key securely

Run:

```bash
npx wrangler secret put GEMINI_API_KEY
```

Paste your Gemini API key when Wrangler prompts you. The value is stored as an encrypted Worker secret. Do not put the key in `index.html` or `wrangler.toml`.

## 5. Deploy the Worker

From the repository root, run:

```bash
npx wrangler deploy --config wrangler.toml
```

The configuration deploys `api/worker.js` as the Worker named `fertibot-api`.

Expected Worker URL:

```
https://frosty-glade-c23a.jebastin1107.workers.dev
```

If Cloudflare displays a different Worker URL, update the `API_BASE_URL` constant near the top of the script in `index.html` to that base URL only. Do not append `/api/chat`.

## 6. Verify the backend

Open this health endpoint in a browser:

```
https://frosty-glade-c23a.jebastin1107.workers.dev/health
```

A configured service should return JSON similar to:

```json
{"ok":true,"configured":true,"model":"gemini-2.5-flash"}
```

If `configured` is false, add the secret again and redeploy.

## 7. Publish the frontend

In GitHub:

1. Open the repository **Settings → Pages**.
2. Set the source to **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**.
4. Save and wait for the Pages deployment to finish.

Frontend URL:

https://jebastin1107.github.io/fretiinfo/

## 8. Test these functions

- Send a normal text question.
- Press Enter to send; use Shift+Enter for a new line.
- Attach a JPG, PNG or WEBP crop photo and ask for an assessment.
- Attach a TXT, CSV, JSON or PDF document.
- Send a file without typing a separate question.
- Try a detailed fertilizer comparison in Tamil or English.
- Reload the page and check the Worker health status.

Photo uploads are resized and converted to JPEG in the browser. Keep uploads under 4 MB before selection. Supported document uploads are limited to 4 MB.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Send shows AI service unavailable | Open `/health`; confirm `configured:true` and check Cloudflare Worker logs |
| API key missing | Run `npx wrangler secret put GEMINI_API_KEY`, then deploy again |
| 404 from the Worker | Confirm the URL ends with `/api/chat` for chat requests; health checks use `/health` |
| CORS error | Confirm `ALLOWED_ORIGIN` in `wrangler.toml` is exactly `https://jebastin1107.github.io` |
| Photo not accepted | Use JPG, PNG or WEBP; convert HEIC/HEIF to JPG first |
| Document upload fails | Use TXT, CSV, JSON or PDF, smaller than 4 MB |
| Gemini quota error | Check Gemini API quota/billing and try again later |
| New frontend changes do not appear | Confirm GitHub Pages publishes `main /(root)`, then hard-refresh the page |

## Security notes

- `GEMINI_API_KEY` is a Cloudflare secret, not a frontend credential.
- This project does not implement user login or user access tokens. The public Worker endpoint can be called by anyone who knows its URL.
- CORS is a browser-origin policy, not authentication. Before sharing the chatbot publicly, configure Cloudflare rate limiting and usage alerts.
- Image-based plant assessments are suggestions, not laboratory diagnoses. Confirm fertilizer rates using soil tests, product labels and local agricultural recommendations.
