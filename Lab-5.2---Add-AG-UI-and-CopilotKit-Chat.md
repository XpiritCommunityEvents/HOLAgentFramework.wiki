# Lab 5.2 - Guided tour: AG-UI and CopilotKit Chat

This optional tour follows the second frontend path in the completed GloboTicket reference: the Responses API-backed Agent Framework assistant exposed through the AG-UI protocol and rendered with CopilotKit. Follow the same progression as the original lab, from the server endpoint to the browser UI and then a side-by-side comparison with SignalR.

This is a **read-only tour**; do not add packages or edit the solution. It builds on the application and assistant from [Lab 5.1](Lab-5.1---Integrating-Agent-Framework-into-an-existing-application). Open `exercises/module5/completed/GloboTicket.slnx`; paths below are relative to the repository root.

> [!NOTE]
> The Agent Framework AG-UI hosting package in the reference uses a prerelease version. The actual version is managed centrally in `Directory.Packages.props`; check the repository's pinned version rather than using a version number from an older copy of these instructions.

## 1. Trace the server endpoint

In `exercises/module5/completed/frontend/frontend.csproj`, find the `Microsoft.Agents.AI.Hosting.AGUI.AspNetCore` package reference. Its version is managed in `Directory.Packages.props` at the repository root.

Open `exercises/module5/completed/frontend/Program.cs`. Find `AddAGUIServer()` beside `AddSignalR()`, then follow the endpoint mapping:

```csharp
app.MapAGUIServer("/ag-ui", app.Services.GetRequiredService<AIAgent>());
```

The endpoint resolves the same singleton `AIAgent` used by SignalR. The two transports therefore share the assistant configuration, model, and catalog tools. The agent itself is created directly from the OpenAI Responses client; AG-UI adapts its runs to protocol events streamed over Server-Sent Events (SSE). No second agent is constructed for the AG-UI path.

## 2. Find the two chat experiences

Open `exercises/module5/completed/frontend/Views/Chat/Index.cshtml`. The page contains separate workspaces for the hand-built SignalR chat and the AG-UI + CopilotKit chat, with a selector to switch between them. The SignalR UI owns its message rendering and hub-event handling; the AG-UI workspace provides a mount point for CopilotKit.

Then inspect `exercises/module5/completed/frontend/ClientApp/comparison.js`. It remembers the selected experience for the browser session and loads the AG-UI stylesheet and bundle only when that experience is selected. This keeps the larger CopilotKit bundle off the SignalR path until needed.

## 3. Follow the browser client

In `exercises/module5/completed/frontend/ClientApp/agui-chat.jsx`, find the pieces that connect the prebuilt UI to the server:

- `HttpAgent` targets `/ag-ui` and uses the `GloboTicketAssistant` agent ID;
- `CopilotKit` registers that agent for this development-only client and enables its inspector; and
- `CopilotChat` supplies the chat UI, including its input, welcome text, and disclaimer.

The AG-UI client is intentionally headless: it defines how the browser communicates with the agent, while CopilotKit provides the message interface, run controls, tool activity, and inspector. The package versions and the `build:ag-ui` script are in `exercises/module5/completed/package.json`; generated browser assets are under `exercises/module5/completed/frontend/wwwroot/js/`.

## 4. Compare conversation identity and safety boundaries

The AG-UI client stores a `threadId` in `sessionStorage` and reuses it for later runs in the same browser session. Compare this with the SignalR conversation ID in `exercises/module5/completed/frontend/ClientApp/signalr-chat.js` and the owner-aware key in `exercises/module5/completed/frontend/Services/AI/ConversationStore.cs`.

These identifiers are not interchangeable. The AG-UI `threadId` is supplied by the browser and is not an authorization mechanism; the AG-UI route does not use SignalR's `ConversationStore` to enforce its owner-scoped session behavior. The reference enables `agents__unsafe_dev_only` for this local workshop UI, not as a production security model.

## 5. Observe both paths

If the AppHost is already running from Lab 5.1, open the **Chat** page. Otherwise, with model credentials configured, start it from the repository root:

```pwsh
dotnet run --project ./exercises/module5/completed/AppHost/AppHost.csproj
```

Try the same catalog question in each experience. As you switch between them, observe:

1. SignalR connects to `/chatHub` and renders application-specific hub events.
2. AG-UI sends runs to `/ag-ui` and streams protocol events over SSE.
3. Both paths reach the same assistant and catalog tools, but their browser UI and conversation identifiers are separate.
4. CopilotKit displays message and tool activity; use its inspector to examine an AG-UI exchange.
5. Refreshing within the browser session preserves the AG-UI thread ID.

The catalog data is recreated when the Development catalog starts, so use events present in the running app rather than hard-coded dates or assumptions about persisted sample data.

## Finish the tour

The key comparison is the boundary between the agent and its presentation: one Agent Framework agent can serve both a custom SignalR experience and a protocol-native AG-UI client. The transport does not make the browser-provided thread identifier a security boundary; production deployments need authenticated endpoint access and server-side user-scoped conversation handling.

References:

- [AG-UI .NET SDK abstractions](https://docs.ag-ui.com/sdk/dotnet/abstractions/overview)
- [AG-UI JavaScript `HttpAgent`](https://docs.ag-ui.com/sdk/js/client/http-agent)
- [AG-UI client guidance](https://docs.ag-ui.com/quickstart/clients)
- [Microsoft Agent Framework AG-UI integration](https://learn.microsoft.com/agent-framework/integrations/by-component/ui/ag-ui/)
- [Microsoft Agent Framework AG-UI getting started](https://learn.microsoft.com/agent-framework/integrations/by-component/ui/ag-ui/getting-started)
- [CopilotKit v2 `CopilotChat`](https://docs.copilotkit.ai/reference/v2/components/CopilotChat)
- [CopilotKit self-managed agents](https://docs.copilotkit.ai/claude-sdk-python/backend/self-managed-agents)
