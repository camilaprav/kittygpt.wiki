# 🧠 Using the Completion API

Welcome to the detailed guide for `kittygpt`'s `completion()` API! This page covers everything you need to know to send ChatGPT completion logs, handle streaming responses, and tap into powerful features like function calling and custom logging.

---

## 🔹 Basic Usage

```js
import completion from 'https://esm.sh/@camilaprav/kittygpt/completion.js';

const result = await completion([{ role: 'user', content: 'Tell me a cat joke.' }]);
console.log(result.content);
```

---

## 🧩 Options Reference

```js
completion(logs, {
  endpoint,       // 🌍 Custom endpoint (default: OpenAI or "/completion")
  key,            // 🔐 API key (if calling OpenAI directly)
  model,          // 🧠 GPT model (default: "gpt-4o")
  sysmsg,         // 📜 System message (string | array | function)
  rolemap,        // 🧾 Role remapping for custom roles
  stream,         // 💧 Stream callback (chunk => ...)
  format,         // 📦 { type: 'json_schema', schema: { ... } }
  fns,            // 🧰 Function map: name -> { parameters, handler }
  call,           // 🔧 "auto", "force", or a specific function name
  maxRetries,     // 🔁 Max retries for force-mode function call (default: 3)
  logger          // 🪵 true (default logger) or a custom function
});
```

---

## 🔧 Defaults

You can override default endpoint/model globally:

```js
completion.defaultEndpoint = '/completion';
completion.defaultModel = 'gpt-4o';
completion.defaultKey = 'sk-🤫🤫🤫';
```

You can also override the default logger:

```js
completion.defaultLogger = logs => {
  console.log('Final response:', logs.at(-1));
};
```

---

## 🧼 `purrify(logs, rolemap)`

This utility cleans and prepares your message log to make it compatible with GPT.

### 🔍 What It Does:

- Removes non-standard roles unless mapped
- Remaps roles (e.g., `annotation` -> `user`)
- Merges consecutive messages from the same role
- Drops falsy messages
- Normalizes content arrays into clean text

### 🧪 Example:

```js
purrify([
  { role: 'note', content: 'Not shown' },
  { role: 'user', content: 'Hi there' },
  { role: 'assistant', content: 'Hello!' },
  { role: 'debug', content: 'log: a = 1' }
], {
  debug: 'assistant'
});
```

Yields:

```js
[
  { role: 'user', content: 'Hi there' },
  { role: 'assistant', content: 'Hello!\nlog: a = 1' }
]
```

---

## 💧 `bodystream(body, callback)`

Used internally by `completion()` when `stream` is enabled.

### How It Works:

- Reads the `ReadableStream` from the API
- Parses Server-Sent Events line-by-line
- Extracts `delta.content` tokens from the response
- Calls `callback(token)` as each chunk arrives
- Returns the final assembled string

### Example Usage:

```js
await completion(logs, {
  stream: token => process.stdout.write(token)
});
```

Or use directly:

```js
let final = await bodystream(res.body, x => console.log('Chunk:', x));
```

---

## 📝 Notes

- `completion()` is fully async and retry-safe.
- Returns either a full message or a `function_call` result depending on context.
- Streaming (`opt.stream`) and function calling (`opt.call`) are **mutually exclusive**.

---

## 📎 Related

- [[Voicechat API](https://github.com/camilaprav/kittygpt/wiki/Voicechat-API)](https://github.com/camilaprav/kittygpt/wiki/Voicechat-API)
- [[Local Server Setup](https://github.com/camilaprav/kittygpt/wiki/Server-Guide)](https://github.com/camilaprav/kittygpt/wiki/Server-Guide)
- [[Function Calling](https://github.com/camilaprav/kittygpt/wiki/Function-Calling)](https://github.com/camilaprav/kittygpt/wiki/Function-Calling)

---

Happy hacking! 🐾