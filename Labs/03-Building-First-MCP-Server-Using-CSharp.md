# Lab 03 – Building Your First MCP Server Using C#

## 1. Context

An MCP server exposes capabilities over Streamable HTTP. This lab hosts a first Northwind server with one echo tool, then lists that tool and calls it from a client. The client also sends an empty message and an unknown tool name.

## 2. Goal

Create a .NET 10 Web application named `FirstMcpServer` and a console application named `FirstMcpClient`.

When the server is running, the client must list `echo`, print `hello ORD-1001` and `hello SKU-MUG`, print `Echo '': rejected` for an empty message, and print `UnknownTool:` with an exception name for `missing_echo`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. Use two terminals: start the server, then run the client.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab03
cd C:\LearnPath\Module13\Lab03
dotnet new web -n FirstMcpServer -f net10.0
cd FirstMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in FirstMcpServer

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

[McpServerToolType]
public static class EchoTool
{
    [McpServerTool, Description("Echoes the message back to the client.")]
    public static string Echo(string message)
    {
        if (string.IsNullOrWhiteSpace(message))
        {
            return "Echo '': rejected";
        }

        return $"hello {message}";
    }
}
```

### Step 3 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab03
dotnet new console -n FirstMcpClient -f net10.0
cd FirstMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in FirstMcpClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5903"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
foreach (var tool in await client.ListToolsAsync())
{
    Console.WriteLine($"Tool: {tool.Name}");
}

await CallEchoAsync(client, "ORD-1001");
await CallEchoAsync(client, "SKU-MUG");
await CallEchoAsync(client, "   ");
await CallUnknownAsync(client);

static async Task CallEchoAsync(McpClient client, string message)
{
    var result = await client.CallToolAsync(
        "echo",
        new Dictionary<string, object?> { ["message"] = message });
    Console.WriteLine(result.Content.OfType<TextContentBlock>().First().Text);
}

static async Task CallUnknownAsync(McpClient client)
{
    try
    {
        await client.CallToolAsync(
            "missing_echo",
            new Dictionary<string, object?> { ["message"] = "ORD-1001" });
        Console.WriteLine("UnknownTool: succeeded");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"UnknownTool: {ex.GetType().Name}");
    }
}
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab03\FirstMcpServer\FirstMcpServer.csproj
dotnet build C:\LearnPath\Module13\Lab03\FirstMcpClient\FirstMcpClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab03\FirstMcpServer
dotnet run --urls http://localhost:5903
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab03\FirstMcpClient
dotnet run
```

## 6. Expected Output

The unknown-tool exception name can vary. The remaining lines must include:

```text
Tool: echo
hello ORD-1001
hello SKU-MUG
Echo '': rejected
```

The last line must start with `UnknownTool:`.

## 7. Verification

1. Confirm the server starts on port `5903`.
2. Confirm the client lists `echo`.
3. Confirm the client prints `hello ORD-1001` and `hello SKU-MUG`.
4. Confirm the empty message is rejected.
5. Confirm the unknown tool `missing_echo` fails.
6. Confirm the server uses Streamable HTTP.
