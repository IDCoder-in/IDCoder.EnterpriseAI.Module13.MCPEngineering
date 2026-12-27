# Lab 05 – Implementing MCP Resources

## 1. Context

MCP resources expose readable documents. Northwind publishes packing and catalog notes from SQL Server so a client can list resources and read `order://ORD-1001` and `catalog://SKU-MUG`. A missing resource `order://ORD-9999` is a corner case.

## 2. Goal

Create a .NET 10 Web application named `OrderResourcesServer` and a console application named `OrderResourcesClient`.

When the server is running, the client must list `order://ORD-1001` and `catalog://SKU-MUG`, read text that contains `ORD-1001` and `32.08`, read catalog text that contains `SKU-MUG` and `7.08`, and print `MissingResource:` with an exception name for `order://ORD-9999`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

This lab is self-contained. Use two terminals: start the server, then run the client.

## 4. Step-by-Step Practice

### Step 1 – Create the server project

```powershell
mkdir C:\LearnPath\Module13\Lab05
cd C:\LearnPath\Module13\Lab05
dotnet new web -n OrderResourcesServer -f net10.0
cd OrderResourcesServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in OrderResourcesServer

```csharp
using System.ComponentModel;
using System.Globalization;
using Microsoft.Data.SqlClient;
using ModelContextProtocol.Server;

await SeedAsync();
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithResourcesFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

static async Task SeedAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindMcp1305') IS NULL CREATE DATABASE [NorthwindMcp1305];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindMcp1305;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

[McpServerResourceType]
public static class OrderResources
{
    private const string ConnectionString =
        "Server=localhost,1433;Database=NorthwindMcp1305;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    [McpServerResource(UriTemplate = "order://ORD-1001", Name = "ord-1001", MimeType = "text/plain")]
    [Description("Northwind order ORD-1001")]
    public static string GetOrder()
    {
        using SqlConnection db = new(ConnectionString);
        db.Open();
        using SqlCommand command = new("SELECT Customer, Total FROM dbo.Orders WHERE OrderId = 'ORD-1001'", db);
        using SqlDataReader reader = command.ExecuteReader();
        if (!reader.Read())
        {
            return "Unknown order ORD-1001";
        }

        string total = reader.GetDecimal(1).ToString("0.00", CultureInfo.InvariantCulture);
        return $"ORD-1001 {reader.GetString(0)} total {total}";
    }

    [McpServerResource(UriTemplate = "catalog://SKU-MUG", Name = "sku-mug", MimeType = "text/plain")]
    [Description("Northwind catalog SKU-MUG")]
    public static string GetMug()
    {
        using SqlConnection db = new(ConnectionString);
        db.Open();
        using SqlCommand command = new("SELECT Name, Price FROM dbo.Catalog WHERE Sku = 'SKU-MUG'", db);
        using SqlDataReader reader = command.ExecuteReader();
        if (!reader.Read())
        {
            return "Unknown sku SKU-MUG";
        }

        string price = reader.GetDecimal(1).ToString("0.00", CultureInfo.InvariantCulture);
        return $"SKU-MUG {reader.GetString(0)} price {price}";
    }

    [McpServerResource(UriTemplate = "catalog://SKU-TEA", Name = "sku-tea", MimeType = "text/plain")]
    [Description("Northwind catalog SKU-TEA")]
    public static string GetTea()
    {
        using SqlConnection db = new(ConnectionString);
        db.Open();
        using SqlCommand command = new("SELECT Name, Price FROM dbo.Catalog WHERE Sku = 'SKU-TEA'", db);
        using SqlDataReader reader = command.ExecuteReader();
        if (!reader.Read())
        {
            return "Unknown sku SKU-TEA";
        }

        string price = reader.GetDecimal(1).ToString("0.00", CultureInfo.InvariantCulture);
        return $"SKU-TEA {reader.GetString(0)} price {price}";
    }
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

await ReadAndPrintAsync(client, "order://ORD-1001");
await ReadAndPrintAsync(client, "catalog://SKU-MUG");
await ReadAndPrintAsync(client, "catalog://SKU-TEA");
await ReadMissingAsync(client, "order://ORD-9999");

static async Task ReadAndPrintAsync(McpClient client, string uri)
{
    var read = await client.ReadResourceAsync(uri);
    Console.WriteLine($"Read: {((TextResourceContents)read.Contents[0]).Text}");
}

static async Task ReadMissingAsync(McpClient client, string uri)
{
    try
    {
        await client.ReadResourceAsync(uri);
        Console.WriteLine("MissingResource: succeeded");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"MissingResource: {ex.GetType().Name}");
    }
}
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

Resource order can vary. The output must include:

```text
Resource: order://ORD-1001
Resource: catalog://SKU-MUG
Resource: catalog://SKU-TEA
Read: ORD-1001 Northwind Retail total 32.08
Read: SKU-MUG Ceramic mug price 7.08
Read: SKU-TEA Tea price 12.50
```

The last line must start with `MissingResource:`.

## 7. Verification

1. Confirm the resource URI `order://ORD-1001` is listed.
2. Confirm the order resource text contains `32.08`.
3. Confirm the catalog resources contain `SKU-MUG` `7.08` and `SKU-TEA` `12.50`.
4. Confirm `order://ORD-9999` is reported as a missing resource.
5. Confirm the server is running on port `5905`.
