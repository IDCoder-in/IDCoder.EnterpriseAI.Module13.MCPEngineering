# Lab 09 – Connecting an AI Agent to MCP Tools

## 1. Context

An agent can treat MCP tools as its own tools. This lab gives `OrderAgent` the MCP `GetOrderTotal` tool and asks for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web application named `AgentMcpServer` and a console application named `AgentMcpClient`.

When the server is running, the agent must print a non-empty answer that mentions `32.08`.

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
mkdir C:\LearnPath\Module13\Lab09
cd C:\LearnPath\Module13\Lab09
dotnet new web -n AgentMcpServer -f net10.0
cd AgentMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in AgentMcpServer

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

### Step 3 – Create the agent project

```powershell
cd C:\LearnPath\Module13\Lab09
dotnet new console -n AgentMcpClient -f net10.0
cd AgentMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 4 – Replace Program.cs in AgentMcpClient

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;
using OpenAI;
using OpenAI.Chat;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5909"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var mcp = await McpClient.CreateAsync(transport);
IList<McpClientTool> tools = await mcp.ListToolsAsync();

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "Use the MCP order tool when asked for a total. Reply with the total.",
    name: "OrderAgent",
    tools: [.. tools]);
AgentResponse response = await agent.RunAsync("What is the total of ORD-1001?");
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
dotnet build C:\LearnPath\Module13\Lab09\AgentMcpServer\AgentMcpServer.csproj
dotnet build C:\LearnPath\Module13\Lab09\AgentMcpClient\AgentMcpClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab09\AgentMcpServer
dotnet run --urls http://localhost:5909
```

In a second terminal, run the agent:

```powershell
cd C:\LearnPath\Module13\Lab09\AgentMcpClient
dotnet run
```

## 6. Expected Output

The answer varies. The answer must mention `32.08`.

## 7. Verification

1. Confirm the agent answer is not empty.
2. Confirm the answer mentions `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
