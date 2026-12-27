# Lab 11 – Implementing MCP Authentication and Authorization

## 1. Context

An MCP server must reject callers that do not present a valid token. This lab requires `Authorization: Bearer learnpath` before a client can call `GetOrderTotal`. A missing token and a wrong token must fail with HTTP `401`. A valid token must succeed.

## 2. Goal

Create a .NET 10 Web application named `SecureMcpServer` and a console application named `SecureMcpClient`.

When the server is running, `curl.exe` without a token must print HTTP `401`. A client without the token must fail. A client with `Bearer learnpath` must print `32.08` for `ORD-1001` and `Unknown order ORD-9999`.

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
mkdir C:\LearnPath\Module13\Lab11
cd C:\LearnPath\Module13\Lab11
dotnet new web -n SecureMcpServer -f net10.0
cd SecureMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in SecureMcpServer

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
app.Use(async (context, next) =>
{
    if (!string.Equals(context.Request.Headers.Authorization, "Bearer learnpath", StringComparison.Ordinal))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Unauthorized");
        return;
    }

    await next();
});
app.MapMcp();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1311') IS NULL CREATE DATABASE [NorthwindMcp1311];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1311;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1311;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
cd C:\LearnPath\Module13\Lab11
dotnet new console -n SecureMcpClient -f net10.0
cd SecureMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in SecureMcpClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

try
{
    await CallAsync(token: null, "ORD-1001");
    Console.WriteLine("UnauthorizedCall: succeeded");
}
catch (Exception ex)
{
    Console.WriteLine($"UnauthorizedCall: {ex.GetType().Name}");
}

try
{
    await CallAsync(token: "Bearer wrong-token", "ORD-1001");
    Console.WriteLine("WrongTokenCall: succeeded");
}
catch (Exception ex)
{
    Console.WriteLine($"WrongTokenCall: {ex.GetType().Name}");
}

string total = await CallAsync(token: "Bearer learnpath", "ORD-1001");
Console.WriteLine($"AuthorizedTotal: {total}");
string unknown = await CallAsync(token: "Bearer learnpath", "ORD-9999");
Console.WriteLine($"AuthorizedUnknown: {unknown}");
string empty = await CallAsync(token: "Bearer learnpath", "   ");
Console.WriteLine($"AuthorizedEmpty: {empty}");

static async Task<string> CallAsync(string? token, string orderId)
{
    var options = new HttpClientTransportOptions
    {
        Endpoint = new Uri("http://localhost:5912"),
        TransportMode = HttpTransportMode.StreamableHttp
    };
    if (!string.IsNullOrWhiteSpace(token))
    {
        options.AdditionalHeaders = new Dictionary<string, string>
        {
            ["Authorization"] = token
        };
    }

    await using var client = await McpClient.CreateAsync(new HttpClientTransport(options));
    var result = await client.CallToolAsync(
        "get_order_total",
        new Dictionary<string, object?> { ["orderId"] = orderId });
    return result.Content.OfType<TextContentBlock>().First().Text;
}
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab11\SecureMcpServer\SecureMcpServer.csproj
dotnet build C:\LearnPath\Module13\Lab11\SecureMcpClient\SecureMcpClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab11\SecureMcpServer
dotnet run --urls http://localhost:5912
```

In a second terminal, post an initialize request without a token, then run the client:

```powershell
cd C:\LearnPath\Module13\Lab11
@'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"Lab11","version":"1.0"}}}
'@ | Set-Content -Encoding utf8 .\initialize.json
curl.exe -s -o initialize-response.txt -w "HTTP %{http_code}`n" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary "@initialize.json" http://localhost:5912
curl.exe -s -o initialize-authorized.txt -w "HTTP %{http_code}`n" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "Authorization: Bearer learnpath" --data-binary "@initialize.json" http://localhost:5912
cd C:\LearnPath\Module13\Lab11\SecureMcpClient
dotnet run
```

## 6. Expected Output

The first `curl.exe` call must print `HTTP 401`. The authorized `curl.exe` call must print a success status such as `HTTP 200`. The unauthorized and wrong-token client calls must fail. The remaining client lines must include:

```text
AuthorizedTotal: 32.08
AuthorizedUnknown: Unknown order ORD-9999
AuthorizedEmpty: OrderId '': rejected
```

## 7. Verification

1. Confirm the `curl.exe` initialize without a token returns HTTP `401`.
2. Confirm the call without a token fails.
3. Confirm the call with `Bearer wrong-token` fails.
4. Confirm the call with `Bearer learnpath` returns `32.08`.
5. Confirm the authorized unknown order returns `Unknown order ORD-9999`.
6. Confirm the server is running on port `5912`.
