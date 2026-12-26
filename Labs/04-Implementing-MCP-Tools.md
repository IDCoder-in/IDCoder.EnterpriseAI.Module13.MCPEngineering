# Lab 04 – Implementing MCP Tools

## 1. Context

MCP tools are callable operations. This lab exposes `GetOrderTotal` and calls it for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web application named `OrderToolsServer` and a console application named `OrderToolsClient`.

When the server is running, the client must print `32.08`.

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
mkdir C:\LearnPath\Module13\Lab04
cd C:\LearnPath\Module13\Lab04
dotnet new web -n OrderToolsServer -f net10.0
cd OrderToolsServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in OrderToolsServer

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
public static class OrderTools
{
    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static string GetOrderTotal(string orderId)
        => orderId == "ORD-1001" ? "32.08" : "0";
}
```

### Step 3 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab04
dotnet new console -n OrderToolsClient -f net10.0
cd OrderToolsClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in OrderToolsClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5904"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
foreach (var tool in await client.ListToolsAsync())
{
    Console.WriteLine($"Tool: {tool.Name}");
}

var result = await client.CallToolAsync(
    "get_order_total",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
Console.WriteLine($"Total: {result.Content.OfType<TextContentBlock>().First().Text}");
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab04\OrderToolsServer\OrderToolsServer.csproj
dotnet build C:\LearnPath\Module13\Lab04\OrderToolsClient\OrderToolsClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab04\OrderToolsServer
dotnet run --urls http://localhost:5904
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab04\OrderToolsClient
dotnet run
```

## 6. Expected Output

```text
Tool: get_order_total
Total: 32.08
```

## 7. Verification

1. Confirm the tool name is `get_order_total`.
2. Confirm the total is `32.08`.
3. Confirm the server is running on port `5904`.
