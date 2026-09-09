# Lab 2.2 - Tools and Function Calling

In this lab, we will give the GloboTicket assistant a .NET function that generates discount codes. Agent Framework calls these functions **tools**. We will also protect the tool with function middleware, add reusable instructions as an Agent Skill, and require approval for a sensitive tool call.

The discount generator is deliberately simple. Later today, we will connect the assistant to the real GloboTicket application.

> 💡 If you want to step through your program, set a breakpoint and run it by right-clicking the project in **Solution Explorer** and choosing **Debug > Start New Instance**.

## Implement a GloboTicket discount tool

### Steps

1. Create `UserSessionContext.cs` in the `HolAgentFramework` project:

    ```csharp
    namespace HolAgentFramework;

    public sealed record UserSessionContext(string? UserId)
    {
        public bool IsAuthenticated => !string.IsNullOrWhiteSpace(UserId);
    }
    ```

    In a real application this value would come from its authentication system. For this console exercise, we will read a test user ID from configuration.

2. Add an `Application` section to `appsettings.json`:

    ```json
    {
      "OpenAI": {
        "Model": "gpt-4o",
        "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com/openai/v1"
      },
      "Application": {
        "UserId": ""
      }
    }
    ```

3. Create `DiscountTools.cs`:

    ```csharp
    using System.ComponentModel;

    namespace HolAgentFramework;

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

    This is an ordinary C# method. The `Description` attribute and the explicit tool name explain its purpose to the model; no framework-specific attribute or plugin import is needed. Note that it uses constructor injection of the `UserSessionContext` to determine whether the user is signed-in.

4. Add the project namespace at the top of `Program.cs`:

    ```csharp
    using HolAgentFramework;
    ```

5. After creating `chatClient`, create the fake user context and turn the method into an `AITool`:

    ```csharp
    var userContext = new UserSessionContext(configuration["Application:UserId"]?.Trim());
    var discountTools = new DiscountTools(userContext);

    List<AITool> tools =
    [
        AIFunctionFactory.Create(
            discountTools.GetDiscountCode,
            DiscountTools.ToolName,
            "Generate a GloboTicket discount code for the signed-in user.")
    ];
    ```

6. Add the tools to the `ChatOptions` used to create the agent:

    ```csharp
    ChatOptions = new ChatOptions
    {
        Instructions = """
            You are a digital assistant for GloboTicket, a concert ticketing company. You help customers with their ticket purchasing.
            Tone: warm and friendly, but to the point. Do not make things up when you don't know the answer. Just tell the user that
            you don't know the answer based on your knowledge.
            """,
        Tools = tools
    }
    ```

7. Temporarily set `Application:UserId` to your name, run the application, and ask for a discount. The model can discover and call the function from its name, description, and input schema.

The tool works for a configured user, but it currently assumes that one is always present. Let us enforce the sign-in rule before the function is entered.

## Prevent function calls using middleware

Function middleware can inspect a function call, stop it, or continue to the next step. It plays the same role as middleware in an ASP.NET request pipeline.

### Steps

1. Create `AnonymousUserFilter.cs`:

    ```csharp
    using Microsoft.Agents.AI;
    using Microsoft.Extensions.AI;

    namespace HolAgentFramework;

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

    The middleware checks both the function name and trusted application state. It does not rely on a name that the user happened to mention in the conversation.

2. Instantiate the filter next to the user context:

    ```csharp
    var userContext = new UserSessionContext(configuration["Application:UserId"]?.Trim());
    var discountTools = new DiscountTools(userContext);
    var anonymousUserFilter = new AnonymousUserFilter(userContext);
    ```

3. Wrap the agent with the middleware. Replace the current agent construction with this pattern, keeping the `ChatClientAgentOptions` you already configured:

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
                    """,
                Tools = tools
            }
        })
        .AsBuilder()
        .Use(anonymousUserFilter.InvokeAsync) // <-- middleware is added here
        .Build();
    ```

4. Leave `Application:UserId` empty, run the application, and ask for a discount. The middleware should return the sign-in message without invoking `GetDiscountCode`.

5. Set a test identity in `appsettings.json`, for example:

    ```json
    "Application": {
      "UserId": "Ada"
    }
    ```

    Run the application again and request a discount. The tool should now generate a code whose random part is prefixed with `ADA`.

6. Clear the test value again when you are finished. The checked-in workshop state keeps `Application:UserId` empty so that no identity is accidentally assumed.

7. After creating the `AgentSession` and before the chat loop, show whether the configured test user is signed in:

    ```csharp
    Console.WriteLine("GloboTicket assistant.");
    Console.WriteLine(userContext.IsAuthenticated
        ? $"Signed in as {userContext.UserId}."
        : "Not signed in; discount requests will be blocked.");
    ```

## Add an Agent Skill

The previous Semantic Kernel version of this exercise used a YAML prompt function. Agent Framework now represents these reusable instruction bundles as [Agent Skills](https://agentskills.io/).

### Steps

1. Create the folder `skills/music-recommender` in the project. In that folder, create a file named `SKILL.md` with this content:

    ```markdown
    ---
    name: music-recommender
    description: Recommends high-quality artists or bands similar to a user's stated musical preferences. Use when the user asks for music recommendations.
    ---

    # Music recommender

    When recommending music:

    1. Identify the artist, band, genre, or musical preference in the request.
    2. Recommend exactly 10 artists or bands that are strong stylistic matches.
    3. Be selective: prefer established, high-quality recommendations over weak associations.
    4. Present the recommendations as a concise bulleted list.
    5. Include a short reason for each recommendation.
    6. Do not invent artists or unsupported facts.
    ```

    The YAML front matter tells the agent when the skill is relevant. The Markdown body contains the detailed instructions that are loaded on demand.

2. Make sure the skill is copied to the build output. Add this item to the existing content `ItemGroup` in `HolAgentFramework.csproj`:

    ```xml
    <None Update="skills\**\*">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    ```

3. After creating `chatClient` and before constructing the agent, create an `AgentSkillsProvider`:

    ```csharp
    var skillsPath = Path.Combine(AppContext.BaseDirectory, "skills");
    using var skillsProvider = new AgentSkillsProvider(
        skillsPath,
        options: new AgentSkillsProviderOptions
        {
            DisableLoadSkillApproval = true,
            DisableRunSkillScriptApproval = true,
            DisableReadSkillResourceApproval = true,
        });
    ```

    Approval is disabled here because this workshop contains only the trusted skill you just created. Review skills and use the normal approval flow before enabling this for third-party content.

4. Add the provider to the agent options:

    ```csharp
    Name = "GloboTicketAssistant",
    AIContextProviders = [skillsProvider],
    ChatOptions = new ChatOptions
    ```

5. Add one more line to the instructions:

    ```txt
    Load an available skill when its description matches the user's request.
    ```

6. Run the application, tell the assistant your favorite artist or music style, and ask for recommendations. It should load `music-recommender` and follow its instructions.

## Require approval for a tool

Some functions should not run without a person explicitly approving them. To see the approval flow, we will add a harmless current-time tool and mark it as approval-required.

### Steps

1. Add this local function at the bottom of `Program.cs`, after the chat loop:

    ```csharp
    static string GetCurrentUtcTime() =>
        DateTimeOffset.UtcNow.ToString("yyyy-MM-dd HH:mm:ss 'UTC'");
    ```

2. Replace the `tools` list with:

    ```csharp
    List<AITool> tools =
    [
        AIFunctionFactory.Create(
            discountTools.GetDiscountCode,
            DiscountTools.ToolName,
            "Generate a GloboTicket discount code for the signed-in user."),
        new ApprovalRequiredAIFunction(
            AIFunctionFactory.Create(
                GetCurrentUtcTime,
                "get_current_utc_time",
                "Get the current date and time in UTC."))
    ];
    ```

3. The streaming loop must now detect an approval request, ask the user, and send the resulting approval response back through the same session. Replace the current streaming call in the chat loop with:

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

    The program now has two chat loops. The outer loop gets a new prompt. The inner loop completes that prompt, including all approval requests.

    The parts of the inner loop have these purposes:

    1. `message` contains the input for the next agent run. At first, it contains the user's prompt.
    2. `while (true)` repeats the agent run when the agent requests approval. The program does not get a new prompt during this loop.
    3. `approvalRequests` is a new, empty list for each agent run. This prevents the program from processing an old request again.
    4. `RunStreamingAsync(message, session)` starts the agent run. The `await foreach` loop writes each update as soon as it arrives.
    5. `OfType<ToolApprovalRequestContent>()` selects approval requests from the update contents. Other content does not enter the approval list.
    6. A count of zero means that the agent does not need approval. The `break` statement ends the inner loop.
    7. The `foreach` loop asks for a separate decision for each request. The call ID identifies the applicable tool call.
    8. Only `y` or `Y` approves the call. All other input rejects the call.
    9. `CreateResponse(approved, null)` creates a response for the request. It copies the request ID and tool call into the response. The `null` value means that the response has no reason text.
    10. The new `ChatMessage` contains all approval responses. The next agent run receives this message.

    The inner loop then runs again. The agent can run an approved tool, or continue after a rejected tool call. The loop ends when the agent sends no new approval requests.

    The code uses the same `AgentSession` for each agent run. The session preserves the conversation state while the approval cycle continues.

4. Run the application and ask for the current UTC time. Try denying the call, then ask again and approve it. Discount requests do not prompt for approval, but they are still protected by the anonymous-user middleware.

This concludes lab 2.2.
