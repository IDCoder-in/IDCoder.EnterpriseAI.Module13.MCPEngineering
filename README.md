# Module 13 – Model Context Protocol

This module teaches Model Context Protocol for enterprise .NET systems. You will build an MCP server in C#, expose tools, resources, and prompts, then connect a client, an AI application, and an agent. Later labs integrate MCP with REST APIs and secure tool execution.

## Learning objectives

- Explain MCP architecture, hosts, clients, and servers.
- Set up an MCP development environment for C#.
- Build an MCP server and implement tools, resources, and prompts.
- Build an MCP client and connect an AI application to the server.
- Connect an AI agent to MCP tools.
- Wrap enterprise REST APIs as MCP capabilities.
- Authenticate callers and authorize tool execution.

## Prerequisites

- ASP.NET Core Web API experience.
- AI agent and tool-calling experience from Modules 11 and 12.

## Required software and technology

- .NET 10 SDK
- Git
- MCP C# SDK packages named in the labs
- A chat model, when a lab connects an AI application or agent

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

Follow the labs in the order listed above. Build the server before the client, then connect AI applications and add security.
