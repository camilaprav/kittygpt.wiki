Welcome to the guide for KittyGPT's `autoassist()` feature! This API turns any web app into a **fully voice-interactable experience** with a single function call.

Let ChatGPT *see* the page, *click* elements, *fill* inputs, and *navigate* like a real user.

> ✨ Think of it as a smart layer that makes your SPA apps instantly voice-accessible.
>
> ⚠️ Requires a server to retrieve the real-time token, an unfortunate OpenAI API limitation.
> See [Local Proxy & Hosting Guide](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) to get started quickly.

---

## 🔹 Basic Demo

```html
<body>
  <style>
    body {
      font-family: sans-serif;
      padding: 2rem;
      line-height: 1.5;
    }
    button, input, select {
      margin: 0.5rem 0;
      display: block;
    }
  </style>

  <script type="module">
    import autoassist from 'https://esm.sh/@camilaprav/kittygpt/autoassist.js';

    document.addEventListener('DOMContentLoaded', async () => {
      document.getElementById('start').addEventListener('click', async ev => {
        ev.target.disabled = true;
        let session = await autoassist();
        console.log('Voice session started.');
      });
    });
  </script>

  <h1>🐾 KittyGPT Autoassist Demo</h1>

  <p>Talk to ChatGPT! Try commands like:</p>
  <ul>
    <li>"Click the Submit button."</li>
    <li>"Select Banana from the fruit menu."</li>
    <li>"Type Hello World into the text box."</li>
    <li>"Go back" or "Go forward" (browser navigation).</li>
  </ul>

  <button id="start">🎙️ Start Voice Chat</button>

  <h2>Interactive Elements</h2>

  <input type="text" id="textbox" placeholder="Type here...">
  <select id="fruit">
    <option value="">--Select a fruit--</option>
    <option value="apple">Apple</option>
    <option value="banana">Banana</option>
    <option value="cherry">Cherry</option>
  </select>
  <button id="submit">Submit</button>

  <h2>Status</h2>
  <p id="status">No actions yet.</p>

  <script>
    document.getElementById('submit').addEventListener('click', () => {
      const text = document.getElementById('textbox').value;
      const fruit = document.getElementById('fruit').value;
      const status = `Submitted text: "${text}", selected fruit: "${fruit || 'none'}".`;
      document.getElementById('status').textContent = status;
    });
  </script>
</body>
```

With just that `autoassist()` call at the top, your entire app becomes navigable by voice!

ChatGPT will be able to:

- **Navigate** back/forward in history
- **Click** on buttons, links, inputs, etc.
- **Fill** text inputs by dictation
- **Select** dropdown options

---

## 🧐 How It Works

When you call `autoassist()`, KittyGPT will:

1. **Snapshot** your visible DOM into a compact description to preserve input token cost and avoid overwhelming ChatGPT.
2. **Map** interactive elements (buttons, links, inputs, selects).
3. **Sync** changes if the DOM updates (using MutationObserver).
4. **Expose** this information to ChatGPT via system instructions and available tools.

Then, when the user speaks naturally, ChatGPT will:

- Understand references to visible elements
- Propose clicks, fills, and selections accordingly
- Execute them via automatically created functions

---

## 🔧 Custom Functions

Want your app to expose *more* capabilities? `autoassist()` returns the underlying voicechat session, so you can call `session.sysupdate()` to add custom tools!

```js
let session = await autoassist();
session.sysupdate(null, {
  reloadPage: {
    handler: () => location.reload()
  },
  logoutUser: {
    handler: () => console.log('Simulate logout here.')
  }
});
```

You can also call `session.sysupdate({ ... })` to manage custom instructions anytime, just like the [Voice Chat API](https://github.com/camilaprav/kittygpt/wiki/Voice-Chat-API).

---

## 🧩 Options Reference

You can pass options directly to `autoassist(opt)` which are forwarded to `voicechat()`:

```js
autoassist({
  endpoint,   // 🌍 Voicechat endpoint (default: /voicechat)
  model,      // 🧠 Model (default: gpt-4o-realtime-preview)
  voice,      // 🎤 Voice (default: alloy)
  silent,     // 🤫 Disables verbal function call confirmations
  transcript, // 📈 Partial transcript callback (delta => ...)
  debug       // 🔎 Enable debug logging
})
```

_Note: Beware of a peculiarity of OpenAI's API that makes it so that `silent: true` also makes it only execute one action at a time. It doesn't allow multiple requests in a single stream of speech._

---

## 💻 Server Requirements

Remember: `autoassist()` needs a server to retrieve the OpenAI real-time session token.

Use:

```bash
npx @camilaprav/kittygpt-serve
```

or roll your own using KittyGPT's provided Express middlewares.

See [Deploying a Local Server](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) for details.

---

## 🧵 Real-world Uses

- Voice-enabling SPAs, dashboards, admin panels
- Accessibility helpers for complex apps
- Smart automation demos
- Companion features for video games, shopping sites, educational tools

---

Happy hacking! 🐾