# Lab 2.3 - Agent Skills and PDF Processing

In this lab, you will implement the Agent Skills integration so a skill can work with a PDF supplied by the user. The skill instructions and Python scripts are already provided in `exercises/module2/start/skills/pdf`; the exercise is to wire the skill into the agent and provide the application capabilities it needs.

Continue from the previous lab. The starter project already contains `PdfSkillSupport.cs`, the PDF skill instructions, and the Python scripts. Do not recreate those files. The completed state is `exercises/module2/completed/exercise-03`.

The agent continues to be created from the `responsesClient` of the OpenAI Responses API, as configured in Lab 2.1. Skills and function tools in this lab are Agent Framework features; they do not require replacing the model client.

## Inspect the PDF skill

**Goal:** Understand what a "skill" is before wiring one in — a self-contained package of instructions and scripts the agent can load and run, rather than a single C# function like the tools from Lab 2.2.

Review `skills/pdf/SKILL.md` to understand which PDF operations the skill supports. Also have a look at the other files in the PDF skill package. Finally, have a look at `PdfSkillSupport.cs`, which implements script execution logic for the Python scripts; that support class is provided for you.

A skill package like this typically bundles natural-language instructions (`SKILL.md`) telling the model what the skill can do and when to use it, alongside actual executable scripts that do the real work (here, Python scripts that manipulate PDFs). The agent reads the instructions to decide *when* to reach for the skill, and then relies on your application to actually run the scripts, which is what `PdfSkillSupport.cs` provides.

## Add the download tool

**Goal:** Give the agent a way to fetch a PDF from a URL the user provides, so there is a real local file for the PDF skill to operate on.

Add this entry to the existing `tools` list in `Program.cs`:

```csharp
AIFunctionFactory.Create(PdfSkillSupport.DownloadFile)
```

For example, the list should still contain the tools from Lab 2.2 and now include:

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
        "Get the current date and time in UTC.")),
    AIFunctionFactory.Create(PdfSkillSupport.DownloadFile)
];
```

This lets the agent download a PDF from a public HTTP or HTTPS URL into the application's working directory before asking the PDF skill to process it. The supplied support class handles URL validation, GitHub blob URL normalization, file-name sanitization, download limits, and the working directory.

Notice the pattern: `DownloadFile` is registered exactly like the tools in Lab 2.2, using the same `AIFunctionFactory.Create(...)`. Skills and tools are complementary — the download tool bridges the gap between "the user mentioned a URL" and "there is a file on disk the skill can open."

## Run skill scripts

**Goal:** Register the PDF skill itself with the agent, and control how much the skill is allowed to do without asking for permission first.

Underneath the `tools` list (and before the agent is created), create an `AgentSkillsProvider` with the following settings:

```csharp
var skillsPath = Path.Combine(AppContext.BaseDirectory, "skills");
using var skillsProvider = new AgentSkillsProvider(
    skillsPath,
    options: new AgentSkillsProviderOptions
    {
        DisableLoadSkillApproval = false,
        DisableRunSkillScriptApproval = true,
        DisableReadSkillResourceApproval = true,
        IncludeDetailedErrors = true
    },
    scriptRunner: PdfSkillSupport.RunPythonScriptAsync);
```

- `skillsPath` points at the `skills` folder next to the compiled application, where `AgentSkillsProvider` looks for skill packages such as the PDF skill you inspected above.
- `AgentSkillsProvider` is itself an `AIContextProvider` (the same extensibility point you used for `MyContextProvider` in Lab 2.1), but a built-in one supplied by the framework specifically for discovering and running skills.
- The three `Disable*Approval` flags each gate a different action: loading a skill package, running one of its scripts, and reading one of its resource files. Setting `DisableLoadSkillApproval = false` means the user is still asked to confirm before a skill is loaded for the first time, while leaving the other two `true` lets an already-approved skill run its scripts and read its files without further prompts — useful once you trust the skill's contents.
- `IncludeDetailedErrors = true` surfaces the underlying error (for example, a missing Python package) instead of a generic failure message, which is helpful while you are debugging the integration.
- `scriptRunner: PdfSkillSupport.RunPythonScriptAsync` tells the provider *how* to actually execute a skill's scripts — in this case, by shelling out to Python using the logic already implemented in `PdfSkillSupport.cs`.

Add it in `ChatClientAgentOptions.AIContextProviders`, next to `Name`:

```csharp
AIContextProviders = [skillsProvider],
```

Multiple context providers can be combined in this list; each one contributes its own instructions and messages (or, in the skills provider's case, the ability to load and run skills) to every agent run. The completed exercise registers only `skillsProvider`; if you still have `new MyContextProvider()` from Lab 2.1 in the list, remove it (or keep it if you like the pirate talk).

In the snippet above, skill Loading approval remains enabled, while the sample code allows the trusted skill scripts and resources to run without an extra prompt. Detailed errors make missing Python dependencies or script failures visible.

## Make sure the PDF skill can execute
The PDF skill uses Python scripts to actually do the work. The Devcontainer has Python installed including 2 packages required by the PDF skill. Without these packages, the skill cannot work.

Execute these lines in the same terminal window to ensure the packages are installed and added to the PATH.

```pwsh
python3 -m venv /home/vscode/.venv
/home/vscode/.venv/bin/python -m pip install --upgrade pip
/home/vscode/.venv/bin/python -m pip install pypdf pdfplumber
export PATH="/home/vscode/.venv/bin:$PATH"
```

## Try the PDF workflow

**Goal:** See the download tool and the PDF skill work together end to end, from a URL in a chat message to extracted ticket details.

Run the application and paste a public PDF URL into a prompt, for example:

```text
I have tickets to Martin Garrix. You can find them here:  

https://raw.githubusercontent.com/vriesmarcel/vslive-2026-vegas-sk/main/CT4EB6AF_mobile_267842.pdf
  
Please inspect the ticket and tell me the artist, venue, date, and ticket number.
```

Approve skill loading when prompted. Verify that the agent downloads the PDF and uses the PDF skill to extract information from it.

Under the hood, several pieces you added across this lab cooperate in one run: the model recognizes the URL and calls the `DownloadFile` tool to save the PDF locally, the `AgentSkillsProvider` offers the PDF skill's instructions so the model knows it can now inspect that file, and — once you approve loading the skill — its Python scripts (executed through `PdfSkillSupport.RunPythonScriptAsync`) read the PDF and return the extracted details for the model to summarize.

This concludes lab 2.3.
