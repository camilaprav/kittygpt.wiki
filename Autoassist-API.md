Welcome to the guide for KittyGPT's `autoassist()` feature! This API turns any web app into a **fully voice-interactable experience** with a single function call.

Let ChatGPT *see* the page, *click* elements, *fill* inputs, and *navigate* like a real user.

> ✨ Think of it as a smart layer that makes your SPA apps instantly voice-accessible.
>
> ⚠️ Requires a server to retrieve the real-time token, an unfortunate OpenAI API limitation.
> See [Deploying a Local Server](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) to get started quickly.

---

## 🔹 Basic Usage

```html
<body>
  <button id="start">Start Voice Assistant</button>
  <script type="module">
    import autoassist from 'https://esm.sh/@camilaprav/kittygpt/autoassist.js';

    document.querySelector('#start').onclick = async () => {
      await autoassist();
    };
  </script>
</body>
```

With just that, your app becomes navigable by voice!

ChatGPT will be able to:

- **Navigate** back/forward in history
- **Click** on buttons, links, inputs, etc.
- **Fill** text inputs by dictation
- **Select** dropdown options

---

## 🔹 How It Works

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

## 🔹 Extending with Custom Functions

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

## 🔹 Options

You can pass options directly to `autoassist(opt)` which are forwarded to `voicechat()`:

```js
autoassist({
  endpoint,   // 🌍 Voicechat endpoint (default: /voicechat)
  model,      // 🧠 Model (default: gpt-4o-realtime-preview)
  voice,      // 🎤 Voice (default: alloy)
  transcript, // 📈 Partial transcript callback (delta => ...)
  debug       // 🔎 Enable debug logging
})
```

---

## 💻 Server Requirements

Remember: `autoassist()` needs a server to retrieve the OpenAI real-time session token.

Use:

```bash
npx @camilaprav/kittygpt-serve
```

or roll your own using KittyGPT's provided Express middlewares.

See [Local Proxy & Hosting Guide](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) for details.

---

## 🧵 Real-world Uses

- Voice-enabling SPAs, dashboards, admin panels
- Accessibility helpers for complex apps
- Smart automation demos
- Companion features for video games, shopping sites, educational tools

---

Happy hacking! 🐾