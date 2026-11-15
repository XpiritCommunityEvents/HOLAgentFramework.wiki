# Lab 4.2 - Harness Agents, Skills and Tool Approval

In this lab, you extend the transportation agent from Lab 4.1 into a **Harness agent** that books both a ride and a hotel, reads a PDF concert ticket to figure out the event details, and requires explicit user approval before it books anything.

**Goal:** At the end of this lab, the agent downloads a PDF ticket, extracts the event info from it using an agent *skill*, books a hotel and a ride, and pauses for your approval before either booking is made.

> 👉🏻 Start from your Lab 4.1 result (`exercises/module4/completed/exercise-01`). The finished reference solution is `exercises/module4/completed/exercise-02`.

The booking evaluator from Lab 4.1 uses `ResponsesClient.AsAIAgent` and a typed `RunAsync<EvalVerdict>`. The Harness agent is the deliberate exception: `ChatClientHarnessExtensions.AsHarnessAgent` accepts `IChatClient` and has no Responses-client overload, so this path adapts the Responses client with `AsIChatClient(model)` first. The configured Azure endpoint is the resource root, with `/openai/v1/` appended in code. Keep `OPENAI001` suppression file-scoped in files that call `GetResponsesClient()`.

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

Add a rooms array to `HotelBookingFunctions.cs` to provide sample data for available rooms. 

```csharp
    private static readonly AvailableRoom[] Rooms =
    [
        // Seattle
        new(301, "Standard", 180, "The Edgewater Hotel", "WiFi, ocean view", "Seattle"),
        new(302, "Deluxe", 260, "Fairmont Olympic Hotel", "WiFi, spa, room service", "Seattle"),
        new(303, "Suite", 410, "Four Seasons Hotel Seattle", "WiFi, infinity pool, spa", "Seattle"),
        new(304, "Standard", 160, "Hotel Theodore", "WiFi, coffee bar", "Seattle"),
        new(305, "Deluxe", 220, "W Seattle", "WiFi, fitness center, pet friendly", "Seattle"),

        // Las Vegas
        new(401, "Standard", 150, "Bellagio Hotel & Casino", "WiFi, casino, fountain view", "Las Vegas"),
        new(402, "Deluxe", 230, "The Venetian Resort", "WiFi, casino, gondola rides", "Las Vegas"),
        new(403, "Suite", 450, "Wynn Las Vegas", "WiFi, spa, golf course", "Las Vegas"),
        new(404, "Standard", 120, "Caesars Palace", "WiFi, casino, pools", "Las Vegas"),
        new(405, "Suite", 520, "ARIAL Resort & Casino", "WiFi, modern tech, dining", "Las Vegas"),
        new(406, "Deluxe", 290, "The Cosmopolitan of Las Vegas", "WiFi, balcony, nightlife", "Las Vegas"),
        new(407, "Standard", 110, "MGM Grand", "WiFi, lazy river, casino", "Las Vegas"),
        new(408, "Suite", 380, "Mandalay Bay", "WiFi, beach pool, aquarium", "Las Vegas"),

        // Ibiza
        new(501, "Deluxe", 340, "Ushuaïa Ibiza Beach Hotel", "WiFi, pool parties, stage view", "Ibiza"),
        new(502, "Suite", 620, "Ibiza Gran Hotel", "WiFi, spa, luxury casino", "Ibiza"),
        new(503, "Standard", 210, "Hard Rock Hotel Ibiza", "WiFi, beach access, live music", "Ibiza"),
        new(504, "Deluxe", 450, "Nobu Hotel Ibiza Bay", "WiFi, oceanfront, fine dining", "Ibiza"),
        new(505, "Standard", 190, "Pikes Ibiza", "WiFi, cocktail bar, boutique vibe", "Ibiza"),
        new(506, "Suite", 580, "Six Senses Ibiza", "WiFi, infinity pool, wellness center", "Ibiza"),
        new(507, "Deluxe", 310, "Destino Pacha Ibiza Resort", "WiFi, sunset view, DJ events", "Ibiza"),

        // Amsterdam
        new(601, "Standard", 195, "The Dylan Amsterdam", "WiFi, canal view, courtyard garden", "Amsterdam"),
        new(602, "Deluxe", 360, "Waldorf Astoria Amsterdam", "WiFi, historic canal palace, spa", "Amsterdam"),
        new(603, "Suite", 490, "Conservatorium Hotel", "WiFi, indoor pool, spa, museum district", "Amsterdam"),
        new(604, "Standard", 175, "Pulitzer Amsterdam", "WiFi, canal boat tour, terrace", "Amsterdam"),
        new(605, "Deluxe", 280, "W Amsterdam", "WiFi, rooftop pool, lounge", "Amsterdam"),
        new(606, "Standard", 150, "Hotel Okura Amsterdam", "WiFi, Michelin dining, spa", "Amsterdam"),
        new(607, "Deluxe", 310, "Sofitel Legend The Grand Amsterdam", "WiFi, spa, historic building", "Amsterdam"),

        // Paris
        new(701, "Suite", 750, "The Ritz Paris", "WiFi, spa, historic bar", "Paris"),
        new(702, "Deluxe", 580, "Le Meurice", "WiFi, Tuileries garden view, dining", "Paris"),
        new(703, "Standard", 290, "Hôtel Plaza Athénée", "WiFi, Eiffel tower view, spa", "Paris"),
        new(704, "Suite", 820, "Four Seasons Hotel George V", "WiFi, courtyard, 3 Michelin stars", "Paris"),
        new(705, "Standard", 220, "Mama Shelter Paris East", "WiFi, rooftop bar, modern design", "Paris"),

        // New York
        new(801, "Deluxe", 420, "The Plaza Hotel", "WiFi, Central Park view, champagne bar", "New York"),
        new(802, "Suite", 650, "The Carlyle, A Rosewood Hotel", "WiFi, live jazz, historic charm", "New York"),
        new(803, "Standard", 260, "The Standard, High Line", "WiFi, rooftop lounge, river view", "New York"),
        new(804, "Deluxe", 390, "1 Hotel Central Park", "WiFi, eco-friendly, fitness center", "New York"),
        new(805, "Suite", 540, "The NoMad Hotel", "WiFi, library bar, classic decor", "New York"),

        // Tokyo
        new(901, "Deluxe", 460, "Aman Tokyo", "WiFi, city panorama, traditional onsen", "Tokyo"),
        new(902, "Suite", 510, "Park Hyatt Tokyo", "WiFi, Shinjuku view, indoor pool", "Tokyo"),
        new(903, "Standard", 210, "Hotel Gracery Shinjuku", "WiFi, Godzilla view, central location", "Tokyo"),
        new(904, "Deluxe", 370, "The Ritz-Carlton Tokyo", "WiFi, Roppongi views, club lounge", "Tokyo"),
        new(905, "Standard", 185, "Hoshinoya Tokyo", "WiFi, hot spring, Japanese breakfast", "Tokyo"),

        // London
        new(1001, "Suite", 680, "The Savoy", "WiFi, Thames view, butler service", "London"),
        new(1002, "Deluxe", 520, "Claridge's", "WiFi, afternoon tea, art deco style", "London"),
        new(1003, "Standard", 240, "The Hoxton, Shoreditch", "WiFi, restaurant, vibrant lounge", "London"),
        new(1004, "Deluxe", 410, "The Langham London", "WiFi, spa, cocktail bar", "London"),
        new(1005, "Suite", 600, "The Shard Shangri-La", "WiFi, skyline infinity pool, skyline view", "London"),

        // Rome
        new(1101, "Deluxe", 360, "Hotel de Russie", "WiFi, terraced gardens, spa", "Rome"),
        new(1102, "Suite", 490, "Hassler Roma", "WiFi, Spanish Steps view, terrace", "Rome"),
        new(1103, "Standard", 210, "Hotel Eden", "WiFi, panoramic rooftop, central", "Rome"),
        new(1104, "Deluxe", 330, "The St. Regis Rome", "WiFi, historic ballroom, butler service", "Rome")
    ];
}
```

---

## Step 2: Add PDF skill support

**Goal:** Let the agent download a file from a URL and run a Python script against it, so it can read a PDF ticket instead of relying on the model to "imagine" its contents.

Copy `PdfSkillSupport.cs` from the completed sample as-is — it's infrastructure, not something you write by hand. It provides two things the agent will use:

- `DownloadFile(url, fileName)` — an `[Description]`-annotated function the agent can call as a tool. It validates the URL, normalizes GitHub "blob" links to raw content links, and saves the file into a sandboxed `work` folder.
- `RunPythonScriptAsync(...)` — not a tool itself, but the execution strategy that the agent *skill* below uses to actually run a `.py` script and capture its stdout/stderr.

You need to provide the skills to the agent. Therefore you need to have it available during runtime.
- First, create a `skills` folder in your project to hold the agent skill files.
- Copy the `pdf/` folder (containing `SKILL.md`, `REFERENCE.md`, `FORMS.md`, and the `scripts/*.py` files) into your this `skills` folder. This is an **agent skill**: a folder of instructions and scripts the agent can discover and load at runtime — `SKILL.md` tells the model when and how to use `scripts/extract_text.py` to pull text out of a PDF.
- Make sure the running app can access the skills as well. Copy the skills folder by copying this to the bin folder. Open the `csproj` file and add the following item group

```xml
<None Update="skills\**\*">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</None>
```
- Finally, make sure the Python scripts van be executed in your environment by running this command in your terminal

```bash
python3 -m venv /home/vscode/.venv
/home/vscode/.venv/bin/python -m pip install --upgrade pip
/home/vscode/.venv/bin/python -m pip install pypdf pdfplumber
export PATH="/home/vscode/.venv/bin:$PATH"
```

This way the AI Agent, knows where to find skills, and the skills know how to run Python scripts.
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
var chatclient = new OpenAI.OpenAIClient(
    new ApiKeyCredential(token),
    new OpenAI.OpenAIClientOptions { Endpoint = new Uri(new Uri(endpoint), "openai/v1/") })
    .GetResponsesClient()
    .AsIChatClient(model);

var agent = chatclient.AsHarnessAgent(new HarnessAgentOptions()
{
    HarnessInstructions = instructions,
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
var instructions = """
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
cancels the process. In each response, summarize the current status of both bookings.
""";
```

This spells out the exact skill call (`run_skill_script` + `scripts/extract_text.py`) so the model doesn't try the wrong script, and raises the exit condition to "both a hotel and a ride booked".

Update `BookingEvaluator.Instructions` and `EvaluateAsync` so the judge sees the evidence needed to determine whether the task is complete. Judging only `context.LastResponse.Text` is not sufficient: successful bookings appear in tool results, while customer replies can be supplied through `AskForUserInput`.

```csharp
private const string Instructions =
    "You are an evaluator for a travel-booking agent. You are given the customer's latest input, the agent's " +
    "tool activity, and the agent's latest response. The agent's task is to book a hotel room and a ride for " +
    "the customer. The customer already owns the event tickets; ticket purchases never need to be verified. " +
    "Set 'answered' to true in any of these cases: " +
    "(1) the tool activity shows both a hotel room and a ride were booked successfully - treat the booking " +
    "tools' success results as authoritative and do not demand confirmation numbers, stay dates, receipts, or " +
    "other details those tools do not return; " +
    "(2) the customer indicates they are done, satisfied, or wants to stop (for example 'I'm good', 'we are " +
    "good', 'stop', 'thanks', 'bye'), or cancels the process; " +
    "(3) the agent is blocked waiting on the customer, for example on an approval decision or information only " +
    "the customer can supply: looping again would only repeat the same question. " +
    "Set 'answered' to false only when booking work the agent can still perform on its own remains outstanding. " +
    "When false, use 'gapAnalysis' to explain what remains. " +
    "If structured output is unavailable, respond with VERDICT: DONE or VERDICT: MORE.";
```

Keep the existing early `ToolApprovalRequestContent` check in `EvaluateAsync`; it returns `Stop()` so the approval request reaches the caller, even when the response has no text. This yields control to the caller; it does not mean the booking is complete.

Pass a formatted evidence message to the evaluator instead of only the latest response text:

```csharp
var response = await _evaluatorAgent.RunAsync<EvalVerdict>(
    BuildEvidence(context), cancellationToken: cancellationToken).ConfigureAwait(false);
```

Add `BuildEvidence` to `BookingEvaluator`. It should include the text from `context.InitialMessages`, the latest response's function calls and results (correlating results to tool names by call ID), and `context.LastResponse.Text`. This lets the judge verify successful `BookRoom` and `BookARide` results and detect customer replies such as cancellation or satisfaction. Continue only when the agent can still perform booking work on its own; stop when it is blocked waiting for the customer rather than looping on the same question. The complete reference implementation is in `exercises/module4/completed/exercise-02/BookingEvaluator.cs`.

---

## Step 6: Stream responses and handle approvals

**Goal:** Replace the single blocking `RunAsync` call with a streaming loop that can react to approval requests, not just plain text answers.

Replace `LetAgentFindRide` and rename the method to `LetAgentFindRideAndHotel` with:

```csharp
    public async Task LetAgentFindRideAndHotel(IConfiguration config)
    {
        var question = """
I have tickets to Martin Garrix, you can find them here: https://raw.githubusercontent.com/vriesmarcel/vslive-2026-vegas-sk/main/CT4EB6AF_mobile_267842.pdf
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
                AgentResponsePrinter.PrintResponseUpdate(item);
                updates.Add(item);
            }

            input = CollectUserReply(updates.ToAgentResponse());
        }

        Console.WriteLine("******** Done ***********");
    }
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
- Otherwise, it prints a `you>` prompt and reads free text for a new turn. This is separate from the `AskForUserInput` tool, which reads input during a run.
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

This concludes Lab 4.2.
