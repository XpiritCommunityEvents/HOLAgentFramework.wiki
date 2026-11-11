# Lab 5.1 - Guided tour: Integrating Agent Framework into an existing application

In this lab, take a guided tour through the completed Agent Framework integration in GloboTicket, a concert-ticketing application. Follow the same path the implementation takes: from the Aspire application model, through the catalog's MCP tools and the frontend agent, to a streamed chat turn.

This is now a **read-only tour** of the reference implementation, not an exercise in changing a starter solution. The separate topics from the original lab remain in the same order. Open the solution at `exercises/module5/completed/GloboTicket.slnx`; all paths below are relative to the repository root. There is no `src/GloboTicket` or `exercises/module5/start` solution in the current repository.

## Prerequisites

To follow along in the code, you need:

- the workshop repository open in your development environment;
- the .NET 10 SDK configured in [Lab 0.2](Lab-0.2---Preparing-your-machine) and Docker Desktop or another Docker-compatible container runtime; and
- an Azure OpenAI-compatible endpoint and API key if you want to run the application.

You can complete the tour by reading the files without starting the application or changing any code.

## 1. Orient yourself in the application

Start with `exercises/module5/completed/AppHost/AppHost.cs`. Identify the SQL Server and `EventCatalogDb` resources, the separate `catalog`, `ordering`, and `frontend` projects, and the dependencies Aspire passes to the frontend. Notice that the frontend is also registered as the Agent Framework DevUI's agent service.

Trace how the AppHost supplies the OpenAI endpoint, model name, and secret API-key parameter. The reference currently names the model `gpt-6-luna`; the endpoint and deployment are workshop configuration, not values the agent discovers automatically.

The catalog initializes its database in Development. In `exercises/module5/completed/catalog/Program.cs`, note that startup calls `EnsureDeletedAsync` followed by `EnsureCreatedAsync`. Running the AppHost in Development therefore recreates the sample catalog database; do not treat it as a place to keep data.

## 2. Follow the existing application and catalog

Before the assistant is involved, GloboTicket is an ordinary multi-service application. Use `exercises/module5/completed/GloboTicket-DataFlow-Diagram.md` to follow the browse, basket, and order paths. The diagram is background context: the assistant's catalog tools read event data; they do not place orders.

Now open `exercises/module5/completed/catalog/Program.cs` and `exercises/module5/completed/catalog/MCP/CatalogTool.cs`. Find where the catalog maps `/mcp`, then inspect the five read-only tools: event search by artist, date range, or location; listing artists; and retrieving event details by ID. Notice how the tools validate inputs, limit list results, pass cancellation through to the repository, and format results for the assistant.

This is the GloboTicket MCP integration related to [Lab 2.4](Lab-2.4---Model-Context-Protocol-integration). Here, the catalog server is already part of the application; the frontend consumes it.

## 3. Trace model configuration into the frontend

Return to `exercises/module5/completed/AppHost/AppHost.cs` and find how Aspire provides the OpenAI configuration and catalog URL to the frontend. The API key is declared as the secret parameter `openai-api-key`; it must not be stored in a committed source or settings file. If you choose to run the application, store the workshop key in this AppHost's user secrets from the repository root:

```pwsh
dotnet user-secrets set "Parameters:openai-api-key" "<your-api-key>" --project ./exercises/module5/completed/AppHost/AppHost.csproj
```

In `exercises/module5/completed/frontend/Program.cs`, locate the code that reads the catalog URL, creates an `McpClient` for `/mcp/`, and calls `ListToolsAsync`. Follow the OpenAI Responses client into the `AIAgent` creation: it is used directly with `AsAIAgent` and receives the already-discovered MCP tools through `ChatClientAgentOptions.ChatOptions`. This AppHost supplies the full `/openai/v1/` base endpoint. Sensitive telemetry is enabled only in Development; the file-scoped `OPENAI001` suppression is required by the pinned SDK.

Notice the order of these registrations. The MCP client discovers tools during frontend startup, and the discovered tool list is supplied to the agent registration later in the same file.

## 4. Meet the assistant

Open `exercises/module5/completed/frontend/Services/AI/ChatAssistant.cs`. Read the assistant's name, description, and instructions, then follow how the Responses client and catalog tools become an `AIAgent`. The tools are attached through `ChatOptions`; the assistant is instructed to rely on the catalog for current event information rather than inventing facts.

Back in `exercises/module5/completed/frontend/Program.cs`, find the singleton `AIAgent` registration. Both chat transports use this registered agent. In Development, the app also maps the Agent Framework DevUI endpoints, which Aspire's dashboard exposes through its `devui` resource.

## 5. Follow one SignalR conversation

The hand-built chat path is the original frontend integration. Start at `exercises/module5/completed/frontend/Controllers/ChatController.cs`: for an anonymous visitor it creates an HTTP-only owner cookie. Then follow:

- `exercises/module5/completed/frontend/ClientApp/signalr-chat.js`, which keeps a conversation ID in `sessionStorage`, connects to `/chatHub`, and handles the `NewResponse`, `ReceiveMessagePart`, and `ResponseDone` events;
- `exercises/module5/completed/frontend/Services/AI/ChatHub.cs`, which validates the conversation ID, selects a conversation for the authenticated subject or anonymous owner, creates an `AgentSession`, and streams response text back to the caller; and
- `exercises/module5/completed/frontend/Services/AI/ConversationStore.cs`, which keys sessions by owner and conversation and uses a turn lock to prevent overlapping runs from mutating the same session.

Consider why the connection ID is not used as the conversation identity: it can change when a browser reconnects. Also note the boundary of this sample: `ConversationStore` is in process memory, so a production multi-instance deployment would need shared, user-scoped storage and a retention policy.

## 6. See what the tests protect

Browse `exercises/module5/completed/unittests/FrontendAgentContractTests.cs` and `exercises/module5/completed/unittests/CatalogToolContractTests.cs`. The frontend test uses a recording chat client and test SignalR clients to check that a reconnecting owner retains their conversation, another owner does not see that history, and streamed events arrive in order. The catalog tests cover tool contracts without requiring a live model.

These are tests of the reference implementation. The tour does not require copying tests or changing the solution.

## 7. Run the application and observe

If you have the workshop model credentials, start the completed application from the repository root:

```pwsh
dotnet run --project ./exercises/module5/completed/AppHost/AppHost.csproj
```

In the Aspire dashboard, wait for the services to start and open the **Web UI** endpoint. Select **Chat** and try:

```text
Which artists are in the catalog?
```

```text
Are there any concerts in Chicago?
```

Then ask a follow-up that depends on the previous answer. Observe the streaming response in the browser, and open the **devui** resource to inspect the registered `GloboTicketAssistant`. Catalog dates and seeded data can change, so use events and locations shown by the running application rather than assuming fixed values.

## Finish the tour

Trace the full request once more: Aspire supplies configuration and service endpoints; the frontend discovers catalog MCP tools and gives them to one Agent Framework agent; SignalR sends that agent's streamed updates to the browser; and the in-memory conversation store preserves history while separating owners. Stop the AppHost when you are finished.
