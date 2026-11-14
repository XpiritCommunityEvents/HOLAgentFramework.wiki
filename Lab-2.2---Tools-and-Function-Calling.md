# Lab 2.2 - Tools and Function Calling

In this lab, you will give the GloboTicket agent application functions it can call. You will add a discount-code function, protect it with middleware, and add a tool that requires explicit user approval.

Continue from the project in `exercises/module2/start`. The starter project contains the skills, `UserSessionContext.cs`, and other support code from the earlier steps. Use those supplied classes; do not recreate them. You need to add `DiscountTools.cs`, implement `AnonymousUserFilter.cs`, and update `Program.cs`. The completed state is `exercises/module2/completed/exercise-02`.

Continue with the `Program.cs` you built in Lab 2.1 (or copy `exercises/module2/completed/exercise-01`). The agent is created from the `responsesClient` defined in the starter, and the `OPENAI001` suppression at the top of the file must stay in place; the tool, middleware, and approval patterns in this lab are provider-neutral.

The completed exercise no longer uses `MyContextProvider` (the pirate persona) or the `runOptions` from Lab 2.1. Remove the `AIContextProviders = [new MyContextProvider()]` line from the agent options and the `runOptions` variable so the agent answers normally; you may keep `MyContextProvider.cs` in the project, it is simply no longer registered.

## Add a discount-code tool

**Goal:** Give the agent a real C# function it can call, so it can go beyond generating text and actually perform an action — generating a discount code — on behalf of the user.

In `appsettings.json`, set a test identity:

```json
"Application": {
  "UserId": "student@example.com"
}
```

This simulates a signed-in user for the rest of the lab. `UserSessionContext` (already supplied) reads this value, and later steps use it to decide whether a request is anonymous.

Create `DiscountTools.cs`:

```csharp
using System.ComponentModel;

namespace AgentFramework101;

public sealed class DiscountTools(UserSessionContext userContext)
{
    public const string ToolName = "get_globoticket_discount_code";

    [Description("Generate a GloboTicket discount code for the signed-in user.")]
    public string GetDiscountCode()
    {
        // Anonymous calls never reach the tool because middleware blocks them.
        var userName = userContext.UserId!;
        var prefix = userName[..Math.Min(4, userName.Length)].ToUpperInvariant();
        var code = $"{prefix}{Random.Shared.Next(1000, 9999)}";
        return $"Here's your GloboTicket code: GLOBO-{code}";
    }
}
```

- `DiscountTools` takes the shared `UserSessionContext` as a constructor dependency, so the function can look up who is asking without any extra plumbing.
- `ToolName` is a constant string identifier for the function. Keeping it as a named constant (instead of a magic string) means the same value can be reused safely later, when the middleware needs to check which tool is being called.
- The `[Description(...)]` attribute is not just documentation: the Agent Framework reads it and sends it to the model as part of the function's schema, so the model knows *when* it is appropriate to call this function.
- `GetDiscountCode()` is plain C# — no framework code inside it. It builds a pseudo-random code from the user's name, so it also demonstrates that the function has access to application state (the signed-in user) that the model itself does not have.

In `Program.cs`, after `var responsesClient = ...` and before the agent is created, create the user context and the tool:

```csharp
// Fake user context for demonstration purposes. Set the Application:UserId in appsettings.json or your environment.
var userContext = new UserSessionContext(configuration["Application:UserId"]?.Trim());

Console.WriteLine(userContext.IsAuthenticated
    ? $"Signed in as {userContext.UserId}."
    : "Not signed in; discount requests will be blocked.");

var discountTools = new DiscountTools(userContext);

List<AITool> tools =
[
    AIFunctionFactory.Create(
        discountTools.GetDiscountCode,
        DiscountTools.ToolName,
        "Generate a discount code for the signed-in user.")
];
```

- `AIFunctionFactory.Create(...)` wraps the plain C# method `discountTools.GetDiscountCode` into an `AIFunction` — a self-describing object the model can discover and invoke. It uses reflection to build a JSON schema for the function's parameters (there are none here) and attaches the name and description you pass in.
- `tools` is a `List<AITool>` because an agent can be given several tools at once; you will add a second one later in this lab.

Now run the application and ask for a discount code to see the tool in action.

```csharp
dotnet run
```

If you run the application now and ask for a discount code, the agent makes something up, because it does not know how to generate one. We should give the agent the tool to generate a discount code.

Add the list to the existing `ChatOptions` (after `Instructions`, adding a comma after the closing `"""`):

```csharp
Tools = tools
```

Setting `Tools` on `ChatOptions` is what actually exposes the function to the model. Without this line, the `AIFunction` you created would exist in your code but the model would never see or be able to call it.

Run the application and ask:

```text
Can I have a discount code?
```

The model should discover the function from its name, description, and generated parameter schema. Behind the scenes, the model decides on its own that this request matches the `get_globoticket_discount_code` tool, the Agent Framework invokes your C# method for you, and the returned string is fed back into the conversation as the tool's result. You will get back something like.

```
Sure! Here's your GloboTicket discount code: **GLOBO-STUD5217**. Enjoy the show!
```

## Block anonymous calls with middleware

**Goal:** Add an authorization check in front of the discount-code tool, so the model itself never has to be trusted to enforce business rules like "only signed-in users get a discount."

`UserSessionContext.cs` is supplied in the starter project. Create a new file named `AnonymousUserFilter.cs`:

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace AgentFramework101;

public sealed class AnonymousUserFilter(UserSessionContext userContext)
{
    public async ValueTask<object?> InvokeAsync(
        AIAgent _,
        FunctionInvocationContext context,
        Func<FunctionInvocationContext, CancellationToken, ValueTask<object?>> next,
        CancellationToken cancellationToken)
    {
        if (context.Function.Name == DiscountTools.ToolName && !userContext.IsAuthenticated)
        {
            return "Please sign in before requesting a discount code.";
        }

        return await next(context, cancellationToken);
    }
}
```

- `AnonymousUserFilter` receives the shared `UserSessionContext`, so it can check whether the current user has an identity.
- `InvokeAsync` runs whenever the agent invokes a function. The `FunctionInvocationContext` identifies the function the model selected.
- The condition targets only `DiscountTools.ToolName`. If an anonymous user requests that tool, the filter returns a sign-in message instead of executing the function.
- Calling `next(context, cancellationToken)` passes all permitted calls to the next middleware component and ultimately to the requested function.

Before you create the agent, create an instance of the filter in `Program.cs`:

```csharp
var anonymousUserFilter = new AnonymousUserFilter(userContext);
```

Update the agent creation so the middleware is appended after `AsAIAgent(...)`:

```csharp
AIAgent agent = responsesClient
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
                """,
            Tools = tools
        }
    }, model: model)
    .AsBuilder()
        .Use(anonymousUserFilter.InvokeAsync) // Apply the anonymous user filter to each agent turn
    .Build();
```

- `AsBuilder()` switches from the configured agent to the middleware builder.
- `Use(...)` adds the filter to the function-invocation pipeline.
- `Build()` creates the final `AIAgent` with the middleware attached. The model can still select the discount tool, but the application now decides whether the call may execute.

Set `Application:UserId` (in the `appsettings.json`)to an empty string and run again. 

```
dotnet run
Can I get a discount code?
```

The tool call should return the sign-in message.

Now restore a test identity and verify that a discount code is generated. 

Clear the test identity when finished.

## Require approval for a tool call

**Goal:** Add a second tool that is safe to call, but still requires an explicit yes/no confirmation from the user before it actually runs — useful for actions that are sensitive, irreversible, or simply worth a human double-check.

Add this function at the bottom of `Program.cs`:

```csharp
/// <summary>
/// Tool: current date and time
/// </summary>
static string GetCurrentUtcTime() =>
    DateTimeOffset.UtcNow.ToString("yyyy-MM-dd HH:mm:ss 'UTC'");
```

This is an ordinary local function with no framework code in it — same pattern as `GetDiscountCode`, just without a dependency on `UserSessionContext`.

Add it to the same `tools` list, after the discount-code function (add a comma after the existing entry):

```csharp
List<AITool> tools =
[
    AIFunctionFactory.Create(
        discountTools.GetDiscountCode,
        DiscountTools.ToolName,
        "Generate a discount code for the signed-in user."),
    new ApprovalRequiredAIFunction(AIFunctionFactory.Create(
        GetCurrentUtcTime,
        "get_current_utc_time",
        "Get the current date and time in UTC."))
];
```

- `AIFunctionFactory.Create(...)` builds the `AIFunction` exactly as before.
- Wrapping it in `ApprovalRequiredAIFunction` changes how the Agent Framework handles the call: instead of invoking the function immediately when the model requests it, the framework pauses and surfaces a `ToolApprovalRequestContent` for your application to act on. The function itself doesn't need to know it requires approval — the wrapper adds that behavior transparently.

Replace the `RunAsync`/`RunStreamingAsync` call in the prompt loop (keep the prompt reading and empty-input check) with an approval-aware loop:

```csharp
    ChatMessage message = new(ChatRole.User, prompt);

    while (true)
    {
        List<ToolApprovalRequestContent> approvalRequests = [];

        await foreach (AgentResponseUpdate update in
            agent.RunStreamingAsync(message, session))
        {
            approvalRequests.AddRange(
                update.Contents.OfType<ToolApprovalRequestContent>());
            AgentResponseHelper.HandleResponseUpdate(update);
        }

        Console.WriteLine();

        if (approvalRequests.Count == 0)
        {
            break;
        }

        List<AIContent> responses = [];
        foreach (var approvalRequest in approvalRequests)
        {
            Console.Write(
                $"Approve tool call {approvalRequest.ToolCall.CallId}? [y/N] ");
            var approved = string.Equals(
                Console.ReadLine(),
                "y",
                StringComparison.OrdinalIgnoreCase);
            responses.Add(approvalRequest.CreateResponse(approved, null));
        }

        message = new ChatMessage(ChatRole.User, responses);
    }
}
```

- The `while (true)` loop is necessary because a single user prompt can now take more than one round trip: the model may ask to call the approval-required tool, which pauses the run and returns an approval request instead of a final answer.
- Each streamed `update` is inspected for `ToolApprovalRequestContent`. Any found are collected into `approvalRequests`; everything else is still handled by `AgentResponseHelper.HandleResponseUpdate` as before, so normal text keeps streaming to the console.
- If there are no approval requests after the stream completes, the model produced a final answer and the loop exits with `break`.
- Otherwise, the code prompts you in the console for each pending approval and calls `approvalRequest.CreateResponse(approved, null)` to record your decision as an `AIContent` item.
- Those responses are packaged into a new `ChatMessage` and sent back in as the next `message`, which lets the run continue: an approved call is executed for real, a denied call is not, and the model reacts to either outcome.


Run the application and ask for the current UTC time, deny the call, and then repeat it while approving the call. Discount-code requests should still be governed by the anonymous-user middleware.

This concludes lab 2.2.
