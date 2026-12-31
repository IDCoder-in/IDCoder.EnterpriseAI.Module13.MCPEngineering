# Lab 04 – Implementing MCP Tools

## 1. Context

Tools are the most used part of MCP. The rules for good tools from Module 11 (Lab 04) are still valid. In MCP, one thing is new: **you do not know who uses your tool**. It can be a program that you have never seen, with a model that you do not know. So the tool must explain and protect itself.

> **Concept – a vending machine.** Nobody stands next to it and helps. So the labels must be clear, a wrong coin must fall through, and in case of an error, the display says what to do. A good MCP tool works like this.

## 2. Goal

- Describe parameters completely, with limits.
- Return text or structured data.
- Report errors in the right way.
- Give hints about dangerous tools.
- Show progress for slow tools.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab04
cd C:\LearnPath\Module13\Lab04
dotnet new web -n McpTools -f net10.0
cd McpTools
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

### Step 2 – What the client learns about a tool

> **Concept.** Names, descriptions, types and limits go into the **schema**. An `enum` becomes a list of allowed values. `[Range]` becomes a minimum and maximum. The more there is in the schema, the fewer wrong calls you get. The schema is a **label** and not a guard, so check important limits in the method as well.

**Create:** `GoodLabels.cs`

```csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Text.Json;
using System.Text.Json.Serialization;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[JsonConverter(typeof(JsonStringEnumConverter<Speed>))]
public enum Speed { Standard, Express }

[McpServerToolType]
public sealed class DeliveryTools
{
    [McpServerTool(Name = "get_delivery_cost"), Description("Calculates the delivery cost of a parcel in euros. Use it when a customer asks about shipping prices.")]
    public static decimal GetCost(
        [Description("Weight in kilograms"), Range(0.1, 30)] double weight,
        [Description("Standard = 3 days, Express = next day")] Speed speed = Speed.Standard) => (weight > 5 ? 7.90m : 4.90m) + (speed == Speed.Express ? 5m : 0m);
}

public static class GoodLabels
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<DeliveryTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        McpClientTool tool = (await client.ListToolsAsync())[0];
        Console.WriteLine($"{tool.Name}: {tool.Description}");
        Console.WriteLine(JsonSerializer.Serialize(tool.JsonSchema.GetProperty("properties"), new JsonSerializerOptions { WriteIndented = true }));
        Console.WriteLine($"7 kg, Express: {Mcp.Text(await client.CallToolAsync(tool.Name, new Dictionary<string, object?> { ["weight"] = 7, ["speed"] = "Express" }))}");
        Console.WriteLine($"99 kg        : {Mcp.Text(await client.CallToolAsync(tool.Name, new Dictionary<string, object?> { ["weight"] = 99 }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await GoodLabels.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
get_delivery_cost: Calculates the delivery cost of a parcel in euros. Use it when a customer asks about shipping prices.
{
  "weight": {
    "description": "Weight in kilograms",
    "type": "number",
    "minimum": 0.1,
    "maximum": 30
  },
  "speed": {
    "description": "Standard = 3 days, Express = next day",
    "type": "string",
    "enum": [
      "Standard",
      "Express"
    ],
    "default": "Standard"
  }
}
7 kg, Express: 12.90
99 kg        : 7.90
```

Look at the last line: 99 kg is outside of the range, and the tool still answers. The label alone does not stop anybody. Step 4 adds the guard.

### Step 3 – Text or structure

> **Concept.** A model reads text well. A **program** needs fields. With `UseStructuredContent = true`, the client gets both: the text, and a JSON object with a known form. The client also learns the form in advance (output schema).

**Create:** `Structure.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

public sealed record OrderInfo(string Id, string State, decimal Total);

[McpServerToolType]
public sealed class OrderTools
{
    [McpServerTool, Description("Returns an order as text.")]
    public static string GetOrderText(string id) => $"Order {id} is delivered. The total is 32.08 euros.";

    [McpServerTool(UseStructuredContent = true), Description("Returns an order with fields.")]
    public static OrderInfo GetOrder(string id) => new(id, "delivered", 32.08m);
}

public static class Structure
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<OrderTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string name in new[] { "get_order_text", "get_order" })
        {
            CallToolResult r = await client.CallToolAsync(name, new Dictionary<string, object?> { ["id"] = "ORD-1001" });
            Console.WriteLine($"{name}\n   text     : {Mcp.Text(r)}\n   structure: {(r.StructuredContent is { } s ? $"total = {s.GetProperty("total").GetDecimal().ToString(System.Globalization.CultureInfo.InvariantCulture)}" : "(none)")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Structure.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
get_order_text
   text     : Order ORD-1001 is delivered. The total is 32.08 euros.
   structure: (none)
get_order
   text     : {"id":"ORD-1001","state":"delivered","total":32.08}
   structure: total = 32.08
```

### Step 4 – Errors that help

> **Concept.** There are two kinds of errors:
>
> - The **call** was fine, but the task did not work ("order not found"). The result has `IsError = true`, and the model can read the text and react.
> - The **request** itself was wrong (unknown tool). This is a protocol error, and the client gets an exception.
>
> In your tool, throw an `McpException` with a helpful sentence. The SDK hides the text of all **other** exceptions, so that no internal details get out.

**Create:** `HelpfulErrors.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class ErrorTools
{
    [McpServerTool, Description("Calculates the delivery cost.")]
    public static string Cost(double weight) => weight is >= 0.1 and <= 30 ? "7.90" : throw new McpException($"{weight} kg is not possible. The weight must be between 0.1 and 30. For heavier parcels, split the order.");

    [McpServerTool, Description("A tool with a bug.")]
    public static string Buggy() => throw new InvalidOperationException("Login failed for user 'sa' on SQL-07");
}

public static class HelpfulErrors
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ErrorTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (var (name, args) in new (string, Dictionary<string, object?>)[] { ("cost", new() { ["weight"] = 7 }), ("cost", new() { ["weight"] = 99 }), ("buggy", []), ("no_such_tool", []) })
            try
            {
                CallToolResult r = await client.CallToolAsync(name, args);
                Console.WriteLine($"{name,-12} IsError={r.IsError ?? false,-5} {Mcp.Text(r)}");
            }
            catch (McpException ex) { Console.WriteLine($"{name,-12} exception     {ex.Message}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await HelpfulErrors.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
cost         IsError=False 7.90
cost         IsError=True  An error occurred invoking 'cost': 99 kg is not possible. The weight must be between 0.1 and 30. For heavier parcels, split the order.
buggy        IsError=True  An error occurred invoking 'buggy'.
no_such_tool exception     Request failed (remote): Unknown tool: 'no_such_tool'
```

The line for `buggy` does not say `SQL-07`. The real reason belongs into the **log** of the server.

### Step 5 – Hints about dangerous tools

> **Concept – annotations.** A tool can say about itself: "I only read", "I delete something", "you can call me twice without a problem". A careful host then asks the user before it calls a dangerous tool. **But**: these are hints from the server, and a bad server can lie. Never build your security on them.

**Create:** `Hints.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class CustomerTools
{
    [McpServerTool(ReadOnly = true), Description("Shows a customer.")] public static string ShowCustomer(int id) => $"customer {id}";
    [McpServerTool(ReadOnly = false, Destructive = false, Idempotent = true), Description("Sets the language of a customer.")] public static string SetLanguage(int id, string language) => "saved";
    [McpServerTool(ReadOnly = false, Destructive = true), Description("Deletes a customer forever.")] public static string DeleteCustomer(int id) => "deleted";
    [McpServerTool, Description("A tool without hints.")] public static string Mystery() => "?";
}

public static class Hints
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<CustomerTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (McpClientTool t in (await client.ListToolsAsync()).OrderBy(t => t.Name))
        {
            var a = t.ProtocolTool.Annotations;
            string host = a?.ReadOnlyHint == true ? "call it" : a?.DestructiveHint == false ? "call it and show it to the user" : "ask the user first";
            Console.WriteLine($"{t.Name,-16} readOnly={a?.ReadOnlyHint?.ToString() ?? "?",-5} destructive={a?.DestructiveHint?.ToString() ?? "?",-5} -> host: {host}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Hints.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
delete_customer  readOnly=False destructive=True  -> host: ask the user first
mystery          readOnly=?     destructive=?     -> host: ask the user first
set_language     readOnly=False destructive=False -> host: call it and show it to the user
show_customer    readOnly=True  destructive=?     -> host: call it
```

Without hints, the host must assume the worst: "ask the user first".

### Step 6 – Progress for slow tools

> **Concept.** A tool that works for 30 seconds looks like a broken one. With `IProgress<ProgressNotificationValue>`, the server reports how far it is. The parameter is filled in by the SDK, and the client does not see it. The `CancellationToken` works in the same way, and lets the tool stop when the user cancels.

**Create:** `Progress.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class ReportTools
{
    [McpServerTool, Description("Creates a sales report. Takes some seconds.")]
    public static async Task<string> CreateReport(IProgress<ProgressNotificationValue> progress, CancellationToken cancellationToken)
    {
        string[] steps = ["read orders", "calculate", "write report"];
        for (int i = 0; i < steps.Length; i++)
        {
            progress.Report(new() { Progress = i + 1, Total = steps.Length, Message = steps[i] });
            await Task.Delay(200, cancellationToken);
        }
        return "report ready: 128 orders";
    }
}

public static class Progress
{
    private sealed class Printer : IProgress<ProgressNotificationValue>
    {
        public void Report(ProgressNotificationValue v) => Console.WriteLine($"   {v.Progress} of {v.Total}: {v.Message}");
    }

    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<ReportTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine("without progress:");
        Console.WriteLine($"   {Mcp.Text(await client.CallToolAsync("create_report"))}");
        Console.WriteLine("with progress:");
        Console.WriteLine($"   {Mcp.Text(await client.CallToolAsync("create_report", progress: new Printer()))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Progress.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
without progress:
   report ready: 128 orders
with progress:
   1 of 3: read orders
   2 of 3: calculate
   3 of 3: write report
   report ready: 128 orders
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

if (only is "all" or "1") await GoodLabels.RunAsync();
if (only is "all" or "2") await Structure.RunAsync();
if (only is "all" or "3") await HelpfulErrors.RunAsync();
if (only is "all" or "4") await Hints.RunAsync();
if (only is "all" or "5") await Progress.RunAsync();
```

## 6. Expected Output

All parts are exact.

**Checklist for an MCP tool**

- [ ] Clear name and description, with "use it when ..."
- [ ] Each parameter has a description. Limits are in the schema **and** in the code
- [ ] Structured result if a program needs the fields
- [ ] `McpException` with a helpful sentence for expected errors
- [ ] Honest hints: read-only or destructive
- [ ] Progress and cancellation if it takes longer than some seconds

## 7. Verification

1. Part 1: find `enum`, `minimum` and `maximum` in the schema.
2. Part 3: which line hides an internal detail?
3. Part 4: what does the host do with the tool without hints?
4. **Try it.** Add a check to `GetCost` in part 1, so that 99 kg gives an error.
5. **Think.** Your tool returns 5,000 orders. What do you do? (Return the first 20 and the total number, and offer a filter as a parameter.)

**Key takeaways**

- You do not know the caller, so explain and check everything.
- `McpException` = text for the model. Other exceptions are hidden.
- Hints are helpful, but they are no security.

Next: [Lab 05 – Implementing MCP Resources](05-Implementing-MCP-Resources.md)
