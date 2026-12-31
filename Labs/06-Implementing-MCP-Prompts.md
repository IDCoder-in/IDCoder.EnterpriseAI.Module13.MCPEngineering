# Lab 06 – Implementing MCP Prompts

## 1. Context

A **prompt** in MCP is a ready-made template that a server offers. The **user** chooses it, for example from a menu or with `/answer-complaint`. The server fills in the gaps and returns finished messages.

> **Concept – form letters in an office.** Each clerk could write their own letter. But then there are 20 styles, and 5 of them contain mistakes. So the office has good templates: choose one, fill in the name, done. If the lawyer changes a sentence, it is changed for everybody at once.

| | Tool | Resource | Prompt |
|---|---|---|---|
| Decides | Model | Application | **User** |
| Returns | A result | Content | Messages for a model |

**Important:** the server does **not** run the prompt. It returns text. The host sends it to its own model.

## 2. Goal

- Offer a prompt with arguments.
- Compare a quick prompt of a user with a good template.
- Return several messages (with examples).
- Put current data into a prompt.
- Change a prompt for all users in one place, and suggest values.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module13\Lab06
cd C:\LearnPath\Module13\Lab06
dotnet new web -n McpPrompts -f net10.0
cd McpPrompts
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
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

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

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

**Create:** `Send.cs`

```csharp
using Microsoft.Extensions.AI;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class Send
{
    // Gets a prompt from the server and sends its messages to OUR model.
    public static async Task<string> RunAsync(McpClient client, string prompt, Dictionary<string, object?> arguments, int maxTokens = 120)
    {
        GetPromptResult result = await client.GetPromptAsync(prompt, arguments);
        return (await Ai.Chat.GetResponseAsync(result.ToChatMessages(), Ai.Options(maxTokens: maxTokens))).Text.ReplaceLineEndings(" ").Trim();
    }
}
```

### Step 2 – A prompt with gaps

> **Concept.** A method with `[McpServerPrompt]` returns a text. Its parameters are the gaps. The client can ask which arguments a prompt has, and a host can show a small form for them.

**Create:** `WithGaps.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

[McpServerPromptType]
public sealed class LetterPrompts
{
    [McpServerPrompt(Name = "answer_complaint"), Description("Answers a complaint in the style of our shop")]
    public static string AnswerComplaint([Description("First name of the customer")] string customer, [Description("What went wrong")] string problem, [Description("What we offer")] string offer = "a voucher of 5 euros") => $"""
        Write an answer to a customer of a tea shop.
        Customer: {customer}
        Problem: {problem}
        Our offer: {offer}

        Rules: exactly three short sentences. Sentence 1: say sorry and name the problem. Sentence 2: the offer. Sentence 3: thank the customer.
        Do not give reasons and do not promise anything else. No subject line and no signature.
        """;
}

public static class WithGaps
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithPrompts<LetterPrompts>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        McpClientPrompt prompt = (await client.ListPromptsAsync())[0];
        Console.WriteLine($"{prompt.Name}: {prompt.Description}");
        foreach (PromptArgument a in prompt.ProtocolPrompt.Arguments!) Console.WriteLine($"   {a.Name,-9} {(a.Required == true ? "required" : "optional")}  {a.Description}");
        GetPromptResult r = await client.GetPromptAsync(prompt.Name, new Dictionary<string, object?> { ["customer"] = "Lena", ["problem"] = "the mug arrived broken" });
        Console.WriteLine($"\nmessages: {r.Messages.Count}, role: {r.Messages[0].Role}\n{((TextContentBlock)r.Messages[0].Content).Text}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WithGaps.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
answer_complaint: Answers a complaint in the style of our shop
   customer  required  First name of the customer
   problem   required  What went wrong
   offer     optional  What we offer

messages: 1, role: User
Write an answer to a customer of a tea shop.
Customer: Lena
Problem: the mug arrived broken
Our offer: a voucher of 5 euros

Rules: exactly three short sentences. Sentence 1: say sorry and name the problem. Sentence 2: the offer. Sentence 3: thank the customer.
Do not give reasons and do not promise anything else. No subject line and no signature.
```

No model was called. The server returned only the finished text.

### Step 3 – Quick prompt or template

> **Concept.** Users write short prompts, because they are in a hurry. An expert in your team thinks about a good one **once**, and everybody uses it. We compare both for the same problem.

**Create:** `QuickOrTemplate.cs`

```csharp
using ModelContextProtocol.Client;

public static class QuickOrTemplate
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithPrompts<LetterPrompts>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (var (customer, problem) in new[] { ("Lena", "the mug arrived broken"), ("Omar", "the parcel was two weeks late") })
        {
            string quick = (await Ai.AskAsync($"write answer to {customer}, {problem}", maxTokens: 160)).ReplaceLineEndings(" ");
            string template = await Send.RunAsync(client, "answer_complaint", new() { ["customer"] = customer, ["problem"] = problem });
            Console.WriteLine($"{customer}\n   quick   ({quick.Length,3} characters, voucher: {(quick.Contains("5") ? "yes" : "no")}): {(quick.Length > 170 ? quick[..170] + "..." : quick)}");
            Console.WriteLine($"   template({template.Length,3} characters, voucher: {(template.Contains("5") ? "yes" : "no")}): {template}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await QuickOrTemplate.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Lena
   quick   (688 characters, voucher: no): Hi Lena,  I hope this message finds you well. I'm sorry to hear that the mug you received was broken. I understand how disappointing it must be to receive an item that do...
   template(109 characters, voucher: yes): Lena, I'm sorry about the broken mug. Your voucher of 5 euros is our offer. Thank you for your understanding.
Omar
   quick   (326 characters, voucher: no): Omar, I wanted to let you know that your parcel was two weeks late in arriving. I apologize for any inconvenience this may have caused. We are currently investigating the...
   template(111 characters, voucher: yes): Omar, I'm sorry your parcel arrived two weeks late. A 5 euro voucher is our offer. Thank you for your patience.
```

### Step 4 – Several messages with examples

> **Concept.** A prompt can also return a whole conversation. So you can include **examples** (few-shot, Module 05) that the user does not have to know about. User messages show the input, and assistant messages show the desired answer. The method `Ask` puts the same short task in front of each message, so that the model sees the pattern clearly.

**Create:** `WithExamples.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

[McpServerPromptType]
public sealed class TicketPrompts
{
    [McpServerPrompt(Name = "ticket_line"), Description("Turns a message into one ticket line")]
    public static IEnumerable<ChatMessage> TicketLine([Description("The message of the customer")] string message) =>
    [
        new(ChatRole.User, Ask("My parcel has not arrived for a week!")), new(ChatRole.Assistant, "DELIVERY | high | parcel one week late"),
        new(ChatRole.User, Ask("Do you have the mug in green?")), new(ChatRole.Assistant, "PRODUCT | low | question about colour of mug"),
        new(ChatRole.User, Ask("I was charged two times.")), new(ChatRole.Assistant, "PAYMENT | high | charged twice"),
        new(ChatRole.User, Ask(message))
    ];

    private static string Ask(string message) => $"Write one ticket line (DELIVERY, PAYMENT or PRODUCT | high or low | summary), nothing else. Do not answer the customer.\nMessage: {message}";
}

public static class WithExamples
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithPrompts<TicketPrompts>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string message in new[] { "The driver threw my parcel over the fence and everything is broken!", "Which teapot fits for four people?" })
        {
            Console.WriteLine($"message : {message}");
            Console.WriteLine($"without : {(await Ai.AskAsync($"Turn this into a ticket line: {message}", maxTokens: 60)).ReplaceLineEndings(" ")}");
            Console.WriteLine($"examples: {await Send.RunAsync(client, "ticket_line", new() { ["message"] = message }, 40)}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WithExamples.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
message : The driver threw my parcel over the fence and everything is broken!
without : **Ticket Line:**  **Ticket Number:** [Please provide a unique ticket number]  **Customer Name:** [Please provide customer name]  **Issue Description:** The driver threw my parcel over the fence and everything is broken!  **Date and Time:** [Please provide the date and time of the incident
examples: DELIVERY | high | parcel damage during delivery

message : Which teapot fits for four people?
without : Ticket Line:   **Ticket ID:** [Your Ticket ID]  **Ticket Type:** Product Inquiry  **Ticket Description:** Which teapot fits for four people?  **Customer Name:** [Your Name]  **Contact Information:** [Your Contact Information]  ---  This ticket line is formatted to clearly indicate that you
examples: PRODUCT | low | teapot for four people
```

### Step 5 – Current data in the prompt

> **Concept.** The server knows your systems. So it can fill in more than what the user types. The user gives only the order number, and the server adds the facts. Then nobody has to copy data by hand, and the model does not invent any.

**Create:** `WithData.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Server;

public sealed class OrderStore
{
    public string? Find(string id) => id switch { "ORD-1002" => "customer: Omar; product: kettle; state: delayed; new date: Friday", _ => null };
}

[McpServerPromptType]
public sealed class OrderPrompts
{
    [McpServerPrompt(Name = "inform_about_order"), Description("Informs a customer about their order")]
    public static string Inform(OrderStore store, [Description("Order number")] string orderId) =>
        $"Facts: {store.Find(orderId) ?? throw new McpException($"There is no order {orderId}")}\n\nWrite one or two short sentences to the customer with these facts. No subject line, no signature, no other facts.";
}

public static class WithData
{
    public static async Task RunAsync()
    {
        await using WebApplication server = await Mcp.StartAsync(m => m.WithPrompts<OrderPrompts>(), b => b.Services.AddSingleton<OrderStore>());
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string id in new[] { "ORD-1002", "ORD-9999" })
            try { Console.WriteLine($"{id}: {await Send.RunAsync(client, "inform_about_order", new() { ["orderId"] = id })}"); }
            catch (McpException ex) { Console.WriteLine($"{id}: ERROR {ex.Message}"); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithData.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
ORD-1002: Omar, the kettle you ordered is now delayed and will be shipped on Friday instead of the original date.
ORD-9999: ERROR Request failed (remote): There is no order ORD-9999
```

### Step 6 – Suggestions for a gap

> **Concept – completion.** When the user fills in a gap, the host can ask the server for suggestions, as in a search field. The server handles this with `WithCompleteHandler`.

**Create:** `Suggestions.cs`

```csharp
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

public static class Suggestions
{
    public static async Task RunAsync()
    {
        string[] problems = ["the mug arrived broken", "the parcel was late", "the parcel was empty", "the wrong product was sent"];
        await using WebApplication server = await Mcp.StartAsync(m => m.WithPrompts<LetterPrompts>().WithCompleteHandler((request, _) =>
        {
            string typed = request.Params?.Argument.Value ?? "";
            string[] hits = request.Params?.Argument.Name == "problem" ? problems.Where(p => p.StartsWith(typed, StringComparison.OrdinalIgnoreCase)).ToArray() : [];
            return ValueTask.FromResult(new CompleteResult { Completion = new Completion { Values = hits, Total = hits.Length } });
        }));
        await using McpClient client = await Mcp.ConnectAsync(server);
        foreach (string typed in new[] { "the", "the par", "xyz" })
        {
            CompleteResult r = await client.CompleteAsync(new PromptReference { Name = "answer_complaint" }, "problem", typed);
            Console.WriteLine($"'{typed}' -> {(r.Completion.Values.Count == 0 ? "(nothing)" : string.Join(" | ", r.Completion.Values))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Suggestions.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
'the' -> the mug arrived broken | the parcel was late | the parcel was empty | the wrong product was sent
'the par' -> the parcel was late | the parcel was empty
'xyz' -> (nothing)
```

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

if (only is "all" or "1") await WithGaps.RunAsync();
if (only is "all" or "2") await QuickOrTemplate.RunAsync();
if (only is "all" or "3") await WithExamples.RunAsync();
if (only is "all" or "4") await WithData.RunAsync();
if (only is "all" or "5") await Suggestions.RunAsync();
```

## 6. Expected Output

Parts 1 and 5 are exact. The texts of the model can differ.

**Common mistakes**

| Mistake | Better |
|---|---|
| "The server runs the prompt" | It returns text. The host runs it |
| Secret rules in a prompt | The user can read everything in it |
| Trusting the arguments | They can contain instructions (prompt injection). Never derive rights from them |
| A prompt for something that must always be the same | C# |

## 7. Verification

1. Part 1: which argument is optional?
2. Part 2: compare the length and the voucher.
3. Part 3: only the version with examples has the form `A | b | c`.
4. **Try it.** Change the third rule in `AnswerComplaint`. How many clients do you have to change? (None.)
5. **Think.** Where do you check that a user may see order `ORD-1002`? (In the server, with the logged-in user. See Lab 11.)

**Key takeaways**

- MCP prompt = shared template, chosen by the user, run by the host.
- Experts write it once, and everybody benefits.
- Prompts can contain examples and current data.

Next: [Lab 07 – Building an MCP Client](07-Building-An-MCP-Client.md)
