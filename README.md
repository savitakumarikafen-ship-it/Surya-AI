# Surya AI ☀️

A chat app with image generation, built as an installable PWA (Progressive Web App).

## What's inside
- `index.html` — the whole app (chat UI, sunrise splash animation, emoji picker, image attach, image generation)
- `manifest.json` — makes the app installable on a phone home screen
- `service-worker.js` — enables offline loading + install prompt
- `icon-192.png`, `icon-512.png` — app icons

## How chat works
The chat calls Claude (`claude-sonnet-4-6`) directly from the browser using the standard
Anthropic Messages API. It supports text, emoji, and image attachments (vision).

## How image generation works
Tap the 🍌 button to generate an image from your typed prompt using Google's
Gemini 2.5 Flash Image model (nicknamed "Nano Banana"). This requires your own
free Google AI Studio API key — get one at https://aistudio.google.com/apikey,
then paste it into ⚙️ Settings inside the app. Generated images are saved in the
chat history along with everything else.

## Installing it on your phone

1. Host these 5 files somewhere with HTTPS — the easiest free options are:
   - **GitHub Pages**: create a repo, upload the files, enable Pages in repo settings.
   - **Netlify / Vercel**: drag-and-drop the folder onto their dashboard (netlify.com/drop is instant, no account needed).
2. Open the hosted link on your phone in Chrome (Android) or Safari (iPhone).
3. Tap the browser menu → **"Add to Home Screen"** (iPhone) or **"Install app"** (Android).
   The app now opens full-screen from your home screen with its own icon, just like a native app.
4. Open ⚙️ Settings inside the app once and add:
   - Your Gemini API key (required for the 🍌 image generation button)
   - Your Anthropic API key (only needed if chat replies stop working once self-hosted —
     inside a Claude.ai preview, chat works automatically without a key)

## Notes
- Chat history (including generated/attached images) is saved on-device using local storage,
  so it stays between visits. Use the 🗑️ button to start a fresh chat.
- All API keys are stored only on your device, never sent anywhere except directly to
  Anthropic/Google when you use the app.
