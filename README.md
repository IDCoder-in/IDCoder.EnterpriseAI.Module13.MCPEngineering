# Module 13 – Model Context Protocol

Every AI application needs tools: files, databases, tickets. Without a standard, you write a new connection for each application and each tool. The **Model Context Protocol (MCP)** is this standard. It is like USB-C: one plug that fits everywhere.

```text
AI application (host) ── MCP client ◀── protocol ──▶ MCP server ── your data and actions
```

You build small servers and clients in C#, one topic in each lab. In most labs, server and client run in **one** program, so that you can see both sides without a second terminal.

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Explain host, client and server, and the three things a server offers.
- Build tools, resources and prompts in C#.
- Write a client, and connect a chat application and an agent.
- Put an existing REST API behind MCP.
- Protect a server with login, rights, checks and limits.

## Prerequisites

- C# with `async`/`await`.
- Basic knowledge of ASP.NET Core and HTTP (Module 02).
- For Labs 08 and 09: tools and agents (Modules 11 and 12).

## Setup

You need the **.NET 10 SDK** and a chat model. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b        # chat
```

Later, `docker start learnpath-ollama` is enough.

> **Small models make mistakes.** `qwen2.5:3b` is free and runs on a normal computer, but it sometimes chooses a wrong tool or calculates wrongly. The labs show such mistakes on purpose and explain how your program protects itself. A larger model makes fewer mistakes, but never none.

Never write a real API key in a source file. Use environment variables or user secrets.

Most labs do **not** need a model, because MCP itself is normal software. Only some steps in Labs 05 and 06, and Labs 08 and 09, use one.

The labs use `ModelContextProtocol.AspNetCore` 2.5.0. The servers choose a free port automatically. Only one step in Lab 03 uses the fixed port 5903 and a second terminal. Lab 02 shows the MCP Inspector, which needs Node.js. This step is optional. All example data is in memory.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Understanding MCP Architecture](Labs/01-Understanding-MCP-Architecture.md) | What is MCP, and what problem does it solve? | Without and with a standard |
| 2. [Setting Up an MCP Development Environment](Labs/02-Setting-Up-MCP-Development-Environment.md) | What do I need, and how do both connections work? | stdio and HTTP |
| 3. [Building Your First MCP Server Using C#](Labs/03-Building-First-MCP-Server-Using-CSharp.md) | How do I build a server? | Smallest server and a server with your own service |
| 4. [Implementing MCP Tools](Labs/04-Implementing-MCP-Tools.md) | How do I write good tools? | Bare and clear descriptions; good and bad input |
| 5. [Implementing MCP Resources](Labs/05-Implementing-MCP-Resources.md) | How do I offer data for reading? | Tool and resource; fixed and with a parameter |
| 6. [Implementing MCP Prompts](Labs/06-Implementing-MCP-Prompts.md) | How do I offer ready-made prompts? | Free question and a tested prompt |
| 7. [Building an MCP Client](Labs/07-Building-An-MCP-Client.md) | How does the other side work? | Good calls, errors, timeouts |
| 8. [Connecting an AI Application to an MCP Server](Labs/08-Connecting-AI-Application-To-MCP-Server.md) | How does a chat application use a server? | Without and with tools |
| 9. [Connecting an AI Agent to MCP Tools](Labs/09-Connecting-AI-Agent-To-MCP-Tools.md) | How does an agent use several servers? | All tools and selected tools; hidden instructions |
| 10. [Integrating MCP with Enterprise REST APIs](Labs/10-Integrating-MCP-With-Enterprise-REST-APIs.md) | How do I connect an existing REST API? | One to one and a well-designed tool |
| 11. [Implementing MCP Authentication and Authorization](Labs/11-Implementing-MCP-Authentication-And-Authorization.md) | Who may use which tool? | No token, wrong role, right role |
| 12. [Implementing Secure MCP Tool Execution](Labs/12-Implementing-Secure-MCP-Tool-Execution.md) | How do I run dangerous tools safely? | Without and with checks, limits and approval |

## Recommended learning sequence

Do Labs 01 to 04 first, and then Lab 07 for the other side. Labs 05 and 06 are short and independent. Labs 08 to 10 connect MCP with your applications. Before other people may reach your server, read **Labs 11 and 12**.

Module 13.1 is a larger project that uses all of these topics together.
