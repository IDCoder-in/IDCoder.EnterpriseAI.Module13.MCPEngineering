# Lab 12 – Implementing Secure MCP Tool Execution

## 1. Context

Authentication is not enough. A tool must also authorize the action. This lab lets a warehouse caller read `ORD-1001`, and blocks a refund unless the role is `Finance`.

## 2. Goal

Create a .NET 10 Web application named `SecureToolsServer` and a console application named `SecureToolsClient`.

When the server is running, the client must print the order total and a blocked refund for the warehouse role.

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
mkdir C:\LearnPath\Module13\Lab12
cd C:\LearnPath\Module13\Lab12
dotnet new web -n SecureToolsServer -f net10.0
cd SecureToolsServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in SecureToolsServer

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
public static class SecureOrderTools
{
    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static string GetOrderTotal(string orderId, string role)
    {
        if (role is not ("Warehouse" or "Finance"))
        {
            return "Forbidden";
        }

        return orderId == "ORD-1001" ? "32.08" : "0";
    }

    [McpServerTool, Description("Refund a Northwind order. Finance role required.")]
    public static string RefundOrder(string orderId, string role)
    {
        if (!string.Equals(role, "Finance", StringComparison.OrdinalIgnoreCase))
        {
            return "Refund blocked for role " + role;
        }

        return $"Refund completed for {orderId} total 32.08";
    }
}
```

### Step 3 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab12
dotnet new console -n SecureToolsClient -f net10.0
cd SecureToolsClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in SecureToolsClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5913"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);

var total = await client.CallToolAsync(
    "get_order_total",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001", ["role"] = "Warehouse" });
Console.WriteLine($"Total: {total.Content.OfType<TextContentBlock>().First().Text}");

var refund = await client.CallToolAsync(
    "refund_order",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001", ["role"] = "Warehouse" });
Console.WriteLine($"Refund: {refund.Content.OfType<TextContentBlock>().First().Text}");
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab12\SecureToolsServer\SecureToolsServer.csproj
dotnet build C:\LearnPath\Module13\Lab12\SecureToolsClient\SecureToolsClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab12\SecureToolsServer
dotnet run --urls http://localhost:5913
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab12\SecureToolsClient
dotnet run
```

## 6. Expected Output

```text
Total: 32.08
Refund: Refund blocked for role Warehouse
```

## 7. Verification

1. Confirm the warehouse role can read the total `32.08`.
2. Confirm the warehouse refund is blocked.
3. Confirm the server is running on port `5913`.
