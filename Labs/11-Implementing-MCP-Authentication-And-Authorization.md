# Lab 11 – Implementing MCP Authentication and Authorization

## 1. Context

An MCP server must reject callers that do not present a valid token. This lab requires `Authorization: Bearer learnpath` before a client can call `GetOrderTotal`.

## 2. Goal

Create a .NET 10 Web application named `SecureMcpServer` and a console application named `SecureMcpClient`.

When the server is running, a client without the token must fail, and a client with the token must print `32.08`.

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
mkdir C:\LearnPath\Module13\Lab11
cd C:\LearnPath\Module13\Lab11
dotnet new web -n SecureMcpServer -f net10.0
cd SecureMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in SecureMcpServer

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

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
    await CallAsync(authorized: false);
    Console.WriteLine("UnauthorizedCall: succeeded");
}
catch (Exception ex)
{
    Console.WriteLine($"UnauthorizedCall: {ex.GetType().Name}");
}

string total = await CallAsync(authorized: true);
Console.WriteLine($"AuthorizedTotal: {total}");

static async Task<string> CallAsync(bool authorized)
{
    var options = new HttpClientTransportOptions
    {
        Endpoint = new Uri("http://localhost:5912"),
        TransportMode = HttpTransportMode.StreamableHttp
    };
    if (authorized)
    {
        options.AdditionalHeaders = new Dictionary<string, string>
        {
            ["Authorization"] = "Bearer learnpath"
        };
    }

    await using var client = await McpClient.CreateAsync(new HttpClientTransport(options));
    var result = await client.CallToolAsync(
        "get_order_total",
        new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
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

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab11\SecureMcpClient
dotnet run
```

## 6. Expected Output

The unauthorized call must fail. The authorized total must be `32.08`.

## 7. Verification

1. Confirm the call without a token fails.
2. Confirm the call with `Bearer learnpath` returns `32.08`.
3. Confirm the server is running on port `5912`.
