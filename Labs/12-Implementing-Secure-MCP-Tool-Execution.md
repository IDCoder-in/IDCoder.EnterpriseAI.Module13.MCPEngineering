# Lab 12 – Implementing Secure MCP Tool Execution

## 1. Context

Lab 11 answered the question "Who may come in?". This lab is about what happens **after** that. A user with a valid token can make mistakes, an agent can go in circles, and somebody can trick a model. So each execution needs protection.

> **Concept – a power tool.** Only trained people get the key (Lab 11). In addition, the saw has a cover, an emergency stop, a fuse and a switch for both hands. Each protection alone can fail. Together, they rarely do. This is called **defence in depth**.

| Protection | Against |
|---|---|
| Check the input | Wrong or dangerous values |
| Limit the frequency | Agents that go in circles |
| Limit time and size | Slow or huge results |
| Clean the output | Secret data in the answer |
| Confirmation | Actions that cannot be undone |
| Protocol (audit) | "Who did that?" |

## 2. Goal

- Check input strictly in the tool.
- Put rules around **all** tools with a filter.
- Limit the frequency, the time and the size.
- Remove secret data from results.
- Ask the user on the other side for a confirmation.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab12
cd C:\LearnPath\Module13\Lab12
dotnet new web -n SecureMcpTools -f net10.0
cd SecureMcpTools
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

### Step 2 – Check the input

> **Concept.** The schema is a request, and the check in the method is the law. Check in this order: form, then limits, then the **business rule** with your own data. Say what is allowed, instead of searching for what is bad.

**Create:** `CheckInput.cs`

```csharp
using System.ComponentModel;
using System.Text.RegularExpressions;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class RefundTools
{
    private static readonly Dictionary<string, decimal> Paid = new() { ["ORD-1001"] = 32.08m };

    [McpServerTool(Name = "refund_unsafe"), Description("Refunds money, without checks.")]
    public static string Unsafe(string orderId, decimal amount) => $"refunded {amount} for {orderId}";

    [McpServerTool(Name = "refund"), Description("Refunds money for an order.")]
    public static string Refund(string orderId, decimal amount)
    {
        if (!Regex.IsMatch(orderId, @"^ORD-\d{4}$")) throw new McpException("orderId must look like ORD-1001.");
        if (amount is <= 0 or > 500) throw new McpException("amount must be between 0.01 and 500.");
        if (!Paid.TryGetValue(orderId, out decimal paid)) throw new McpException($"There is no order {orderId}.");
        if (amount > paid) throw new McpException($"The customer paid only {paid}. A larger refund is not possible.");
        return $"refunded {amount} for {orderId}";
    }
}

public static class CheckInput
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<RefundTools>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (var (id, amount) in new[] { ("ORD-1001", 10m), ("ORD-1001", -10m), ("ORD-1001", 400m), ("1001'; DROP TABLE Orders", 5m), ("ORD-7777", 5m) })
        {
            Dictionary<string, object?> args = new() { ["orderId"] = id, ["amount"] = amount };
            Console.WriteLine($"{id}, {amount}\n   unsafe: {Mcp.Text(await client.CallToolAsync("refund_unsafe", args))}");
            Console.WriteLine($"   safe  : {Mcp.Text(await client.CallToolAsync("refund", args)).Replace("An error occurred invoking 'refund': ", "")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await CheckInput.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
ORD-1001, 10
   unsafe: refunded 10 for ORD-1001
   safe  : refunded 10 for ORD-1001
ORD-1001, -10
   unsafe: refunded -10 for ORD-1001
   safe  : amount must be between 0.01 and 500.
ORD-1001, 400
   unsafe: refunded 400 for ORD-1001
   safe  : The customer paid only 32.08. A larger refund is not possible.
1001'; DROP TABLE Orders, 5
   unsafe: refunded 5 for 1001'; DROP TABLE Orders
   safe  : orderId must look like ORD-1001.
ORD-7777, 5
   unsafe: refunded 5 for ORD-7777
   safe  : There is no order ORD-7777.
```

The refund of 400 has a perfect form. Only the comparison with **your data** finds the mistake.

### Step 3 – One guard for all tools

> **Concept – call filter.** You do not want to write logging, time limit and size limit into each tool. `AddCallToolFilter` places one function around **every** call. `next` runs the real tool. A new tool of a colleague is protected automatically.

**Create:** `Guard.cs`

```csharp
using System.ComponentModel;
using System.Diagnostics;
using System.Text.RegularExpressions;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class DataTools
{
    [McpServerTool(Name = "quick"), Description("Fast tool")] public static string Quick() => "12 orders";
    [McpServerTool(Name = "slow"), Description("Slow tool")] public static async Task<string> Slow(CancellationToken ct) { await Task.Delay(10_000, ct); return "late"; }
    [McpServerTool(Name = "huge"), Description("Returns too much")] public static string Huge() => new('x', 50_000);
    [McpServerTool(Name = "leaky"), Description("Returns private data")] public static string Leaky() => "Lena, lena@example.com, card 4111 1111 1111 1111, likes tea";
}

public static class Guard
{
    private static CallToolResult Error(string text) => new() { IsError = true, Content = [new TextContentBlock { Text = text }] };

    public static void AddTo(IMcpServerBuilder m) => m.WithRequestFilters(f => f.AddCallToolFilter(next => async (context, cancellationToken) =>
    {
        string tool = context.Params!.Name;
        Stopwatch watch = Stopwatch.StartNew();
        using CancellationTokenSource time = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
        time.CancelAfter(TimeSpan.FromSeconds(1));
        CallToolResult result;
        try { result = await next(context, time.Token); }
        catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested) { result = Error("The tool was stopped after 1 second. Ask for less data."); }

        foreach (TextContentBlock block in result.Content.OfType<TextContentBlock>())
        {
            block.Text = Regex.Replace(block.Text, @"\b(?:\d[ -]?){13,16}\b", "[card number removed]");
            block.Text = Regex.Replace(block.Text, @"[\w.+-]+@[\w-]+\.[\w.]+", "[email removed]");
            if (block.Text.Length > 1000) block.Text = block.Text[..100] + $"... (shortened, {block.Text.Length} characters)";
        }
        Console.WriteLine($"   audit: {tool,-6} {(result.IsError == true ? "ERROR" : "ok"),-5} {Math.Round(watch.Elapsed.TotalSeconds)} s");
        return result;
    }));

    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => { m.WithTools<DataTools>(); AddTo(m); });
        await using McpClient client = await Mcp.ConnectAsync(server);
        Console.WriteLine("four calls through one guard:");
        foreach (string tool in new[] { "quick", "slow", "huge", "leaky" })
        {
            string text = Mcp.Text(await client.CallToolAsync(tool));
            Console.WriteLine($"{tool,-6} -> {(text.Length > 130 ? text[..20] + " [...] " + text[^35..] : text)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Guard.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
four calls through one guard:
   audit: quick  ok    0 s
quick  -> 12 orders
   audit: slow   ERROR 1 s
slow   -> The tool was stopped after 1 second. Ask for less data.
   audit: huge   ok    0 s
huge   -> xxxxxxxxxxxxxxxxxxxx [...] xx... (shortened, 50000 characters)
   audit: leaky  ok    0 s
leaky  -> Lena, [email removed], card [card number removed], likes tea
```

Removing data by pattern is the **last** safety net, because patterns miss things. It is better if the tool does not return private data at all.

### Step 4 – Not too often

> **Concept – rate limit.** A person clicks perhaps 10 times per minute. An agent in a circle calls 10 times per **second**. Limit the calls for each user. .NET has a ready-made limiter for this. The error text tells the agent to stop, and not only "429".

**Create:** `NotTooOften.cs`

```csharp
using System.Threading.RateLimiting;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class NotTooOften
{
    public static async Task RunAsync()
    {
        // 3 calls per minute for each user. The user comes from the token (Lab 11). Here we use the header directly.
        using PartitionedRateLimiter<string> limiter = PartitionedRateLimiter.Create<string, string>(user =>
            RateLimitPartition.GetFixedWindowLimiter(user, _ => new FixedWindowRateLimiterOptions { PermitLimit = 3, Window = TimeSpan.FromMinutes(1) }));

        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<DataTools>().WithRequestFilters(f => f.AddCallToolFilter(next => async (context, ct) =>
        {
            string user = context.Services!.GetRequiredService<IHttpContextAccessor>().HttpContext!.Request.Headers.Authorization.ToString();
            using RateLimitLease lease = limiter.AttemptAcquire(user);
            return lease.IsAcquired ? await next(context, ct)
                : new CallToolResult { IsError = true, Content = [new TextContentBlock { Text = "Too many calls. Stop calling tools and answer with what you know." }] };
        })), b => b.Services.AddHttpContextAccessor());

        foreach (string user in new[] { "lena", "omar" })
        {
            await using McpClient client = await Mcp.ConnectAsync(server, user);
            for (int i = 1; i <= (user == "lena" ? 5 : 1); i++) Console.WriteLine($"{user} call {i}: {Mcp.Text(await client.CallToolAsync("quick"))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await NotTooOften.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
lena call 1: 12 orders
lena call 2: 12 orders
lena call 3: 12 orders
lena call 4: Too many calls. Stop calling tools and answer with what you know.
lena call 5: Too many calls. Stop calling tools and answer with what you know.
omar call 1: 12 orders
```

Lena's limit does not affect Omar. A limit for all users together would mean that one crazy agent blocks everybody.

### Step 5 – Ask the person on the other side

> **Concept – elicitation.** The server wants to delete something, and it wants a yes from a **person**. But the person sits at the client. With *elicitation*, the server sends a question back, the client shows it, and the call continues with the answer. In our stateless server, this happens in two rounds: the server answers "I need input" (`InputRequiredException`), and the client repeats the call **with** the answer.

**Create:** `AskBack.cs`

```csharp
using System.ComponentModel;
using System.Text.Json;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class DeleteTools
{
    public static int Deleted;

    [McpServerTool(Name = "delete_customer", Destructive = true), Description("Deletes a customer forever.")]
    public static string Delete(RequestContext<CallToolRequestParams> context, string name)
    {
        if (context.Server.ClientCapabilities?.Elicitation is null || !context.Server.IsMrtrSupported)
            throw new McpException("This action needs a confirmation, and this client cannot ask its user. Nothing was deleted.");

        if (context.Params!.InputResponses?.TryGetValue("confirm", out InputResponse? response) != true)          // 1st round: ask
            throw new InputRequiredException(new Dictionary<string, InputRequest>
            {
                ["confirm"] = InputRequest.ForElicitation(new ElicitRequestParams
                {
                    Message = $"Delete the customer {name} and all orders forever? Type the name to confirm.",
                    RequestedSchema = new() { Properties = new Dictionary<string, ElicitRequestParams.PrimitiveSchemaDefinition> { ["typed"] = new ElicitRequestParams.StringSchema { Title = "Name" } }, Required = ["typed"] }
                })
            });

        ElicitResult? answer = response!.Deserialize(InputResponse.ElicitResultJsonTypeInfo);                       // 2nd round: check
        string typed = answer is { Action: "accept", Content: { } c } && c.TryGetValue("typed", out JsonElement v) ? v.ToString() : "";
        if (typed != name) throw new McpException("Not confirmed. Nothing was deleted.");
        Deleted++;
        return $"{name} was deleted";
    }
}

public static class AskBack
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<DeleteTools>());
        foreach (var (label, typed) in new (string, string?)[] { ("client without this ability", null), ("person refuses", ""), ("person types a wrong name", "Omar"), ("person confirms", "Lena") })
        {
            DeleteTools.Deleted = 0;
            McpClientOptions options = new();
            if (typed is not null) options.Handlers.ElicitationHandler = (question, _) =>
            {
                Console.WriteLine($"   question: {question!.Message}");
                return ValueTask.FromResult(typed == "" ? new ElicitResult { Action = "decline" }
                    : new ElicitResult { Action = "accept", Content = new Dictionary<string, JsonElement> { ["typed"] = JsonSerializer.SerializeToElement(typed) } });
            };
            Console.WriteLine(label);
            await using McpClient client = await Mcp.ConnectAsync(server, options: options);
            string text = Mcp.Text(await client.CallToolAsync("delete_customer", new Dictionary<string, object?> { ["name"] = "Lena" }));
            Console.WriteLine($"   result  : {text.Replace("An error occurred invoking 'delete_customer': ", "")} (deleted: {DeleteTools.Deleted})");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await AskBack.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
client without this ability
   result  : This action needs a confirmation, and this client cannot ask its user. Nothing was deleted. (deleted: 0)
person refuses
   question: Delete the customer Lena and all orders forever? Type the name to confirm.
   result  : Not confirmed. Nothing was deleted. (deleted: 0)
person types a wrong name
   question: Delete the customer Lena and all orders forever? Type the name to confirm.
   result  : Not confirmed. Nothing was deleted. (deleted: 0)
person confirms
   question: Delete the customer Lena and all orders forever? Type the name to confirm.
   result  : Lena was deleted (deleted: 1)
```

Look at the first case. If the client cannot ask, the server **refuses**. In case of doubt, nothing happens.

> **For production.** A dishonest client could send a yes without asking anybody, so the confirmation protects honest users from mistakes. It does not replace the permission check from Lab 11. In addition, the server should sign the question, so that an answer fits only **this** action and only once. Module 13.1 builds this completely.

### Step 6 – Who did that?

> **Concept – audit.** After a problem, you need five facts: **who**, **when**, **what**, **with which values**, and **result**. But never write secrets into the protocol. It is read by many people and kept for a long time.

**Create:** `AuditLine.cs`

```csharp
using System.Text.Json;

public static class AuditLine
{
    private static readonly HashSet<string> Secret = ["password", "cardNumber", "token"];

    private static string Create(string user, string tool, Dictionary<string, object?> args, string result) => JsonSerializer.Serialize(new
    {
        time = "2026-05-04T12:00:00Z", user, tool, args = args.ToDictionary(a => a.Key, a => Secret.Contains(a.Key) ? "***" : a.Value), result
    });

    public static Task RunAsync()
    {
        Console.WriteLine(Create("lena", "refund", new() { ["orderId"] = "ORD-1001", ["amount"] = 10 }, "ok"));
        Console.WriteLine(Create("omar", "pay", new() { ["orderId"] = "ORD-1002", ["cardNumber"] = "4111111111111111" }, "refused: limit"));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await AuditLine.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
{"time":"2026-05-04T12:00:00Z","user":"lena","tool":"refund","args":{"orderId":"ORD-1001","amount":10},"result":"ok"}
{"time":"2026-05-04T12:00:00Z","user":"omar","tool":"pay","args":{"orderId":"ORD-1002","cardNumber":"***"},"result":"refused: limit"}
```

Write down the **refused** calls as well. Many refused calls in a short time are often the first sign of an attack.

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

if (only is "all" or "1") await CheckInput.RunAsync();
if (only is "all" or "2") await Guard.RunAsync();
if (only is "all" or "3") await NotTooOften.RunAsync();
if (only is "all" or "4") await AskBack.RunAsync();
if (only is "all" or "5") await AuditLine.RunAsync();
```

## 6. Expected Output

All parts are exact.

**Checklist before you publish a server**

- [ ] Token, role and ownership are checked (Lab 11)
- [ ] Each parameter is checked in the code
- [ ] Limits for frequency, time and size
- [ ] No private data in results and errors
- [ ] Confirmation for actions that cannot be undone
- [ ] Protocol of all calls, also of the refused ones
- [ ] Tools do only one thing and have only the necessary rights

## 7. Verification

1. Part 1: which calls would have caused damage without checks?
2. Part 2: four different problems, one guard.
3. Part 4: the customer is deleted in only one of four cases.
4. **Try it.** Use the guard from part 2 for the refund tools from part 1.
5. **Think.** Which protection would you **not** leave out for a tool that only reads the weather? (Limits for frequency and time. A confirmation is not necessary.)

**Key takeaways**

- Several simple protections are better than one perfect one.
- One filter protects all tools, also future ones.
- In case of doubt: refuse, explain, write it down.

You have finished Module 13. Module 13.1 uses all of this in one complete project. In Module 14, several agents work together.
