# Lab 11 – Implementing MCP Authentication and Authorization

## 1. Context

Until now, anybody who knew the address could use your server. Two questions are missing:

| | Question | Error |
|---|---|---|
| **Authentication** | *Who are you?* | 401 |
| **Authorization** | *What may you do?* | 403 |

> **Concept – a concert.** At the entrance, somebody checks your ticket: is it real, and is it for today? That is authentication. The backstage area has another door with a list of names. That is authorization. A real ticket does not mean that you may go everywhere.

## 2. Goal

- Lock the whole server with a token.
- Give roles to users, and hide tools.
- Use the identity inside a tool.
- Understand signed tokens with an expiry date.
- Know how real systems do it with OAuth.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab11
cd C:\LearnPath\Module13\Lab11
dotnet new web -n McpSecurity -f net10.0
cd McpSecurity
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.0
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Mcp.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class Mcp
{
    // Starts a real MCP server over HTTP on a free port, inside this program.
    public static async Task<WebApplication> StartAsync(
        Action<IMcpServerBuilder> add, Action<WebApplicationBuilder>? services = null, Action<WebApplication>? middleware = null)
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder();
        builder.Logging.ClearProviders();                                   // keep the console clean
        builder.WebHost.UseUrls("http://127.0.0.1:0");                      // 0 = any free port
        services?.Invoke(builder);
        add(builder.Services.AddMcpServer().WithHttpTransport(o => o.Stateless = true));

        WebApplication app = builder.Build();
        middleware?.Invoke(app);
        app.MapMcp();
        await app.StartAsync();
        return app;
    }

    // Connects a client to this server.
    public static Task<McpClient> ConnectAsync(WebApplication server, string? token = null, McpClientOptions? options = null)
    {
        HttpClientTransportOptions transport = new() { Endpoint = new Uri(server.Urls.First()), TransportMode = HttpTransportMode.StreamableHttp };
        if (token is not null) transport.AdditionalHeaders = new Dictionary<string, string> { ["Authorization"] = $"Bearer {token}" };
        return McpClient.CreateAsync(new HttpClientTransport(transport), options);
    }

    public static string Text(CallToolResult result) => string.Join("\n", result.Content.OfType<TextContentBlock>().Select(c => c.Text));
}
```

`Mcp.cs` is plumbing. `Mcp.StartAsync(...)` starts a real MCP server on a free port, and `Mcp.ConnectAsync(server)` connects a client to it. Both run in **one** program, so you need only one terminal. In real life, they are two programs, often on two computers. Lab 03 shows this.

### Step 2 – Open or locked

> **Concept.** The simplest lock is a middleware before `MapMcp()`. It looks at the header `Authorization: Bearer <token>`. Without the right token, no MCP message gets through, not even the list of tools.

**Create:** `SimpleLock.cs`

```csharp
using System.ComponentModel;
using System.Security.Cryptography;
using System.Text;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class SalaryTools
{
    [McpServerTool, Description("Returns the salary of an employee.")]
    public static string GetSalary(string name) => $"{name}: 4,200";
}

public static class SimpleLock
{
    public static async Task RunAsync()
    {
        string secret = Convert.ToHexString(RandomNumberGenerator.GetBytes(16));             // in production: from a key vault
        await using WebApplication open = await Mcp.StartAsync(m => m.WithTools<SalaryTools>());
        await using WebApplication locked = await Mcp.StartAsync(m => m.WithTools<SalaryTools>(), middleware: app => app.Use(async (context, next) =>
        {
            byte[] sent = Encoding.UTF8.GetBytes(context.Request.Headers.Authorization.ToString()), expected = Encoding.UTF8.GetBytes($"Bearer {secret}");
            if (!CryptographicOperations.FixedTimeEquals(sent, expected)) { context.Response.StatusCode = 401; return; }
            await next();
        }));

        foreach (var (label, server, token) in new[] { ("open server, no token  ", open, null), ("locked, no token       ", locked, null), ("locked, wrong token    ", locked, "abc"), ("locked, right token    ", locked, secret) })
            try
            {
                await using McpClient client = await Mcp.ConnectAsync(server, token);
                Console.WriteLine($"{label}: {Mcp.Text(await client.CallToolAsync("get_salary", new Dictionary<string, object?> { ["name"] = "Omar" }))}");
            }
            catch (HttpRequestException ex) { Console.WriteLine($"{label}: {(int?)ex.StatusCode} {ex.StatusCode}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await SimpleLock.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
open server, no token  : Omar: 4,200
locked, no token       : 401 Unauthorized
locked, wrong token    : 401 Unauthorized
locked, right token    : Omar: 4,200
```

`FixedTimeEquals` compares without stopping at the first wrong character. So an attacker cannot guess the token by measuring the time.

One shared token is enough for a small internal server. But the server does not know **who** is calling, only that somebody has the token.

### Step 3 – Tokens with an identity

> **Concept – JWT.** A signed token contains facts (**claims**): name, role, expiry date, and for which server it was made (**audience**). Everybody can read it, but nobody can change it, because the **signature** would no longer fit. The server checks it without asking a database.

**Create:** `Tokens.cs`

```csharp
using System.Security.Claims;
using System.Security.Cryptography;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

// Plays the login server of the company. In production, this is Microsoft Entra ID, Keycloak or similar.
public static class Tokens
{
    private static readonly SymmetricSecurityKey Key = new(RandomNumberGenerator.GetBytes(32));

    public static string Create(string user, string role, int minutes = 10, string audience = "shop-mcp", SecurityKey? key = null) =>
        new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
        {
            Issuer = "company-login", Audience = audience,
            Subject = new ClaimsIdentity([new Claim("name", user), new Claim("role", role)]),
            NotBefore = DateTime.UtcNow.AddHours(-1), Expires = DateTime.UtcNow.AddMinutes(minutes),
            SigningCredentials = new SigningCredentials(key ?? Key, SecurityAlgorithms.HmacSha256)
        });

    // The rules of the door: signature, issuer, audience and expiry date.
    public static void AddTo(WebApplicationBuilder builder)
    {
        builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(o =>
        {
            o.MapInboundClaims = false;
            o.TokenValidationParameters = new TokenValidationParameters { ValidIssuer = "company-login", ValidAudience = "shop-mcp", IssuerSigningKey = Key, ClockSkew = TimeSpan.Zero, NameClaimType = "name", RoleClaimType = "role" };
        });
        builder.Services.AddAuthorization(o => o.FallbackPolicy = new Microsoft.AspNetCore.Authorization.AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
    }

    public static void Use(WebApplication app) { app.UseAuthentication(); app.UseAuthorization(); }
}
```

**Create:** `CheckTokens.cs`

```csharp
using System.Security.Cryptography;
using Microsoft.IdentityModel.Tokens;
using ModelContextProtocol.Client;

public static class CheckTokens
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<SalaryTools>(), Tokens.AddTo, Tokens.Use);
        foreach (var (label, token) in new (string, string?)[]
        {
            ("no token", null), ("valid", Tokens.Create("lena", "clerk")), ("expired", Tokens.Create("lena", "clerk", minutes: -1)),
            ("made for another server", Tokens.Create("lena", "clerk", audience: "other-mcp")),
            ("signed by a stranger", Tokens.Create("lena", "manager", key: new SymmetricSecurityKey(RandomNumberGenerator.GetBytes(32))))
        })
            try { await using McpClient client = await Mcp.ConnectAsync(server, token); Console.WriteLine($"{label,-24} -> welcome"); }
            catch (HttpRequestException ex) { Console.WriteLine($"{label,-24} -> {(int?)ex.StatusCode} {ex.StatusCode}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await CheckTokens.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
no token                 -> 401 Unauthorized
valid                    -> welcome
expired                  -> 401 Unauthorized
made for another server  -> 401 Unauthorized
signed by a stranger     -> 401 Unauthorized
```

The check of the **audience** is important. Without it, a token that was made for a harmless server would also open this one.

### Step 4 – Roles: not everybody sees every tool

> **Concept.** `[Authorize(Roles = "...")]` on a tool, together with `AddAuthorizationFilters()`, does two things: a user without the role does not **see** the tool, and cannot **call** it either. The second part is the important one. Hiding alone is no protection, because somebody can guess the name.

**Create:** `Roles.cs`

```csharp
using System.ComponentModel;
using Microsoft.AspNetCore.Authorization;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class OfficeTools
{
    [McpServerTool, Description("Returns the state of an order.")] public static string GetOrder(string id) => $"{id} is on its way";
    [McpServerTool, Authorize(Roles = "manager"), Description("Refunds an order.")] public static string RefundOrder(string id) => $"{id} is refunded";
}

public static class Roles
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<OfficeTools>().AddAuthorizationFilters(), Tokens.AddTo, Tokens.Use);
        foreach (string role in new[] { "clerk", "manager" })
        {
            await using McpClient client = await Mcp.ConnectAsync(server, Tokens.Create("lena", role));
            Console.WriteLine($"{role}\n   sees  : {string.Join(", ", (await client.ListToolsAsync()).Select(t => t.Name).Order())}");
            try { Console.WriteLine($"   refund: {Mcp.Text(await client.CallToolAsync("refund_order", new Dictionary<string, object?> { ["id"] = "ORD-1001" }))}"); }
            catch (McpException ex) { Console.WriteLine($"   refund: {ex.Message}"); }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Roles.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
clerk
   sees  : get_order
   refund: Request failed (remote): Access forbidden: This tool requires authorization.
manager
   sees  : get_order, refund_order
   refund: ORD-1001 is refunded
```

An agent of the clerk does not even know that refunds exist. So it cannot be tricked into calling the tool.

### Step 5 – Which data belongs to me?

> **Concept.** Roles are not enough. Two customers have the same role `customer`, but each of them may see only their **own** orders. Take the name from the token: a parameter of the type `ClaimsPrincipal` is filled in by the SDK, and the client cannot influence it. Compare this with a tool that has the user as a normal parameter.

**Create:** `OwnData.cs`

```csharp
using System.ComponentModel;
using System.Security.Claims;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class MyOrderTools
{
    private static readonly Dictionary<string, string> Orders = new() { ["lena"] = "ORD-1001 (tea)", ["omar"] = "ORD-1002 (secret present)" };

    [McpServerTool(Name = "orders_wrong"), Description("WRONG: trusts the parameter.")]
    public static string Wrong(string user) => Orders[user];

    [McpServerTool(Name = "orders_right"), Description("RIGHT: uses the identity from the token.")]
    public static string Right(ClaimsPrincipal user) => Orders[user.Identity!.Name!];
}

public static class OwnData
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithTools<MyOrderTools>(), Tokens.AddTo, Tokens.Use);
        await using McpClient lena = await Mcp.ConnectAsync(server, Tokens.Create("lena", "customer"));
        Dictionary<string, object?> trick = new() { ["user"] = "omar" };
        Console.WriteLine("Lena is logged in and sends user = omar");
        Console.WriteLine($"   wrong: {Mcp.Text(await lena.CallToolAsync("orders_wrong", trick))}");
        Console.WriteLine($"   right: {Mcp.Text(await lena.CallToolAsync("orders_right", trick))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await OwnData.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Lena is logged in and sends user = omar
   wrong: ORD-1002 (secret present)
   right: ORD-1001 (tea)
```

This is the most frequent security hole in tools for agents: an identity as a parameter. The model fills in what the user says.

### Step 6 – How real systems do it

> **Concept – OAuth 2.1.** For public MCP servers, the standard uses OAuth: the client goes to a **login server**, the user logs in there and agrees, and the client gets a short-lived token. The MCP server never sees the password. We play the steps, so that you know the names.

**Create:** `OAuthPlay.cs`

```csharp
public static class OAuthPlay
{
    public static Task RunAsync()
    {
        foreach (var (who, what) in new[]
        {
            ("client -> MCP server", "hello"), ("MCP server -> client", "401, my login server is https://login.example.com"),
            ("client -> browser", "please log in"), ("user -> login server", "password + 'yes, this app may read my orders'"),
            ("login server -> client", "token: user=lena, scope=orders.read, valid for 10 minutes"), ("client -> MCP server", "hello + token"), ("MCP server -> client", "welcome lena")
        })
            Console.WriteLine($"{who,-24} {what}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await OAuthPlay.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
client -> MCP server     hello
MCP server -> client     401, my login server is https://login.example.com
client -> browser        please log in
user -> login server     password + 'yes, this app may read my orders'
login server -> client   token: user=lena, scope=orders.read, valid for 10 minutes
client -> MCP server     hello + token
MCP server -> client     welcome lena
```

The SDK supports this on both sides: `HttpClientTransportOptions.OAuth` for the client, and `AddMcp(...)` for the authentication of the server. Your code in the tools stays the same, because it only sees the `ClaimsPrincipal`.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await SimpleLock.RunAsync();
if (only is "all" or "2") await CheckTokens.RunAsync();
if (only is "all" or "3") await Roles.RunAsync();
if (only is "all" or "4") await OwnData.RunAsync();
if (only is "all" or "5") await OAuthPlay.RunAsync();
```

## 6. Expected Output

All parts are exact.

**Four doors, one after the other**

1. HTTPS, so that nobody can read the token on the way
2. Authentication: is the token real, valid, and made for **me**?
3. Role or scope: may this user use this **tool**?
4. Ownership: may this user see this **data**?

**Common mistakes**

| Mistake | Better |
|---|---|
| Token in the URL | In the header. URLs end up in logs |
| Only hiding tools | Check at the call as well |
| `role` or `user` as a tool parameter | From the token |
| Passing the token on to other APIs | A separate token for each system |

## 7. Verification

1. Part 2: four of five tokens are refused. Why, in each case?
2. Part 3: the clerk does not see the refund and cannot call it.
3. Part 4: which tool shows the secret present?
4. **Try it.** Add a role `auditor` that may see everything but change nothing.
5. **Think.** Why are tokens valid only for minutes and not for years? (A stolen token soon becomes useless.)

**Key takeaways**

- First who, then what, then whose data.
- Identity comes from the token, never from the model.
- Hide **and** check.

Next: [Lab 12 – Implementing Secure MCP Tool Execution](12-Implementing-Secure-MCP-Tool-Execution.md)
