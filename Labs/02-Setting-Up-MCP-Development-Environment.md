# Lab 02 – Setting Up an MCP Development Environment

## 1. Context

The C# MCP SDK ships as `ModelContextProtocol` and `ModelContextProtocol.AspNetCore`. This lab restores those packages and prints the loaded SDK assembly.

## 2. Goal

Create a .NET 10 console application named `McpSetupLab`.

The application must print an MCP assembly name that contains `ModelContextProtocol`.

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
```

### Step 2 – Replace Program.cs

```csharp
using ModelContextProtocol.Client;

Console.WriteLine($"Sdk: {typeof(McpClient).Assembly.GetName().Name}");
Console.WriteLine("Transport: Streamable HTTP");
Console.WriteLine("Ready: ORD-1001");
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

The SDK line must contain `ModelContextProtocol`. The remaining lines must include `Streamable HTTP` and `ORD-1001`.

## 7. Verification

1. Confirm the MCP SDK assembly is printed.
2. Confirm the transport is Streamable HTTP.
3. Confirm the ready line contains `ORD-1001`.
