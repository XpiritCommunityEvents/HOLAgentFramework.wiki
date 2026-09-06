# Lab 2.1 - Turning Prompts into Conversations

In this lab, we will introduce Agent Framework into your application and turn the single request from module 1 into a conversation.

> 💡 For your convenience, a complete solution for module 2 is available in `exercises/module2/completed`. We recommend that you go through the steps yourself for maximum learning effect.

## Add Agent Framework to your application

**Goal:** replace the low-level chat-completions client from module 1 with an Agent Framework agent.

> 👉🏻 Continue working in `src/HolAgentFramework` and run all commands in that folder.

### Steps

1. Remove the packages used by the module 1 client and add the packages used by Agent Framework:

    ```pwsh
    dotnet remove package Azure.AI.Inference
    dotnet remove package Azure.Identity
    dotnet add package Microsoft.Extensions.Configuration.UserSecrets
    dotnet add package Microsoft.Extensions.Configuration.EnvironmentVariables
    dotnet add package Microsoft.Agents.AI
    dotnet add package Microsoft.Agents.AI.OpenAI
    ```

2. In `HolAgentFramework.csproj`, replace the existing content item group with the following. The application still needs `appsettings.json` at runtime, but the image from the old multimodal sample no longer needs to be copied:

    ```xml
    <ItemGroup>
      <None Update="appsettings.json">
        <CopyToOutputDirectory>Always</CopyToOutputDirectory>
      </None>
    </ItemGroup>
    ```

3. Update `appsettings.json`. Notice that the setting is named `Endpoint`, with a lowercase `p`, and that the API key is not stored in this file:

    ```json
    {
      "OpenAI": {
        "Model": "gpt-4o",
        "Endpoint": "https://[[foundryname]].openai.azure.com/openai/v1"
      }
    }
    ```

    Keep using the `OpenAI:ApiKey` user secret that you created in module 1.

4. Replace the contents of `Program.cs` with the following initialization code:

    ```csharp
    using Microsoft.Agents.AI;
    using Microsoft.Extensions.AI;
    using Microsoft.Extensions.Configuration;
    using OpenAI;
    using System.ClientModel;

    var configuration = new ConfigurationBuilder()
        .AddJsonFile(Path.Combine(AppContext.BaseDirectory, "appsettings.json"))
        .AddUserSecrets<Program>()
        .AddEnvironmentVariables()
        .Build();

    var model = configuration["OpenAI:Model"]
        ?? throw new InvalidOperationException("Set OpenAI:Model in appsettings.json or your environment.");
    var endpoint = configuration["OpenAI:Endpoint"]
        ?? throw new InvalidOperationException("Set OpenAI:Endpoint in appsettings.json or your environment.");
    var apiKey = configuration["OpenAI:ApiKey"]
        ?? throw new InvalidOperationException("Set OpenAI:ApiKey in user secrets or your environment.");

    var openAIClient = new OpenAIClient(
        new ApiKeyCredential(apiKey),
        new OpenAIClientOptions { Endpoint = new Uri(endpoint) });

    using IChatClient chatClient = openAIClient.GetChatClient(model).AsIChatClient();
    ```

    `OpenAIClient` connects to the OpenAI-compatible endpoint. `AsIChatClient()` exposes it through the common `Microsoft.Extensions.AI` abstraction that Agent Framework uses.

## Build a simple agent

**Goal:** create an agent with instructions and invoke it from a console loop.

### Steps

1. Add the following code after the client initialization:

    ```csharp
    AIAgent agent = chatClient.AsAIAgent(new ChatClientAgentOptions
    {
        Name = "GloboTicketAssistant",
        ChatOptions = new ChatOptions
        {
            Instructions = """
                You are a digital assistant for GloboTicket, a concert ticketing company. You help customers with their ticket purchasing.
                Tone: warm and friendly, but to the point. Do not make things up when you don't know the answer. Just tell the user that
                you don't know the answer based on your knowledge.
                """
        }
    });
    ```

    The instructions give the agent its role, tone, and boundaries. We will add tools and more context in the next lab.

2. Add a simple chat loop:

    ```csharp
    Console.WriteLine("GloboTicket assistant.");

    while (true)
    {
        Console.Write("\n> ");
        string? prompt = Console.ReadLine();

        if (string.IsNullOrWhiteSpace(prompt))
        {
            continue;
        }

        AgentResponse response = await agent.RunAsync(prompt);
        Console.WriteLine(response.Text);
    }
    ```

3. Run the application:

    ```pwsh
    dotnet run
    ```

    Try this prompt sequence:

    ```txt
    My name is <your name>
    Tell me my name
    ```

    The second response will usually reveal that every call is still independent. The agent needs a session to carry the conversation forward.

## Keep the conversation in a session

**Goal:** reuse one `AgentSession` so that each turn includes the conversation so far.

### Steps

1. Create a session after constructing the agent and before starting the chat loop:

    ```csharp
    AgentSession session = await agent.CreateSessionAsync();
    ```

2. Pass that session to every call in the loop:

    ```csharp
    AgentResponse response = await agent.RunAsync(prompt, session);
    Console.WriteLine(response.Text);
    ```

    The session owns the conversation state. Reusing it allows later turns to refer to earlier ones without manually maintaining message history.

3. Run the application and repeat the prompt sequence. The assistant should now remember the name from the first turn.

4. Ask when your favorite artist is in town. The instructions tell the agent not to invent an answer when its current knowledge is insufficient. We will give it access to useful tools and context later.

## Set options for an individual run

**Goal:** control model behavior for a particular call without changing the agent's defaults.

Agent Framework accepts run-specific `ChatOptions`. For example, create the following before the loop:

```csharp
var runOptions = new ChatClientAgentRunOptions(new ChatOptions
{
    MaxOutputTokens = 500,
    Temperature = 0.5f,
    TopP = 1.0f,
    FrequencyPenalty = 0.0f,
    PresencePenalty = 0.0f
});
```

Pass the options to the call:

```csharp
AgentResponse response = await agent.RunAsync(prompt, session, runOptions);
```

Run the application and experiment with the values. When you are done, remove `runOptions` and return to `RunAsync(prompt, session)`. The rest of the workshop uses the model defaults, which is also how the completed solution is configured.

## Use streaming responses

**Goal:** stream updates as they arrive so that the application feels faster and more responsive.

Replace the non-streaming call in the loop with:

```csharp
await foreach (AgentResponseUpdate update in agent.RunStreamingAsync(prompt, session))
{
    Console.Write(update);
}

Console.WriteLine();
```

Run the application once more. The text should now appear incrementally, while the same session continues to preserve the conversation.

This concludes lab 2.1.
