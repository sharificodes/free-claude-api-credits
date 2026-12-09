# C# / .NET

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

## Supported models (sample)

`claude-opus-4.8`, `claude-fable-5`, `deepseek-v4-flash-0731`, `deepseek-v4-pro-0813`, `gpt-5.6-luna`, `qwen3.8-27b`, `seed-2.1-turbo`, `gemma-2-2b` — full list: `GET /v1/models` or https://www.codecraftapi.com/models

Use the OpenAI .NET SDK with BaseUrl `https://www.codecraftapi.com/v1` and API key `cc_...`.

```csharp
var client = new OpenAIClient(
    new ApiKeyCredential("cc_your_key_here"),
    new OpenAIClientOptions { Endpoint = new Uri("https://www.codecraftapi.com/v1") });

var chat = client.GetChatClient("claude-opus-4.8");
var result = await chat.CompleteChatAsync(new[] { new UserChatMessage("Hello!") });
Console.WriteLine(result.Value.Content[0].Text);
```
