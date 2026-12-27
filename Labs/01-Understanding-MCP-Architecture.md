# Lab 01 – Understanding MCP Architecture

## 1. Context

Northwind order services need a shared protocol so a warehouse assistant can list tools, read packing notes, and render prompts without hard-coding each integration. **Model Context Protocol (MCP)** connects a host application to those capabilities through a client and a server.

This lab prints the host, client, and server roles, the three MCP capability types, and the Northwind order facts. It then probes a missing MCP server and rejects an empty capability name.

## 2. Goal

Create a .NET 10 console application named `McpArchitectureLab`.

The application must print the host, client, and server roles, tools, resources, and prompts, `ORD-1001` total `32.08`, `SKU-TEA` `12.50`, and `SKU-MUG` `7.08`. A probe of unused port `5999` must print `MissingServer:` with an exception name. An empty capability name must print `Capability '': rejected`.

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
mkdir C:\LearnPath\Module13\Lab01
cd C:\LearnPath\Module13\Lab01
dotnet new console -n McpArchitectureLab -f net10.0
cd McpArchitectureLab
```

### Step 2 – Replace Program.cs

```csharp
PrintRole("Host", "Northwind order assistant");
PrintRole("Client", "MCP client in the assistant");
PrintRole("Server", "Order MCP server on Streamable HTTP");
PrintCapability("Tools");
PrintCapability("Resources");
PrintCapability("Prompts");
PrintCapability("   ");
Console.WriteLine("Transport: Streamable HTTP");
Console.WriteLine("Order: ORD-1001 total 32.08");
Console.WriteLine("Catalog: SKU-TEA 12.50");
Console.WriteLine("Catalog: SKU-MUG 7.08");
Console.WriteLine("Unknown: ORD-9999");
Console.WriteLine("Role: Warehouse");
Console.WriteLine("Role: Finance");
Console.WriteLine("Sensitive: Refund");
await ProbeMissingServerAsync();

static void PrintRole(string role, string name)
{
    Console.WriteLine($"{role}: {name}");
}

static void PrintCapability(string name)
{
    if (string.IsNullOrWhiteSpace(name))
    {
        Console.WriteLine("Capability '': rejected");
        return;
    }

    Console.WriteLine($"Capability: {name}");
}

static async Task ProbeMissingServerAsync()
{
    using HttpClient http = new() { Timeout = TimeSpan.FromSeconds(3) };
    try
    {
        using HttpResponseMessage response = await http.GetAsync("http://localhost:5999");
        Console.WriteLine($"MissingServer: {(int)response.StatusCode}");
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

The missing-server exception name can vary. The remaining lines must include:

```text
Host: Northwind order assistant
Client: MCP client in the assistant
Server: Order MCP server on Streamable HTTP
Capability: Tools
Capability: Resources
Capability: Prompts
Capability '': rejected
Transport: Streamable HTTP
Order: ORD-1001 total 32.08
Catalog: SKU-TEA 12.50
Catalog: SKU-MUG 7.08
Unknown: ORD-9999
Role: Warehouse
Role: Finance
Sensitive: Refund
```

The last line must start with `MissingServer:`.

## 7. Verification

1. Confirm the host, client, and server roles are printed.
2. Confirm tools, resources, and prompts are printed.
3. Confirm the order line contains `ORD-1001` and `32.08`.
4. Confirm the catalog lines contain `SKU-TEA` `12.50` and `SKU-MUG` `7.08`.
5. Confirm the empty capability name is rejected.
6. Confirm the unused port `5999` prints `MissingServer:`.
