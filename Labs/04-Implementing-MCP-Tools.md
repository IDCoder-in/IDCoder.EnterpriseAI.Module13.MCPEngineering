# Lab 04 – Implementing MCP Tools

## 1. Context

MCP tools are callable operations. Northwind order tools read live SQL Server rows so `GetOrderTotal` and `GetSkuPrice` stay aligned with the catalog. This lab lists those tools, then calls them for `ORD-1001`, `ORD-9999`, `SKU-TEA`, `SKU-MUG`, and an empty order id.

## 2. Goal

Create a .NET 10 Web application named `OrderToolsServer` and a console application named `OrderToolsClient`.

When the server is running, the client must list `get_order_total` and `get_sku_price`, print total `32.08` for `ORD-1001`, print `Unknown order ORD-9999`, print `12.50` for `SKU-TEA`, print `7.08` for `SKU-MUG`, and print `OrderId '': rejected` for an empty order id.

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
mkdir C:\LearnPath\Module13\Lab04
cd C:\LearnPath\Module13\Lab04
dotnet new web -n OrderToolsServer -f net10.0
cd OrderToolsServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in OrderToolsServer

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
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1304') IS NULL CREATE DATABASE [NorthwindMcp1304];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1304;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, Customer nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL);
        IF OBJECT_ID('dbo.Catalog') IS NULL
        CREATE TABLE dbo.Catalog (Sku nvarchar(20) PRIMARY KEY, Name nvarchar(80) NOT NULL, Price decimal(10,2) NOT NULL);
        MERGE dbo.Orders AS t
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS Customer, CAST(32.08 AS decimal(10,2)) AS Total) AS s
        ON t.OrderId = s.OrderId
        WHEN MATCHED THEN UPDATE SET Customer = s.Customer, Total = s.Total
        WHEN NOT MATCHED THEN INSERT (OrderId, Customer, Total) VALUES (s.OrderId, s.Customer, s.Total);
        MERGE dbo.Catalog AS t
        USING (VALUES ('SKU-TEA','Tea', CAST(12.50 AS decimal(10,2))), ('SKU-MUG','Ceramic mug', CAST(7.08 AS decimal(10,2)))) AS s(Sku, Name, Price)
        ON t.Sku = s.Sku
        WHEN MATCHED THEN UPDATE SET Name = s.Name, Price = s.Price
        WHEN NOT MATCHED THEN INSERT (Sku, Name, Price) VALUES (s.Sku, s.Name, s.Price);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

[McpServerToolType]
public static class OrderTools
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1304;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static async Task<string> GetOrderTotal(string orderId)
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

    [McpServerTool, Description("Return the catalog price for a Northwind SKU.")]
    public static async Task<string> GetSkuPrice(string sku)
    {
        if (string.IsNullOrWhiteSpace(sku))
        {
            return "Sku '': rejected";
        }

        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Price FROM dbo.Catalog WHERE Sku = @sku", db);
        command.Parameters.AddWithValue("@sku", sku);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal price
            ? price.ToString("0.00", CultureInfo.InvariantCulture)
            : $"Unknown sku {sku}";
    }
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

await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "ORD-9999" });
await CallAndPrintAsync(client, "Price", "get_sku_price", new Dictionary<string, object?> { ["sku"] = "SKU-TEA" });
await CallAndPrintAsync(client, "Price", "get_sku_price", new Dictionary<string, object?> { ["sku"] = "SKU-MUG" });
await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "   " });
await CallAndPrintAsync(client, "Price", "get_sku_price", new Dictionary<string, object?> { ["sku"] = "SKU-UNKNOWN" });

static async Task CallAndPrintAsync(
    McpClient client,
    string label,
    string tool,
    Dictionary<string, object?> arguments)
{
    var result = await client.CallToolAsync(tool, arguments);
    Console.WriteLine($"{label}: {result.Content.OfType<TextContentBlock>().First().Text}");
}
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
Tool: get_sku_price
Total: 32.08
Total: Unknown order ORD-9999
Price: 12.50
Price: 7.08
Total: OrderId '': rejected
Price: Unknown sku SKU-UNKNOWN
```

Tool order can vary. Both tool names must appear.

## 7. Verification

1. Confirm the tool names `get_order_total` and `get_sku_price` are listed.
2. Confirm `ORD-1001` returns `32.08`.
3. Confirm `ORD-9999` returns `Unknown order ORD-9999`.
4. Confirm `SKU-TEA` returns `12.50` and `SKU-MUG` returns `7.08`.
5. Confirm the empty order id is rejected.
6. Confirm the server is running on port `5904`.
