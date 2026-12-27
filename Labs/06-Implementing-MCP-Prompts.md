# Lab 06 – Implementing MCP Prompts

## 1. Context

MCP prompts are reusable templates. This lab publishes `order_total_prompt` and `sku_price_prompt`, renders them for `ORD-1001`, `ORD-9999`, and `SKU-MUG`, then asks for an unknown prompt name.

## 2. Goal

Create a .NET 10 Web application named `OrderPromptsServer` and a console application named `OrderPromptsClient`.

When the server is running, the client must list `order_total_prompt` and `sku_price_prompt`, print rendered prompts that mention `ORD-1001`, `ORD-9999`, and `SKU-MUG`, print `OrderId '': rejected` for an empty order id, and print `UnknownPrompt:` with an exception name for `missing_prompt`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. Use two terminals: start the server, then run the client.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab06
cd C:\LearnPath\Module13\Lab06
dotnet new web -n OrderPromptsServer -f net10.0
cd OrderPromptsServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in OrderPromptsServer

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithPromptsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

[McpServerPromptType]
public static class OrderPrompts
{
    [McpServerPrompt, Description("Ask about an order total.")]
    public static string OrderTotalPrompt(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return "OrderId '': rejected";
        }

        return $"What is the total of {orderId}?";
    }

    [McpServerPrompt, Description("Ask about a catalog price.")]
    public static string SkuPricePrompt(string sku)
    {
        if (string.IsNullOrWhiteSpace(sku))
        {
            return "Sku '': rejected";
        }

        return $"What is the price of {sku}?";
    }
}
```

### Step 3 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab06
dotnet new console -n OrderPromptsClient -f net10.0
cd OrderPromptsClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in OrderPromptsClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5906"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
foreach (var prompt in await client.ListPromptsAsync())
{
    Console.WriteLine($"Prompt: {prompt.Name}");
}

await RenderAsync(client, "order_total_prompt", new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
await RenderAsync(client, "order_total_prompt", new Dictionary<string, object?> { ["orderId"] = "ORD-9999" });
await RenderAsync(client, "sku_price_prompt", new Dictionary<string, object?> { ["sku"] = "SKU-MUG" });
await RenderAsync(client, "order_total_prompt", new Dictionary<string, object?> { ["orderId"] = "   " });
await RenderUnknownAsync(client);

static async Task RenderAsync(McpClient client, string name, Dictionary<string, object?> arguments)
{
    var result = await client.GetPromptAsync(name, arguments);
    foreach (var message in result.Messages)
    {
        string text = message.Content is TextContentBlock block ? block.Text : message.Content?.ToString() ?? string.Empty;
        Console.WriteLine($"PromptText: {text}");
    }
}

static async Task RenderUnknownAsync(McpClient client)
{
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
}
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab06\OrderPromptsServer\OrderPromptsServer.csproj
dotnet build C:\LearnPath\Module13\Lab06\OrderPromptsClient\OrderPromptsClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab06\OrderPromptsServer
dotnet run --urls http://localhost:5906
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab06\OrderPromptsClient
dotnet run
```

## 6. Expected Output

The prompt text can vary in formatting. The output must include `order_total_prompt`, `sku_price_prompt`, `ORD-1001`, `ORD-9999`, `SKU-MUG`, and `OrderId '': rejected`. The last line must start with `UnknownPrompt:`.

## 7. Verification

1. Confirm the prompt names `order_total_prompt` and `sku_price_prompt` are listed.
2. Confirm the rendered prompts mention `ORD-1001` and `ORD-9999`.
3. Confirm the catalog prompt mentions `SKU-MUG`.
4. Confirm the empty order id is rejected.
5. Confirm `missing_prompt` is reported as an unknown prompt.
6. Confirm the server is running on port `5906`.
