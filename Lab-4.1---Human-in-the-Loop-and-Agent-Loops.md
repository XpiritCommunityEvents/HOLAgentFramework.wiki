# Lab 4.1 - Human-in-the-Loop and Agent Loops

In this lab, you extend the transportation agent from a single-shot function-calling agent into an agent that can ask the user questions mid-conversation, and that keeps running in a loop until a booking is actually confirmed.

**Goal:** At the end of this lab, your agent asks the user for missing information through a proper tool call (instead of just replying with text), and an evaluator agent decides when the booking task is truly complete.

> 👉🏻 Start from `exercises/module4/start`. The finished reference solution is `exercises/module4/completed/exercise-01`.

---

## Step 1: Enable the experimental Agents API

**Goal:** Silence the compiler warning for the preview APIs you are about to use.

`LoopAgent` and `LoopEvaluator` are still experimental in `Microsoft.Agents.AI`. Add this at the top of `ChatWithAgent.cs`, and its matching `restore` at the bottom of the file:

```csharp
#pragma warning disable MAAI001 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
```

---

## Step 2: Give the agent a way to ask questions as a tool call

**Goal:** Replace "asking in plain text" with a real function the agent must call, so the conversation can pause for user input in a structured way.

Add two tool functions to `ChatWithAgent`:

```csharp
[Description("Asks the user for input based on the provided question.")]
public string AskForUserInput([Description("The question to ask the user")] string questionToASk)
{
    Console.WriteLine(questionToASk);
    return Console.ReadLine() ?? string.Empty;
}

[Description("Displays a message to the user. Use this to show your output to the end user")]
public void ShowMessage([Description("The message to display")] string message)
{
    Console.WriteLine(message);
}
```

- `AskForUserInput` prints the question and blocks on `Console.ReadLine()`, returning the answer as the function's result — the agent receives that answer back as a function result, not as free text it has to parse.
- `ShowMessage` gives the agent an explicit way to display output, instead of just ending its turn with plain text.

Both need `using System.ComponentModel;` for the `[Description]` attribute.

---

## Step 3: Update the agent's instructions

**Goal:** Tell the agent to use the new tool instead of asking questions in plain text, and define when it should stop.

Update the `instructions` string in `CreateTransportationAgent`:

```csharp
var instructions = """
    You are an expert in finding transportation options from a given hotel location to the concert location.
    You will try to get the best options available for an afordable price.
    Make sure the customer will be there at least 30 minutes before the concert starts at the venue.
    You always suggest 3 options with different price ranges.
    
    Never ask the user a question as plain text: nobody reads it. Whenever you need information from
    the user, call the AskForUserInput function and wait for its result. Booking functions request
    approval on their own, so call them directly instead of asking for permission in text first.

    ##Exit condition: 
    The agent should exit once a ride has been successfully booked or the user cancels the process.
    """;
```

The two new paragraphs matter: the first forces every question through `AskForUserInput` so the app can actually capture the answer; the second gives the agent (and, later, the evaluator) a clear definition of "done".

---

## Step 4: Register the new tools

**Goal:** Make `AskForUserInput` and `ShowMessage` callable by the agent, alongside the existing ride functions.

In `CreateTransportationAgent`, extend the `tools` list passed to `AsAIAgent`:

```csharp
.AsAIAgent( 
    tools: [
     AIFunctionFactory.Create(AskForUserInput),
     AIFunctionFactory.Create(ShowMessage),
     AIFunctionFactory.Create(RideInformationSystemService.GetAvailableRides),
     AIFunctionFactory.Create(RideInformationSystemService.BookARide)
    ],
    instructions: instructions,
    name: "TransportationAgent");
```

---

## Step 5: Create a `BookingEvaluator`

**Goal:** Build a judge that inspects the agent's latest response and decides whether the booking task is actually finished.

Add a new file `BookingEvaluator.cs` that derives from `LoopEvaluator`:

```csharp
public class BookingEvaluator : LoopEvaluator
{
    private readonly IChatClient _EvaluatorClient;
    private readonly string _instructions;

    public BookingEvaluator(IConfiguration config)
    {
        var model = config["OpenAI:Model"] ?? throw new InvalidOperationException("OpenAI:Model is not configured.");
        var endpoint = config["OpenAI:EndPoint"] ?? throw new InvalidOperationException("OpenAI:EndPoint is not configured.");
        var token = config["OpenAI:ApiKey"] ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");
        _instructions = DefaultInstructions;

        _EvaluatorClient = new OpenAI.Chat.ChatClient(
            model,
            new ApiKeyCredential(token),
            new OpenAI.OpenAIClientOptions { Endpoint = new Uri(new Uri(endpoint), "openai/v1/") })
            .AsIChatClient();
    }
}
```

The evaluator builds its own `IChatClient` — it is a separate "judge" model call, independent from the transportation agent it is grading.

Add the judge instructions and the structured verdict it should return:

```csharp
public const string DefaultInstructions =
    "You are an evaluator. You are given the agent's latest response. " +
    "Decide whether the agent has fully completed his task of making a booking for the customer. " +
    "Set 'answered' to true if the request has been fully addressed, or false if more work is still required. " +
    "When 'answered' is false, use 'gapAnalysis' to explain what is still missing or what work remains.";

private class EvalVerdict
{
    public bool Answered { get; set; }
    public string? GapAnalysis { get; set; }
}
```

Now implement `EvaluateAsync`, the method `LoopEvaluator` calls after every agent turn:

```csharp
public override async ValueTask<LoopEvaluation> EvaluateAsync(LoopContext context, CancellationToken cancellationToken = default)
{
    List<ChatMessage> judgeMessages =
    [
        new ChatMessage(ChatRole.System, this._instructions),
        new ChatMessage(ChatRole.User, [new TextContent($"\n\n## Agent's latest response:\n{context.LastResponse.Text}")]),
    ];

    ChatResponse<EvalVerdict> response = await this._EvaluatorClient
        .GetResponseAsync<EvalVerdict>(judgeMessages, cancellationToken: cancellationToken)
        .ConfigureAwait(false);

    if (response.TryGetResult(out EvalVerdict? verdict) && verdict is not null && verdict.Answered)
    {
        return LoopEvaluation.Stop();
    }

    return LoopEvaluation.Continue("Your previous response did not fully address the original request. Please continue.");
}
```

- `context.LastResponse.Text` is the transportation agent's most recent reply.
- `GetResponseAsync<EvalVerdict>` asks the model for **structured output** matching `EvalVerdict`, so you get a typed `Answered`/`GapAnalysis` result instead of parsing free text.
- `LoopEvaluation.Stop()` ends the loop; `LoopEvaluation.Continue(feedback)` feeds the agent another turn with the feedback message, telling it what's still missing.

> 💡 The completed sample also adds a text-marker fallback (`VERDICT: DONE` / `VERDICT: MORE`) for models that don't support structured output. It's optional, but useful if you switch models.

---

## Step 6: Wrap the agent in a `LoopAgent`

**Goal:** Make the transportation agent keep running — including further `AskForUserInput` round-trips — until the `BookingEvaluator` confirms the booking is done.

At the end of `CreateTransportationAgent`, instead of returning the plain agent, wrap it:

```csharp
AIAgent loopAgent = new LoopAgent(
    innerAgent: agent,
    evaluator: new BookingEvaluator(config),
    options: new LoopAgentOptions()
);
return loopAgent;
```

`LoopAgent` runs `innerAgent`, hands its response to the `evaluator`, and — as long as the evaluator returns `Continue` — runs the inner agent again with the evaluator's feedback appended, instead of returning control to the caller.

---

## Step 7: Run the agent through a session

**Goal:** Preserve conversation state across the multiple turns the loop and the `AskForUserInput` tool now require.

Update `LetAgentFindRide` to create a session and run the agent against it, instead of calling `RunAsync(question)` directly:

```csharp
var transportationAgent = CreateTransportationAgent(config);

var session = await transportationAgent.CreateSessionAsync();
List<ChatMessage> input = [new ChatMessage(ChatRole.User, question)];

var response = await transportationAgent.RunAsync(input, session);

AgentResponsePrinter.PrintResponse(response);
```

A session keeps the full message history — including tool calls, `AskForUserInput` answers, and the evaluator's feedback loop — attached to a single conversation, so every internal turn the `LoopAgent` runs has the right context.

---

## Step 8: Run and interact

Run the app:

```powershell
dotnet run --project module-04-agentic.csproj
```

The agent now searches for rides, and — instead of just printing "would you like me to book this?" as text — calls `AskForUserInput` and waits for your answer on the console. Once you confirm a ride, the `BookingEvaluator` checks the result; if it isn't satisfied yet, the loop continues automatically with feedback until the booking is confirmed.

---

## Expected success criteria

- The agent asks for confirmation via a visible `AskForUserInput` prompt, not as trailing chat text.
- You can answer on the console and the agent continues the conversation using that answer.
- The loop stops automatically once a ride has been booked.

## Troubleshooting

- If you get warning/error `MAAI001`, make sure the `#pragma warning disable/restore MAAI001` pair wraps the `LoopAgent`/`LoopEvaluator` usage.
- If the loop never stops, check that `BookingEvaluator` is being constructed with a valid `OpenAI:Model`/`OpenAI:EndPoint`/`OpenAI:ApiKey` — it uses its own `IChatClient`, separate from the transportation agent.
- Compare your files against `exercises/module4/completed/exercise-01/` if you get stuck.

This concludes Lab 4.1.
