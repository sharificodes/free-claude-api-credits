# Python

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

## مدل‌های پشتیبانی‌شده (نمونه)

`claude-opus-4.8`, `claude-fable-5`, `deepseek-v4-flash-0731`, `deepseek-v4-pro-0813`, `gpt-5.6-luna`, `qwen3.8-27b`, `seed-2.1-turbo`, `gemma-2-2b` — لیست کامل: `GET /v1/models` یا https://www.codecraftapi.com/models

```python
from openai import OpenAI

client = OpenAI(
    api_key="cc_your_key_here",
    base_url="https://www.codecraftapi.com/v1",
)

response = client.chat.completions.create(
    model="claude-opus-4.8",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

Streaming:

```python
stream = client.chat.completions.create(
    model="claude-opus-4.8",
    messages=[{"role": "user", "content": "Count to three"}],
    stream=True,
)
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="")
```
