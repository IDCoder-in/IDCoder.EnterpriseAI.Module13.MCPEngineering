# Lab 03 – Building Your First MCP Server Using C#

## 1. Context

An MCP server exposes capabilities over Streamable HTTP. This lab hosts a first server with one echo tool and calls it from a client.

## 2. Goal

Create a .NET 10 Web application named `FirstMcpServer` and a console application named `FirstMcpClient`.

When the server is running, the client must print `hello ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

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
    public static string Echo(string message) => $"hello {message}";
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
var result = await client.CallToolAsync(
    "echo",
    new Dictionary<string, object?> { ["message"] = "ORD-1001" });
Console.WriteLine(result.Content.OfType<TextContentBlock>().First().Text);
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

```text
hello ORD-1001
```

## 7. Verification

1. Confirm the server starts on port `5903`.
2. Confirm the client prints `hello ORD-1001`.
3. Confirm the server uses Streamable HTTP.
