# Lab 2.1 - Turning Prompts into Conversations

In this lab, you will replace a one-shot model call with an Agent Framework agent. You will create a session so the agent can remember earlier turns, stream its responses, and provide additional context through an `AIContextProvider`.

The starter project is `exercises/module2/start`. It already contains the application setup and several support files used by later steps, including `AgentResponseHelper.cs`, `TicketSummary.cs`, `UserSessionContext.cs`, `PdfSkillSupport.cs`, and the `skills` folder. Do not recreate those supplied files. Add your work to `Program.cs` and create only the new `MyContextProvider.cs` file shown below; use `exercises/module2/completed/exercise-01` to compare the finished result.

The exercise starter uses the OpenAI Responses API directly to create its `AIAgent`. Its configured endpoint is the full `/openai/v1/` base URL. Keep the `OPENAI001` warning suppression file-scoped in `Program.cs` as required by the pinned OpenAI SDK. The separate Module 2 `demo01` intentionally remains a Chat Completions example.

## Create an agent

**Goal:** Create an `AIAgent` from the OpenAI Responses client, so the framework — not you — takes care of message history, tool/skill loading, and consistent instructions across every call.

In `Program.cs`, configure the Responses client and replace the `// implement the lab exercise here` comment with the agent definition below. `model` and `endpoint` are read from the existing configuration, and `endpoint` includes `/openai/v1/`. Keep `#pragma warning disable OPENAI001` at the top of the file and restore it at the end.

```csharp
AIAgent agent = new OpenAI.OpenAIClient(
        new ApiKeyCredential(apiKey),
        new OpenAI.OpenAIClientOptions { Endpoint = new Uri(endpoint) })
    .GetResponsesClient()
    .AsAIAgent(
        options: new ChatClientAgentOptions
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
        },
        model: model);
```

- `GetResponsesClient()` selects the Responses API, then `AsAIAgent(...)` creates an `AIAgent` directly from that client with the configured deployment name.
- `Name` identifies the agent; it is useful for logging and for scenarios with multiple agents.
- `Instructions` is the agent's persona and set of ground rules. Unlike a one-off system message, it is attached to the agent itself, so it applies to every run without you having to repeat it.
- The last line of the instructions ("Load an available skill...") is what lets the agent pick up the skills already provided in the `skills` folder when a user's request matches one.

## Create a session and add a simple console loop:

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

- `agent.CreateSessionAsync()` creates an `AgentSession`, which is where the conversation's message history lives. Without it, every `RunAsync` call would be a brand-new, memory-less conversation, just like in Lab 1.1.
- The loop reads a prompt from the console, skips empty input, and calls `agent.RunAsync(prompt, session)` to get a response. Passing the same `session` object on every iteration is what turns a series of independent calls into a real conversation.

## Run the application

In your terminal window make sure you navigate to the directory containing your project before running the application. 

```csharp
dotnet run
```

or make sure you select the right csproj file and start the application. 
Ask:

```text
My name is <your name>
Tell me my name
```

The same `AgentSession` is passed to both calls, so the agent can use the earlier turn. Behind the scenes, the session appends both your message and the agent's reply to its history, and that full history is sent back to the model on the next call — this is how the agent "remembers" your name.

## Add run options

**Goal:** Tune how a specific run generates text — without touching the agent's persistent definition from the previous step.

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

- `Temperature` and `TopP`/`TopK` control randomness and diversity of the generated text; setting `Temperature = 0f` here makes responses more deterministic, which is useful while testing.
- `FrequencyPenalty` discourages the model from repeating the same words too often.
- `MaxOutputTokens` caps the length of the response, the same idea as `max_tokens` in Lab 1.2, just expressed through the strongly-typed `ChatOptions` object instead of a raw JSON field.

Pass `runOptions` to the call:

```csharp
var response = await agent.RunAsync(prompt, session, runOptions);
```

These settings affect a run without changing the agent definition. That separation matters: `Instructions` and `Name` describe *who* the agent is and stay fixed, while `runOptions` describe *how* a single call should behave and can be changed freely, or even omitted, per request. The Responses-backed `AIAgent` still supports the same session, run, and streaming operations.

## Stream the response

**Goal:** Show the agent's answer incrementally as it is generated, instead of waiting for the full response.

Replace the non-streaming call with this loop:

```csharp
await foreach (AgentResponseUpdate update in agent.RunStreamingAsync(prompt, session))
{
    AgentResponseHelper.HandleResponseUpdate(update);
}

Console.WriteLine();
```

- `RunStreamingAsync` returns an `IAsyncEnumerable<AgentResponseUpdate>` instead of a single awaited result. Each `update` is a small chunk of the response as it becomes available from the model.
- `AgentResponseHelper.HandleResponseUpdate(update)` (already provided in the starter project) writes each chunk to the console as it arrives, giving the familiar "typing" effect you see in chat UIs.
- Open `AgentResponseHelper.cs` and inspect the `HandleResponseUpdate` method. Notice that an update can contain different content types—not just text—and that the helper handles each supported type appropriately.
- The trailing `Console.WriteLine()` adds a newline after the streamed text finishes, before the loop prompts for the next input.


Run the application using the `dotnet run` command in your terminal, and see how the streaming affects the User Experience (UX) by displaying the agent's response incrementally.

Keep reusing the same `session` for every prompt.

## Provide application context

**Goal:** Let your application inject extra information into every run — such as data pulled from a database or the current user — without hard-coding it into the agent's `Instructions` or into every prompt.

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

- With this class you can add custom context to every interaction with the agent, ensuring that certain instructions or messages are always included without requiring the user to type them each time.In this case, the agent responds like a pirate.
- `AIContextProvider` is a hook the Agent Framework calls right before each run, giving your application code a chance to add its own instructions and messages on top of what the user typed.
- `ProvideAIContextAsync` returns an `AIContext` object. Here it adds an extra `Instructions` string (layered on top of the agent's own instructions) and an extra `ChatMessage`, as if the user had said it themselves.
- In a real application this is where you would look up things like the signed-in user's name, order history, or preferences (see `UserSessionContext.cs`) and feed them into the conversation dynamically, instead of writing them into a static prompt.

Register it by adding `AIContextProviders` to `ChatClientAgentOptions`:in the creation of the AI Agent.

```csharp
AIContextProviders = [new MyContextProvider()],
```

Run the application by using the `dotnet run` command in your terminal.

Ask 
```
Do you have any good Music recommendations?
```

Observe the extra application-provided context. Even though you never typed anything about rock music or pirates, the agent's answer reflects both — proof that the context provider's `Instructions` and `Messages` were merged into the run.

## Optional: request a typed response

**Goal:** Instead of parsing free-form text, ask the agent to return a strongly-typed C# object, which is much easier to bind to a UI or pass to other code.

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

- `RunAsync<TicketSummary>(...)` tells the Agent Framework to constrain the model's output to the shape of `TicketSummary` and deserialize it for you, instead of returning plain text.
- `structuredResponse.Result` is already a populated `TicketSummary` instance, so you can access its properties (`TicketNumber`, `Artist`, `Title`, and so on) directly, with compile-time safety instead of manually parsing a string.

Restore the streaming loop afterward so the completed exercise remains conversational.

This concludes lab 2.1.
