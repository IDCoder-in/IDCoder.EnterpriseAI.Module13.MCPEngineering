# Lab 01 – Understanding MCP Architecture

## 1. Context

In Modules 11 and 12, the tools were C# methods **inside** your program. But what if another team has a good tool? Or if you want to use yours in five different programs? **MCP** (Model Context Protocol) is an open standard for this: a common language between AI applications and tools.

> **Concept – USB.** In the past, each device had its own plug: printer, mouse, camera. With USB, there is **one** plug. The computer does not need to know who built the mouse. MCP is the USB plug for AI: any MCP application can use any MCP server.

| Role | Job | Example |
|---|---|---|
| **Host** | The application with the model and the user | Your chat program, Claude, VS Code |
| **Client** | One connection from the host to one server | An `McpClient` object |
| **Server** | Offers abilities | "Orders", "Files", "Calendar" |

A server can offer three things:

| | Who decides about the use? | Like |
|---|---|---|
| **Tool** | The **model** | An action: "track parcel P-77" |
| **Resource** | The **application** | A document to read: "the return rules" |
| **Prompt** | The **user** | A template to choose: "write a complaint answer" |

**Important:** the server has no model. It only offers abilities. The model lives in the host.

## 2. Goal

- See why a standard saves work.
- Follow the conversation between client and server, message by message.
- Meet tool, resource and prompt in one small server.
- Look at the real messages on the wire.
- Know when MCP is not worth it.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab01
cd C:\LearnPath\Module13\Lab01
dotnet new web -n McpIdea -f net10.0
cd McpIdea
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

### Step 2 – Why a standard?

> **Concept.** 4 applications and 6 tools without a standard: each pair needs its own connection, so 4 × 6 = 24. With a standard, each application learns MCP once, and each tool learns it once: 4 + 6 = 10.

**Create:** `WhyStandard.cs`

```csharp
public static class WhyStandard
{
    public static Task RunAsync()
    {
        foreach (var (apps, tools) in new[] { (1, 1), (2, 3), (4, 6), (10, 20) })
            Console.WriteLine($"{apps,2} applications, {tools,2} tools: without standard {apps * tools,3} connections, with MCP {apps + tools,2}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WhyStandard.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
 1 applications,  1 tools: without standard   1 connections, with MCP  2
 2 applications,  3 tools: without standard   6 connections, with MCP  5
 4 applications,  6 tools: without standard  24 connections, with MCP 10
10 applications, 20 tools: without standard 200 connections, with MCP 30
```

Look at the first line as well. With **one** application and **one** tool, MCP is more work and not less.

### Step 3 – The conversation as a play

> **Concept.** Client and server send each other **JSON-RPC** messages: a request with a `method` and an `id`, and an answer with the same `id`. We play it first with simple C#, so that you know the order: get to know each other, ask what is there, use something.

**Create:** `Play.cs`

```csharp
using System.Text.Json.Nodes;

public static class Play
{
    // A tiny "server" that understands three methods. This is NOT the real SDK.
    private static string Server(string json)
    {
        JsonNode request = JsonNode.Parse(json)!;
        string result = (string)request["method"]! switch
        {
            "initialize" => """{"serverInfo":{"name":"orders"},"capabilities":{"tools":{}}}""",
            "tools/list" => """{"tools":[{"name":"get_order","description":"Returns the state of an order"}]}""",
            "tools/call" => $$"""{"content":[{"type":"text","text":"{{request["params"]!["arguments"]!["id"]}} is on its way"}]}""",
            _ => """{"error":"unknown method"}"""
        };
        return $$"""{"jsonrpc":"2.0","id":{{request["id"]}},"result":{{result}}}""";
    }

    public static Task RunAsync()
    {
        foreach (string message in new[]
        {
            """{"jsonrpc":"2.0","id":1,"method":"initialize"}""",
            """{"jsonrpc":"2.0","id":2,"method":"tools/list"}""",
            """{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_order","arguments":{"id":"ORD-1001"}}}"""
        })
            Console.WriteLine($"client -> {message}\nserver <- {Server(message)}\n");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Play.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
client -> {"jsonrpc":"2.0","id":1,"method":"initialize"}
server <- {"jsonrpc":"2.0","id":1,"result":{"serverInfo":{"name":"orders"},"capabilities":{"tools":{}}}}

client -> {"jsonrpc":"2.0","id":2,"method":"tools/list"}
server <- {"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"get_order","description":"Returns the state of an order"}]}}

client -> {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_order","arguments":{"id":"ORD-1001"}}}
server <- {"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"ORD-1001 is on its way"}]}}
```

Message 2 is the clever part: the client **asks** the server what it can do. So nobody has to program the list of tools into the client.

### Step 4 – A real server with all three abilities

> **Concept.** Now the real SDK. The attributes `[McpServerTool]`, `[McpServerResource]` and `[McpServerPrompt]` turn normal methods into abilities. The client connects and asks for the three lists.

**Create:** `ThreeAbilities.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class OrderTools
{
    [McpServerTool, Description("Returns the state of an order.")]
    public static string GetOrder(string id) => $"{id} is on its way";
}

[McpServerResourceType]
public sealed class RuleResources
{
    [McpServerResource(UriTemplate = "rules://returns", Name = "return-rules", MimeType = "text/plain"), Description("The rules for returns")]
    public static string Returns() => "Returns are possible within 14 days.";
}

[McpServerPromptType]
public sealed class LetterPrompts
{
    [McpServerPrompt, Description("An answer to a complaint")]
    public static string AnswerComplaint(string customer) => $"Write a friendly answer to {customer}. Say sorry once and offer a solution.";
}

public static class ThreeAbilities
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<OrderTools>().WithResources<RuleResources>().WithPrompts<LetterPrompts>());
        await using McpClient client = await Mcp.ConnectAsync(server);

        foreach (McpClientTool t in await client.ListToolsAsync()) Console.WriteLine($"tool     {t.Name,-18} {t.Description}");
        foreach (McpClientResource r in await client.ListResourcesAsync()) Console.WriteLine($"resource {r.Uri,-18} {r.Description}");
        foreach (McpClientPrompt p in await client.ListPromptsAsync()) Console.WriteLine($"prompt   {p.Name,-18} {p.Description}");

        CallToolResult call = await client.CallToolAsync("get_order", new Dictionary<string, object?> { ["id"] = "ORD-1001" });
        ReadResourceResult read = await client.ReadResourceAsync("rules://returns");
        GetPromptResult prompt = await client.GetPromptAsync("answer_complaint", new Dictionary<string, object?> { ["customer"] = "Lena" });
        Console.WriteLine($"\ncall the tool     : {Mcp.Text(call)}");
        Console.WriteLine($"read the resource : {read.Contents.OfType<TextResourceContents>().First().Text}");
        Console.WriteLine($"get the prompt    : {((TextContentBlock)prompt.Messages[0].Content).Text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ThreeAbilities.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
tool     get_order          Returns the state of an order.
resource rules://returns    The rules for returns
prompt   answer_complaint   An answer to a complaint

call the tool     : ORD-1001 is on its way
read the resource : Returns are possible within 14 days.
get the prompt    : Write a friendly answer to Lena. Say sorry once and offer a solution.
```

`GetOrder` became `get_order`. The SDK changes names into this form, because it is common in MCP.

### Step 5 – The real messages

> **Concept.** Is it really JSON-RPC? We listen. A small middleware in the server prints each message that arrives. The parts are the same as in our play.

**Create:** `OnTheWire.cs`

```csharp
using System.Text.Json.Nodes;
using ModelContextProtocol.Client;

public static class OnTheWire
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<OrderTools>(), middleware: app => app.Use(async (context, next) =>
        {
            context.Request.EnableBuffering();
            string body = await new StreamReader(context.Request.Body).ReadToEndAsync();
            context.Request.Body.Position = 0;
            if (body != "") Console.WriteLine($"arrives: {JsonNode.Parse(body)!["method"]}");
            await next();
        }));
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine($"connected to a server with version {client.NegotiatedProtocolVersion} of the protocol");
        await client.ListToolsAsync();
        await client.CallToolAsync("get_order", new Dictionary<string, object?> { ["id"] = "ORD-1001" });
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await OnTheWire.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
arrives: server/discover
connected to a server with version 2026-07-28 of the protocol
arrives: tools/list
arrives: tools/call
```

> Depending on the protocol version, the first message is `initialize` or a newer `server/discover`. The idea is the same: first get to know each other, then work.

### Step 6 – When is MCP worth it?

> **Concept.** MCP adds a network connection, a second program and security questions. Do it for a reason.

**Create:** `WorthIt.cs`

```csharp
public static class WorthIt
{
    private static string Decide(bool severalApps, bool otherTeam) => (severalApps, otherTeam) switch
    {
        (false, false) => "normal C# tool",
        (true, false) => "MCP, or a shared library",
        _ => "MCP"
    };

    public static Task RunAsync()
    {
        foreach (var (what, apps, team) in new[]
        {
            ("A calculator inside your chat program", false, false), ("Order data for your chat, your IDE and a bot", true, false),
            ("Tools that a partner company offers", true, true)
        })
            Console.WriteLine($"{Decide(apps, team),-25} {what}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await WorthIt.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
normal C# tool            A calculator inside your chat program
MCP, or a shared library  Order data for your chat, your IDE and a bot
MCP                       Tools that a partner company offers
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

if (only is "all" or "1") await WhyStandard.RunAsync();
if (only is "all" or "2") await Play.RunAsync();
if (only is "all" or "3") await ThreeAbilities.RunAsync();
if (only is "all" or "4") await OnTheWire.RunAsync();
if (only is "all" or "5") await WorthIt.RunAsync();
```

## 6. Expected Output

All parts are exact. Only the protocol version can change with a newer SDK.

**Common mistakes**

| Mistake | Correct |
|---|---|
| "MCP makes the model smarter" | It only gives access |
| "The server calls the model" | The host does. The server only offers abilities |
| "MCP replaces REST" | An MCP server often sits **in front of** a REST API (Lab 10) |

## 7. Verification

1. Part 2: find the matching `id` in request and answer.
2. Part 3: name the three abilities, and who decides about each.
3. Part 4: compare the methods with part 2.
4. **Try it.** Add a tool `cancel_order`. Did you have to change the client to see it in the list?
5. **Think.** "Today's exchange rate": tool or resource? (Both are possible. If the model should fetch it when needed: a tool.)

**Key takeaways**

- MCP = one plug between AI applications and tools.
- Host, client, server. The model is in the host.
- Tool = model decides, resource = application decides, prompt = user decides.

Next: [Lab 02 – Setting Up an MCP Development Environment](02-Setting-Up-MCP-Development-Environment.md)
