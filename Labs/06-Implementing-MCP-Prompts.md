# Lab 06 – Implementing MCP Prompts

## 1. Context

MCP prompts are reusable templates. This lab publishes `order_total_prompt` and renders it for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web application named `OrderPromptsServer` and a console application named `OrderPromptsClient`.

When the server is running, the client must print a prompt that mentions `ORD-1001`.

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
        => $"What is the total of {orderId}?";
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

var result = await client.GetPromptAsync(
    "order_total_prompt",
    new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
foreach (var message in result.Messages)
{
    Console.WriteLine($"PromptText: {message.Content}");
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

The prompt text varies in formatting. The output must include `order_total_prompt` and `ORD-1001`.

## 7. Verification

1. Confirm the prompt name is `order_total_prompt`.
2. Confirm the rendered prompt mentions `ORD-1001`.
3. Confirm the server is running on port `5906`.
