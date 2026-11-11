# Lab 4.1 - Agent Loops

In this lab, you explore and build **Agent Loops** using Microsoft Agent Framework. You will experience firsthand why single-shot agent runs often fail complex multi-step workflows, see how adding an evaluation loop keeps the agent working toward an end goal, and learn how to enable real mid-conversation user interaction with tools and prompt engineering.

**Goal:** Understand how `LoopAgent` and `LoopEvaluator` work together, observe the interaction challenges in agent loops, and equip your agent with structured input tools and instructions to complete an end-to-end booking workflow.

> 👉🏻 Start from the transportation-agent starter in `exercises/module4/start`. The `LoopAgent` reference solution is `exercises/module4/completed/exercise-01` (and demonstrated in `demos/module-04/demo01`).

The transportation agent and evaluator use the OpenAI Responses API directly to create `AIAgent` instances. The configured Azure endpoint is the resource root; client construction appends `/openai/v1/`. Keep `OPENAI001` suppression file-scoped in each file that calls `GetResponsesClient()`.

---
## Step 1: Update appsettings
The starter `appsettings.json` file contains a url to an endpoint that does not exist. Update `appsettings.json` with the following information.

```json
{
  "OpenAI": {
    "Model": "gpt-6-luna",
    "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com",
    "ApiKey": "<set this in your user secrets>"
  }
}
```

## Step 2: Run the starter agent as-is and observe the limitation

**Goal:** See how a standard single-shot agent behaves when trying to complete a multi-step booking task.

Open `ChatWithAgent.cs` in `exercises/module4/start`. Notice that the starter agent has access to `GetAvailableRides` and `BookARide` which are defined in the `RideInformationSystemService` class. They are invoked with a single-shot call in the `LetAgentFindRide` method.

```csharp
var transportationAgent = CreateTransportationAgent(config);
var agentresult = await transportationAgent.RunAsync(question);
```

Run the project from the terminal or use the debug option by right clicking on your csproj file -> debug -> new instance:

```powershell
dotnet run --project module-04-agentic.csproj
```

### 🔍 What happened?
The agent calls `GetAvailableRides`, finds 3 ride options, and ends its output with a question like:
> *"Which option would you like me to book?"*

Because `RunAsync` is a single turn, the program immediately terminates. The agent never actually books the ride, and the goal is **not completed**.

The starter's transportation agent uses the OpenAI Responses API directly. In `CreateTransportationAgent`, the client setup follows this pattern; keep the existing booking tools and instructions in `ChatOptions`:

```csharp
#pragma warning disable OPENAI001
AIAgent agent = new OpenAI.OpenAIClient(
    new ApiKeyCredential(token),
    new OpenAI.OpenAIClientOptions
    {
        Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
    })
    .GetResponsesClient()
    .AsAIAgent(
        options: new ChatClientAgentOptions
        {
            Name = "TransportationAgent",
            ChatOptions = new ChatOptions
            {
                Instructions = instructions,
                Tools = tools
            }
        },
        model: model);
#pragma warning restore OPENAI001
```

`ResponsesClient.AsAIAgent` takes the deployment name separately from the agent options. The resource-root endpoint gets `/openai/v1/` appended in the client options.

---

## Step 3: Enable the experimental Agents API

**Goal:** Silence the compiler warning for the preview loop APIs.

`LoopAgent` and `LoopEvaluator` are currently experimental in `Microsoft.Agents.AI`. Add this suppression at the top of `ChatWithAgent.cs`, and the restore command at the bottom of the file:

```csharp
#pragma warning disable MAAI001 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
```

And at the bottom of the file:

```csharp
#pragma warning restore MAAI001 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
```

---

## Step 4: Create the `BookingEvaluator`

**Goal:** Create a judge that evaluates the agent's latest response after each turn to decide if the booking task is complete.

Create a new file `BookingEvaluator.cs` that inherits from `LoopEvaluator`:

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.AI;
using Microsoft.Agents.AI;
using Microsoft.Extensions.Configuration;
using System.ClientModel;

namespace ModuleAgent;

#pragma warning disable OPENAI001
#pragma warning disable MAAI001 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.

public class BookingEvaluator : LoopEvaluator
{
    private readonly AIAgent _EvaluatorAgent;
    private readonly string _instructions;
    private readonly string _feedbackMessageTemplate;

    public const string DefaultInstructions =
        "You are an evaluator. You are given the agent's latest response. " +
        "Decide whether the agent has fully completed his task of making a booking for the customer. " +
        "Set 'answered' to true if the request has been fully addressed, or false if more work is still required. " +
        "When 'answered' is false, use 'gapAnalysis' to explain what is still missing or what work remains. " +
        "If you cannot return structured output, reply with " + DoneVerdictMarker + " when the request has been fully " +
        "addressed, or " + MoreVerdictMarker + " when more work is still required." +
        CriteriaPlaceholder;

    public const string DoneVerdictMarker = "VERDICT: DONE";
    public const string MoreVerdictMarker = "VERDICT: MORE";
    public const string CriteriaPlaceholder = "{criteria}";
    public const string GapAnalysisPlaceholder = "{gap_analysis}";

    public const string DefaultFeedbackMessageTemplate =
        "Your previous response did not fully address the original request. " +
        "The following is still missing or incomplete: " + GapAnalysisPlaceholder + " " +
        "Please continue and fully address the original request.";

    private const string UnknownGapAnalysis = "<unknown>";

    public BookingEvaluator(IConfiguration config)
    {
        var model = config["OpenAI:Model"] ?? throw new InvalidOperationException("OpenAI:Model is not configured.");
        var endpoint = config["OpenAI:EndPoint"] ?? throw new InvalidOperationException("OpenAI:EndPoint is not configured.");
        var token = config["OpenAI:ApiKey"] ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");
        _instructions = DefaultInstructions;
        _feedbackMessageTemplate = DefaultFeedbackMessageTemplate;

        _EvaluatorAgent = new OpenAI.OpenAIClient(
            new ApiKeyCredential(token),
            new OpenAI.OpenAIClientOptions
            {
                Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
            })
            .GetResponsesClient()
            .AsAIAgent(
                options: new ChatClientAgentOptions
                {
                    Name = "BookingEvaluator",
                    ChatOptions = new ChatOptions
                    {
                        Instructions = _instructions
                    }
                },
                model: model);
    }

    public override async ValueTask<LoopEvaluation> EvaluateAsync(LoopContext context, CancellationToken cancellationToken = default)
    {
        bool answered;
        string gapAnalysis = UnknownGapAnalysis;
        AgentResponse<EvalVerdict> response = await this._EvaluatorAgent
            .RunAsync<EvalVerdict>(context.LastResponse.Text, cancellationToken: cancellationToken)
            .ConfigureAwait(false);

        EvalVerdict? verdict = response.Result;
        if (verdict is not null)
        {
            answered = verdict.Answered;
            if (!string.IsNullOrWhiteSpace(verdict.GapAnalysis))
            {
                gapAnalysis = verdict.GapAnalysis;
            }
        }
        else
        {
            // Fallback for models not supporting structured output
            string text = response.Text.ToUpperInvariant();
            answered = !text.Contains(MoreVerdictMarker) && text.Contains(DoneVerdictMarker);
        }

        if (answered)
        {
            return LoopEvaluation.Stop();
        }

        string feedback = this._feedbackMessageTemplate.Replace(GapAnalysisPlaceholder, gapAnalysis);
        return LoopEvaluation.Continue(feedback);
    }

    private class EvalVerdict
    {
        public bool Answered { get; set; }
        public string? GapAnalysis { get; set; }
    }
}

#pragma warning restore MAAI001 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
#pragma warning restore OPENAI001
```

- `BookingEvaluator` calls an LLM as a separate judge to inspect `context.LastResponse.Text`.
- `LoopEvaluation.Stop()` stops the loop once the task is finished.
- `LoopEvaluation.Continue(feedback)` instructs the loop to keep going and passes feedback describing what is still missing.

---

## Step 5: Wrap the agent in a `LoopAgent` and use a session

**Goal:** Configure the agent to loop with the evaluator, and maintain conversation state across turns with `AgentSession`.

In `ChatWithAgent.cs`, update `CreateTransportationAgent` to wrap the agent in a `LoopAgent` by adding this to the bottom of the method. Instead of returning the agent, return the `loopAgent`.

```csharp
AIAgent loopAgent = new LoopAgent(
    innerAgent: agent,
    evaluator: new BookingEvaluator(config),
    options: new LoopAgentOptions()
);
return loopAgent;
```

Next, update `LetAgentFindRide` to create a session so the message history and evaluator feedback are preserved across multiple turns:

```csharp
Console.WriteLine("******** Create the agent ***********");
var transportationAgent = CreateTransportationAgent(config);

Console.WriteLine("******** Start the agent ***********");
var session = await transportationAgent.CreateSessionAsync();

List<ChatMessage> input = [new ChatMessage(ChatRole.User, question)];

var response = await transportationAgent.RunAsync(input, session);

AgentResponsePrinter.PrintResponse(response);
Console.WriteLine("******** Done ***********");
```

---

## Step 6: Run the loop agent and observe the interaction problem

**Goal:** Experience why an autonomous loop fails when it needs user input but lacks interaction tools.

Run the project:

```powershell
dotnet run --project module-04-agentic.csproj
```

### 🔍 What happened?
Now the agent tries to reach the end goal! The `BookingEvaluator` checks the first response, sees that no ride has been booked yet, and returns `LoopEvaluation.Continue(...)` with feedback.

However, notice what happens next:
- The agent asks a question in plain text (such as *"Which ride would you like to book?"*).
- Because this runs inside an automated loop, **no human is answering the text**.
- The agent receives evaluator feedback saying the booking is still incomplete, so it asks again or repeats its search.
- The agent is essentially "talking to an empty room" and looping without making progress because it has no mechanism to pause and collect user input.

---

## Step 7: Add user interaction tools (`AskForUserInput` and `ShowMessage`)

**Goal:** Give the agent real tool functions that block on console input so the user can interact mid-loop.

In `ChatWithAgent.cs`, add the following methods:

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

Make sure `using System.ComponentModel;` is included.

Now register both methods in the `tools` list in `CreateTransportationAgent`:

```csharp
tools: [
    AIFunctionFactory.Create(AskForUserInput),
    AIFunctionFactory.Create(ShowMessage),
    AIFunctionFactory.Create(RideInformationSystemService.GetAvailableRides),
    AIFunctionFactory.Create(RideInformationSystemService.BookARide)
],
```

- `AskForUserInput` prints the prompt and blocks on `Console.ReadLine()`, returning the user's reply directly to the agent as a tool call result.
- `ShowMessage` allows the agent to explicitly display information to the user during its loop.

---

## Step 8: Update the agent's instructions (Prompt)

**Goal:** Explicitly instruct the agent to use `AskForUserInput` whenever it needs information, and define the loop exit condition.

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

### Why this prompt matters:
1. **Tool enforcement:** It strictly forbids asking questions in plain text, ensuring every question triggers the `AskForUserInput` tool.
2. **Clear exit criteria:** It aligns the agent with the `BookingEvaluator` so both understand when the task is officially finished.

---

## Step 9: Run and test the complete interactive loop

**Goal:** Verify that the agent now interacts with you and successfully completes the booking.

Run the application:

```powershell
dotnet run --project module-04-agentic.csproj
```

### 🎯 Expected interactive flow:
1. The agent searches for available rides using `GetAvailableRides`.
2. Instead of printing plain text and stopping, it calls `AskForUserInput` and prints the 3 ride options to your console.
3. The console pauses and waits for your input. Type your choice (e.g., `Option 1` or `UberX`) and press **Enter**.
4. The agent receives your selection via the tool result and calls `BookARide`.
5. The `BookingEvaluator` evaluates the updated turn, detects that `BookARide` succeeded, and returns `LoopEvaluation.Stop()`.
6. The loop finishes cleanly with the ride confirmed!

---

This concludes Lab 4.1.
