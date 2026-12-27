# Lab 08 – Connecting an AI Application to an MCP Server

## 1. Context

An AI application can pass MCP tools to `IChatClient`. This lab lists the Northwind order tools from MCP, then asks Groq, OpenAI, or Ollama to use them for two questions. An empty question is rejected before the model is called.

## 2. Goal

Create a .NET 10 Web application named `AiMcpServer` and a console application named `AiMcpApp`.

When the server is running, the application must print `McpTools` of at least `2`, a non-empty answer about `32.08`, a non-empty answer about `7.08`, and `Question '': rejected` for an empty question.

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

This lab is self-contained. Use two terminals: start the server, then run the application.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab08
cd C:\LearnPath\Module13\Lab08
dotnet new web -n AiMcpServer -f net10.0
cd AiMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in AiMcpServer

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
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1308') IS NULL CREATE DATABASE [NorthwindMcp1308];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1308;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
        "Server=localhost,1433;Database=NorthwindMcp1308;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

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
Console.WriteLine($"Chat: {DescribeChatProvider()}");

IChatClient chat = new ChatClientBuilder(CreateChatClient())
    .UseFunctionInvocation()
    .Build();

await AskAsync(chat, tools, "Use the MCP tool to get the total of ORD-1001. Reply with the total.");
await AskAsync(chat, tools, "Use the MCP tool to get the price of SKU-MUG. Reply with the price.");
await AskAsync(chat, tools, "   ");

static async Task AskAsync(IChatClient chat, IList<McpClientTool> tools, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    ChatResponse response = await chat.GetResponseAsync(
        question,
        new ChatOptions { Tools = [.. tools] });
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

The answers vary. `McpTools` must be at least `2`. `Chat:` must be `Groq`, `OpenAI`, or `Ollama`. The first answer must mention `32.08`. The second answer must mention `7.08`. The empty question must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the application discovered at least two MCP tools.
2. Confirm the first answer mentions `32.08`.
3. Confirm the second answer mentions `7.08`.
4. Confirm the empty question is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
6. Confirm no API key is stored in `Program.cs`.
