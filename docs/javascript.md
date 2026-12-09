# JavaScript / TypeScript

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

## Supported models (sample)

`claude-opus-4.8`, `claude-fable-5`, `deepseek-v4-flash-0731`, `deepseek-v4-pro-0813`, `gpt-5.6-luna`, `qwen3.8-27b`, `seed-2.1-turbo`, `gemma-2-2b` — full list: `GET /v1/models` or https://www.codecraftapi.com/models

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
