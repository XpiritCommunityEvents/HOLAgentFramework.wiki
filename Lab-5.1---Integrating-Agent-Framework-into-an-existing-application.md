# Lab 5.1 - Guided tour: Integrating Agent Framework into an existing application

Take a guided tour through the completed Agent Framework integration in GloboTicket, a concert-ticketing application. Trace the application from its Aspire model through two MCP services to the frontend agent, then follow a simulated ticket order from discovery to an approved receipt.

This is a **read-only tour** of the reference implementation, so there is only a `completed` folder for Module 5. Open `exercises/module5/completed/GloboTicket.slnx`; all paths below are relative to the repository root.

## Prerequisites

To follow along in the code, you need:

- the workshop repository open in your development environment;
- the .NET 10 SDK and Docker-compatible container runtime; and
- an Azure OpenAI-compatible endpoint and API key if you want to run the application.

You can complete the tour by reading the files without starting the application. For run commands, secret configuration and the full order walkthrough, see the [Module 5 README](https://github.com/XpiritCommunityEvents/HOLAgentFramework/blob/main/exercises/module5/README.md).

## 1. Orient yourself in the application

Start with `exercises/module5/completed/AppHost/AppHost.cs` which implements the [Aspire](https://aspire.dev) orchestration. Identify the SQL Server, `EventCatalogDb` and `OrderingDb`, and the separate `catalog`, `ordering` and `frontend` projects. Aspire supplies the service endpoints and database connections; the AppHost also configures the model, registers the developer frontend with DevUI, and starts MCP Inspector during local run mode.

The catalog initializes its database in Development. In `exercises/module5/completed/catalog/Program.cs`, note the `EnsureDeletedAsync` followed by `EnsureCreatedAsync`: starting the sample in Development recreates the catalog database. The ordering service creates its own database but retains persisted quotes and orders across ordinary stops.

## 2. Explore the MCP services

The catalog exposes its event-discovery tools at `/mcp`. Inspect `exercises/module5/completed/catalog/Program.cs`, `exercises/module5/completed/catalog/MCP/CatalogTool.cs` and `exercises/module5/completed/catalog/MCP/CatalogContext.cs`. In addition to discovery tools, the catalog provides the `catalog://events/{eventId}` resource and the `discover_concerts` prompt with artist argument completion.

The ordering service is a separate MCP server. In `exercises/module5/completed/ordering/Program.cs`, find its stateful HTTP transport and `/mcp` endpoint. Then inspect `exercises/module5/completed/ordering/MCP/OrderingContext.cs` and `OrderingTools.cs`. The service offers `quote_tickets`, `submit_order` and `get_order`, along with an order receipt resource, policy resource and `guided_checkout` prompt. It can optionally collect fictitious customer details using MCP form elicitation; that only collects data and does not approve or submit an order.

Ordering obtains current prices from the catalog independently. Both MCP tools and the regular HTTP checkout use the same ordering service, which calculates quotes and persists immutable quotes and receipts. See `exercises/module5/completed/ordering/Services/OrderingService.cs` for the pricing and retry behavior.

## 3. Trace MCP discovery into the agent

In `exercises/module5/completed/frontend/Program.cs`, follow the two `McpClient` instances as they connect to the Aspire-provided catalog and ordering URLs and discover their tools. The frontend excludes the optional customer-elicitation tool. It wraps `submit_order` in `ApprovalRequiredAIFunction`, so the client must authorize the proposed order before the tool executes.

The same file creates the OpenAI Responses client and registers one `AIAgent` using `ChatAssistant.Create`. The AppHost supplies the full `/openai/v1/` endpoint, model and secret API key. In `exercises/module5/completed/frontend/Services/AI/ChatAssistant.cs`, read the agent's instructions: it must use current catalog information, quote before offering an order, use fictitious customer details, and never claim that a simulated order reserves or issues tickets.

The frontend exposes AG-UI at `/ag-ui` and the Responses/Conversations endpoints used by DevUI. Follow the AG-UI chat and approval card in [Lab 5.2](Lab-5.2---Add-AG-UI-and-CopilotKit-Chat).

## 4. Trace a simulated order

The order workflow has distinct steps:

1. The agent searches the catalog and selects event IDs; it asks rather than guessing if required choices are missing.
2. `quote_tickets` fetches current catalog prices and returns an authoritative quote with its line items, discounts, fees, total and expiry. It does not submit an order or reserve seats.
3. The client presents the exact quote and fictitious customer details for approval. Rejecting does not submit anything.
4. On approval, `submit_order` persists a simulated order. `get_order` retrieves its receipt.

A quote is immutable and short-lived. An unused expired quote requires a new quote and approval. A retry with the same quote and normalized customer details returns the original receipt; changed details conflict. No real payment, email delivery, inventory reservation or ticket issuance occurs in this demo application.

The regular basket and checkout also use the ordering service's quote and submission APIs. See `exercises/module5/completed/frontend/Services/Ordering/HttpOrderSubmissionService.cs` and `exercises/module5/completed/frontend/Controllers/CheckoutController.cs`.

## 5. Explore the contracts and try the app

Browse `exercises/module5/completed/unittests/OrderingMcpContractTests.cs`, `OrderingContractTests.cs` and `AgUiOrderingApprovalTests.cs`. They cover the MCP quote/submit/retry contract and approval behavior without requiring a live model.

With model credentials configured, run the AppHost using the commands in the [Module 5 README](https://github.com/XpiritCommunityEvents/HOLAgentFramework/blob/main/exercises/module5/README.md). In Chat Support, ask to find tickets for an artist in a city within a budget and place the simulated order after approval. Use a catalog result, review the displayed quote, reject once, then request and approve a new quote. You can also use the AppHost's MCP Inspector links to explore the catalog and ordering servers directly.

## Finish the tour

The full path is: Aspire supplies service configuration; the frontend discovers tools from the catalog and ordering MCP servers; one Agent Framework agent uses those tools; and an explicit client approval gates simulated order submission. The sample app does not implement any authentication.
