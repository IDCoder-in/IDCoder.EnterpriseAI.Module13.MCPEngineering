# Lab 08 – Connecting an AI Application to an MCP Server

## 1. Context

An AI application can pass MCP tools to `IChatClient`. This lab lists the order tool from MCP and asks Groq, OpenAI, or Ollama to use it for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web application named `AiMcpServer` and a console application named `AiMcpApp`.

When the server is running, the application must print a non-empty answer about `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab08
cd C:\LearnPath\Module13\Lab08
dotnet new web -n AiMcpServer -f net10.0
cd AiMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in AiMcpServer

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly();
var app = builder.Build();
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

### Step 3 – Create the AI application

```powershell
cd C:\LearnPath\Module13\Lab08
dotnet new console -n AiMcpApp -f net10.0
cd AiMcpApp
dotnet add package ModelContextProtocol --version 2.5.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 4 – Replace Program.cs in AiMcpApp

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;
using OpenAI;
using OpenAI.Chat;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5908"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var mcp = await McpClient.CreateAsync(transport);
IList<McpClientTool> tools = await mcp.ListToolsAsync();
Console.WriteLine($"McpTools: {tools.Count}");

IChatClient chat = new ChatClientBuilder(CreateChatClient())
    .UseFunctionInvocation()
    .Build();
ChatResponse response = await chat.GetResponseAsync(
    "Use the MCP tool to get the total of ORD-1001. Reply with the total.",
    new ChatOptions { Tools = [.. tools] });
Console.WriteLine($"Answer: {response.Text}");

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab08\AiMcpServer\AiMcpServer.csproj
dotnet build C:\LearnPath\Module13\Lab08\AiMcpApp\AiMcpApp.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab08\AiMcpServer
dotnet run --urls http://localhost:5908
```

In a second terminal, run the application:

```powershell
cd C:\LearnPath\Module13\Lab08\AiMcpApp
dotnet run
```

## 6. Expected Output

The answer varies. `McpTools` must be at least `1`. The answer must mention `32.08`.

## 7. Verification

1. Confirm the application discovered at least one MCP tool.
2. Confirm the answer mentions `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
