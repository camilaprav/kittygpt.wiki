Welcome to the detailed guide for KittyGPT's `completion()` API! This page covers everything you need to know to send ChatGPT completion logs, handle streaming responses, and tap into powerful features like function calling and custom logging.

---

## 🔹 Basic Usage

```html
<body>
  <h1>Check your console</h1>
  <script type="module">
    import completion from 'https://esm.sh/@camilaprav/kittygpt/completion.js';

    let result = await completion([{ role: 'user', content: 'Tell me a cat joke.' }], {
      endpoint: 'https://api.openai.com/v1/chat/completions',
      key: 'sk-🤫🤫🤫',
    });

    console.log(`Cat joke:`);
    console.log(result.content);
  </script>
</body>
```

---

## 🔹 Streaming Usage

```html
<body>
  <h1>Cat Joke</h1>
  <script type="module">
    import completion from 'https://esm.sh/@camilaprav/kittygpt/completion.js';

    let p = document.createElement('p');
    document.body.append(p);

    let result = await completion([{ role: 'user', content: 'Tell me a cat joke.' }], {
      endpoint: 'https://api.openai.com/v1/chat/completions',
      key: 'sk-🤫🤫🤫',
      stream: x => p.textContent += x,
    });
  </script>
</body>

```

---

## 🔹 Function Calling

```html
<body>
  <h1>Wait for alert...</h1>
  <script type="module">
    import completion from 'https://esm.sh/@camilaprav/kittygpt/completion.js';

    let result = await completion([{ role: 'user', content: 'Make the cat purr.' }], {
      endpoint: 'https://api.openai.com/v1/chat/completions',
      key: 'sk-🤫🤫🤫',
      fns: { purr: { handler: () => alert('Purrrr-meow! 🐾') } },
    });
  </script>
</body>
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

You can override the following default options globally:

```js
completion.defaultEndpoint = '/completion';
completion.defaultModel = 'gpt-4o';
completion.defaultKey = 'sk-🤫🤫🤫';
```

You can also override the default logger (but the default one is very good especially in browser environments):

```js
completion.defaultLogger = logs => {
  console.log('Final response:', logs.at(-1));
};
```

---

## 🧼 `purrify(logs, rolemap)`

Cleans and prepares a chat history for the completions API.

Called automatically but also exported in case it's useful elsewhere.

### 🧐 Why?

Because GPT **only accepts strict message formats**. Raw logs often include extra roles, metadata, or structure that will choke the API call. `purrify()` solves that.

### 🔍 What it does

1. **🚫 Removes messages with roles not supported by GPT**

   GPT only supports `"system"`, `"user"`, and `"assistant"`. Messages with other roles are dropped unless a rolemap entry is provided.

2. **📃 Supports `rolemap` to explicitly remap unknown roles**

   For example:

   ```js
   rolemap: {
     warning: 'assistant',
     annotation: 'user'
   }
   ```
   This gives you fine-grained control over custom log roles without guessing or assuming.

3. **💻 Merges consecutive messages from the same role**

   Some models ignore all but the first or last same-role message. Merging prevents silent loss.

4. **🧹 Strips all keys except `role` and `content`**

   Keeps logs rich in-app, but sends only what GPT needs and accepts.

5. **🪄 Normalizes content arrays**

   Converts `["Line 1", false, "Line 2", null]` into `"Line 1\nLine 2"`

### 🪄 Purrify Example

```js
purrify([
  { role: 'annotation', content: 'User clicked here.' },
  { role: 'user', content: 'What does this do?' },
  false && { role: 'user', content: 'Never makes it into the logs, without breaking anything.' },
  { role: 'assistant', content: 'It activates the laser.' },
  { role: 'debug', content: 'firing laser()' }
], {
  annotation: 'user',
  debug: 'assistant'
});
```

Yields:

```js
[
  { role: 'user', content: 'User clicked here.\n\nWhat does this do?' },
  { role: 'assistant', content: 'It activates the laser.\nfiring laser()' },
]
```

🧠 *Cleaned. Mapped. Merged. GPT-safe.*

---

## 💧 `bodystream(body, cb)`

Handles streaming response bodies from the API.

Used internally when `opt.stream` is provided but also exported in case it's useful elsewhere.

- Uses `ReadableStream.getReader()`
- Decodes chunks with `TextDecoder`
- Parses Server-Sent Events line-by-line
- Calls `cb(content)` as each token arrives
- Returns the full assembled message string
- Automatically ignores partial JSON strings ChatGPT sometimes spits out for some reason.

---

## 📝 Notes

- `completion()` is fully async and retry-safe.
- Returns either a full message or a `function_call` result depending on context.
- Streaming (`opt.stream`) and function calling (`opt.call`) are **mutually exclusive**.

---

Happy hacking! 🐾