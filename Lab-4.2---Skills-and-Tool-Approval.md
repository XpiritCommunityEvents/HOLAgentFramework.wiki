# Lab 4.2 - Skills and Tool Approval

In this lab, you extend the transportation agent from Lab 4.1 into a **Harness agent** that books both a ride and a hotel, reads a PDF concert ticket to figure out the event details, and requires explicit user approval before it books anything.

**Goal:** At the end of this lab, the agent downloads a PDF ticket, extracts the event info from it using an agent *skill*, books a hotel and a ride, and pauses for your approval before either booking is made.

> 👉🏻 Start from your Lab 4.1 result (`exercises/module4/completed/exercise-01`). The finished reference solution is `exercises/module4/completed/exercise-02`.

---

## Step 1: Add hotel booking as a tool

**Goal:** Give the agent a second domain — hotels — using the same pattern as `RideInformationSystemService`.

Add `AvailableRoom.cs`:

```csharp
public sealed record AvailableRoom(
    int RoomId,
    string RoomType,
    decimal PricePerNight,
    string HotelName,
    string Amenities,
    string City);
```

Add `HotelBookingFunctions.cs` with two functions, following the same `[Description]` pattern as the ride functions:

```csharp
public static class HotelBookingFunctions
{
    [Description("Gets available hotel rooms in a city")]
    public static AvailableRoom[] GetAvailableRooms(
        [Description("City where the guest needs a room")] string city) =>
        Rooms.Where(room => room.City.Equals(city, StringComparison.OrdinalIgnoreCase)).ToArray();

    [Description("Books the selected hotel room")]
    public static string BookRoom(
        [Description("ID of the selected room")] int roomId)
    {
        AvailableRoom? room = Rooms.FirstOrDefault(room => room.RoomId == roomId);
        return room is null
            ? $"Room {roomId} was not found."
            : $"Booked room {roomId} at {room.HotelName} in {room.City}.";
    }

    private static readonly AvailableRoom[] Rooms = [ /* copy the room list from the completed sample */ ];
}
```

Copy the `Rooms` array from `exercises/module4/completed/exercise-02/HotelBookingFunctions.cs` — it's just sample data.

---

## Step 2: Add PDF skill support

**Goal:** Let the agent download a file from a URL and run a Python script against it, so it can read a PDF ticket instead of relying on the model to "imagine" its contents.

Copy `PdfSkillSupport.cs` from the completed sample as-is — it's infrastructure, not something you write by hand. It provides two things the agent will use:

- `DownloadFile(url, fileName)` — an `[Description]`-annotated function the agent can call as a tool. It validates the URL, normalizes GitHub "blob" links to raw content links, and saves the file into a sandboxed `work` folder.
- `RunPythonScriptAsync(...)` — not a tool itself, but the execution strategy that the agent *skill* below uses to actually run a `.py` script and capture its stdout/stderr.

Also copy the `pdf/` folder (containing `SKILL.md`, `REFERENCE.md`, `FORMS.md`, and the `scripts/*.py` files) into your project. This is an **agent skill**: a folder of instructions and scripts the agent can discover and load at runtime — `SKILL.md` tells the model when and how to use `scripts/extract_text.py` to pull text out of a PDF.

---

## Step 3: Add the required packages

**Goal:** Pull in the Harness agent and logging packages this exercise needs.

```powershell
dotnet add package Microsoft.Extensions.AI.OpenAI
dotnet add package Microsoft.Extensions.Logging
dotnet add package Microsoft.Extensions.Logging.Console
dotnet add package Microsoft.Extensions.DependencyInjection.Abstractions
```

`Microsoft.Agents.AI.Harness` should already be referenced from Lab 4.1.

---

## Step 4: Replace `AsAIAgent` + `LoopAgent` with `AsHarnessAgent`

**Goal:** Move from a manually-wrapped loop agent to the built-in Harness agent, which natively supports skills, file access, and tool approval.

In `CreateTransportationAgent`, replace the `AsAIAgent(...)` / `LoopAgent` construction with:

```csharp
var chatclient = new OpenAI.Chat.ChatClient(
    model,
    new ApiKeyCredential(token),
    new OpenAI.OpenAIClientOptions { Endpoint = new Uri(new Uri(endpoint), "openai/v1/") })
    .AsIChatClient();

var agent = chatclient.AsHarnessAgent(new HarnessAgentOptions()
{
    HarnessInstructions = harnessAgentInstructions,
    DisableWebSearch = true,
    // Without this the harness auto-approves every tool call, so approval requests never reach the caller.
    DisableToolAutoApproval = true,
    // Discovers pdf/SKILL.md and gives the harness load_skill / read_skill_resource / run_skill_script.
    AgentSkillsSource = new AgentFileSkillsSource(
        PdfSkillSupport.SkillsDirectory,
        PdfSkillSupport.RunPythonScriptAsync,
        new AgentFileSkillsSourceOptions { AllowedScriptExtensions = [".py"] }),
    // Lets the agent read files the skill scripts produce, rooted at the sandbox directory.
    FileAccessStore = new FileSystemAgentFileStore(PdfSkillSupport.WorkingDirectory),
    // Reading skill text is harmless; executing a script still prompts the user.
    ToolApprovalAgentOptions = new ToolApprovalAgentOptions
    {
        AutoApprovalRules = [AgentSkillsProvider.ReadOnlyToolsAutoApprovalRule],
    },
    LoopEvaluators = [new BookingEvaluator(config)],
    Description = "An agent that helps users find a hotel and transportation options based on a concert booking.",
    ChatOptions = new ChatOptions
    {
        Tools = [
            AIFunctionFactory.Create(AskForUserInput),
            AIFunctionFactory.Create(PdfSkillSupport.DownloadFile),
            AIFunctionFactory.Create(RideInformationSystemService.GetAvailableRides),
            new ApprovalRequiredAIFunction(AIFunctionFactory.Create(RideInformationSystemService.BookARide)),
            AIFunctionFactory.Create(HotelBookingFunctions.GetAvailableRooms),
            new ApprovalRequiredAIFunction(AIFunctionFactory.Create(HotelBookingFunctions.BookRoom)),
        ],
    },
});

return agent;
```

Key points:

- `AsHarnessAgent` replaces `AsAIAgent` + your own `LoopAgent` wrapper — the harness has its own built-in loop, skills, and approval pipeline, and you still plug in your `BookingEvaluator` via `LoopEvaluators`.
- Wrapping `BookARide` and `BookRoom` in `new ApprovalRequiredAIFunction(...)` means the harness will **pause and ask for approval** before calling them, instead of executing immediately — this is what turns a booking call into a `ToolApprovalRequestContent` the app must respond to.
- `AgentSkillsSource` + `FileAccessStore` wire in the PDF skill and the sandbox folder from Step 2.

---

## Step 5: Update the instructions

**Goal:** Tell the agent how to handle a PDF ticket link and that it now needs both a hotel and a ride booked.

```csharp
var harnessAgentInstructions = """
You are an expert in coordinating interactions between the transportation and hotel booking agents.
You will ensure that the user receives consistent and accurate information from both agents.
Never ask the user a question as plain text: nobody reads it. Whenever you need information from
the user, call the AskForUserInput function and wait for its result. Booking functions request
approval on their own, so call them directly instead of asking for permission in text first.

When the user references a document by URL, call DownloadFile to fetch it into the working
directory first, then use the matching skill to read it. For a PDF ticket, load the 'pdf'
skill and call run_skill_script with scriptName='scripts/extract_text.py' and the downloaded
PDF path as its only argument. Use the returned text to identify the event date, venue, and
city. Do not call check_bounding_boxes.py, check_fillable_fields.py, or extract_form_*.py for
a ticket. Use convert_pdf_to_images.py only after extract_text.py reports no text layer, and
only when the required image/OCR dependencies are available. Never guess document contents.

You are done the moment both a hotel and a ride have been successfully booked or when the user
cancels the process.
""";
```

This spells out the exact skill call (`run_skill_script` + `scripts/extract_text.py`) so the model doesn't try the wrong script, and raises the exit condition to "both a hotel and a ride booked".

> 💡 The `BookingEvaluator` instructions also gained one sentence in the completed sample: it now treats the agent as "answered" when it's genuinely blocked waiting on the user (e.g. an approval decision), so the loop doesn't spin re-asking the same question.

---

## Step 6: Stream responses and handle approvals

**Goal:** Replace the single blocking `RunAsync` call with a streaming loop that can react to approval requests, not just plain text answers.

Replace the body of `LetAgentFindRide` (now `LetAgentFindRideAndHotel`) with:

```csharp
var question = """
I have tickets to Martin Garrix, you can find them here: https://github.com/vriesmarcel/vslive-2026-vegas-sk/blob/main/CT4EB6AF_mobile_267842.pdf
""";

var transportationAgent = CreateTransportationAgent(config);
var session = await transportationAgent.CreateSessionAsync();

List<ChatMessage> input = [new ChatMessage(ChatRole.User, question)];

// Each pass runs until the agent needs something from the user; the reply becomes the next pass's input.
while (input.Count > 0)
{
    var updates = new List<AgentResponseUpdate>();
    await foreach (var item in transportationAgent.RunStreamingAsync(input, session))
    {
        AgentResponsePrinter.HandleResponseUpdate(item);
        updates.Add(item);
    }

    input = CollectUserReply(updates.ToAgentResponse());
}

Console.WriteLine("******** Done ***********");
```

`RunStreamingAsync` yields incremental `AgentResponseUpdate`s as the agent works (text, tool calls, approval requests) instead of one final result — you print each update as it arrives, then turn the accumulated updates back into a response to decide what to do next.

Add the helper that inspects the response for pending approvals and prompts accordingly:

```csharp
private static List<ChatMessage> CollectUserReply(AgentResponse response)
{
    var approvals = response.Messages
        .SelectMany(message => message.Contents)
        .OfType<ToolApprovalRequestContent>()
        .ToList();

    if (approvals.Count > 0)
    {
        List<AIContent> replies = [];
        foreach (var request in approvals)
        {
            AgentResponsePrinter.Write(ConsoleColor.Yellow, $"\nApprove {AgentResponsePrinter.DescribeToolCall(request.ToolCall)}? (y/n) ");
            var approved = (Console.ReadLine() ?? "n").TrimStart().StartsWith('y');
            replies.Add(request.CreateResponse(approved, approved ? "Approved by user." : "Denied by user."));
        }

        return [new ChatMessage(ChatRole.User, replies)];
    }

    AgentResponsePrinter.Write(ConsoleColor.Green, "\nyou> ");
    var answer = Console.ReadLine();
    return string.IsNullOrWhiteSpace(answer) ? [] : [new ChatMessage(ChatRole.User, answer)];
}
```

- If the latest response contains one or more `ToolApprovalRequestContent` items (from the `ApprovalRequiredAIFunction`s in Step 4), it prompts `y/n` for each and sends back an approval/denial via `request.CreateResponse(...)`.
- Otherwise, it falls back to the normal `AskForUserInput` flow: print a `you>` prompt and read free text.
- An empty list return value ends the outer `while` loop in `LetAgentFindRideAndHotel`.

---

## Step 7: Wire up `Program.cs`

**Goal:** Call the new hotel + ride flow.

```csharp
await new ChatWithAgent().LetAgentFindRideAndHotel(config);
```

---

## Step 8: Run it

```powershell
dotnet run --project module-04-agentic.csproj
```

Watch the agent: it calls `DownloadFile` on the ticket URL, loads the `pdf` skill and runs `extract_text.py` to read the event details, looks up hotel rooms and rides, and **stops to ask for your `y/n` approval** before actually booking either one.

---

## Expected success criteria

- The agent downloads and reads the PDF ticket via the `pdf` skill instead of guessing its contents.
- Both `BookARide` and `BookRoom` pause with a visible `Approve ... ? (y/n)` prompt before executing.
- The conversation ends once both a hotel and a ride are booked (or you cancel).

## Troubleshooting

- `ModuleNotFoundError` from a script means the required Python packages aren't installed: `python -m pip install pypdf pdfplumber`.
- If no approval prompt appears before a booking, confirm the booking functions are wrapped in `new ApprovalRequiredAIFunction(...)` and `DisableToolAutoApproval = true` is set.
- If the agent tries the wrong PDF script, check the instructions text from Step 5 — it explicitly restricts the agent to `extract_text.py` for tickets.
- Compare your files against `exercises/module4/completed/exercise-02/` if you get stuck.

This concludes Lab 4.2.
