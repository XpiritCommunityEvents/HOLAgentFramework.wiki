# Lab 2.4 - Structured responses

Sometimes you want to process an agent's response in code instead of displaying free-form text. Agent Framework can request a response that matches a .NET type and deserialize it for you. Let us try that with a concert summary.

## Return a structured show summary

### Steps

1. Create `ShowSummary.cs` in the `HolAgentFramework` project:

    ```csharp
    namespace HolAgentFramework;

    public sealed class ShowSummary
    {
        public string Artist { get; set; } = string.Empty;
        public string Title { get; set; } = string.Empty;
        public string Venue { get; set; } = string.Empty;
        public string Description { get; set; } = string.Empty;
        public DateTime Date { get; set; } = DateTime.MinValue;
    }
    ```

    Each public property becomes part of the response schema sent to the model.

2. In the chat loop, temporarily replace the approval-aware streaming block from lab 2.2 with this typed call:

    ```csharp
    var structuredResponse = await agent.RunAsync<ShowSummary>(prompt, session);
    Console.WriteLine($"Artist: {structuredResponse.Result.Artist}");
    Console.WriteLine($"Title: {structuredResponse.Result.Title}");
    Console.WriteLine($"Venue: {structuredResponse.Result.Venue}");
    Console.WriteLine($"Description: {structuredResponse.Result.Description}");
    Console.WriteLine($"Date: {structuredResponse.Result.Date}");
    ```

    `RunAsync<ShowSummary>` asks for output matching `ShowSummary`. Its `Result` property contains the deserialized object, so you do not need to parse a JSON string yourself.

3. Run the application and provide all the facts needed to populate the object, for example:

    ```txt
    Create a show summary for The Contoso Keys. The show is called Midnight Compile, it is at the Fabrikam Hall on 2030-06-15 at 20:00, and it is an acoustic benefit concert.
    ```

    Inspect the five values written to the console. Try changing the details and confirm that your code can address each field directly.

> 💡 Structured responses work best for focused operations with a known result shape. A conversational assistant normally uses text or streaming responses, and can switch to a typed call only for the operation that needs one.

## Restore the conversational flow

The completed Module 2 application keeps `ShowSummary` as the reusable response model, but leaves the interactive chat in streaming mode so that tool approvals continue to work. Replace the temporary typed call with the approval-aware loop again:

```csharp
ChatMessage message = new(ChatRole.User, prompt);

while (true)
{
    List<ToolApprovalRequestContent> approvalRequests = [];

    await foreach (var update in agent.RunStreamingAsync(message, session))
    {
        approvalRequests.AddRange(update.Contents.OfType<ToolApprovalRequestContent>());
        Console.Write(update);
    }

    Console.WriteLine();

    if (approvalRequests.Count == 0)
    {
        break;
    }

    List<AIContent> responses = [];
    foreach (var approvalRequest in approvalRequests)
    {
        Console.Write($"Approve tool call {approvalRequest.ToolCall.CallId}? [y/N] ");
        var approved = string.Equals(Console.ReadLine(), "y", StringComparison.OrdinalIgnoreCase);
        responses.Add(approvalRequest.CreateResponse(approved, null));
    }

    message = new ChatMessage(ChatRole.User, responses);
}
```

Run the application one last time. Confirm that ordinary responses stream, the session remembers earlier turns, a discount request is checked by `AnonymousUserFilter`, a music request can load the skill, and a current-time request asks for approval. Your project should now have the same functional end state as `exercises/module2/completed`.

This concludes lab 2.4.
