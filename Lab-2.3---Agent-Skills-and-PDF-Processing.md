# Lab 2.3 - Agent Skills and PDF Processing

In this lab, you will implement the Agent Skills integration so a skill can work with a PDF supplied by the user. The skill instructions and Python scripts are already provided in `exercises/module2/start/skills/pdf`; the exercise is to wire the skill into the agent and provide the application capabilities it needs.

Continue from the previous lab. The starter project already contains `PdfSkillSupport.cs`, the PDF skill instructions, and the Python scripts. Do not recreate those files. The completed state is `exercises/module2/completed/exercise-03`.

## Prepare the PDF skill

Install the Python packages used by the supplied scripts:

```pwsh
python -m pip install pypdf pdfplumber
```

Review `skills/pdf/SKILL.md` to understand which PDF operations the skill supports. Do not recreate the supplied skill files or `PdfSkillSupport.cs`; that support class is provided for you.

## Add the download tool

Add this entry to the existing `tools` list in `Program.cs`:

```csharp
AIFunctionFactory.Create(PdfSkillSupport.DownloadFile)
```

For example, the list should still contain the tools from Lab 2.2 and now include:

```csharp
List<AITool> tools =
[
    // Existing discount and approval tools...
    AIFunctionFactory.Create(PdfSkillSupport.DownloadFile)
];
```

This lets the agent download a PDF from a public HTTP or HTTPS URL into the application's working directory before asking the PDF skill to process it. The supplied support class handles URL validation, GitHub blob URL normalization, file-name sanitization, download limits, and the working directory.

## Run skill scripts

Replace the simple `AgentSkillsProvider` from Lab 2.1 with this configured provider:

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

Add it in `ChatClientAgentOptions.AIContextProviders`:

```csharp
AIContextProviders =
[
    new MyContextProvider(),
    skillsProvider
],
```

Note: the `MyContextProvider` can be removed if you're annoyed by the Pirate talk.

Loading approval remains enabled, while the supplied workshop configuration allows the trusted skill scripts and resources to run without an extra prompt. Detailed errors make missing Python dependencies or script failures visible.

## Try the PDF workflow

Run the application and paste a public PDF URL into a prompt, for example:

```text
I have tickets to Martin Garrix. You can find them here:
https://github.com/vriesmarcel/vslive-2026-vegas-sk/blob/main/CT4EB6AF_mobile_267842.pdf
Please inspect the ticket and tell me the artist, venue, date, and ticket number.
```

Approve skill loading when prompted. Verify that the agent downloads the PDF and uses the PDF skill to extract information from it.

This concludes lab 2.3.
