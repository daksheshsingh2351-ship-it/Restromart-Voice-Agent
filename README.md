<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/26845a3f-30b2-4ff9-be23-05859c50a3d5

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Deploy to Vercel

Import this repository in Vercel and keep the detected Vite build settings. The
`api/[...path].ts` function serves the Express API and `/api/live` WebSocket.

Configure these environment variables in the Vercel project settings:

- `GEMINI_API_KEY` for AI chat, voice, and speech features.
- `DATABASE_URL` for durable PostgreSQL persistence. Without it, writes use
  instance-local memory and are not durable across serverless invocations.
- `APP_URL` as the deployed site origin (for example,
  `https://your-project.vercel.app`) for callback and payment URLs.

`RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` are optional; without them checkout
runs in demo mode. Vercel WebSocket connections are limited by the function
maximum duration (configured here as 300 seconds).
