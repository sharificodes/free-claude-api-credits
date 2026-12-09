# JavaScript / TypeScript

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "cc_your_key_here",
  baseURL: "https://www.codecraftapi.com/v1",
});

const response = await client.chat.completions.create({
  model: "claude-opus-4.8",
  messages: [{ role: "user", content: "Hello!" }],
});
console.log(response.choices[0].message.content);
```
