# Lab 03 – Building Your First MCP Server Using C#

## 1. Context

You build an HTTP server that offers tools, line by line. Then you run it in its **own terminal**, and connect to it from a second one, just like in real life.

> **Concept – opening a small shop.** You need four things: a room (the web application), a sign on the door (name and version), goods with labels (tools with descriptions) and an open door (the address). As soon as you open the door, anybody who knows the address can come in. So in Lab 11, there will also be a lock.

## 2. Goal

- Write the smallest possible server.
- Give it a name and instructions.
- Use services through dependency injection.
- Understand stateless and stateful servers.
- Run server and client in two terminals.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab03
cd C:\LearnPath\Module13\Lab03
dotnet new web -n FirstMcpServer -f net10.0
cd FirstMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
if (args.FirstOrDefault() == "server") { await Server.RunAsync(); return; }   // this program can also play the server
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

In the first steps, client and server run in one program. The line with `"server"` is for Step 6.

### Step 2 – The smallest server

> **Concept.** Five lines are enough: create a builder, add MCP, choose HTTP, register the tools, open the door with `MapMcp()`. Here we write them once **without** the helper, so that you see each line.

**Create:** `Smallest.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]                                                        // 1. "this class has tools"
public sealed class TeaTools
{
    [McpServerTool, Description("Returns how many minutes a tea needs.")]   // 2. "this method is a tool"
    public static string GetBrewingTime([Description("green, black or herbal")] string tea) => tea.ToLowerInvariant() switch
    {
        "green" => "2 minutes at 75 degrees", "black" => "4 minutes at 95 degrees", "herbal" => "8 minutes at 100 degrees",
        _ => $"unknown tea '{tea}'. Known: green, black, herbal"
    };
}

public static class Smallest
{
    public static async Task RunAsync()
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.Logging.ClearProviders();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Services.AddMcpServer()                                      // 3. add MCP
            .WithHttpTransport(o => o.Stateless = true)                      // 4. speak HTTP
            .WithTools<TeaTools>();                                          // 5. offer these tools
        await using WebApplication app = builder.Build();
        app.MapMcp();                                                        // 6. open the door
        await app.StartAsync();

        await using McpClient client = await Mcp.ConnectAsync(app);
        foreach (string tea in new[] { "green", "herbal", "coffee" })
            Console.WriteLine($"{tea,-7}: {Mcp.Text(await client.CallToolAsync("get_brewing_time", new Dictionary<string, object?> { ["tea"] = tea }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Smallest.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
green  : 2 minutes at 75 degrees
herbal : 8 minutes at 100 degrees
coffee : unknown tea 'coffee'. Known: green, black, herbal
```

### Step 3 – A sign on the door

> **Concept.** A server can introduce itself: name, version and **instructions**. The instructions are a short manual for the model of the host: what is this server good for, and in which order are the tools used? They help above all when a host is connected to many servers.

**Create:** `Sign.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

public static class Sign
{
    public static async Task RunAsync()
    {
        foreach (bool sign in new[] { false, true })
        {
            await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<TeaTools>(), b =>
            {
                if (sign) b.Services.Configure<McpServerOptions>(o =>
                {
                    o.ServerInfo = new Implementation { Name = "tea-server", Version = "1.2.0" };
                    o.ServerInstructions = "Facts about tea. Use get_brewing_time before you tell somebody how to make tea.";
                });
            });
            await using McpClient client = await Mcp.ConnectAsync(server);
            Console.WriteLine($"{(sign ? "with sign" : "without  ")}: {client.ServerInfo?.Name} {client.ServerInfo?.Version} | {client.ServerInstructions ?? "(no instructions)"}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Sign.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
without  : FirstMcpServer 1.0.0.0 | (no instructions)
with sign: tea-server 1.2.0 | Facts about tea. Use get_brewing_time before you tell somebody how to make tea.
```

### Step 4 – Tools with services

> **Concept.** A real tool needs a database or an API. Write the service as a **parameter** of the method. The SDK recognises that it is a registered service, and fills it in. The client does not see this parameter. It sees only the ones that it has to fill in itself.

**Create:** `WithServices.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

public sealed class StockService
{
    private readonly Dictionary<string, int> _stock = new() { ["mug"] = 12, ["kettle"] = 0 };
    public int Get(string product) => _stock.GetValueOrDefault(product.ToLowerInvariant(), -1);
}

[McpServerToolType]
public sealed class StockTools
{
    [McpServerTool, Description("Returns the stock of a product.")]
    public static string GetStock(StockService stock, [Description("For example mug")] string product) =>
        stock.Get(product) is var n and >= 0 ? $"{n} pieces" : $"unknown product '{product}'";
}

public static class WithServices
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<StockTools>(), b => b.Services.AddSingleton<StockService>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        McpClientTool tool = (await client.ListToolsAsync())[0];
        Console.WriteLine($"parameters for the client: {string.Join(", ", tool.JsonSchema.GetProperty("properties").EnumerateObject().Select(p => p.Name))}");
        foreach (string p in new[] { "mug", "kettle", "sofa" })
            Console.WriteLine($"{p,-6}: {Mcp.Text(await client.CallToolAsync("get_stock", new Dictionary<string, object?> { ["product"] = p }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WithServices.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
parameters for the client: product
mug   : 12 pieces
kettle: 0 pieces
sofa  : unknown product 'sofa'
```

### Step 5 – Stateless or stateful?

> **Concept.** With `Stateless = true`, the server treats each request alone, like a vending machine. You can run ten copies behind a load balancer, and each copy can answer each request. This also means: **do not keep data of a user in a field**. We show what goes wrong with a static counter when there are two clients.

**Create:** `NoMemory.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class BasketTools
{
    private static readonly List<string> Shared = [];                             // WRONG: one basket for everybody
    private static readonly Dictionary<string, List<string>> ByUser = [];

    [McpServerTool, Description("Adds a product (wrong way).")]
    public static string AddShared(string product) { Shared.Add(product); return string.Join(", ", Shared); }

    [McpServerTool, Description("Adds a product to the basket with this id.")]
    public static string AddById(string basketId, string product)
    {
        if (!ByUser.TryGetValue(basketId, out List<string>? b)) ByUser[basketId] = b = [];
        b.Add(product);
        return string.Join(", ", b);
    }
}

public static class NoMemory
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<BasketTools>());
        await using McpClient lena = await Mcp.ConnectAsync(server), omar = await Mcp.ConnectAsync(server);

        await lena.CallToolAsync("add_shared", new Dictionary<string, object?> { ["product"] = "tea" });
        Console.WriteLine($"shared, Omar sees: {Mcp.Text(await omar.CallToolAsync("add_shared", new Dictionary<string, object?> { ["product"] = "mug" }))}");
        await lena.CallToolAsync("add_by_id", new Dictionary<string, object?> { ["basketId"] = "B-1", ["product"] = "tea" });
        Console.WriteLine($"by id , Omar sees: {Mcp.Text(await omar.CallToolAsync("add_by_id", new Dictionary<string, object?> { ["basketId"] = "B-2", ["product"] = "mug" }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await NoMemory.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
shared, Omar sees: tea, mug
by id , Omar sees: mug
```

In a real system, the baskets are in a database, and the server checks that the basket belongs to the logged-in user (Labs 11 and 12).

### Step 6 – Two terminals

> **Concept.** Now the real situation: the server is a program of its own with a fixed address. The client knows only this address. It does not matter in which language the server is written, or on which computer it runs.

**Create:** `Server.cs`

```csharp
public static class Server
{
    public static async Task RunAsync()
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://localhost:5903");
        builder.Services.AddMcpServer().WithHttpTransport(o => o.Stateless = true).WithTools<TeaTools>();
        WebApplication app = builder.Build();
        app.MapMcp();
        await app.RunAsync();                                               // runs until Ctrl+C
    }
}
```

**Create:** `OtherTerminal.cs`

```csharp
using ModelContextProtocol.Client;

public static class OtherTerminal
{
    public static async Task RunAsync()
    {
        try
        {
            await using McpClient client = await McpClient.CreateAsync(new HttpClientTransport(new() { Endpoint = new Uri("http://localhost:5903"), TransportMode = HttpTransportMode.StreamableHttp }));
            Console.WriteLine($"connected to port 5903, tools: {string.Join(", ", (await client.ListToolsAsync()).Select(t => t.Name))}");
            Console.WriteLine($"black: {Mcp.Text(await client.CallToolAsync("get_brewing_time", new Dictionary<string, object?> { ["tea"] = "black" }))}");
        }
        catch (HttpRequestException)
        {
            Console.WriteLine("Nobody answers on port 5903. Start the server in another terminal: dotnet run -- server");
        }
    }
}
```

**Terminal 1** (the server keeps running, stop it with `Ctrl+C`):

```powershell
dotnet run -- server
```

**Terminal 2:** open a second terminal in the same folder.

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await OtherTerminal.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
connected to port 5903, tools: get_brewing_time
black: 4 minutes at 95 degrees
```

> If Windows says that a file is in use, the server is still running and blocks the build. Use `dotnet run --no-build -- 5` in the second terminal, after you have built the project once.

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
if (args.FirstOrDefault() == "server") { await Server.RunAsync(); return; }   // this program can also play the server

if (only is "all" or "1") await Smallest.RunAsync();
if (only is "all" or "2") await Sign.RunAsync();
if (only is "all" or "3") await WithServices.RunAsync();
if (only is "all" or "4") await NoMemory.RunAsync();
if (only is "all" or "5") await OtherTerminal.RunAsync();
```

Without a server in the other terminal, part 5 prints a hint.

## 6. Expected Output

All parts are exact.

| Line | Job |
|---|---|
| `AddMcpServer()` | Adds the protocol |
| `WithHttpTransport(...)` | Chooses the way |
| `WithTools<T>()` | Registers a class with tools |
| `MapMcp()` | Opens the address |

**Common mistakes**

| Mistake | Result |
|---|---|
| `MapMcp()` forgotten | 404 |
| `[McpServerTool]` forgotten | The tool is not in the list |
| User data in static fields | Users see the data of others |

## 7. Verification

1. Part 3: the client does not see the parameter `stock`.
2. Part 4: who sees whose tea?
3. Part 5: stop the server and run part 5 again.
4. **Try it.** Add a tool `get_caffeine(tea)`. Which file do you change?
5. **Think.** Your server uses port 5903 on `localhost`. Who can reach it? (Only programs on this computer.)

**Key takeaways**

- A server = web application + `AddMcpServer` + tools + `MapMcp`.
- Services come through parameters, and the client does not see them.
- Stateless servers are easy to copy. Never store user data in static fields.

Next: [Lab 04 – Implementing MCP Tools](04-Implementing-MCP-Tools.md)
