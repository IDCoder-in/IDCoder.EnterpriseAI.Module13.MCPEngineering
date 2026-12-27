# Lab 07 – Building an MCP Client

## 1. Context

An MCP client discovers server capabilities and calls them. This lab hosts one Northwind server with tools, resources, and prompts. The client lists those capabilities, then makes two order-total calls against the running server: `ORD-1001` and `ORD-9999`. It also reads a missing resource and requests an unknown prompt.

## 2. Goal

Create a .NET 10 Web application named `ClientLabServer` and a console application named `OrderMcpClient`.

When the server is running, the client must list `get_order_total`, print `32.08` for `ORD-1001`, print `Unknown order ORD-9999`, list `order://ORD-1001`, print `MissingResource:` for `order://ORD-9999`, and print `UnknownPrompt:` for `missing_prompt`.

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
mkdir C:\LearnPath\Module13\Lab07
cd C:\LearnPath\Module13\Lab07
dotnet new web -n ClientLabServer -f net10.0
cd ClientLabServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in ClientLabServer

```csharp
using System.ComponentModel;
using System.Globalization;
using Microsoft.Data.SqlClient;
using ModelContextProtocol.Server;

await SeedAsync();
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly()
    .WithResourcesFromAssembly()
    .WithPromptsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1307') IS NULL CREATE DATABASE [NorthwindMcp1307];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1307;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
public static class OrderTools
{
    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static async Task<string> GetOrderTotal(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return "OrderId '': rejected";
        }

        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1307;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Total FROM dbo.Orders WHERE OrderId = @id", db);
        command.Parameters.AddWithValue("@id", orderId);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal total
            ? total.ToString("0.00", CultureInfo.InvariantCulture)
            : $"Unknown order {orderId}";
    }
}

[McpServerResourceType]
public static class OrderResources
{
    [McpServerResource(UriTemplate = "order://ORD-1001", Name = "ord-1001", MimeType = "text/plain")]
    [Description("Northwind order ORD-1001")]
    public static string GetOrder()
    {
        using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1307;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
        db.Open();
        using SqlCommand command = new("SELECT Total FROM dbo.Orders WHERE OrderId = 'ORD-1001'", db);
        object? value = command.ExecuteScalar();
        string total = value is decimal amount ? amount.ToString("0.00", CultureInfo.InvariantCulture) : "0.00";
        return $"ORD-1001 Northwind Retail total {total}";
    }
}

[McpServerPromptType]
public static class OrderPrompts
{
    [McpServerPrompt, Description("Ask about an order total.")]
    public static string OrderTotalPrompt(string orderId)
        => $"What is the total of {orderId}?";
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

foreach (var resource in await client.ListResourcesAsync())
{
    Console.WriteLine($"Resource: {resource.Uri}");
}

foreach (var prompt in await client.ListPromptsAsync())
{
    Console.WriteLine($"Prompt: {prompt.Name}");
}

await CallTotalAsync(client, "ORD-1001");
await CallTotalAsync(client, "ORD-9999");
await CallTotalAsync(client, "   ");

var read = await client.ReadResourceAsync("order://ORD-1001");
Console.WriteLine($"Read: {((TextResourceContents)read.Contents[0]).Text}");

try
{
    await client.ReadResourceAsync("order://ORD-9999");
    Console.WriteLine("MissingResource: succeeded");
}
catch (Exception ex)
{
    Console.WriteLine($"MissingResource: {ex.GetType().Name}");
}

var rendered = await client.GetPromptAsync(
    "order_total_prompt",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
foreach (var message in rendered.Messages)
{
    string text = message.Content is TextContentBlock block ? block.Text : message.Content?.ToString() ?? string.Empty;
    Console.WriteLine($"PromptText: {text}");
}

try
{
    await client.GetPromptAsync(
        "missing_prompt",
        new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
    Console.WriteLine("UnknownPrompt: succeeded");
}
catch (Exception ex)
{
    Console.WriteLine($"UnknownPrompt: {ex.GetType().Name}");
}

static async Task CallTotalAsync(McpClient client, string orderId)
{
    var result = await client.CallToolAsync(
        "get_order_total",
        new Dictionary<string, object?> { ["orderId"] = orderId });
    Console.WriteLine($"Total: {result.Content.OfType<TextContentBlock>().First().Text}");
}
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

The output must include:

```text
ToolCount: 1
Tool: get_order_total
Resource: order://ORD-1001
Prompt: order_total_prompt
Total: 32.08
Total: Unknown order ORD-9999
Total: OrderId '': rejected
Read: ORD-1001 Northwind Retail total 32.08
```

`MissingResource:` and `UnknownPrompt:` must each print an exception name. `PromptText:` must mention `ORD-1001`.

## 7. Verification

1. Confirm the client lists `get_order_total`.
2. Confirm the first total is `32.08`.
3. Confirm the second call returns `Unknown order ORD-9999`.
4. Confirm the empty order id is rejected.
5. Confirm the missing resource and unknown prompt fail.
6. Confirm the server is running on port `5907`.
