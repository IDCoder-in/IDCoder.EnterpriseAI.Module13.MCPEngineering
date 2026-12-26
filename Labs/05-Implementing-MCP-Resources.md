# Lab 05 – Implementing MCP Resources

## 1. Context

MCP resources expose readable documents. This lab publishes `order://ORD-1001` and reads the packing note.

## 2. Goal

Create a .NET 10 Web application named `OrderResourcesServer` and a console application named `OrderResourcesClient`.

When the server is running, the client must read a resource that contains `ORD-1001` and `32.08`.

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
mkdir C:\LearnPath\Module13\Lab05
cd C:\LearnPath\Module13\Lab05
dotnet new web -n OrderResourcesServer -f net10.0
cd OrderResourcesServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs in OrderResourcesServer

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithResourcesFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

[McpServerResourceType]
public static class OrderResources
{
    [McpServerResource(UriTemplate = "order://ORD-1001", Name = "ord-1001", MimeType = "text/plain")]
    [Description("Northwind order ORD-1001")]
    public static string GetOrder() => "ORD-1001 Northwind Retail total 32.08";
}
```

### Step 3 – Create the client project

```powershell
cd C:\LearnPath\Module13\Lab05
dotnet new console -n OrderResourcesClient -f net10.0
cd OrderResourcesClient
dotnet add package ModelContextProtocol --version 2.5.0
```

### Step 4 – Replace Program.cs in OrderResourcesClient

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5905"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var client = await McpClient.CreateAsync(transport);
foreach (var resource in await client.ListResourcesAsync())
{
    Console.WriteLine($"Resource: {resource.Uri}");
}

var read = await client.ReadResourceAsync("order://ORD-1001");
Console.WriteLine($"Read: {((TextResourceContents)read.Contents[0]).Text}");
```

### Step 5 – Build both projects

```powershell
dotnet build C:\LearnPath\Module13\Lab05\OrderResourcesServer\OrderResourcesServer.csproj
dotnet build C:\LearnPath\Module13\Lab05\OrderResourcesClient\OrderResourcesClient.csproj
```

## 5. Execution

Start the server:

```powershell
cd C:\LearnPath\Module13\Lab05\OrderResourcesServer
dotnet run --urls http://localhost:5905
```

In a second terminal, run the client:

```powershell
cd C:\LearnPath\Module13\Lab05\OrderResourcesClient
dotnet run
```

## 6. Expected Output

```text
Resource: order://ORD-1001
Read: ORD-1001 Northwind Retail total 32.08
```

## 7. Verification

1. Confirm the resource URI is `order://ORD-1001`.
2. Confirm the resource text contains `32.08`.
3. Confirm the server is running on port `5905`.
