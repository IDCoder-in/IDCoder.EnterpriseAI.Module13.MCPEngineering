# Lab 05 – Implementing MCP Resources

## 1. Context

A **resource** is something to **read**: a document, a price list, a file, a record. Each one has an address (URI), like a web page.

> **Concept – library and librarian.** A tool is like the librarian: you ask, and they do something for you. A resource is like a book on the shelf: it has a number, anybody with permission can take it out and read it, and reading does not change it.

| | Tool | Resource |
|---|---|---|
| Who decides? | The model | The application or the user |
| Has side effects? | Possible | **Never** |
| Address | A name + arguments | A URI, for example `rules://returns` |
| Typical use | "Track parcel P-77" | The user attaches "return rules" to the chat |

## 2. Goal

- Offer fixed resources, and read them.
- Use a template for many similar resources.
- Give a resource to a model as context.
- Return different types of content.
- Protect resources against bad addresses.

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
mkdir C:\LearnPath\Module13\Lab05
cd C:\LearnPath\Module13\Lab05
dotnet new web -n McpResources -f net10.0
cd McpResources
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

### Step 2 – Fixed resources

> **Concept.** A method with `[McpServerResource]` and a fixed URI is one document. The client first asks for the **list** (only names and descriptions, no content), and then reads only what it needs. So a list with 100 documents stays small.

**Create:** `Fixed.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerResourceType]
public sealed class RuleResources
{
    [McpServerResource(UriTemplate = "rules://returns", Name = "return-rules", MimeType = "text/plain"), Description("How customers can return products")]
    public static string Returns() => "Returns are possible within 14 days. The customer pays the shipping. Used tea cannot be returned.";

    [McpServerResource(UriTemplate = "rules://delivery", Name = "delivery-rules", MimeType = "text/plain"), Description("Delivery times and costs")]
    public static string Delivery() => "Delivery takes 3 working days and costs 4.90. It is free for orders of 50 euros or more.";
}

public static class Fixed
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithResources<RuleResources>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (McpClientResource r in (await client.ListResourcesAsync()).OrderBy(r => r.Uri)) Console.WriteLine($"{r.Uri,-17} {r.MimeType}  {r.Description}");
        ReadResourceResult result = await client.ReadResourceAsync("rules://delivery");
        Console.WriteLine($"\nread rules://delivery:\n   {((TextResourceContents)result.Contents[0]).Text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Fixed.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
rules://delivery  text/plain  Delivery times and costs
rules://returns   text/plain  How customers can return products

read rules://delivery:
   Delivery takes 3 working days and costs 4.90. It is free for orders of 50 euros or more.
```

### Step 3 – One template for many

> **Concept.** You have 10,000 orders, and you do not write 10,000 methods. A **template** has a gap in its address: `orders://{id}`. The client fills in the gap. Templates are in their own list, because the server cannot name all possible addresses.

**Create:** `Templates.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerResourceType]
public sealed class OrderResources
{
    private static readonly Dictionary<string, string> Orders = new() { ["ORD-1001"] = """{"id":"ORD-1001","state":"delivered","total":32.08}""", ["ORD-1002"] = """{"id":"ORD-1002","state":"delayed","total":49.90}""" };

    [McpServerResource(UriTemplate = "orders://{id}", Name = "order", MimeType = "application/json"), Description("One order by its number")]
    public static string Order(string id) => Orders.TryGetValue(id, out string? json) ? json : throw new McpException($"There is no order {id}");
}

public static class Templates
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithResources<OrderResources>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine($"fixed resources: {(await client.ListResourcesAsync()).Count}");
        foreach (McpClientResourceTemplate t in await client.ListResourceTemplatesAsync()) Console.WriteLine($"template       : {t.UriTemplate}  {t.Description}");
        foreach (string uri in new[] { "orders://ORD-1001", "orders://ORD-1002", "orders://ORD-9999" })
            try { Console.WriteLine($"{uri} -> {((TextResourceContents)(await client.ReadResourceAsync(uri)).Contents[0]).Text}"); }
            catch (McpException ex) { Console.WriteLine($"{uri} -> ERROR {ex.Message}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Templates.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
fixed resources: 0
template       : orders://{id}  One order by its number
orders://ORD-1001 -> {"id":"ORD-1001","state":"delivered","total":32.08}
orders://ORD-1002 -> {"id":"ORD-1002","state":"delayed","total":49.90}
orders://ORD-9999 -> ERROR Request failed (remote): There is no order ORD-9999
```

### Step 4 – A resource as context for a model

> **Concept.** This is the main use. The **application** reads the resource and puts the text into the prompt, for example because the user has clicked on "attach: delivery rules". The model does not know anything about MCP here. It only sees the text. Compare the answers without and with the resource.

**Create:** `AsContext.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class AsContext
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithResources<RuleResources>());
        await using McpClient client = await Mcp.ConnectAsync(server);

        const string question = "I am ordering tea for 20 euros. What do I pay for delivery, and how long does it take? Answer in one short sentence.";
        string rules = ((TextResourceContents)(await client.ReadResourceAsync("rules://delivery")).Contents[0]).Text;
        Console.WriteLine($"without: {await Ai.AskAsync(question, maxTokens: 80)}");
        Console.WriteLine($"with   : {await Ai.AskAsync($"Rules of our shop:\n{rules}\n\nQuestion: {question}", maxTokens: 80)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AsContext.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
without: The delivery charges for your tea order amounting to 20 euros are not included as it's not specified, and the delivery time also varies and is not provided with the order amount.
with   : For an order of 20 euros, you pay 4.90 for delivery, which takes 3 working days.
```

This is a small form of RAG (Module 09). The difference is that the text comes from a server that perhaps another team maintains.

### Step 5 – Different content

> **Concept.** Resources are not only text. The **MIME type** says what it is: `text/markdown`, `application/json`, `image/png`. Text arrives as `TextResourceContents`, and everything else as `BlobResourceContents` (bytes).

**Create:** `Types.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerResourceType]
public sealed class MixedResources
{
    [McpServerResource(UriTemplate = "docs://guide", Name = "guide", MimeType = "text/markdown")]
    public static string Guide() => "# Tea guide\n\n- Green: 2 minutes\n- Black: 4 minutes";

    [McpServerResource(UriTemplate = "docs://logo", Name = "logo", MimeType = "image/png")]
    public static BlobResourceContents Logo() => BlobResourceContents.FromBytes(new byte[] { 0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A }, "docs://logo", "image/png");
}

public static class Types
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithResources<MixedResources>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string uri in new[] { "docs://guide", "docs://logo" })
            Console.WriteLine((await client.ReadResourceAsync(uri)).Contents[0] switch
            {
                TextResourceContents t => $"{uri}: {t.MimeType}, {t.Text.Split('\n').Length} lines, first: {t.Text.Split('\n')[0]}",
                BlobResourceContents b => $"{uri}: {b.MimeType}, {b.DecodedData.Length} bytes",
                _ => $"{uri}: unknown"
            });
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Types.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
docs://guide: text/markdown, 4 lines, first: # Tea guide
docs://logo: image/png, 8 bytes
```

### Step 6 – Protect the gap

> **Concept – path traversal.** A template with a file name is dangerous. `files://../secret.txt` tries to leave the folder. Do not search for bad characters. It is safer to calculate the **full path** and check that it is still **inside** the allowed folder. Or use a fixed list of allowed names.

**Create:** `ProtectGap.cs`

```csharp
public static class ProtectGap
{
    private static readonly string Folder = Path.GetFullPath("public-docs");

    private static string ReadUnsafe(string name) => File.ReadAllText(Path.Combine(Folder, name));

    private static string ReadSafe(string name)
    {
        string full = Path.GetFullPath(Path.Combine(Folder, name));
        if (!full.StartsWith(Folder + Path.DirectorySeparatorChar, StringComparison.OrdinalIgnoreCase)) return "refused: outside of the folder";
        return File.Exists(full) ? File.ReadAllText(full) : "not found";
    }

    public static Task RunAsync()
    {
        Directory.CreateDirectory(Folder);
        File.WriteAllText(Path.Combine(Folder, "guide.txt"), "Green tea: 2 minutes");
        File.WriteAllText("secret.txt", "SALARY LIST");
        Console.WriteLine($"unsafe: guide.txt     -> {ReadUnsafe("guide.txt")}");
        Console.WriteLine($"unsafe: ../secret.txt -> {ReadUnsafe("../secret.txt")}");
        foreach (string n in new[] { "guide.txt", "../secret.txt", @"C:\Windows\win.ini", "other.txt" }) Console.WriteLine($"safe  : {n,-18} -> {ReadSafe(n)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await ProtectGap.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
unsafe: guide.txt     -> Green tea: 2 minutes
unsafe: ../secret.txt -> SALARY LIST
safe  : guide.txt          -> Green tea: 2 minutes
safe  : ../secret.txt      -> refused: outside of the folder
safe  : C:\Windows\win.ini -> refused: outside of the folder
safe  : other.txt          -> not found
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

if (only is "all" or "1") await Fixed.RunAsync();
if (only is "all" or "2") await Templates.RunAsync();
if (only is "all" or "3") await AsContext.RunAsync();
if (only is "all" or "4") await Types.RunAsync();
if (only is "all" or "5") await ProtectGap.RunAsync();
```

## 6. Expected Output

All parts except for part 3 are exact.

| Situation | Tool or resource? |
|---|---|
| The model should look something up when needed | Tool |
| The user attaches a document | Resource |
| Something is changed | Tool |
| The same text for many conversations | Resource |

> **In practice:** not every host supports resources well. If the model itself should be able to read a document, many servers offer an **additional** tool such as `read_rules`.

## 7. Verification

1. Part 2: the fixed list is empty, and the template is in the other list.
2. Part 3: only one answer knows your price and your 3 days.
3. Part 5: which line shows the leak?
4. **Try it.** Add the resource `rules://guarantee`.
5. **Think.** May a resource count how often it was read? (A log is fine. But reading must not change the business data.)

**Key takeaways**

- Resource = readable content with an address, without side effects.
- First the list, then the content.
- Check each value that comes out of a template.

Next: [Lab 06 – Implementing MCP Prompts](06-Implementing-MCP-Prompts.md)
