# Lab 12 – Implementing Secure MCP Tool Execution

## 1. Context

Authentication is not enough. A tool must also authorize the action. This lab lets `Warehouse` and `Finance` read `ORD-1001` from SQL Server, blocks a refund unless the role is `Finance`, and rejects an unknown role.

## 2. Goal

Create a .NET 10 Web application named `SecureToolsServer` and a console application named `SecureToolsClient`.

When the server is running, the client must print total `32.08` for `Warehouse`, `Refund blocked for role Warehouse`, `Refund completed for ORD-1001 total 32.08` for `Finance`, `Forbidden` for role `Unknown`, and `Unknown order ORD-9999` for a Finance refund of a missing order.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

This lab is self-contained. Use two terminals: start the server, then run the client.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab12
cd C:\LearnPath\Module13\Lab12
dotnet new web -n SecureToolsServer -f net10.0
cd SecureToolsServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in SecureToolsServer

```csharp
using System.ComponentModel;
using System.Globalization;
using Microsoft.Data.SqlClient;
using ModelContextProtocol.Server;

await SeedAsync();
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1312') IS NULL CREATE DATABASE [NorthwindMcp1312];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1312;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, Customer nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL);
        MERGE dbo.Orders AS t
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS Customer, CAST(32.08 AS decimal(10,2)) AS Total) AS s
        ON t.OrderId = s.OrderId
        WHEN MATCHED THEN UPDATE SET Customer = s.Customer, Total = s.Total
        WHEN NOT MATCHED THEN INSERT (OrderId, Customer, Total) VALUES (s.OrderId, s.Customer, s.Total);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

[McpServerToolType]
public static class SecureOrderTools
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1312;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static async Task<string> GetOrderTotal(string orderId, string role)
    {
        if (role is not ("Warehouse" or "Finance"))
        {
            return "Forbidden";
        }

        return await ReadTotalAsync(orderId);
    }

    [McpServerTool, Description("Refund a Northwind order. Finance role required.")]
    public static async Task<string> RefundOrder(string orderId, string role)
    {
        if (!string.Equals(role, "Finance", StringComparison.OrdinalIgnoreCase))
        {
            return "Refund blocked for role " + role;
        }

        string total = await ReadTotalAsync(orderId);
        if (total.StartsWith("Unknown order", StringComparison.Ordinal) || total.StartsWith("OrderId", StringComparison.Ordinal))
        {
            return total;
        }

        return $"Refund completed for {orderId} total {total}";
    }

    private static async Task<string> ReadTotalAsync(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return "OrderId '': rejected";
        }

        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Total FROM dbo.Orders WHERE OrderId = @id", db);
        command.Parameters.AddWithValue("@id", orderId);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal total
            ? total.ToString("0.00", CultureInfo.InvariantCulture)
            : $"Unknown order {orderId}";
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
foreach (var tool in await client.ListToolsAsync())
{
    Console.WriteLine($"Tool: {tool.Name}");
}

await CallAndPrintAsync(client, "Total", "get_order_total", "ORD-1001", "Warehouse");
await CallAndPrintAsync(client, "Total", "get_order_total", "ORD-1001", "Finance");
await CallAndPrintAsync(client, "Total", "get_order_total", "ORD-1001", "Unknown");
await CallAndPrintAsync(client, "Refund", "refund_order", "ORD-1001", "Warehouse");
await CallAndPrintAsync(client, "Refund", "refund_order", "ORD-1001", "Finance");
await CallAndPrintAsync(client, "Refund", "refund_order", "ORD-9999", "Finance");
await CallAndPrintAsync(client, "Total", "get_order_total", "   ", "Warehouse");

static async Task CallAndPrintAsync(
    McpClient client,
    string label,
    string tool,
    string orderId,
    string role)
{
    var result = await client.CallToolAsync(
        tool,
        new Dictionary<string, object?> { ["orderId"] = orderId, ["role"] = role });
    Console.WriteLine($"{label}: {result.Content.OfType<TextContentBlock>().First().Text}");
}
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
Tool: get_order_total
Tool: refund_order
Total: 32.08
Total: 32.08
Total: Forbidden
Refund: Refund blocked for role Warehouse
Refund: Refund completed for ORD-1001 total 32.08
Refund: Unknown order ORD-9999
Total: OrderId '': rejected
```

Tool order can vary. Both tool names must appear.

## 7. Verification

1. Confirm the Warehouse role can read the total `32.08`.
2. Confirm the Finance role can also read the total `32.08`.
3. Confirm role `Unknown` prints `Forbidden`.
4. Confirm the Warehouse refund is blocked.
5. Confirm the Finance refund is allowed for `ORD-1001`.
6. Confirm a Finance refund of `ORD-9999` returns `Unknown order ORD-9999`.
7. Confirm the server is running on port `5913`.
