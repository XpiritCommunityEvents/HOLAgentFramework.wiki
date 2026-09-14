# Lab 2.3 - Agent Skills and PDF Processing

In this lab, you will extend the Agent Skills integration so a skill can work with a PDF supplied by the user. The skill instructions and Python scripts are already provided in `exercises/module2/start/skills/pdf`; the exercise is to wire the skill into the agent and provide the application capabilities it needs.

Continue from the previous lab. The completed state is `exercises/module2/completed/exercise-03`.

## Prepare the PDF skill

Install the Python packages used by the supplied scripts:

```pwsh
python -m pip install pypdf pdfplumber
```

Review `skills/pdf/SKILL.md` to understand which PDF operations the skill supports. Do not recreate the supplied skill files.

## Add the download tool

Expose `PdfSkillSupport.DownloadFile` as an `AITool` and add it to the agent's tools. This lets the agent download a PDF from a public HTTP or HTTPS URL into the application's working directory before asking the PDF skill to process it.

The supplied support class handles URL validation, GitHub blob URL normalization, file-name sanitization, download limits, and the working directory. Use it rather than duplicating that plumbing.

## Run skill scripts

Configure `AgentSkillsProvider` with:

- The application's `skills` directory.
- `PdfSkillSupport.RunPythonScriptAsync` as the script runner.
- Skill approval settings appropriate for the workshop. Keep loading approval enabled, and use the supplied settings for reading resources and running the trusted scripts.
- Detailed errors enabled so missing Python dependencies or script failures are visible.

Register the provider in `ChatClientAgentOptions.AIContextProviders` and keep the existing music skill available.

## Try the PDF workflow

Run the application and provide a public PDF URL, such as the supplied Martin Garrix ticket example. Ask the assistant to inspect the ticket. Approve skill loading when prompted and verify that the PDF skill downloads and extracts information from the document.

This concludes lab 2.3.
