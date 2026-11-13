# Lab 5.2 - Guided tour: AG-UI and CopilotKit Chat

Follow the completed GloboTicket chat from its AG-UI endpoint to CopilotKit's browser UI, then inspect how the UI handles an approved simulated ticket order. This is the only chat experience in the current Module 5 frontend.

This tour is a follow-up of [Lab 5.1](Lab-5.1---Integrating-Agent-Framework-into-an-existing-application). Open `exercises/module5/completed/GloboTicket.slnx` using the solution explorer to get started; paths below are relative to the repository root.

> [!NOTE]
> The Agent Framework AG-UI hosting package uses a prerelease version. Its version is managed centrally in `Directory.Packages.props`.

## 1. Trace the server endpoint

In `exercises/module5/completed/frontend/frontend.csproj`, find the `Microsoft.Agents.AI.Hosting.AGUI.AspNetCore` package reference. Then open `exercises/module5/completed/frontend/Program.cs` and find `AddAGUIServer()` and:

```csharp
app.MapAGUIServer("/ag-ui", AgUiAgent.WithSessionBoundApprovals(
    app.Services.GetRequiredService<AIAgent>()));
```

The endpoint uses the same singleton `AIAgent` configured with tools from both MCP services. The Responses API client is the agent's model transport; AG-UI carries browser runs and streams protocol events. The frontend also maps the Responses and Conversations endpoints used by DevUI.

Before the agent is registered, `submit_order` is wrapped in `ApprovalRequiredAIFunction`. The AG-UI approval card handles that pending tool call with an explicit decision. `exercises/module5/completed/frontend/Services/AI/AgUiAgent.cs` adapts approval messages from the pinned AG-UI stack: CopilotKit's synthetic approval-result message is not a receipt and must not cause the framework to skip the real tool execution.

## 2. Find the chat page and browser client

Open `exercises/module5/completed/frontend/Views/Chat/Index.cshtml`. It contains the AG-UI user interface for the chat assistant.

Inspect `exercises/module5/completed/frontend/ClientApp/agui-chat.jsx`:

- `HttpAgent` targets `/ag-ui` and uses the `GloboTicketAssistant` agent ID.
- The client keeps a `threadId` in `sessionStorage` for later runs in the same browser session.
- `CopilotKit` registers the agent and enables its development inspector.
- `CopilotChat` renders the chat UI, while `useInterrupt` supplies the custom order-approval card.

The source bundle and package scripts are in `exercises/module5/completed/package.json`; the generated browser assets are under `exercises/module5/completed/frontend/wwwroot/js/`.

## 3. Follow the order approval card

When the agent proposes to call `submit_order`, the custom card parses the proposed tool arguments and fetches the authoritative quote from `GET /checkout/quote/{id}`. The card displays event lines, subtotal, discount, administration fee, total, customer details and expiry. It disables approval if the quote has expired, is invalid, or is not a supported ordering action. The user can approve or reject; the approval response is bound to the pending tool call and is not itself an order receipt.

After approval, the ordering service performs the actual submission. The agent can then show the persisted reference and retrieve its receipt with `get_order`. The full pricing, expiry, retry and no-payment contract is described in the [Module 5 README](https://github.com/XpiritCommunityEvents/HOLAgentFramework/blob/main/exercises/module5/README.md).

## 4. Understand the session and trust boundaries

The browser-generated `threadId` identifies the AG-UI conversation; it is not an authorization mechanism. The frontend uses an in-memory hosted session store without user isolation, and pending approvals are also held in memory. A frontend restart therefore requires a new conversation and approval. Persisted quotes and orders live separately in the ordering database.

This solution is a demo, so don't use this as a production security model. The client-side agent registration uses a development-only CopilotKit option; it does not authenticate users or make browser-provided IDs trustworthy. Do not expose the app to untrusted users, and use fictitious customer details only because this information is sent to the LLM.

## 5. Observe the end-to-end flow

With model credentials configured, start the AppHost using the commands in the [Module 5 README](https://github.com/XpiritCommunityEvents/HOLAgentFramework/blob/main/exercises/module5/README.md). Open the frontend's Chat Support page and ask:

> Find two tickets for an artist in a city within my budget, show me the total, then place the simulated order after I approve.

Choose an artist and city from the running catalog, provide a USD budget and fictitious customer details, and review the quote. Reject it first; no order should be submitted. Ask to try again, review the new quote, then approve. Observe the order reference and simulated status. CopilotKit's inspector can show the AG-UI exchange and tool activity. The catalog reseeds on Development startup, so do not assume fixed events or dates. You can even mention a discount code like `SAVE10` or `SAVE25` to see the effect on the quote.

For automated coverage, see `exercises/module5/completed/unittests/AgUiOrderingApprovalTests.cs`, which exercises the AG-UI approval flow, and `frontend/tests/agui-ordering.spec.cjs`, which checks the browser approval card with intercepted responses.

## Finish the tour

The key boundary is between the agent and its presentation: AG-UI streams the agent run, CopilotKit renders tool activity, and the custom card gives the user an authoritative quote before allowing the pending order tool to continue. Approval is not payment, a receipt or a production authorization mechanism.

References:

- [AG-UI .NET SDK abstractions](https://docs.ag-ui.com/sdk/dotnet/abstractions/overview)
- [AG-UI JavaScript `HttpAgent`](https://docs.ag-ui.com/sdk/js/client/http-agent)
- [Microsoft Agent Framework AG-UI integration](https://learn.microsoft.com/agent-framework/integrations/by-component/ui/ag-ui/)
- [CopilotKit v2 `CopilotChat`](https://docs.copilotkit.ai/reference/v2/components/CopilotChat)
