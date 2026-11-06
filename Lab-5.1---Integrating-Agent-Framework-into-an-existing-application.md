# Lab 5.1 - Integrating Agent Framework into an existing application

In this lab, you will integrate Microsoft Agent Framework into GloboTicket, a small but realistic concert-ticketing application. You will connect the existing catalog MCP server to an Agent Framework agent, stream the agent's response through SignalR, and preserve a separate conversation for each browser user.

This lab brings together the concepts from Modules 1 through 3. Module 4 is not required for this lab as it stands on its own regarding agent orchestration.

> 💡 The starting application is `src/GloboTicket`. There is no separate `exercises/module5/start` folder. A completed reference implementation is available in `exercises/module5/completed`; use it if you get stuck or want to compare your result.

## Prerequisites

You need:

- the workshop repository cloned or opened in the development environment from Lab 0.2;
- the .NET 10 SDK;
- Docker Desktop or another Docker-compatible container runtime; and
- an Azure OpenAI-compatible endpoint, a deployed `gpt-6-luna` model, and its API key.

Open `src/GloboTicket/GloboTicket.slnx`. The solution contains these application projects:

- `frontend` - an ASP.NET Core MVC application containing the UI and the chat assistant;
- `catalog` - an ASP.NET Core Web API that serves events and exposes catalog tools over MCP;
- `ordering` - an ASP.NET Core Web API that handles ticket orders and simulated payments;
- `AppHost` - the .NET Aspire host that starts and connects the application resources; and
- `ServiceDefaults` - shared service discovery, resilience, health-check, and OpenTelemetry configuration.

The solution targets .NET 10. Package versions are managed centrally in `Directory.Packages.props` at the repository root, so the individual project files intentionally do not specify package versions.

You can review the application's normal purchase flow in the [GloboTicket Data Flow Diagram](https://github.com/XpiritCommunityEvents/HOLAgentFramework/blob/main/src/GloboTicket/GloboTicket-DataFlow-Diagram.md).

### Understand the Aspire application model

Open `src/GloboTicket/AppHost/AppHost.cs`. Most of the infrastructure is already prepared so that you can focus on the Agent Framework integration:

- `AddSqlServer("sql")` creates the SQL Server resource.
- `AddDatabase("EventCatalogDb", "EventCatalogDb")` creates the catalog database resource.
- The `catalog` project receives that database as its `DefaultConnection`, waits for it to become ready, and exposes a health check.
- The `ordering` project runs as a separate HTTP service.
- The `frontend` project receives the catalog and ordering HTTP endpoints through `ApiConfigs`, receives the OpenAI endpoint, model, and key through `OpenAI`, and waits for all three dependencies.
- The Agent Framework DevUI is connected to the `frontend` agent service.

The catalog initializes its database when it starts in the Development environment. You therefore do not need to run the old standalone `marcelv/globoticket-default-db` command for this lab; Aspire manages SQL Server as part of the application.

### Configure the model

In `src/GloboTicket/AppHost/AppHost.cs`, check that the existing endpoint matches the Azure AI Foundry resource that was provided to you for this workshop:

```csharp
.WithEndpoint("https://semantic-kernel-vslive.services.ai.azure.com/openai/v1/");
```

The AppHost declares the API key as the secret parameter `openai-api-key`. Store the value in the AppHost's user secrets from the repository root:

```pwsh
dotnet user-secrets set "Parameters:openai-api-key" "<your-api-key>" --project ./src/GloboTicket/AppHost/AppHost.csproj
```

> ⚠️ Never put an API key in `AppHost.cs`, `appsettings.json`, or any other committed file.

The existing AppHost registers the deployment as `gpt-6-luna`. If your deployment uses a different deployment name, update the second argument of `AddModel` to match it.

## Inspect the catalog MCP server

The catalog MCP server is already implemented in the starter application. Before consuming it, take a moment to see how it works.

Open `src/GloboTicket/catalog/Program.cs`. The server registers its tool and maps the Streamable HTTP MCP endpoint:

```csharp
builder.Services.AddScoped<CatalogTool>();

builder.Services.AddMcpServer()
    .WithHttpTransport()
    .WithToolsFromAssembly();

// ...

app.MapMcp("/mcp");
```

Next, inspect `src/GloboTicket/catalog/MCP/CatalogTool.cs`. Its five public MCP tools let an agent:

- find events by artist;
- find events in an inclusive date range;
- find events by city or state;
- list artists; and
- retrieve full event details by a stable event ID.

The methods are annotated with `[McpServerTool(ReadOnly = true, Destructive = false)]`. They validate user-controlled input, cap list results at 20, propagate cancellation, and return assistant-readable `ContentBlock` values. The underlying `SqlEventRepository` performs no-tracking, ordered Entity Framework Core queries and includes venue information in event results.

> 💡 This is the permanent GloboTicket MCP integration foreshadowed in [Lab 2.4](Lab-2.4---Model-Context-Protocol-integration). In this lab, you consume the supplied server rather than build another one.

## Connect the frontend to MCP and OpenAI

The `frontend.csproj` already references the packages needed by the completed application:

- `Microsoft.Agents.AI`
- `Microsoft.Agents.AI.DevUI`
- `Microsoft.Agents.AI.Hosting.OpenAI`
- `Microsoft.Agents.AI.OpenAI`
- `Microsoft.Extensions.AI`
- `ModelContextProtocol`

Open `src/GloboTicket/frontend/Program.cs` and make sure its using directives include the following namespaces (some are already present in the starter):

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.DevUI;
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;
using OpenAI;
using System.ClientModel;
```

Find the TODO immediately after `builder.Services.AddSignalR()`. Keep the existing `catalogBaseAddress` check, and create an MCP client for the catalog's `/mcp/` endpoint:

```csharp
string catalogBaseAddress = builder.Configuration["ApiConfigs:EventCatalog:Uri"]
    ?? throw new InvalidOperationException("The event catalog URI is not configured.");

await using McpClient mcpClient = await McpClient.CreateAsync(
    new HttpClientTransport(new HttpClientTransportOptions
    {
        Name = "EventCatalog",
        Endpoint = new Uri($"{catalogBaseAddress.TrimEnd('/')}/mcp/")
    }));

IList<McpClientTool> tools = await mcpClient.ListToolsAsync();
```

Aspire supplies `ApiConfigs:EventCatalog:Uri` when it starts the frontend. Trimming the trailing slash before appending `/mcp/` makes the endpoint correct whether the supplied base address ends with `/` or not.

`McpClientTool` implements the `AITool` abstraction used by `Microsoft.Extensions.AI`, so the discovered tools can be passed directly to an Agent Framework agent. The `await using` declaration keeps the client alive until the web application shuts down because `app.RunAsync()` remains active for the application's lifetime.

Now register the chat client immediately after the MCP tool discovery:

```csharp
builder.Services.AddSingleton<IChatClient>(_ =>
{
    string apiKey = builder.Configuration["OpenAI:ApiKey"]
        ?? throw new InvalidOperationException("The OpenAI API key is not configured.");
    string model = builder.Configuration["OpenAI:Model"]
        ?? throw new InvalidOperationException("The OpenAI model is not configured.");
    Uri endpoint = new(builder.Configuration["OpenAI:Endpoint"]
        ?? throw new InvalidOperationException("The OpenAI endpoint is not configured."));

    var openAIClient = new OpenAIClient(
        new ApiKeyCredential(apiKey),
        new OpenAIClientOptions { Endpoint = endpoint });
    var client = openAIClient.GetChatClient(model).AsIChatClient();

    return new ChatClientBuilder(client)
        .UseOpenTelemetry(sourceName: ChatAssistant.Name, configure: (cfg) => {
            // Allows the DevUI debug panel to see actual prompt text and tool results
            cfg.EnableSensitiveData = true;
        })
        .Build();
});
```

The AppHost passes all three `OpenAI` settings to the frontend. `AsIChatClient()` adapts the OpenAI chat client to the provider-neutral `IChatClient` interface. `ChatClientBuilder` then adds OpenTelemetry so Agent Framework activity appears in the Aspire dashboard and DevUI.

> ⚠️ `EnableSensitiveData = true` exposes prompts and tool results to local telemetry for this workshop. Reconsider that setting before using the same pattern with production or personal data.

## Create the Agent Framework assistant

Create `src/GloboTicket/frontend/Services/AI/ChatAssistant.cs` with the following implementation:

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace GloboTicket.Frontend.Services.AI;

internal static class ChatAssistant
{
    internal const string Name = "GloboTicketAssistant";
    internal const string Description =
        "Assists GloboTicket customers with concert and ticket questions.";

    internal const string Instructions = """
        You are a digital assistant for GloboTicket, a concert ticketing company.
        Help customers find tickets and answer questions about concert dates, venues, and
        artists. Be warm, friendly, and concise. Use the available catalog tools for current
        event information. Do not invent facts; say when the available information does not
        answer the question.
        """;

    internal static AIAgent Create(IChatClient chatClient, IEnumerable<AITool> tools) =>
        chatClient.AsAIAgent(new ChatClientAgentOptions
        {
            Name = Name,
            Description = Description,
            AllowConcurrentInvocation = true,
            ChatOptions = new ChatOptions
            {
                Instructions = Instructions,
                Tools = tools.ToList()
            }
        });
}
```

This uses Agent Framework's `AsAIAgent` adapter to create an `AIAgent` from the registered chat client. The catalog MCP tools are assigned through `ChatOptions.Tools`; the model can then choose an appropriate tool when a catalog question needs current data.

Back in `frontend/Program.cs`, register one application-wide agent after the `IChatClient` registration:

```csharp
builder.Services.AddSingleton<AIAgent>(services => ChatAssistant.Create(
    services.GetRequiredService<IChatClient>(),
    tools));
builder.Services.AddSingleton<ConversationStore>();
```

The starter already registers `ConversationStore`; do not add that line a second time. The two lines are shown together to make the final dependency arrangement clear.

The remaining DevUI registration and endpoint mappings are also already present in the starter:

```csharp
builder.Services.AddOpenAIResponses();
builder.Services.AddOpenAIConversations();
builder.Services.AddDevUI();

// ...

app.MapOpenAIResponses();
app.MapOpenAIConversations();
if (app.Environment.IsDevelopment())
{
    app.MapDevUI();
}
```

Together with `AddDevUI("devui").WithAgentService(frontend)` in the AppHost, these endpoints let the Aspire-hosted DevUI discover and exercise the assistant in Development.

## Connect the agent to SignalR

The browser side of the chat is already complete:

- `ChatController` creates a stable, HTTP-only owner cookie for an anonymous visitor.
- `wwwroot/js/chat.js` creates a conversation ID in `sessionStorage`, sends that ID with every message, and handles the `NewResponse`, `ReceiveMessagePart`, and `ResponseDone` SignalR events.
- `ConversationStore` stores an `AgentSession` by authentication state, tenant, owner, and conversation ID. It also gives every conversation a `SemaphoreSlim` turn lock.

This design does not use the SignalR connection ID as conversation identity. Connection IDs change when a browser reconnects; the owner cookie plus the browser's conversation ID allow the same conversation to survive a SignalR reconnection while still isolating other users.

> 💡 `ConversationStore` deliberately uses process memory for the workshop. A multi-instance production application should persist session state in shared storage and define an appropriate retention policy.

Replace `src/GloboTicket/frontend/Services/AI/ChatHub.cs` with the following code:

```csharp
#nullable enable

using System.Security.Claims;
using Microsoft.Agents.AI;
using Microsoft.AspNetCore.SignalR;

namespace GloboTicket.Frontend.Services.AI;

/// <summary>
/// Connects the browser chat directly to an Agent Framework agent.
/// </summary>
public sealed class ChatHub(
    AIAgent agent,
    ConversationStore conversations) : Hub
{
    internal const string AnonymousOwnerCookie = "GloboTicket.ChatOwner";

    public async Task SendMessage(string conversationId, string message)
    {
        if (string.IsNullOrWhiteSpace(message))
        {
            throw new HubException("Enter a message before sending.");
        }

        Conversation conversation = GetConversation(conversationId);
        CancellationToken cancellationToken = Context.ConnectionAborted;
        await conversation.TurnLock.WaitAsync(cancellationToken);

        try
        {
            conversation.Session ??= await agent.CreateSessionAsync(cancellationToken);
            await StreamAsync(
                agent.RunStreamingAsync(
                    message.Trim(),
                    conversation.Session,
                    cancellationToken: cancellationToken),
                cancellationToken);
        }
        finally
        {
            conversation.TurnLock.Release();
        }
    }

    private async Task StreamAsync(
        IAsyncEnumerable<AgentResponseUpdate> updates,
        CancellationToken cancellationToken)
    {
        await Clients.Caller.SendAsync("NewResponse", cancellationToken);

        await foreach (AgentResponseUpdate update in updates.WithCancellation(cancellationToken))
        {
            if (!string.IsNullOrEmpty(update.Text))
            {
                await Clients.Caller.SendAsync(
                    "ReceiveMessagePart",
                    update.Text,
                    cancellationToken);
            }
        }

        await Clients.Caller.SendAsync("ResponseDone", cancellationToken);
    }

    private Conversation GetConversation(string conversationId)
    {
        if (!Guid.TryParse(conversationId, out Guid id) || id == Guid.Empty)
        {
            throw new HubException("The conversation identifier is invalid.");
        }

        HttpContext httpContext = Context.GetHttpContext()
            ?? throw new HubException("The chat request has no HTTP context.");
        ClaimsPrincipal user = httpContext.User;

        if (user.Identity?.IsAuthenticated is true)
        {
            string subject = user.FindFirstValue("sub") ??
                user.FindFirstValue(ClaimTypes.NameIdentifier) ??
                throw new HubException("The signed-in user has no stable identifier.");
            string tenant = user.FindFirstValue("tid") ?? "default";
            return conversations.GetOrCreate(new ConversationKey(true, tenant, subject, id));
        }

        if (httpContext.Request.Cookies.TryGetValue(
            AnonymousOwnerCookie,
            out string? anonymousOwner) &&
            Guid.TryParseExact(anonymousOwner, "N", out _))
        {
            return conversations.GetOrCreate(
                new ConversationKey(false, string.Empty, anonymousOwner, id));
        }

        throw new HubException("Reload the chat page to start a conversation.");
    }
}
```

There are a few important details in this implementation:

- `Context.ConnectionAborted` cancels model and tool work when the client disconnects.
- `CreateSessionAsync` runs only once for a stored conversation, so later turns include its earlier messages.
- `TurnLock` prevents overlapping requests from mutating the same `AgentSession` concurrently.
- Updates from `RunStreamingAsync` are sent only to `Clients.Caller`.
- The lock is released in a `finally` block even when the model, MCP server, or client connection fails.
- Authenticated identities use a stable subject and tenant; anonymous identities use the validated owner cookie created by `ChatController`.

## Build and test the completed integration

From the repository root, build the solution:

```pwsh
dotnet build ./src/GloboTicket/GloboTicket.slnx
```

The supplied `CatalogToolContractTests` verify that all five catalog tools are explicitly read-only and non-destructive, normalize and bound artist searches, propagate cancellation, include stable source identifiers, and return validation content without querying the repository for invalid input.

The completed reference also contains `unittests/FrontendAgentContractTests.cs`. Add that test harness to your working solution so that your integration has the same contract coverage as the completed state:

```pwsh
Copy-Item ./exercises/module5/completed/unittests/FrontendAgentContractTests.cs ./src/GloboTicket/unittests/FrontendAgentContractTests.cs
```

The test uses a recording `IChatClient` and test SignalR clients to verify three integration properties without calling a live model:

- a browser owner can continue the same `AgentSession` after reconnecting;
- a different owner cannot see the first owner's history; and
- a streamed turn emits `NewResponse`, `ReceiveMessagePart`, and `ResponseDone` in order.

You do not need to remove the starter's shopping-basket tests; they cover separate application behavior. Run all tests after adding the contract test:

```pwsh
dotnet test ./src/GloboTicket/unittests/unittests.csproj
```

Finally, compare your implementation with [the completed Module 5 solution](https://github.com/XpiritCommunityEvents/HOLAgentFramework/tree/main/exercises/module5/completed).

## Run the application

Start the complete distributed application through Aspire:

```pwsh
dotnet run --project ./src/GloboTicket/AppHost/AppHost.csproj
```

Open the Aspire dashboard URL printed in the terminal. Wait until `sql`, `catalog`, `ordering`, `GloboTicketAssistant`, and `devui` are healthy or running, then open the **Web UI** endpoint.

Select **Chat** and try questions that require the catalog tools, for example:

```text
Which artists are in the catalog?
```

```text
Are there any concerts in Chicago?
```

Follow with a question that depends on the previous turn:

```text
Which of those is first, and where is it held?
```

The response should stream into the page, use live catalog data when needed, and remember the earlier turn. You can also open the **devui** resource from the Aspire dashboard to inspect and exercise the registered `GloboTicketAssistant` agent.

> 💡 Catalog dates are seeded by the application and may change as the sample evolves. Ask about artists or locations that you see on the storefront instead of relying on a hard-coded month or year.

## Finish the lab

You now have a complete Agent Framework integration inside an existing web application:

- Aspire orchestrates SQL Server, the catalog, ordering, the model, the frontend, and DevUI.
- The catalog exposes bounded, read-only event tools over MCP.
- The frontend discovers those tools and gives them to an `AIAgent` backed by `IChatClient`.
- SignalR streams agent updates to the browser.
- `AgentSession` instances preserve conversation history while owner-aware keys isolate users.
- Contract tests protect the MCP and conversation behavior without depending on a live model.

Stop the AppHost when you are finished.
