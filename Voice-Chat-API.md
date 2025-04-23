Welcome to the guide for KittyGPT's `voicechat()` API! This API connects to OpenAI's **real-time voice endpoint** and allows you to build spoken interfaces with ChatGPT, in both **browsers** and **NodeJS**. Supports function calling and ChatGPT's output transcripts.

> ⚠️ Requires a server to retrieve the real-time token, an unfortunate OpenAI API limitation.
> See [Deploying a Local Server](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) to get started quickly.

---

## 🔹 Basic Usage (browser)

```html
<body>
  <button id="start">Start Voice Chat</button>
  <script type="module">
    import voicechat from 'https://esm.sh/@camilaprav/kittygpt/voicechat.js';

    document.querySelector('#start').onclick = async ev => {
      ev.target.disabled = true;
      let session = await voicechat();
      session.sysupdate({ main: `You're ChatGPT, a helpful voice assistant.` });
    };
  </script>
</body>
```

This connects to `/voicechat` (which must be proxied by a local server) and starts a WebRTC session with audio input and output.

This endpoint can be easily provisioned by running `npx @camilaprav/kittygpt-serve`, which works a lot like `npx serve` but includes completion and voice chat endpoints. So create a directory, write your `index.html` inside, and run `npx @camilaprav/kittygpt-serve` to have the demo working!

---

## 🔹 Basic Usage (NodeJS)

```bash
npm install @camilaprav/kittygpt
```

```js
import voicechat from '@camilaprav/kittygpt/voicechat.js';

let session = await voicechat({
  endpoint: 'http://localhost:3000/voicechat',
  debug: true, // just so you can tell when you can start talking
});

session.sysupdate({ main: `You're ChatGPT, a helpful voice assistant.` });
```

This also requires a proxy server to be running with the `/voicechat` endpoint.

You can also use `npx @camilaprav/kitty-serve` on a separate terminal tab for this purpose.

## 🔹 Function Calling

```html
<body>
  <button id="start" style="color: inherit">Start Voice Chat</button>
  <script type="module">
    import voicechat from 'https://esm.sh/@camilaprav/kittygpt/voicechat.js';

    document.querySelector('#start').onclick = async ev => {
      ev.target.disabled = true;

      let session = await voicechat({
        fns: {
          setBgColor: {
            parameters: {
              type: 'object',
              properties: {
                color: { type: 'string', description: 'CSS hex color' },
              },
              required: ['color'],
            },
            handler: ({ color }) => document.body.style.backgroundColor = color,
          },
          setTextColor: {
            parameters: {
              type: 'object',
              properties: {
                color: { type: 'string', description: 'CSS hex color' },
              },
              required: ['color'],
            },
            handler: ({ color }) => document.body.style.color = color,
          },
        }
      });

      session.sysupdate({ main: `You're ChatGPT, a helpful voice assistant.` });
    };
  </script>
</body>
```

Try asking it to change background or text colors to whatever you like!

---

## 🧩 Options Reference

```ts
voicechat({
  endpoint,     // 🌐 Token endpoint (default: "/voicechat")
  model,        // 🧠 Model name (default: "gpt-4o-realtime-preview")
  voice,        // 🎤 Voice name (default: "alloy")
  fns,          // 🧰 Function map: name -> { parameters, handler }
  transcript,   // 📝 Callback for streaming transcript (delta => ...)
  debug         // 🐞 Internal logs
})
```

Returns a session object with:

```ts
{
  sysupdate({ main, voice, ... }), // Update session instructions or tools
  setfns(fns),                     // Replace function handlers
  stop()                           // Cleanly stop session
}
```

## 🔧 Default Configs

You can override these defaults globally:

```js
voicechat.defaultEndpoint = '/voicechat';
voicechat.defaultModel = 'gpt-4o-realtime-preview';
voicechat.defaultVoice = 'alloy';
```

---

## 🛠️ Server Requirements

`voicechat()` needs a backend server to:

- Request a token from OpenAI's `/v1/realtime/sessions` endpoint
- Return it to the client securely (do **not** expose your API key in the browser!)

You can:

- Use `npx @camilaprav/kittygpt-serve` (zero-config)
- Or create your own Express server:

```js
import express from 'express';
import midvoicechat from '@camilaprav/kittygpt/middleware/voicechat.js';

const app = express();
app.get('/voicechat', midvoicechat);
app.listen(3000);
```

Be sure to define this in `.env` and load it with `dotenv`:

```
OPENAI_API_VOICECHAT_ENDPOINT=https://api.openai.com/v1/realtime/sessions
OPENAI_API_KEY=sk-🤫🤫🤫
```

---

## 🧠 Tips

- Works with or without function calling.
- Browser users must grant microphone access.
- NodeJS uses `mic` and `speaker` modules.
- Calls `fns[functionName].handler(args)` when tool calling completes.
- Call `session.stop()` to end cleanly and release mic/audio.

---

Happy hacking! 🐾