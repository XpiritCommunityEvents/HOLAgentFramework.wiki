# Lab 2.1 - Turning Prompts into Conversations

In this lab, you will replace a one-shot model call with an Agent Framework agent. You will create a session so the agent can remember earlier turns, stream its responses, and provide additional context through an `AIContextProvider`.

The starter project is `exercises/module2/start`. It already contains the application setup and several support files used by later steps, including `AgentResponseHelper.cs`, `TicketSummary.cs`, `UserSessionContext.cs`, `AnonymousUserFilter.cs`, `PdfSkillSupport.cs`, and the `skills` folder. Do not recreate those supplied files. Add your work to `Program.cs` and create only the new `MyContextProvider.cs` file shown below; use `exercises/module2/completed/exercise-01` to compare the finished result.

## Create an agent

Replace the `// implement the lab exercise here` comment in `Program.cs` with the following agent definition:

```csharp
AIAgent agent = chatClient
    .AsAIAgent(new ChatClientAgentOptions
    {
        Name = "GloboTicketAssistant",
        ChatOptions = new ChatOptions
        {
            Instructions = """
                You are a digital assistant for GloboTicket, a concert ticketing company. You help customers with their ticket purchasing.
                Tone: warm and friendly, but to the point. Do not make things up when you don't know the answer. Just tell the user that
                you don't know the answer based on your knowledge.
                Load an available skill when its description matches the user's request.
                """
        }
    });
```

Create a session and add a simple console loop:

```csharp
AgentSession session = await agent.CreateSessionAsync();

while (true)
{
    Console.Write("\n> ");
    string? prompt = Console.ReadLine();

    if (string.IsNullOrWhiteSpace(prompt))
    {
        continue;
    }

    var response = await agent.RunAsync(prompt, session);
    Console.WriteLine(response.Text);
}
```

Ask:

```text
My name is <your name>
Tell me my name
```

The same `AgentSession` is passed to both calls, so the agent can use the earlier turn.

## Add run options

Before the loop, create run-specific options:

```csharp
var runOptions = new ChatClientAgentRunOptions(new ChatOptions
{
    TopP = 0.5f,
    TopK = 40,
    Temperature = 0f,
    FrequencyPenalty = 0.5f,
    MaxOutputTokens = 500
});
```

Pass `runOptions` to the call:

```csharp
var response = await agent.RunAsync(prompt, session, runOptions);
```

These settings affect a run without changing the agent definition.

## Stream the response

Replace the non-streaming call with this loop:

```csharp
await foreach (AgentResponseUpdate update in agent.RunStreamingAsync(prompt, session))
{
    AgentResponseHelper.HandleResponseUpdate(update);
}

Console.WriteLine();
```

Keep reusing the same `session` for every prompt.

## Provide application context

Create a new file named `MyContextProvider.cs` with this content:

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace AgentFramework101;

internal sealed class MyContextProvider : AIContextProvider
{
    protected override ValueTask<AIContext> ProvideAIContextAsync(
        InvokingContext context,
        CancellationToken cancellationToken = default)
    {
        var aiContext = new AIContext
        {
            Instructions = "Always answer like you are a pirate. Arrr.",
            Messages =
            [
                new ChatMessage(ChatRole.User, "My favorite genre is rock music.")
            ]
        };

        return ValueTask.FromResult(aiContext);
    }
}
```

Register it by adding `AIContextProviders` to `ChatClientAgentOptions`:

```csharp
AIContextProviders = [new MyContextProvider()],
```

Try asking for a music recommendation and observe the extra application-provided context.

The starter project also contains the `music-recommender` Agent Skill. Add an `AgentSkillsProvider` next to the context provider:

```csharp
var skillsPath = Path.Combine(AppContext.BaseDirectory, "skills");
using var skillsProvider = new AgentSkillsProvider(skillsPath);
```

Then register both providers:

```csharp
AIContextProviders =
[
    new MyContextProvider(),
    skillsProvider
],
```

Ask for music recommendations and verify that the skill is loaded when its description matches the request.

## Optional: request a typed response

The starter project already includes `TicketSummary.cs`. Temporarily replace the streaming loop with:

```csharp
var structuredResponse = await agent.RunAsync<TicketSummary>(prompt, session);
Console.WriteLine($"Ticket number: {structuredResponse.Result.TicketNumber}");
Console.WriteLine($"Artist: {structuredResponse.Result.Artist}");
Console.WriteLine($"Title: {structuredResponse.Result.Title}");
Console.WriteLine($"Venue: {structuredResponse.Result.Venue}");
Console.WriteLine($"Description: {structuredResponse.Result.Description}");
Console.WriteLine($"Date: {structuredResponse.Result.Date}");
```

Restore the streaming loop afterward so the completed exercise remains conversational.

This concludes lab 2.1.
