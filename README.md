# FertiBot 🌱

Agriculture-focused multilingual assistant for crop nutrition, soil health, fertilizers, vermicompost and sustainable farming.

## Frontend

Static HTML/CSS/JavaScript hosted on GitHub Pages. Includes local chat history, English/Tamil/Hindi prompts, typo-tolerant intent hints, attachment support, image assessment, responsive layout and offline fallback.

## Live AI

The frontend calls a separately deployed Cloudflare Worker. See [API_SETUP.md](API_SETUP.md) for credentials, request flow, setup and deployment.

**Never commit API keys or tokens.** Store the Gemini key as a Cloudflare Worker secret.

## Deploy

1. Follow the step-by-step [Cloudflare deployment guide](CLOUDFLARE_DEPLOY.md).
2. Configure and deploy the Worker using `API_SETUP.md`.
2. Set the Worker URL in the frontend's `API_BASE_URL` constant.
3. Deploy the static site through GitHub Pages from the repository's selected branch.

## Scope and limitations

FertiBot provides educational agricultural guidance. Image assessments are not laboratory diagnoses. Field application rates require crop, stage, local context and soil-test information.
