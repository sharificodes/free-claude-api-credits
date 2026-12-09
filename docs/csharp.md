# C# / .NET

> 🇮🇷 نسخه فارسی: [README.fa.md](../README.fa.md)

Use the OpenAI .NET SDK with BaseUrl `https://www.codecraftapi.com/v1` and API key `cc_...`.

```csharp
var client = new OpenAIClient(
    new ApiKeyCredential("cc_your_key_here"),
    new OpenAIClientOptions { Endpoint = new Uri("https://www.codecraftapi.com/v1") });

var chat = client.GetChatClient("claude-opus-4.8");
var result = await chat.CompleteChatAsync(new[] { new UserChatMessage("Hello!") });
Console.WriteLine(result.Value.Content[0].Text);
```
