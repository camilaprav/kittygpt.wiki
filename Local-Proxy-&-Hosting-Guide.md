This guide walks you through setting up a **local server proxy** to host your own KittyGPT-powered experiences, including support for `/completion` and `/voicechat` (used by autoassist) endpoints.

Whether you're demoing locally or building your own extensions, this is the quickest way to get up and running.

---

## 🚀 Quickstart with `npx`

Create a `.env` file in the root of your project (or use shell env vars). Include at least your endpoints and OpenAI API key:

```env
OPENAI_API_COMPLETIONS_ENDPOINT=https://api.openai.com/v1/chat/completions
OPENAI_API_VOICECHAT_ENDPOINT=https://api.openai.com/v1/realtime/sessions
OPENAI_API_KEY=sk-🤫🤫🤫
```

With that in place, KittyGPT comes with a built-in local server tool. Just run:

```bash
npx @camilaprav/kittygpt-serve
```

Based on legendary `npx serve`, this will:

* Serve your current directory as static files (like `index.html`)
* Proxy requests to `/completion` and `/voicechat`
* Automatically serve required assets like `meSpeak.js` (for [`session.prompt()`](https://github.com/camilaprav/kittygpt/wiki/Voice-Chat-API#-sysupdate--prompt))

Almost no configuration needed — it just works out of the box!

## 🛠️ Hosting Frontend Demos

Put your HTML files (e.g. voicechat or autoassist demos) in a directory and run:

```bash
npx @camilaprav/kittygpt-serve
```

Then open your browser at:

```
http://localhost:3000
```

Your demos will work right away with voice, completion, and function calling — no extra setup required.

---

## 🧩 Rolling Your Own Server (Express Middlewares)

If you want to integrate KittyGPT into your own custom server setup, use the included Express middlewares.

First, install the packages:

```bash
npm install @camilaprav/kittygpt dotenv express
```

Then set up your server like so:

```js
import express from 'express';
import midcompletion from '@camilaprav/kittygpt/middleware/completion.js';
import midvoicechat from '@camilaprav/kittygpt/middleware/voicechat.js';
import dotenv from 'dotenv';

dotenv.config();
let app = express();

// Optional: Serve static frontend
app.use(express.static('public'));

// Enable JSON parsing (important!)
app.use(express.json());

// Add KittyGPT proxy endpoints
app.use('/completion', completionMiddleware());
app.use('/voicechat', voicechatMiddleware());

app.listen(3000, () => console.log('Proxy listening on http://localhost:3000'));
```

## 🧠 Troubleshooting

* **Missing API key?** Ensure `.env` has `OPENAI_API_KEY`
* **Port conflict?** Use `PORT=4000 npx @camilaprav/kittygpt-serve`
* **Voice not working?** Check browser mic permissions and your OpenAI credits
* **`session.prompt()` not working?**: Ensure `meSpeak.js` and related files are served and included correctly in your HTML before calling `session.prompt()`

## 📦 Deploying Remotely

KittyGPT's middlewares are fully compatible with most Node hosting platforms (Render, Railway, Vercel, etc). Just:

1. Add your `.env`
2. Include a static frontend (if needed)
3. Use the Express middleware setup

---

Happy hacking! 🐾