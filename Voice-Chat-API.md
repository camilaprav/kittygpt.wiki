Welcome to the guide for KittyGPT's `voicechat()` API! This API connects to OpenAI's **real-time voice endpoint** and allows you to build spoken interfaces with ChatGPT, in both **browsers** and **NodeJS**. Supports function calling and ChatGPT's output transcripts.

> ⚠️ Requires a server to retrieve the real-time token, an unfortunate OpenAI API limitation.
> See [Local Proxy & Hosting Guide](https://github.com/camilaprav/kittygpt/wiki/Local-Proxy-&-Hosting-Guide) to get started quickly.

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

      let session = await voicechat();

      session.sysupdate({ main: `You're ChatGPT, a helpful voice assistant.` }, {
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
      });
    };
  </script>
</body>

```

Try asking it to change background or text colors to whatever you like!

Next to the `handler` parameter, which defines the function to be automatically called when ChatGPT sends a function call command to KittyGPT, you can also add a `respond: false` parameter. It defaults to `true`, which automatically prompts ChatGPT to create a response to the successful function call execution. For example ChatGPT will say "OK, I changed the background color to blue. How does that look?"

If you provide `respond: false`, the function will still be executed, but ChatGPT will remain completely silent about it, which can be what you want or crucial if your function call triggers a `prompt()` function call to ask something to ChatGPT. That would interrupt its response midway, causing an unnatural conversation flow that sounds like a glitch.

You may also return `respond: true/false` from the function itself to override it.

## 🔹 `sysupdate()` + `prompt()`

```html
<body>
  <button id="start" style="color: inherit">Start Voice Chat</button>
  <script src="mespeak/mespeak.js"></script>
  <script>
    meSpeak.loadVoice("voices/en/en-us.json", (success, err) => {
      if (!success) throw new Error(err);
    });
  </script>
  <script type="module">
    import voicechat from 'https://esm.sh/@camilaprav/kittygpt/voicechat.js';

    document.querySelector('#start').onclick = async ev => {
      ev.target.disabled = true;
      let session = await voicechat();

      session.sysupdate({
        main: `You're ChatGPT, a helpful voice assistant embedded in an action video-game.`,
        playerHealth: '10/100', // simulate critical conditions
      });

      session.prompt(`Warn the player about an enemy fast approaching.`);
    };
  </script>
</body>
```

After hearing the warning, try asking whether you should tank the enemy of take cover. It will most likely recommend taking cover, mentioning your critical health condition.

`sysupdate()` is a function used to manage instructions in ChatGPT's context memory and/or live update its available functions. It does not produce a response from ChatGPT, but if the user asks a question about it, it will respond accordingly.

To programatically prompt ChatGPT instead of expecting the user to say the right things at the right time, you can use the `prompt()` function, which synthesizes the provided message string and silently injects it into the microphone stream without playing it back to the user, so ChatGPT hears it but the user doesn't. Perfect for usages like the one in the demo.

This demo (as well as the function `prompt()`) requires a server serving `meSpeak.js` and for it to be fully loaded on the page before calling `prompt()`. Since `meSpeak.js` is not CDN-friendly, I've bundled it in `kittygpt-serve`, so if you run that demo HTML from a directory running `npx @camilaprav/kittygpt-serve`, it should work.

If you're rolling your own server, you'll need to host `meSpeak.js` files yourself. You can download them from the official website: https://www.masswerk.at/mespeak/ 

---

## 🧩 API Reference

```js
let session = await voicechat({
  endpoint,     // 🌐 Token endpoint (default: "/voicechat")
  model,        // 🧠 Model name (default: "gpt-4o-realtime-preview")
  voice,        // 🎤 Voice name (default: "alloy")
  transcript,   // 📝 Callback for streaming transcript (chunk => ...)
  debug         // 🐞 Internal logs
})
```

Returns a session object with:

```ts
{
  sysupdate(instructions, fns), // 🔧 Update session instructions or tools
  prompt(msg, polite = false),  // 🎤 Sends a synthesized prompt to ChatGPT over the audio channel, silently simulating user speech
  stop()                        // ❌ Cleanly stop session
}
```

### 🔹 `sysupdate()`

The `instructions` argument to `sysupdate()` is a simple key-value JavaScript object where the keys are instruction identifiers and the values are the ChatGPT instructions themselves. This allows future calls to `sysupdate()` to easily add new instructions, update or remove old ones by setting the value to updated strings or `null`.

The `fns` argument to `sysupdate()` is a key-value JavaScript object where the keys are function names as ChatGPT will see them, and the value is an object of the form:

```js
{
  description,       // Optional: A description that helps ChatGPT know what it does and when to call it
  parameters: {      // Optional: If the function takes parameters, you need to specify them here
    type: 'object',  // Fixed: The ChatGPT API always expect this one
    properties,      // A standard properties descriptor object, just like the ones from the Completions API
    required,        // Optional: An array specifying which properties are mandatory
  },
  handler,           // Your function call handler; will be called with an object containing the arguments ChatGPT provided
  respond,           // Whether to verbally confirm the function execution or do it silently
}
```

Your `handler` functions don't need to return anything, but if they do, the following object format is expected:

```js
{
  success, // Optional: Whether the function executed successfully
  error,   // Optional: Together with `success: false`, this allows ChatGPT to understand and maybe inform the user what went wrong
  respond, // Optional: Whether to verbally confirm the function execution or do it silently; overrides `respond` from the function descriptor above
}
```

If your `handler` throws, `respond` is ignored (considered `true`) and `{ success: false, error: err.message }` are sent to ChatGPT, so it can inform the user about the error, ask about retrying or retrying automatically with different arguments if it thinks that's gonna help.

### 🔹 `prompt()`

Passing `true` to the `polite` flag (second argument of `prompt()` function) enables polite mode, which monitors microphone noise levels and aborts synthesis in case enough noise is detected, meaning most likely the user started talking while synthesis was in progress. Without this flag, the synthesized message usually takes precedence over whatever the user happens to say during it, which is a good default but can easily be overridden.

## 🔧 Default Configs

You can override these defaults globally:

```js
voicechat.defaultEndpoint = '/voicechat';
voicechat.defaultModel = 'gpt-4o-realtime-preview';
voicechat.defaultVoice = 'alloy';
```

## 🧠 Tips

- Works with or without function calling.
- Browser users must grant microphone access.
- NodeJS uses `mic` and `speaker` modules.
- Calls `fns[functionName].handler(args)` when tool calling completes.
- Call `session.stop()` to end cleanly and release mic/audio.

---

Happy hacking! 🐾