# Lab 02 – Setting Up an MCP Development Environment

## 1. Context

Before you build something larger, you want to be sure that the tools on your computer work. In this lab, you check the packages, start a server in two different ways, and learn to find mistakes.

> **Concept – a phone call or a letterbox in the house.** Client and server must be connected somehow. This is the **transport**:

| Transport | How | Good for | Like |
|---|---|---|---|
| **stdio** | The client **starts** the server as a program and talks through its input and output | Tools on your own computer | Talking to somebody in the same room |
| **HTTP** | The server runs somewhere and waits for requests | Many users, other computers | A phone call |

The messages are the same in both cases. Only the way is different.

## 2. Goal

- Check the installed versions.
- Start a server with stdio, and see that it is a separate process.
- Connect the same tools through HTTP.
- Recognise the three most common setup mistakes.
- Use the official Inspector.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab02
cd C:\LearnPath\Module13\Lab02
dotnet new web -n McpSetup -f net10.0
cd McpSetup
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

The line with `"server"` is special. In Step 3, the program starts **itself** a second time, as a server. In real life, these would be two projects.

### Step 2 – Which version do I have?

> **Concept.** MCP is young, and it changes often. If an example from the internet does not compile, the reason is usually a different version. So always look at the version first.

**Create:** `Versions.cs`

```csharp
using ModelContextProtocol.Client;

public static class Versions
{
    public static Task RunAsync()
    {
        Console.WriteLine($".NET                             {Environment.Version}");
        foreach (Type t in new[] { typeof(McpClient), typeof(ModelContextProtocol.AspNetCore.HttpServerTransportOptions) })
            Console.WriteLine($"{t.Assembly.GetName().Name,-32} {t.Assembly.GetName().Version!.ToString(3)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Versions.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
.NET                             10.0.16
ModelContextProtocol.Core        2.5.0
ModelContextProtocol.AspNetCore  2.5.0
```

There are three packages: `ModelContextProtocol.Core` (basics), `ModelContextProtocol` (plus server hosting and dependency injection) and `ModelContextProtocol.AspNetCore` (plus HTTP server). The last one brings the other two with it.

### Step 3 – stdio: the client starts the server

> **Concept.** The client starts a program and writes messages into its **standard input**. The answers come from its **standard output**. This has an important consequence: the server must **never** use `Console.WriteLine` for its own texts, because they would land in the middle of the protocol. Logs go to `Console.Error`.

**Create:** `Server.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class InfoTools
{
    [McpServerTool, Description("Returns the number of the process in which the server runs.")]
    public static int GetProcessId() => Environment.ProcessId;

    [McpServerTool, Description("Adds two numbers.")]
    public static int Add(int a, int b) => a + b;
}

public static class Server
{
    // This runs in the second process, after "McpSetup server".
    public static async Task RunAsync()
    {
        HostApplicationBuilder builder = Host.CreateApplicationBuilder();
        builder.Logging.ClearProviders();
        builder.Services.AddMcpServer().WithStdioServerTransport().WithTools<InfoTools>();
        Console.Error.WriteLine("the server is ready");                    // Error, not Out!
        await builder.Build().RunAsync();
    }
}
```

**Create:** `OverStdio.cs`

```csharp
using ModelContextProtocol.Client;

public static class OverStdio
{
    public static async Task RunAsync()
    {
        Console.WriteLine("the client starts the server:");
        StdioClientTransport transport = new(new StdioClientTransportOptions
        {
            Name = "info", Command = Environment.ProcessPath!, Arguments = ["server"],
            StandardErrorLines = line => Console.WriteLine($"   (log of the server: {line})")
        });
        await using McpClient client = await McpClient.CreateAsync(transport);
        Console.WriteLine($"tools : {string.Join(", ", (await client.ListToolsAsync()).Select(t => t.Name))}");
        Console.WriteLine($"2 + 3 : {Mcp.Text(await client.CallToolAsync("add", new Dictionary<string, object?> { ["a"] = 2, ["b"] = 3 }))}");
        string other = Mcp.Text(await client.CallToolAsync("get_process_id"));
        Console.WriteLine($"same process: {other == Environment.ProcessId.ToString()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OverStdio.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
the client starts the server:
   (log of the server: the server is ready)
tools : get_process_id, add
2 + 3 : 5
same process: False
```

`same process: False` is the proof: a second program was running. When the client is closed, the server ends as well.

### Step 4 – The same tools through HTTP

> **Concept.** For HTTP, only the transport changes. The class `InfoTools` stays as it is. Here client and server run in one process, because the helper `Mcp.cs` starts both.

**Create:** `OverHttp.cs`

```csharp
using ModelContextProtocol.Client;

public static class OverHttp
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<InfoTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine($"address has http: {server.Urls.First().StartsWith("http://127.0.0.1:")}");
        Console.WriteLine($"tools : {string.Join(", ", (await client.ListToolsAsync()).Select(t => t.Name))}");
        Console.WriteLine($"2 + 3 : {Mcp.Text(await client.CallToolAsync("add", new Dictionary<string, object?> { ["a"] = 2, ["b"] = 3 }))}");
        Console.WriteLine($"same process: {Mcp.Text(await client.CallToolAsync("get_process_id")) == Environment.ProcessId.ToString()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await OverHttp.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
address has http: True
tools : get_process_id, add
2 + 3 : 5
same process: True
```

### Step 5 – Three typical mistakes

> **Concept.** Learn the error messages on a good day, and you will recognise them on a bad one. We produce three mistakes on purpose: the server program does not exist, nobody listens at the address, and the class with the tools is not registered.

**Create:** `Mistakes.cs`

```csharp
using ModelContextProtocol.Client;

public static class Mistakes
{
    private static async Task TryAsync(string label, Func<Task<string>> action, string hint)
    {
        string result;
        try { result = await action(); }
        catch (Exception ex) { result = ex.GetBaseException().GetType().Name; }
        Console.WriteLine($"{label,-22} -> {result}\n{"",-22}    {hint}");
    }

    public static async Task RunAsync()
    {
        await TryAsync("wrong program", async () => { await McpClient.CreateAsync(new StdioClientTransport(new() { Command = "no-such-program" })); return "ok"; },
            "Start the command by hand in a terminal. Does it run?");
        await TryAsync("nobody listens", async () => { await McpClient.CreateAsync(new HttpClientTransport(new() { Endpoint = new Uri("http://127.0.0.1:5999"), TransportMode = HttpTransportMode.StreamableHttp })); return "ok"; },
            "Is the server running? Is the port right?");
        await TryAsync("tools not registered", async () =>
        {
            await using WebApplication server = await Mcp.StartAsync(m => { });             // WithTools is missing
            await using McpClient client = await Mcp.ConnectAsync(server);
            return $"connected, tools capability: {(client.ServerCapabilities.Tools is null ? "missing" : "there")}";
        }, "Did you forget WithTools<...>()?");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Mistakes.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
wrong program          -> IOException
                          Start the command by hand in a terminal. Does it run?
nobody listens         -> SocketException
                          Is the server running? Is the port right?
tools not registered   -> connected, tools capability: missing
                          Did you forget WithTools<...>()?
```

The third mistake is the nastiest one, because there is **no** exception. The connection works, and there is simply nothing there.

### Step 6 – The Inspector (optional)

> **Concept.** The **MCP Inspector** is a small web page for testing. You see the tools of a server, fill in arguments and press a button, without writing a client. It needs Node.js.

```powershell
dotnet build
npx @modelcontextprotocol/inspector .\bin\Debug\net10.0\McpSetup.exe server
```

Your browser opens. Click **Connect**, then **Tools**, then **List Tools**, and try `add`. Stop the Inspector with `Ctrl+C`.

> `npx` downloads a program from the internet and runs it. Use it only with packages that you know. This one is published by the MCP project itself.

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

if (only is "all" or "1") await Versions.RunAsync();
if (only is "all" or "2") await OverStdio.RunAsync();
if (only is "all" or "3") await OverHttp.RunAsync();
if (only is "all" or "4") await Mistakes.RunAsync();
```

## 6. Expected Output

The versions can be newer. The other outputs are the same each time.

| Symptom | Look here |
|---|---|
| The client waits forever (stdio) | The server prints to `Console.Out`, or it ended with an error. Read its error output |
| Connection refused | Port, or the server is not running |
| No tools | Registration, attributes |
| 401 / 403 | Authentication (Lab 11) |

## 7. Verification

1. Part 2: the server is a different process.
2. Part 3: the same tools, but the same process.
3. Part 4: which of the three mistakes has no exception?
4. **Try it.** Write `Console.WriteLine("hello")` at the start of `Server.RunAsync`. What does the client do?
5. **Think.** Your tool reads files from the computer of the user. stdio or HTTP? (stdio, because the server must run on this computer.)

**Key takeaways**

- stdio: the client starts the server. HTTP: the server is waiting somewhere.
- With stdio, the output belongs to the protocol. Logs go to `Console.Error`.
- An empty list of tools usually means: not registered.

Next: [Lab 03 – Building Your First MCP Server Using C#](03-Building-First-MCP-Server-Using-CSharp.md)
