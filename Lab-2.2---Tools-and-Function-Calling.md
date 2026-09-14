# Lab 2.2 - Tools and Function Calling

In this lab, you will give the GloboTicket agent application functions it can call. You will add a discount-code function, protect it with middleware, and add a tool that requires explicit user approval.

Continue from the project in `exercises/module2/start`. The starter project contains the skills, `UserSessionContext.cs`, and other support code from the earlier steps. Use those supplied classes; do not recreate them. You need to add `DiscountTools.cs`, implement `AnonymousUserFilter.cs`, and update `Program.cs`. The completed state is `exercises/module2/completed/exercise-02`.

## Add a discount-code tool

In `appsettings.json`, set a test identity:

```json
"Application": {
  "UserId": "student@example.com"
}
```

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
        var userName = userContext.UserId!;
        var prefix = userName[..Math.Min(4, userName.Length)].ToUpperInvariant();
        var code = $"{prefix}{Random.Shared.Next(1000, 9999)}";
        return $"Here's your GloboTicket code: GLOBO-{code}";
    }
}
```

After the `chatClient` is initialized, create the tool:

```csharp
var userContext = new UserSessionContext(configuration["Application:UserId"]?.Trim());
var discountTools = new DiscountTools(userContext);

List<AITool> tools =
[
    AIFunctionFactory.Create(
        discountTools.GetDiscountCode,
        DiscountTools.ToolName,
        "Generate a discount code for the signed-in user.")
];
```

Add the list to the existing `ChatOptions`:

```csharp
Tools = tools
```

Run the application and ask:

```text
Can I have a discount code?
```

The model should discover the function from its name, description, and generated parameter schema.

## Block anonymous calls with middleware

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

Create an instance of the filter in `Program.cs`:

```csharp
var anonymousUserFilter = new AnonymousUserFilter(userContext);
```

Build the agent through the middleware builder. Start with your existing `AsAIAgent(...)` call and append:

```csharp
AIAgent agent = chatClient
    .AsAIAgent(new ChatClientAgentOptions
    {
        Name = "GloboTicketAssistant",
        ChatOptions = new ChatOptions
        {
            Instructions = "...",
            Tools = tools
        }
    })
    .AsBuilder()
    .Use(anonymousUserFilter.InvokeAsync)
    .Build();
```

- `AsBuilder()` switches from the configured agent to the middleware builder.
- `Use(...)` adds the filter to the function-invocation pipeline.
- `Build()` creates the final `AIAgent` with the middleware attached. The model can still select the discount tool, but the application now decides whether the call may execute.

Set `Application:UserId` to an empty string and run again. The tool call should return the sign-in message. Restore a test identity and verify that a discount code is generated. Clear the test identity when finished.

## Require approval for a tool call

Add this function at the bottom of `Program.cs`:

```csharp
static string GetCurrentUtcTime() =>
    DateTimeOffset.UtcNow.ToString("yyyy-MM-dd HH:mm:ss 'UTC'");
```

Add it to the same `tools` list:

```csharp
new ApprovalRequiredAIFunction(
    AIFunctionFactory.Create(
        GetCurrentUtcTime,
        "get_current_utc_time",
        "Get the current date and time in UTC."))
```

Replace the body of the prompt loop with an approval-aware loop:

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
```

Ask for the current UTC time, deny the call, and then repeat it while approving the call. Discount-code requests should still be governed by the anonymous-user middleware.

This concludes lab 2.2.
