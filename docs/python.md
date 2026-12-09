# Python

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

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
