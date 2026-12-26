# Lab 01 – Understanding MCP Architecture

## 1. Context

Model Context Protocol connects a host application to tools, resources, and prompts through a client and a server. This lab prints those roles for a Northwind order assistant.

## 2. Goal

Create a .NET 10 console application named `McpArchitectureLab`.

The application must print the host, client, and server roles, plus the three MCP capability types.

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
Console.WriteLine("Host: Northwind order assistant");
Console.WriteLine("Client: MCP client in the assistant");
Console.WriteLine("Server: Order MCP server");
Console.WriteLine("Capability: Tools");
Console.WriteLine("Capability: Resources");
Console.WriteLine("Capability: Prompts");
Console.WriteLine("Order: ORD-1001 total 32.08");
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

```text
Host: Northwind order assistant
Client: MCP client in the assistant
Server: Order MCP server
Capability: Tools
Capability: Resources
Capability: Prompts
Order: ORD-1001 total 32.08
```

## 7. Verification

1. Confirm the host, client, and server roles are printed.
2. Confirm tools, resources, and prompts are printed.
3. Confirm the order line contains `ORD-1001` and `32.08`.
