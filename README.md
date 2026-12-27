# Module 13 – Model Context Protocol

This module teaches Model Context Protocol for the Northwind MCP order services. You will explain hosts, clients, and servers, set up the C# MCP SDK, then build Streamable HTTP servers that expose tools, resources, and prompts. Later labs connect a client, an AI application, and an agent, wrap an enterprise REST API, and secure tool execution.

Labs use local MCP ports `5903` through `5913`. Order tools and resources read SQL Server container `learnpath-sql` so totals and prices come from live rows: `ORD-1001` total `32.08`, `SKU-TEA` `12.50`, and `SKU-MUG` `7.08`. `ORD-9999` is unknown. Roles are `Warehouse` and `Finance`. Refund is a sensitive Finance action. Chat labs use Groq when `GROQ_API_KEY` is set, otherwise OpenAI when `OPENAI_API_KEY` is set, otherwise Ollama `llama3.2:1b`. Each lab prints more than one variation and includes corner cases such as a missing server, `ORD-9999`, a missing resource, an unknown prompt, REST `404`, HTTP `401`, or a Warehouse refund.

## Learning objectives

- Explain MCP architecture, hosts, clients, servers, tools, resources, and prompts.
- Set up the C# MCP SDK packages `ModelContextProtocol` 2.5.0 and `ModelContextProtocol.AspNetCore` 2.5.0.
- Build an MCP server with `AddMcpServer`, `WithHttpTransport` `Stateless`, `WithToolsFromAssembly`, and `MapMcp`.
- Implement tools, resources, and prompts over Streamable HTTP.
- Build an MCP client with `HttpClientTransport` and `HttpTransportMode.StreamableHttp`.
- Connect an AI application and an AI agent to MCP tools.
- Wrap an enterprise REST API as MCP tools.
- Authenticate callers and authorize sensitive tool execution.
- Handle missing servers, unknown orders, missing resources, unknown prompts, REST `404`, unauthorized callers, and blocked refunds.

## Prerequisites

- ASP.NET Core Web API experience.
- AI agent and tool-calling experience from Modules 11 and 12.
- Docker Desktop running for SQL Server labs and for Ollama when a chat key is not set.

## Required software and technology

- .NET 10 SDK
- Git
- MCP C# SDK packages `ModelContextProtocol` 2.5.0 and `ModelContextProtocol.AspNetCore` 2.5.0
- SQL Server container `learnpath-sql` on `localhost,1433` for order tools and resources
- A Groq API key, an OpenAI API key, or Ollama container `learnpath-ollama` with `llama3.2:1b` for Labs 08 and 09
- `Microsoft.Extensions.AI` 11.1.0 for Labs 08 and 09
- Microsoft Agent Framework packages named in Lab 09

Start SQL Server before a lab that reads order rows:

```powershell
docker start learnpath-sql
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

Connection string:

```text
Server=localhost,1433;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True
```

Start Ollama when Labs 08 or 09 run without a Groq or OpenAI key:

```powershell
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

## Local MCP ports

| Lab | Service | Port |
| --- | --- | --- |
| 03 | First MCP server | 5903 |
| 04 | Order tools server | 5904 |
| 05 | Order resources server | 5905 |
| 06 | Order prompts server | 5906 |
| 07 | Client lab server | 5907 |
| 08 | AI MCP server | 5908 |
| 09 | Agent MCP server | 5909 |
| 10 | Order REST API | 5910 |
| 10 | REST MCP server | 5911 |
| 11 | Secure MCP server | 5912 |
| 12 | Secure tools server | 5913 |

Use HTTP only. Server and client labs need two terminals: start the server, then run the client. Lab 10 needs three terminals: REST API, MCP server, then client. When a lab posts JSON, write a PowerShell JSON file and send it with `curl.exe`.

## Labs

1. [Understanding MCP Architecture](Labs/01-Understanding-MCP-Architecture.md)
2. [Setting Up an MCP Development Environment](Labs/02-Setting-Up-MCP-Development-Environment.md)
3. [Building Your First MCP Server Using C#](Labs/03-Building-First-MCP-Server-Using-CSharp.md)
4. [Implementing MCP Tools](Labs/04-Implementing-MCP-Tools.md)
5. [Implementing MCP Resources](Labs/05-Implementing-MCP-Resources.md)
6. [Implementing MCP Prompts](Labs/06-Implementing-MCP-Prompts.md)
7. [Building an MCP Client](Labs/07-Building-An-MCP-Client.md)
8. [Connecting an AI Application to an MCP Server](Labs/08-Connecting-AI-Application-To-MCP-Server.md)
9. [Connecting an AI Agent to MCP Tools](Labs/09-Connecting-AI-Agent-To-MCP-Tools.md)
10. [Integrating MCP with Enterprise REST APIs](Labs/10-Integrating-MCP-With-Enterprise-REST-APIs.md)
11. [Implementing MCP Authentication and Authorization](Labs/11-Implementing-MCP-Authentication-And-Authorization.md)
12. [Implementing Secure MCP Tool Execution](Labs/12-Implementing-Secure-MCP-Tool-Execution.md)

## Recommended learning sequence

Follow the labs in the order listed above. Learn the architecture and SDK setup first. Build the server, tools, resources, and prompts before the client. Connect the AI application and agent after the client can list and call tools. Add REST integration, authentication, and refund authorization last. Run each lab with the happy-path `ORD-1001` call, then repeat the variations and corner cases in the verification section.
