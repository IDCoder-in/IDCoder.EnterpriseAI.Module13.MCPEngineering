# Lab 10 – Integrating MCP with Enterprise REST APIs

## 1. Context

Enterprise MCP tools often wrap existing REST APIs. This lab hosts an order API, then exposes that API as an MCP tool.

## 2. Goal

Create a .NET 10 Web API named `OrderRestApi`, a Web application named `RestMcpServer`, and a console application named `RestMcpClient`.

When both servers are running, the client must print `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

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
```

### Step 2 – Replace Program.cs in OrderRestApi

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderRestApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult Get(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound();
        }

        return Ok(new { orderId = "ORD-1001", total = 32.08m });
    }
}
```

### Step 4 – Create the MCP server

```powershell
cd C:\LearnPath\Module13\Lab10
dotnet new web -n RestMcpServer -f net10.0
cd RestMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 5 – Replace Program.cs in RestMcpServer

```csharp
using System.ComponentModel;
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
        HttpClient http = httpClientFactory.CreateClient("orders");
        OrderDto? order = await http.GetFromJsonAsync<OrderDto>($"/api/orders/{orderId}");
        return order?.Total.ToString("0.00") ?? "0";
    }
}

public sealed record OrderDto(string OrderId, decimal Total);
```

### Step 6 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab10
dotnet new console -n RestMcpClient -f net10.0
cd RestMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 7 – Replace Program.cs in RestMcpClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5911"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
var result = await client.CallToolAsync(
    "get_order_total",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
Console.WriteLine($"Total: {result.Content.OfType<TextContentBlock>().First().Text}");
```

### Step 8 – Build all projects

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

Run the client:

```powershell
cd C:\LearnPath\Module13\Lab10\RestMcpClient
dotnet run
```

## 6. Expected Output

```text
Total: 32.08
```

## 7. Verification

1. Confirm the REST API returns `ORD-1001`.
2. Confirm the MCP tool reads that API.
3. Confirm the client prints `32.08`.
