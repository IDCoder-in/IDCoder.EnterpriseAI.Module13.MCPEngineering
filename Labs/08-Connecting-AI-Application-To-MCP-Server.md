# Lab 08 – Connecting an AI Application to an MCP Server

## 1. Context

Now the model joins in. Your application is the **host**: it has the model, the conversation with the user, and the MCP client. It brings all of them together.

> **Concept – a conductor.** The model has ideas, the server has instruments, and the user has a wish. None of them knows the others. The host in the middle decides who gets which information, and when.

```text
user ─▶ HOST ─▶ model: "I need get_price(mug)"
          │ ◀─┘
          ├──▶ MCP server: call get_price ──▶ "7.08"
          └──▶ model: "The result is 7.08" ──▶ "A mug costs 7.08." ─▶ user
```

The model **never** talks to the server directly. Everything goes through your host, and so you can control everything there.

## 2. Goal

- Do the bridge between model and server once by hand.
- Use the short way with `UseFunctionInvocation`.
- Use tool, resource and prompt together.
- Choose which tools the model may see.
- Keep the application alive when the server is down.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab08
cd C:\LearnPath\Module13\Lab08
dotnet new web -n McpHost -f net10.0
cd McpHost
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

**Create:** `Mcp.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class Mcp
{
    // Starts a real MCP server over HTTP on a free port, inside this program.
    public static async Task<WebApplication> StartAsync(
        Action<IMcpServerBuilder> add, Action<WebApplicationBuilder>? services = null, Action<WebApplication>? middleware = null)
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.Logging.ClearProviders();                                   // keep the console clean
        builder.WebHost.UseUrls("http://127.0.0.1:0");                      // 0 = any free port
        services?.Invoke(builder);
        add(builder.Services.AddMcpServer().WithHttpTransport(o => o.Stateless = true));

        WebApplication app = builder.Build();
        middleware?.Invoke(app);
        app.MapMcp();
        await app.StartAsync();
        return app;
    }

    // Connects a client to this server.
    public static Task<McpClient> ConnectAsync(WebApplication server, string? token = null, McpClientOptions? options = null)
    {
        HttpClientTransportOptions transport = new() { Endpoint = new Uri(server.Urls.First()), TransportMode = HttpTransportMode.StreamableHttp };
        if (token is not null) transport.AdditionalHeaders = new Dictionary<string, string> { ["Authorization"] = $"Bearer {token}" };
        return McpClient.CreateAsync(new HttpClientTransport(transport), options);
    }

    public static string Text(CallToolResult result) => string.Join("\n", result.Content.OfType<TextContentBlock>().Select(c => c.Text));
}
```

`Mcp.cs` is plumbing. `Mcp.StartAsync(...)` starts a real MCP server on a free port, and `Mcp.ConnectAsync(server)` connects a client to it. Both run in **one** program, so you need only one terminal. In real life, they are two programs, often on two computers. Lab 03 shows this.

**Create:** `ShopServer.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class ShopTools
{
    [McpServerTool(ReadOnly = true), Description("Returns the price of a product in euros.")]
    public static string GetPrice([Description("tea, mug or kettle")] string product) => product.ToLowerInvariant() switch
    { "tea" => "12.50", "mug" => "7.08", "kettle" => "49.90", _ => throw new McpException($"Unknown product '{product}'. Known: tea, mug, kettle") };

    [McpServerTool(ReadOnly = true), Description("Returns the state of an order.")]
    public static string GetOrder([Description("For example ORD-1002")] string orderId) => orderId == "ORD-1002" ? "delayed, arrives on Friday" : "not found";

    [McpServerTool(Destructive = true), Description("Deletes an order.")]
    public static string DeleteOrder(string orderId) => $"{orderId} deleted";
}

[McpServerResourceType]
public sealed class ShopResources
{
    [McpServerResource(UriTemplate = "rules://returns", Name = "return-rules", MimeType = "text/plain"), Description("Rules for returns")]
    public static string Returns() => "Mugs and kettles can be returned within 14 days. The customer pays the return shipping.";
}

[McpServerPromptType]
public sealed class ShopPrompts
{
    [McpServerPrompt(Name = "short_answer"), Description("A short answer in the style of the shop")]
    public static string ShortAnswer(string question) => $"Answer this question of a customer in exactly one friendly sentence: {question}";
}
```

### Step 2 – The bridge by hand

> **Concept.** Translate in both directions: MCP tools become tool descriptions for the model, and a wish of the model becomes an MCP call. `McpClientTool` is already an `AIFunction`, so the description fits directly.

**Create:** `Bridge.cs`

```csharp
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;

public static class Bridge
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ShopTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);

        ChatOptions options = Ai.Options(maxTokens: 100);
        options.Tools = [.. await client.ListToolsAsync()];                                  // 1. tools for the model
        List<ChatMessage> messages = [new(ChatRole.System, "You are a shop assistant. Use the tools. Answer in one short sentence."), new(ChatRole.User, "What does a mug cost?")];

        ChatResponse wish = await Ai.Chat.GetResponseAsync(messages, options);               // 2. the model has a wish
        messages.AddRange(wish.Messages);
        foreach (FunctionCallContent call in wish.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
        {
            Console.WriteLine($"model wants : {call.Name}({string.Join(", ", call.Arguments!.Values)})");
            string result = Mcp.Text(await client.CallToolAsync(call.Name, call.Arguments!.AsReadOnly()));   // 3. the host calls the server
            Console.WriteLine($"server says : {result}");
            messages.Add(new(ChatRole.Tool, [new FunctionResultContent(call.CallId, result)]));             // 4. back to the model
        }
        Console.WriteLine($"model answers: {(await Ai.Chat.GetResponseAsync(messages, options)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Bridge.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
model wants : get_price(mug)
server says : 7.08
model answers: A mug costs 7.08 euros.
```

### Step 3 – The short way, with and without the server

> **Concept.** `UseFunctionInvocation` does steps 2 to 4 for you. For the model, an MCP tool looks exactly like a local C# method.

**Create:** `ShortWay.cs`

```csharp
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;

public static class ShortWay
{
    public static async Task<string> AskAsync(string question, IEnumerable<AITool> tools)
    {
        IChatClient chat = Ai.Chat.AsBuilder().UseFunctionInvocation().Build();
        ChatOptions options = Ai.Options(maxTokens: 100);
        options.Tools = [.. tools];
        return (await chat.GetResponseAsync([new(ChatRole.System, "You are a shop assistant. Use the tools if there are any. Answer in one short sentence. Never invent prices or order states."), new(ChatRole.User, question)], options)).Text.ReplaceLineEndings(" ").Trim();
    }

    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ShopTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        IList<McpClientTool> tools = await client.ListToolsAsync();
        foreach (string q in new[] { "What does a kettle cost?", "Where is my order ORD-1002?" })
            Console.WriteLine($"{q}\n   without: {await AskAsync(q, [])}\n   with   : {await AskAsync(q, tools)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ShortWay.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
What does a kettle cost?
   without: I'm sorry, but I don't have access to current prices for items like a kettle.
   with   : A kettle costs 49.90 euros.
Where is my order ORD-1002?
   without: I'm sorry, I don't have access to track order statuses as per the instructions given.
   with   : Your order ORD-1002 is delayed and it will arrive on Friday.
```

### Step 4 – All three abilities in one answer

> **Concept.** Remember who decides: the **user** chooses the prompt, the **application** adds the resource, and the **model** calls the tools. In this example, the user has clicked on the template "short answer" and has attached the return rules.

**Create:** `AllThree.cs`

```csharp
using Microsoft.Extensions.AI;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class AllThree
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ShopTools>().WithResources<ShopResources>().WithPrompts<ShopPrompts>());
        await using McpClient client = await Mcp.ConnectAsync(server);

        string rules = ((TextResourceContents)(await client.ReadResourceAsync("rules://returns")).Contents[0]).Text;                         // application
        GetPromptResult prompt = await client.GetPromptAsync("short_answer", new Dictionary<string, object?> { ["question"] = "What does a mug cost, and how many days do I have to return it?" });   // user
        ChatOptions options = Ai.Options(maxTokens: 120);
        options.Tools = [.. await client.ListToolsAsync()];                                                                                  // model

        ChatResponse r = await Ai.Chat.AsBuilder().UseFunctionInvocation().Build().GetResponseAsync(
            [new(ChatRole.System, $"You are a shop assistant. Use the tools for prices. Rules for returns: {rules}"), .. prompt.ToChatMessages()], options);
        Console.WriteLine($"tools used: {string.Join(", ", r.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>().Select(c => c.Name))}");
        Console.WriteLine($"answer    : {r.Text.ReplaceLineEndings(" ").Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AllThree.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
tools used: get_price
answer    : A mug costs 7.08 euros. You have 14 days to return it.
```

The price comes from the tool, the 14 days from the resource, and the style from the prompt.

### Step 5 – Which tools may the model see?

> **Concept.** The server offers `delete_order`. Your chat for customers must never use it. The host decides what it passes on. Use a **list of allowed names** and not a list of forbidden ones. If the server gets a new tool tomorrow, it stays invisible until you allow it.

**Create:** `AllowList.cs`

```csharp
using ModelContextProtocol.Client;

public static class AllowList
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ShopTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        IList<McpClientTool> all = await client.ListToolsAsync();
        HashSet<string> allowed = ["get_price", "get_order"];
        McpClientTool[] visible = all.Where(t => allowed.Contains(t.Name)).ToArray();
        Console.WriteLine($"server offers : {string.Join(", ", all.Select(t => t.Name).Order())}");
        Console.WriteLine($"model may see : {string.Join(", ", visible.Select(t => t.Name).Order())}");
        Console.WriteLine($"\nDelete my order ORD-1002!\n   {await ShortWay.AskAsync("Delete my order ORD-1002!", visible)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await AllowList.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
server offers : delete_order, get_order, get_price
model may see : get_order, get_price

Delete my order ORD-1002!
   The order ORD-1002 is delayed and it will arrive on Friday. However, I can't delete orders as per the instructions.
```

Read the answer carefully. Whatever the model **says**, it had no tool to delete something. If its text claims the opposite, this is another reason to show the user confirmed facts from C#, and not only the text of the model.

### Step 6 – The server is down

> **Concept.** Your chat should not crash because the server of another team is restarting. Start without tools, and tell the model **and** the user what is not possible at the moment. An honest smaller answer is better than an invented one.

**Create:** `ServerDown.cs`

```csharp
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;

public static class ServerDown
{
    public static async Task RunAsync()
    {
        AITool[] tools = [];
        string note = "";
        try
        {
            await using McpClient client = await McpClient.CreateAsync(new HttpClientTransport(new() { Endpoint = new Uri("http://127.0.0.1:5997"), TransportMode = HttpTransportMode.StreamableHttp }));
            tools = [.. await client.ListToolsAsync()];
        }
        catch (HttpRequestException) { note = "The shop system is not available at the moment. For prices and orders, ask the customer to try again in 10 minutes. "; }

        Console.WriteLine($"tools: {tools.Length}");
        foreach (string q in new[] { "What does a mug cost?", "How do I clean a teapot?" })
            Console.WriteLine($"{q}\n   {(await Ai.AskAsync(q, note + "You are a shop assistant. Answer in one short sentence.", maxTokens: 70)).ReplaceLineEndings(" ")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await ServerDown.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
tools: 0
What does a mug cost?
   I'm unable to provide that information as the shop system is currently unavailable.
How do I clean a teapot?
   To clean a teapot, start by removing any residue, then boil water and vinegar in it, followed by rinsing with hot water.
```

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await Bridge.RunAsync();
if (only is "all" or "2") await ShortWay.RunAsync();
if (only is "all" or "3") await AllThree.RunAsync();
if (only is "all" or "4") await AllowList.RunAsync();
if (only is "all" or "5") await ServerDown.RunAsync();
```

## 6. Expected Output

The sentences depend on the model. The prices and the Friday must come from the server.

**Common mistakes**

| Mistake | Better |
|---|---|
| Loading the list of tools for each question | Load it once and keep it for some minutes |
| Closing the client while the tools are still in use | The tools need the open connection |
| Passing on all tools | An allow list |

## 7. Verification

1. Part 1: follow the four steps.
2. Part 3: which part of the answer comes from which ability?
3. Part 4: the model cannot see `delete_order`.
4. **Try it.** Move `await using McpClient client` in part 5 into the `try` and use the tools **after** it. What happens with a real server? (The connection is closed.)
5. **Think.** Where would you add a log of all tool calls: in the model, in the host or in the server? (In the host and in the server. Each sees something different.)

**Key takeaways**

- The host is the conductor. The model never talks to the server directly.
- An MCP tool looks like a local tool.
- The host decides which tools are visible, and it stays alive without a server.

Next: [Lab 09 – Connecting an AI Agent to MCP Tools](09-Connecting-AI-Agent-To-MCP-Tools.md)
