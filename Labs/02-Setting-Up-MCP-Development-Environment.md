# Lab 02 – Setting Up an MCP Development Environment

## 1. Context

The C# MCP SDK ships as `ModelContextProtocol` for clients and `ModelContextProtocol.AspNetCore` for Streamable HTTP servers. This lab restores those packages, prints the loaded SDK assembly, and checks two setup corner cases: a missing package and a missing server.

## 2. Goal

Create a .NET 10 console application named `McpSetupLab`.

The application must print an MCP assembly name that contains `ModelContextProtocol`, the Streamable HTTP transport, and `ORD-1001`. Loading `Contoso.Missing.Mcp` must print `MissingPackage:` with an exception name. Connecting to unused port `5999` must print `MissingServer:` with an exception name.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab02
cd C:\LearnPath\Module13\Lab02
dotnet new console -n McpSetupLab -f net10.0
cd McpSetupLab
dotnet add package ModelContextProtocol --version 2.5.0
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

### Step 2 – Replace Program.cs

```csharp
using System.Reflection;
using ModelContextProtocol.Client;

Console.WriteLine($"Sdk: {typeof(McpClient).Assembly.GetName().Name}");
Console.WriteLine($"SdkVersion: {typeof(McpClient).Assembly.GetName().Version}");
Console.WriteLine("Transport: Streamable HTTP");
Console.WriteLine("Ready: ORD-1001");
Console.WriteLine("Catalog: SKU-MUG 7.08");
CheckMissingPackage();
await CheckMissingServerAsync();

static void CheckMissingPackage()
{
    try
    {
        _ = Assembly.Load("Contoso.Missing.Mcp");
        Console.WriteLine("MissingPackage: loaded");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"MissingPackage: {ex.GetType().Name}");
    }
}

static async Task CheckMissingServerAsync()
{
    try
    {
        var transport = new HttpClientTransport(new HttpClientTransportOptions
        {
            Endpoint = new Uri("http://localhost:5999"),
            TransportMode = HttpTransportMode.StreamableHttp,
            ConnectionTimeout = TimeSpan.FromSeconds(5)
        });
        await using var client = await McpClient.CreateAsync(transport);
        Console.WriteLine("MissingServer: connected");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"MissingServer: {ex.GetType().Name}");
    }
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The SDK line must contain `ModelContextProtocol`. The remaining lines must include `Streamable HTTP`, `ORD-1001`, and `SKU-MUG 7.08`. `MissingPackage:` and `MissingServer:` must each print an exception name.

## 7. Verification

1. Confirm the MCP SDK assembly is printed.
2. Confirm the transport is Streamable HTTP.
3. Confirm the ready line contains `ORD-1001`.
4. Confirm the missing package `Contoso.Missing.Mcp` is reported.
5. Confirm the client against unused port `5999` reports a missing server.
