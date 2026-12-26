# Lab 07 – Building an MCP Client

## 1. Context

An MCP client discovers server capabilities and calls them. This lab lists tools and reads the `ORD-1001` total.

## 2. Goal

Create a .NET 10 Web application named `ClientLabServer` and a console application named `OrderMcpClient`.

When the server is running, the client must list `get_order_total` and print `32.08`.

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
mkdir C:\LearnPath\Module13\Lab07
cd C:\LearnPath\Module13\Lab07
dotnet new web -n ClientLabServer -f net10.0
cd ClientLabServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in ClientLabServer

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
cd C:\LearnPath\Module13\Lab07
dotnet new console -n OrderMcpClient -f net10.0
cd OrderMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in OrderMcpClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5907"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
IList<McpClientTool> tools = await client.ListToolsAsync();
Console.WriteLine($"ToolCount: {tools.Count}");
foreach (McpClientTool tool in tools)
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
dotnet build C:\LearnPath\Module13\Lab07\ClientLabServer\ClientLabServer.csproj
dotnet build C:\LearnPath\Module13\Lab07\OrderMcpClient\OrderMcpClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab07\ClientLabServer
dotnet run --urls http://localhost:5907
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab07\OrderMcpClient
dotnet run
```

## 6. Expected Output

```text
ToolCount: 1
Tool: get_order_total
Total: 32.08
```

## 7. Verification

1. Confirm the client lists `get_order_total`.
2. Confirm the total is `32.08`.
3. Confirm the server is running on port `5907`.
