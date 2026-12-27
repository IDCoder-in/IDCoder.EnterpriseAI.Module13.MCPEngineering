# Lab 10 – Integrating MCP with Enterprise REST APIs

## 1. Context

Enterprise MCP tools often wrap existing REST APIs. This lab hosts a Northwind order API backed by SQL Server, then exposes that API as MCP tools. The REST API returns `ORD-1001` and HTTP `404` for `ORD-9999`. The MCP client then calls the same two orders through the tool.

## 2. Goal

Create a .NET 10 Web API named `OrderRestApi`, a Web application named `RestMcpServer`, and a console application named `RestMcpClient`.

When both servers are running, `curl.exe` must print HTTP `200` for `ORD-1001` and HTTP `404` for `ORD-9999`. The MCP client must print `32.08` for `ORD-1001` and `Unknown order ORD-9999`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

This lab is self-contained. Use three terminals: start the REST API, start the MCP server, then run the client.

## 4. Step-by-Step Practice

### Step 1 – Create the REST API

```powershell
mkdir C:\LearnPath\Module13\Lab10
cd C:\LearnPath\Module13\Lab10
dotnet new webapi -n OrderRestApi -f net10.0 --use-controllers
cd OrderRestApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderRestApi.http
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in OrderRestApi

```csharp
using Microsoft.Data.SqlClient;

await SeedAsync();
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1310') IS NULL CREATE DATABASE [NorthwindMcp1310];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1310;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Data.SqlClient;

namespace OrderRestApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1310;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [HttpGet("{orderId}")]
    public async Task<IActionResult> Get(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return BadRequest();
        }

        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @id", db);
        command.Parameters.AddWithValue("@id", orderId);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return NotFound();
        }

        return Ok(new
        {
            orderId = reader.GetString(0),
            total = reader.GetDecimal(1)
        });
    }
}
```

### Step 4 – Create CatalogController

Create `Controllers\CatalogController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Data.SqlClient;

namespace OrderRestApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class CatalogController : ControllerBase
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1310;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [HttpGet("{sku}")]
    public async Task<IActionResult> Get(string sku)
    {
        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Sku, Price FROM dbo.Catalog WHERE Sku = @sku", db);
        command.Parameters.AddWithValue("@sku", sku);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return NotFound();
        }

        return Ok(new
        {
            sku = reader.GetString(0),
            price = reader.GetDecimal(1)
        });
    }
}
```

### Step 5 – Create the MCP server

```powershell
cd C:\LearnPath\Module13\Lab10
dotnet new web -n RestMcpServer -f net10.0
cd RestMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 6 – Replace Program.cs in RestMcpServer

```csharp
using System.ComponentModel;
using System.Globalization;
using System.Net;
using System.Net.Http.Json;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHttpClient("orders", client => client.BaseAddress = new Uri("http://localhost:5910"));
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

[McpServerToolType]
public sealed class OrderTools(IHttpClientFactory httpClientFactory)
{
    [McpServerTool, Description("Return the total for a Northwind order from the REST API.")]
    public async Task<string> GetOrderTotal(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return "OrderId '': rejected";
        }

        HttpClient http = httpClientFactory.CreateClient("orders");
        using HttpResponseMessage response = await http.GetAsync($"/api/orders/{orderId}");
        if (response.StatusCode == HttpStatusCode.NotFound)
        {
            return $"Unknown order {orderId}";
        }

        response.EnsureSuccessStatusCode();
        OrderDto? order = await response.Content.ReadFromJsonAsync<OrderDto>();
        return order?.Total.ToString("0.00", CultureInfo.InvariantCulture) ?? $"Unknown order {orderId}";
    }

    [McpServerTool, Description("Return the catalog price for a Northwind SKU from the REST API.")]
    public async Task<string> GetSkuPrice(string sku)
    {
        if (string.IsNullOrWhiteSpace(sku))
        {
            return "Sku '': rejected";
        }

        HttpClient http = httpClientFactory.CreateClient("orders");
        using HttpResponseMessage response = await http.GetAsync($"/api/catalog/{sku}");
        if (response.StatusCode == HttpStatusCode.NotFound)
        {
            return $"Unknown sku {sku}";
        }

        response.EnsureSuccessStatusCode();
        CatalogDto? item = await response.Content.ReadFromJsonAsync<CatalogDto>();
        return item?.Price.ToString("0.00", CultureInfo.InvariantCulture) ?? $"Unknown sku {sku}";
    }
}

public sealed record OrderDto(string OrderId, decimal Total);
public sealed record CatalogDto(string Sku, decimal Price);
```

### Step 7 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab10
dotnet new console -n RestMcpClient -f net10.0
cd RestMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 8 – Replace Program.cs in RestMcpClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5911"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
foreach (var tool in await client.ListToolsAsync())
{
    Console.WriteLine($"Tool: {tool.Name}");
}

await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "ORD-9999" });
await CallAndPrintAsync(client, "Price", "get_sku_price", new Dictionary<string, object?> { ["sku"] = "SKU-MUG" });
await CallAndPrintAsync(client, "Total", "get_order_total", new Dictionary<string, object?> { ["orderId"] = "   " });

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

### Step 9 – Build all projects

```powershell
dotnet build C:\LearnPath\Module13\Lab10\OrderRestApi\OrderRestApi.csproj
dotnet build C:\LearnPath\Module13\Lab10\RestMcpServer\RestMcpServer.csproj
dotnet build C:\LearnPath\Module13\Lab10\RestMcpClient\RestMcpClient.csproj
```

## 5. Execution

Start the REST API:

```powershell
cd C:\LearnPath\Module13\Lab10\OrderRestApi
dotnet run --urls http://localhost:5910
```

Start the MCP server:

```powershell
cd C:\LearnPath\Module13\Lab10\RestMcpServer
dotnet run --urls http://localhost:5911
```

In a third terminal, probe the REST API, then run the client:

```powershell
curl.exe -s -w "`nHTTP %{http_code}`n" http://localhost:5910/api/orders/ORD-1001
curl.exe -s -w "`nHTTP %{http_code}`n" http://localhost:5910/api/orders/ORD-9999
curl.exe -s -w "`nHTTP %{http_code}`n" http://localhost:5910/api/catalog/SKU-MUG
cd C:\LearnPath\Module13\Lab10\RestMcpClient
dotnet run
```

## 6. Expected Output

The REST probes must include HTTP `200` for `ORD-1001`, HTTP `404` for `ORD-9999`, and HTTP `200` for `SKU-MUG`. The client output must include:

```text
Tool: get_order_total
Tool: get_sku_price
Total: 32.08
Total: Unknown order ORD-9999
Price: 7.08
Total: OrderId '': rejected
```

## 7. Verification

1. Confirm the REST API returns `ORD-1001` with HTTP `200`.
2. Confirm the REST API returns HTTP `404` for `ORD-9999`.
3. Confirm the MCP tool reads that API and prints `32.08`.
4. Confirm the MCP tool prints `Unknown order ORD-9999`.
5. Confirm `SKU-MUG` prints `7.08`.
6. Confirm the empty order id is rejected.
