# Lab 09 – Connecting an AI Agent to MCP Tools

## 1. Context

An agent can treat MCP tools as its own tools. This lab gives `OrderAgent` the MCP `GetOrderTotal` and `GetSkuPrice` tools, then asks two Northwind questions. An empty question is rejected before the agent runs.

## 2. Goal

Create a .NET 10 Web application named `AgentMcpServer` and a console application named `AgentMcpClient`.

When the server is running, the agent must print a non-empty answer that mentions `32.08`, a non-empty answer that mentions `7.08`, and `Question '': rejected` for an empty question.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained. Use two terminals: start the server, then run the agent.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab09
cd C:\LearnPath\Module13\Lab09
dotnet new web -n AgentMcpServer -f net10.0
cd AgentMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in AgentMcpServer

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
app.MapMcp();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1309') IS NULL CREATE DATABASE [NorthwindMcp1309];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1309;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, Customer nvarchar(80) NOT NULL, Total decimal(10,2) NOT NULL);
        IF OBJECT_ID('dbo.Catalog') IS NULL
        CREATE TABLE dbo.Catalog (Sku nvarchar(20) PRIMARY KEY, Name nvarchar(80) NOT NULL, Price decimal(10,2) NOT NULL);
        MERGE dbo.Orders AS t
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS Customer, CAST(32.08 AS decimal(10,2)) AS Total) AS s
        ON t.OrderId = s.OrderId
        WHEN MATCHED THEN UPDATE SET Customer = s.Customer, Total = s.Total
        WHEN NOT MATCHED THEN INSERT (OrderId, Customer, Total) VALUES (s.OrderId, s.Customer, s.Total);
        MERGE dbo.Catalog AS t
        USING (VALUES ('SKU-TEA','Tea', CAST(12.50 AS decimal(10,2))), ('SKU-MUG','Ceramic mug', CAST(7.08 AS decimal(10,2)))) AS s(Sku, Name, Price)
        ON t.Sku = s.Sku
        WHEN MATCHED THEN UPDATE SET Name = s.Name, Price = s.Price
        WHEN NOT MATCHED THEN INSERT (Sku, Name, Price) VALUES (s.Sku, s.Name, s.Price);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

[McpServerToolType]
public static class OrderTools
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1309;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static async Task<string> GetOrderTotal(string orderId)
    {
        if (string.IsNullOrWhiteSpace(orderId))
        {
            return "OrderId '': rejected";
        }

        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Total FROM dbo.Orders WHERE OrderId = @id", db);
        command.Parameters.AddWithValue("@id", orderId);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal total
            ? total.ToString("0.00", CultureInfo.InvariantCulture)
            : $"Unknown order {orderId}";
    }

    [McpServerTool, Description("Return the catalog price for a Northwind SKU.")]
    public static async Task<string> GetSkuPrice(string sku)
    {
        if (string.IsNullOrWhiteSpace(sku))
        {
            return "Sku '': rejected";
        }

        await using SqlConnection db = new(ConnectionString);
        await db.OpenAsync();
        await using SqlCommand command = new("SELECT Price FROM dbo.Catalog WHERE Sku = @sku", db);
        command.Parameters.AddWithValue("@sku", sku);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal price
            ? price.ToString("0.00", CultureInfo.InvariantCulture)
            : $"Unknown sku {sku}";
    }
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
Console.WriteLine($"McpTools: {tools.Count}");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "Use the MCP order tools when asked for a total or a SKU price. Reply with the number.",
    name: "OrderAgent",
    tools: [.. tools]);

await AskAsync(agent, "What is the total of ORD-1001?");
await AskAsync(agent, "What is the price of SKU-MUG?");
await AskAsync(agent, "   ");

static async Task AskAsync(AIAgent agent, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    AgentResponse response = await agent.RunAsync(question);
    Console.WriteLine($"Question: {question}");
    Console.WriteLine($"Answer: {response.Text}");
}

static string DescribeChatProvider()
{
    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY")))
    {
        return "Groq";
    }

    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY")))
    {
        return "OpenAI";
    }

    return "Ollama";
}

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

The answers vary. `McpTools` must be at least `2`. The first answer must mention `32.08`. The second answer must mention `7.08`. The empty question must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the agent discovered at least two MCP tools.
2. Confirm the first answer is not empty and mentions `32.08`.
3. Confirm the second answer is not empty and mentions `7.08`.
4. Confirm the empty question is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
6. Confirm no API key is stored in `Program.cs`.
