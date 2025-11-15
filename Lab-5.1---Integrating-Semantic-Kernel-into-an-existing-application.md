# Lab 5.1 - Integrating Semantic Kernel into an existing application

In this lab, we will integrate Semantic Kernel into a less-than-trivial application: GloboTicket. This is to give you a better sense of how everything comes together in real life scenario.

For these exercises, we assume that you went through the exercises in modules 1 through 4, where you implemented individual building blocks like setting up Semantic Kernel, adding tools and plugins, implementing RAG and building agents. We are going to reuse that knowledge in this lab.

> 💡 If you want to skip the manual work in this lab and just look at a sample implementation, see the final solution in `exercises/module5/final`. It has a fully implemented `ChatAssistantAgent` and uses [`Wolverine`](https://wolverinefx.net/) for asynchronous handling in the background using messaging.

## Prerequisites

We have a fully functioning GloboTicket application in this repository for you to work with. The solution is located in the `src/GloboTicket` folder. You can open the solution with the Solution Explorer in VSCode. It contains 3 projects:

- `frontend` - An ASP.NET MVC application containing the UI
- `catalog` - An ASP.NET WebApi application that serves the available shows, et cetera
- `ordering` - An ASP.NET WebApi application that handles ticket orders and (fake) payments

A short description and sequence diagram of the application can be found in the [GloboTicket DataFlow Diagram document](https://github.com/XpiritCommunityEvents/HOLSemanticKernel/blob/main/src/GloboTicket/GloboTicket-DataFlow-Diagram.md).

The GloboTicket app accesses a SQL Server database via Entity Framework Core. If you are working with this repository from a Dev Container or on GitHub Codespaces, it will automaticall start a SQL Server Docker container with an empty GloboTicket database. You can also start it yourself by running:

```pwsh
docker run -d -p 1433:1433 marcelv/globoticket-default-db
```

Upon startup of the `catalog` service, the database will be populated with sample data automatically. The `catalog` service also has an MCP endpoint for finding events in the catalog. You can inspect how this is set up in the `catalog`'s `Program.cs` and `MCP/CatalogTool.cs`. It uses the same `ModelContextProtocol` package you used in [Lab 2.3](../module2/HOL2-3.md), which can also be used to implement and expose an MCP server in ASP.NET Core.

We will use Semantic Kernel in the `frontend` app so that we can have a chat interface with the user. For your convenience, so you can focus on Semantic Kernel integration, we have some building blocks available for you:

- `Services/AI/ChatHub.cs`: a `SignalR` hub used for implementing bi-directional chat between the UI and the LLM
- `wwwroot/js/chat.js`: client side JavaScript client for the `ChatHub` SignalR hub
- `Views/Chat/Index.cshtml`: UI for the Chat Assistant
- `Services/AI/AgentThreadRepository.cs`: this static class stores `AgentThread` objects in a simple `ConcurrentDictionary`. It allows you to keep track of `AgentThreads` for multiple users. The `ConcurrentDictionary` is indexed by a `sessionId`. We recommend using the SignalR connection ID for the key to store and retrieve a user's `AgentThread` with associated chat history
- Configuration: the `frontend/appsettings.json` has an `OpenAI` section that already has the `Endpoint` and `Model` pre-filled. You will need to add the `OpenAI:ApiKey` setting as a .NET User Secret to this project yourself.

  > ⚠️ Make sure not to commit any secrets to your Git repo!

Also, the necessary NuGet packages are already added to the `frontend.csproj` file:

- `Microsoft.SemanticKernel`
- `Microsoft.SemanticKernel.Agents.Core`
- `Microsoft.SemanticKernel.Plugins.Core` for `TimePlugin`
- `ModelContextProtocol`

Now it's up to you to bring all the pieces together, so in the remainder of this lab, we'll be less specific about the code snippets you have to add.

## Implement an LLM chat loop in the `frontend` app

### Steps

#### Add the KernelBuilder as a DI service

- Open the `globoticket.sln` solution in the `/src/GloboTicket` folder.
- First, make the `KernelBuilder` object available for use in the `frontend` app by adding it to the ASP.NET dependency injection container. You can add the `KernelBuilder` with a `Scoped` lifecycle, which creates a new instance for every user request. The `Kernel` is a lightweight resource, so `Scoped` is a well suited lifetime, ensuring user isolation.

  💡 Hint: use this overload to add the `KernelBuilder`:

  ```csharp
  builder.Services.AddScoped(serviceProvider => {
    // initialize your KernelBuilder, use builder.Configuration to read the `OpenAI` settings
  });
  ```

#### Build a `ChatCompletionAgent` that will handle the request

- Implement a new class called `ChatAssistant`, give it a method with the following signature `public static ChatCompletionAgent CreateChatAssistantAgent(Kernel kernel)`.
- Implement the `CreateChatAssistantAgent` method to do the following:
  - Initialize a `ChatCompletionAgent` with the following instructions:

  ```csharp
  var instructions = """
    You are a digital assistant for GloboTicket, a concert ticketing company.
    You help customers with their ticket purchasing. Tone: warm and friendly, 
    but to the point. Do not make things up when you don't know the answer. Just
    tell the user that you don't know the answer based on your knowledge.
    
    You can help customer find tickets for concerts, provide information about concert dates, venues, and artists,

    Also, you can help customers with transportation options from their hotel to the concert location. Booking hotels is also possible using the available tools.

    Before you book anything, always ask for confirmation.
  """;
  ```

  - Also make sure that the agent has `KernelArguments` with `FunctionChoiceBehavior.Auto()` so we can let it invoke functions
  - Return the agent

#### Wire up the `ChatAssistantAgent` in the `ChatHub`

- Open the `ChatHub` class
- Add a constructor dependency of type `IKernelBuilder`:

  ```csharp
  public class ChatHub(IKernelBuilder kernelBuilder)
  ```

  This dependency will be injected via the ASP.NET Core dependency injection framework.
- Inspect the `SendMessage` method. It already sends 2 messages to the client: `NewResponse` and `ResponseDone`, to mark the start and end of a new LLM response.
- Between these two calls, call the `ChatAssistant.CreateChatAssistantAgent` method to obtain an instance of your agent. Use the `kernelBuilder` dependency to build a `Kernel` instance you can give to `CreateChatAssistantAgent`.
- Also call `AgentThreadRepository.GetOrCreateThread()` to get a thread associated with the current user session.

  💡 You can use `Context.ConnectionId` in the `ChatHub` for the `sessionId` parameter. The `ConnectionId` uniquely identifies the connected client.

- Use `InvokeStreamingAsync` on the agent to get a streaming response and process it in a similar way as in previous labs. Pass the agent's message parts to the connected SignalR client:

  ```csharp
  var stream = agent.InvokeStreamingAsync(
      [new ChatMessageContent(AuthorRole.User, request.Message)],
      thread, cancellationToken: cancellationToken);

  await foreach (var chunk in stream.WithCancellation(cancellationToken))
  {
      if (chunk.Message.Content != null)
      {
          await hubContext.Clients
              .Client(request.SessionId)
              .SendAsync("ReceiveMessagePart", chunk.Message.Content, cancellationToken);
      }
  }
  ```

Run the application, you should now be able to go to the Chat page (button in top right corner) and interact with the LLM.

## Add the catalog MCP server

### Steps

- Using the `ModelContextProtocol`, add a reference from the `frontend` to the `catalog` service's MCP endpoint. The details are:

   ```csharp
   var mcpClient = await McpClient.CreateAsync(new HttpClientTransport(
      new HttpClientTransportOptions
      {
          Name = "EventCatalog",
          Endpoint = new Uri($"{configuration["ApiConfigs:EventCatalog:Uri"]}/mcp/")
      }));
   var tools = await mcpClient.ListToolsAsync();
   ```

  > 💡 Remember that you can add the `tools` as functions to the `KernelBuilder` during the Depenency Injection setup you added in the previous steps.

- Also add the `TimePlugin` from `Microsoft.SemanticKernel.Plugins.Core` to the kernel so it knows the current date and time.

- See if you can get some information about upcoming concerts in january 2026, or ask for one of the artists in the catalog, e.g. "Elton John".

## Add more services

Today you also learned about using agents and RAG. See if you can also build that into the `frontend` app. For example, use the RAG indexed policy documents so you can ask questions about certain venues.