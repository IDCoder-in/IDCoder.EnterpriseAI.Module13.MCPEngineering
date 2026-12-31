# Lab 10 – Integrating MCP with Enterprise REST APIs

## 1. Context

Your company already has REST APIs. You do not have to write them again. You put a thin **MCP server in front of them**. It translates between the world of the models and the world of the APIs.

> **Concept – a hotel concierge.** You say: "A table for two at eight, please." The concierge knows the phone numbers, calls three restaurants, and tells you: "At Luigi's, at eight." You never see the phone calls. A good MCP server is a concierge and not a phone book.

```text
agent ──MCP──▶ MCP server (adapter) ──REST + key──▶ Orders API, Customers API ...
```

## 2. Goal

- See why "one endpoint = one tool" is usually bad.
- Build a task tool that combines several API calls.
- Translate errors and hide the API key.
- Reduce the amount of data.
- Protect the API with a cache and a timeout.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab10
cd C:\LearnPath\Module13\Lab10
dotnet new web -n McpRestAdapter -f net10.0
cd McpRestAdapter
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Mcp.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class Mcp
{
    // Starts a real MCP server over HTTP on a free port, inside this program.
    public static async Task<WebApplication> StartAsync(
        Action<IMcpServerBuilder> add, Action<WebApplicationBuilder>? services = null, Action<WebApplication>? middleware = null)
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.Logging.ClearProviders();                                   // keep the console clean
        builder.WebHost.UseUrls("http://127.0.0.1:0");                      // 0 = any free port
        services?.Invoke(builder);
        add(builder.Services.AddMcpServer().WithHttpTransport(o => o.Stateless = true));

        WebApplication app = builder.Build();
        middleware?.Invoke(app);
        app.MapMcp();
        await app.StartAsync();
        return app;
    }

    // Connects a client to this server.
    public static Task<McpClient> ConnectAsync(WebApplication server, string? token = null, McpClientOptions? options = null)
    {
        HttpClientTransportOptions transport = new() { Endpoint = new Uri(server.Urls.First()), TransportMode = HttpTransportMode.StreamableHttp };
        if (token is not null) transport.AdditionalHeaders = new Dictionary<string, string> { ["Authorization"] = $"Bearer {token}" };
        return McpClient.CreateAsync(new HttpClientTransport(transport), options);
    }

    public static string Text(CallToolResult result) => string.Join("\n", result.Content.OfType<TextContentBlock>().Select(c => c.Text));
}
```

`Mcp.cs` is plumbing. `Mcp.StartAsync(...)` starts a real MCP server on a free port, and `Mcp.ConnectAsync(server)` connects a client to it. Both run in **one** program, so you need only one terminal. In real life, they are two programs, often on two computers. Lab 03 shows this.

**Create:** `CompanyApi.cs`

```csharp
// An "old" company API. It knows nothing about AI. It runs inside this program.
public static class CompanyApi
{
    public static int Requests;

    public static async Task<WebApplication> StartAsync()
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.Logging.ClearProviders();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        WebApplication app = builder.Build();
        app.Use(async (context, next) =>
        {
            Interlocked.Increment(ref Requests);
            if (context.Request.Headers["X-Api-Key"] != "company-key") { context.Response.StatusCode = 401; return; }
            await next();
        });
        app.MapGet("/customers", (string email) => email == "lena@example.com" ? Results.Ok(new[] { new { id = 17, name = "Lena", segment = "B2C", taxId = "T-998877", createdBy = "import-job" } }) : Results.Ok(Array.Empty<object>()));
        app.MapGet("/customers/{id:int}/orders", (int id) => Results.Ok(new[] { new { id = "ORD-1001", statusCode = 40, shipmentId = 5001 }, new { id = "ORD-1002", statusCode = 30, shipmentId = 5002 } }));
        app.MapGet("/shipments/{id:int}", (int id) => id == 5002 ? Results.Ok(new { id, eta = "2026-05-08", carrier = "FastBox", internalRoute = "HH-7-B" }) : Results.NotFound());
        app.MapGet("/reports", () => Results.StatusCode(503));
        await app.StartAsync();
        return app;
    }

    public static void AddTo(WebApplicationBuilder builder, WebApplication api) =>
        builder.Services.AddHttpClient("company", http =>
        {
            http.BaseAddress = new Uri(api.Urls.First());
            http.Timeout = TimeSpan.FromSeconds(3);
            http.DefaultRequestHeaders.Add("X-Api-Key", "company-key");     // stays in the server. Read it from a key vault in production
        });
}
```

### Step 2 – The phone book: one tool for each endpoint

> **Concept.** The simplest idea is to copy each endpoint into a tool. It works, but the model must then know your API: first find the customer, take the id, load the orders, understand `statusCode 30`, take the shipment id ... Four calls, four chances for a mistake.

**Create:** `PhoneBook.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class PhoneBookTools
{
    [McpServerTool, Description("GET /customers?email=")] public static Task<string> GetCustomers(IHttpClientFactory f, string email) => f.CreateClient("company").GetStringAsync($"/customers?email={Uri.EscapeDataString(email)}");
    [McpServerTool, Description("GET /customers/{id}/orders")] public static Task<string> GetCustomerOrders(IHttpClientFactory f, int id) => f.CreateClient("company").GetStringAsync($"/customers/{id}/orders");
    [McpServerTool, Description("GET /shipments/{id}")] public static Task<string> GetShipment(IHttpClientFactory f, int id) => f.CreateClient("company").GetStringAsync($"/shipments/{id}");
}

public static class PhoneBook
{
    public static async Task RunAsync()
    {
        await using WebApplication api = await CompanyApi.StartAsync();
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<PhoneBookTools>(), b => CompanyApi.AddTo(b, api));
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine("Question: When does the open order of lena@example.com arrive?");
        int size = 0;
        foreach (var (tool, args) in new (string, Dictionary<string, object?>)[] { ("get_customers", new() { ["email"] = "lena@example.com" }), ("get_customer_orders", new() { ["id"] = 17 }), ("get_shipment", new() { ["id"] = 5002 }) })
        {
            string text = Mcp.Text(await client.CallToolAsync(tool, args));
            size += text.Length;
            Console.WriteLine($"{tool,-20} -> {text}");
        }
        Console.WriteLine($"3 tool calls, {size} characters for the model, tax id included");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await PhoneBook.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Question: When does the open order of lena@example.com arrive?
get_customers        -> [{"id":17,"name":"Lena","segment":"B2C","taxId":"T-998877","createdBy":"import-job"}]
get_customer_orders  -> [{"id":"ORD-1001","statusCode":40,"shipmentId":5001},{"id":"ORD-1002","statusCode":30,"shipmentId":5002}]
get_shipment         -> {"id":5002,"eta":"2026-05-08","carrier":"FastBox","internalRoute":"HH-7-B"}
3 tool calls, 265 characters for the model, tax id included
```

### Step 3 – The concierge: one tool for each task

> **Concept.** Design a tool from the **question of the user**: "What about the orders of this customer?" The C# code does the three API calls, translates the number codes into words, and returns only what helps. One call for the model, and no knowledge of the API.

**Create:** `Concierge.cs`

```csharp
using System.ComponentModel;
using System.Net;
using System.Net.Http.Json;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

public sealed record CustomerDto(int Id, string Name);
public sealed record OrderDto(string Id, int StatusCode, int ShipmentId);
public sealed record ShipmentDto(string Eta, string Carrier);

[McpServerToolType]
public sealed class ConciergeTools
{
    [McpServerTool(ReadOnly = true), Description("Shows the orders of a customer with state and arrival day. Use it for every question about where the orders of a customer are.")]
    public static async Task<string> GetOrdersOfCustomer(IHttpClientFactory factory, [Description("Email address of the customer")] string email, CancellationToken cancellationToken)
    {
        HttpClient http = factory.CreateClient("company");
        CustomerDto customer = (await http.GetFromJsonAsync<CustomerDto[]>($"/customers?email={Uri.EscapeDataString(email)}", cancellationToken))!.FirstOrDefault()
            ?? throw new McpException($"There is no customer with the email {email}. Ask for another address.");
        List<string> lines = [];
        foreach (OrderDto o in (await http.GetFromJsonAsync<OrderDto[]>($"/customers/{customer.Id}/orders", cancellationToken))!)
        {
            string state = o.StatusCode switch { 10 => "new", 30 => "on its way", 40 => "delivered", _ => "in progress" };
            string eta = "";
            if (o.StatusCode == 30)
            {
                HttpResponseMessage r = await http.GetAsync($"/shipments/{o.ShipmentId}", cancellationToken);
                eta = r.StatusCode == HttpStatusCode.OK ? $", arrives on {(await r.Content.ReadFromJsonAsync<ShipmentDto>(cancellationToken))!.Eta}" : ", arrival day unknown";
            }
            lines.Add($"{o.Id}: {state}{eta}");
        }
        return string.Join("\n", lines);
    }
}

public static class Concierge
{
    public static async Task RunAsync()
    {
        await using WebApplication api = await CompanyApi.StartAsync();
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ConciergeTools>(), b => CompanyApi.AddTo(b, api));
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string email in new[] { "lena@example.com", "nobody@example.com" })
        {
            string text = Mcp.Text(await client.CallToolAsync("get_orders_of_customer", new Dictionary<string, object?> { ["email"] = email }));
            Console.WriteLine($"{email} ({text.Length} characters)\n{text}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Concierge.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
lena@example.com (63 characters)
ORD-1001: delivered
ORD-1002: on its way, arrives on 2026-05-08

nobody@example.com (133 characters)
An error occurred invoking 'get_orders_of_customer': There is no customer with the email nobody@example.com. Ask for another address.
```

**What changed?** One call instead of three, less text, words instead of codes, and no tax id.

### Step 4 – Translate errors

> **Concept.** "503 Service Unavailable" means something to you, but it does not tell the model what to do. Translate the errors in **one place**, so that each tool behaves in the same way.

**Create:** `TranslateErrors.cs`

```csharp
using System.ComponentModel;
using System.Net;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

public static class ApiErrors
{
    public static async Task<string> GetAsync(HttpClient http, string path)
    {
        try
        {
            HttpResponseMessage r = await http.GetAsync(path);
            return r.StatusCode switch
            {
                HttpStatusCode.OK => await r.Content.ReadAsStringAsync(),
                HttpStatusCode.NotFound => throw new McpException("This entry does not exist. Check the number."),
                HttpStatusCode.Unauthorized or HttpStatusCode.Forbidden => throw new McpException("The server has no access to this data. Do not try again. Inform the support."),
                _ => throw new McpException("The company system is busy. Try again in some minutes.")
            };
        }
        catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException) { throw new McpException("The company system does not answer. Try again in some minutes."); }
    }
}

[McpServerToolType]
public sealed class ErrorTools
{
    [McpServerTool, Description("Without translation")] public static Task<string> Raw(IHttpClientFactory f, string path) => f.CreateClient("company").GetStringAsync(path);
    [McpServerTool, Description("With translation")] public static Task<string> Translated(IHttpClientFactory f, string path) => ApiErrors.GetAsync(f.CreateClient("company"), path);
}

public static class TranslateErrors
{
    public static async Task RunAsync()
    {
        await using WebApplication api = await CompanyApi.StartAsync();
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ErrorTools>(), b => CompanyApi.AddTo(b, api));
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string path in new[] { "/shipments/1", "/reports" })
            foreach (string tool in new[] { "raw", "translated" })
                Console.WriteLine($"{path,-13} {tool,-10} -> {Mcp.Text(await client.CallToolAsync(tool, new Dictionary<string, object?> { ["path"] = path }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await TranslateErrors.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
/shipments/1  raw        -> An error occurred invoking 'raw'.
/shipments/1  translated -> An error occurred invoking 'translated': This entry does not exist. Check the number.
/reports      raw        -> An error occurred invoking 'raw'.
/reports      translated -> An error occurred invoking 'translated': The company system is busy. Try again in some minutes.
```

> The parameter `path` exists only for this demonstration. In a real server, **never** let the model choose a path. It could reach each address of your API.

### Step 5 – Protect the API: cache

> **Concept.** An agent asks the same thing again and again, much faster than a person. An old API may not survive that. For data that changes slowly (products, rules, customers), keep the answer for a short time.

**Create:** `WithCache.cs`

```csharp
using Microsoft.Extensions.Caching.Memory;

public static class WithCache
{
    public static async Task RunAsync()
    {
        await using WebApplication api = await CompanyApi.StartAsync();
        using HttpClient http = new() { BaseAddress = new Uri(api.Urls.First()) };
        http.DefaultRequestHeaders.Add("X-Api-Key", "company-key");
        using MemoryCache cache = new(new MemoryCacheOptions());

        foreach (bool useCache in new[] { false, true })
        {
            CompanyApi.Requests = 0;
            for (int i = 0; i < 20; i++)
            {
                const string path = "/shipments/5002";
                if (useCache) await cache.GetOrCreateAsync(path, e => { e.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(30); return http.GetStringAsync(path); });
                else await http.GetStringAsync(path);
            }
            Console.WriteLine($"{(useCache ? "with cache   " : "without cache")}: 20 questions, {CompanyApi.Requests} request(s) to the API");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithCache.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
without cache: 20 questions, 20 request(s) to the API
with cache   : 20 questions, 1 request(s) to the API
```

> **Careful with personal data.** The key of the cache must contain everything that decides about the answer, also the **user**. Otherwise Omar gets the cached orders of Lena.

### Step 6 – Which endpoints become tools?

> **Concept.** Not everything belongs into MCP. Ask: does a user need it in a conversation? How dangerous is it? A good server for an API with 80 endpoints often has only 5 to 10 tools.

**Create:** `WhichOnes.cs`

```csharp
public static class WhichOnes
{
    public static Task RunAsync()
    {
        foreach (var (endpoint, asked, changes, bulk) in new[]
        {
            ("GET /orders/{id}", true, false, false), ("POST /orders/{id}/cancel", true, true, false),
            ("GET /internal/metrics", false, false, false), ("DELETE /customers", false, true, true), ("GET /orders?all=true", true, false, true)
        })
            Console.WriteLine($"{endpoint,-26} -> {(!asked ? "no tool" : bulk ? "tool with filter and maximum" : changes ? "tool with confirmation" : "read-only tool")}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await WhichOnes.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
GET /orders/{id}           -> read-only tool
POST /orders/{id}/cancel   -> tool with confirmation
GET /internal/metrics      -> no tool
DELETE /customers          -> no tool
GET /orders?all=true       -> tool with filter and maximum
```

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await PhoneBook.RunAsync();
if (only is "all" or "2") await Concierge.RunAsync();
if (only is "all" or "3") await TranslateErrors.RunAsync();
if (only is "all" or "4") await WithCache.RunAsync();
if (only is "all" or "5") await WhichOnes.RunAsync();
```

## 6. Expected Output

All parts are exact.

| The API speaks | The tool says |
|---|---|
| `statusCode: 30` | "on its way" |
| 404 | "This entry does not exist. Check the number." |
| 12 fields | The 2 important ones |
| 3 endpoints | 1 task |

**Common mistakes**

| Mistake | Better |
|---|---|
| Generating a tool for each endpoint from the OpenAPI file | Design tools for tasks |
| Passing the token of the user to other systems without a check | A separate key for each system |
| No timeout | Shorter than the patience of the user |

## 7. Verification

1. Compare parts 1 and 2: calls, characters, tax id.
2. Part 3: which text tells the model what to do?
3. Part 4: 20 requests against 1.
4. **Try it.** Add the name of the carrier to the output of the concierge.
5. **Think.** The API changes `statusCode 30` to `35`. What do you have to change with a phone book, and with a concierge? (With the concierge, one line in the server. With a phone book, the model has to guess.)

**Key takeaways**

- Tools for tasks, not for endpoints.
- Translate codes and errors, and leave out what nobody needs.
- The server keeps the key and protects the API.

Next: [Lab 11 – Implementing MCP Authentication and Authorization](11-Implementing-MCP-Authentication-And-Authorization.md)
