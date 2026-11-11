# Lab 1.3 - Multimodal Prompts with an AI Agent

In the previous labs you sent plain text prompts through the Azure AI Inference SDK or a raw Chat Completions HTTP request. In this lab you step up a level of abstraction: you will use the `Microsoft.Agents.AI` framework and the OpenAI Responses API client directly to create an **AI agent**, then send it a **multimodal** message that combines text and an image. The agent will look at a map image of the San Diego area and describe concerts and venues happening nearby.

The [Agent Framework Azure OpenAI guidance](https://learn.microsoft.com/agent-framework/integrations/by-component/model-providers/azure-openai) recommends the Responses client for full-featured agents; Chat Completions remains suitable when broad model compatibility or an existing integration is required. Labs 1.1 and 1.2 retain their distinct provider and protocol examples for comparison.

---

## Prerequisites

- You have completed Lab 1.1 and Lab 1.2 and have a working `OpenAI:ApiKey` user secret.
- You have the Azure AI Foundry endpoint and model name from the proctors.
- The starter at `exercises/module1/start/exercise-03` is a scaffold; build on it rather than creating a project from scratch. The finished reference solution is available at `exercises/module1/completed/exercise-03`.
- You need an image of a map to analyze. The reference solution uses `SanDiego-Area.png`, which is present in the start and completed exercise folder `SanDiego-Area.png`.

---

## Step 1: Open the project 

1. Open the start folder and open the project:

   ```pwsh
   cd exercises/module1/start/exercise-03
   ```

2. Set `appsettings.json` to the Azure resource-root endpoint. The OpenAI client below appends the Azure OpenAI-compatible `/openai/v1/` API base:

   ```json
   {
     "OpenAI": {
       "Model": "gpt-6-luna",
       "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com"
     }
   }
   ```

---

## Step 2: Write the agent instructions

**Goal:** Define what the agent's role is, so it interprets the image correctly.

Add the following prompt below the configuration code:

```csharp
string prompt =
    """
    You are an AI assistant that can give tips about a map. 
    The map is provided as an image as part of the user prompt.
    You need to analyze the image and give information about concerts and venues that happen in this area in the upcoming 3 months.
    Provide information about the concerts in the chat and add location details so I can set pins on this map with an image editing model.
    """;
```

This is the agent's system-level instructions — they set the persona and the task, independent of whatever the user sends in a specific message. Every message the agent processes will be interpreted through the lens of this prompt.

---

## Step 3: Load the image from disk
   
**Goal:** Read the map image into memory so it can be attached to a chat message.

First, take a look at the image `SanDiego-Area.png` in the exercise folder. This is a snapshot of the San Diego area. We will use this image to make the LLM get some venues in the neighborhood.

```csharp
string imagePath = File.Exists(Path.Combine(AppContext.BaseDirectory, "SanDiego-Area.png"))
    ? Path.Combine(AppContext.BaseDirectory, "SanDiego-Area.png")
    : "SanDiego-Area.png";

byte[] imageBytes = await File.ReadAllBytesAsync(imagePath);
```

The path check handles both `dotnet run` (where the working directory may differ from the output directory) and running the compiled binary directly, so the image is found either way. `File.ReadAllBytesAsync` loads the raw PNG bytes, which you will attach to the message in the next step.

---

## Step 4: Create the agent

**Goal:** Create an `AIAgent` directly from the OpenAI Responses client.

The pinned OpenAI SDK requires a file-scoped `OPENAI001` suppression for `GetResponsesClient()`. Add `#pragma warning disable OPENAI001` at the top of `Program.cs` and the matching `#pragma warning restore OPENAI001` at the end of that file.

```csharp
var openAIClient = new OpenAI.OpenAIClient(
    new ApiKeyCredential(apiKey),
    new OpenAI.OpenAIClientOptions
    {
        Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
    });

AIAgent agent = openAIClient.GetResponsesClient()
    .AsAIAgent(
        options: new ChatClientAgentOptions
        {
            Name = "GloboTicketAssistant",
            ChatOptions = new ChatOptions
            {
                Instructions = prompt
            }
        },
        model: model);
```

This creates an Azure-compatible OpenAI client at the resource's `/openai/v1/` base and uses its Responses client directly to create the `AIAgent`. The image-editing model mentioned in the prompt remains a separate service; this agent only analyzes the provided image.

---

## Step 5: Build a multimodal message

**Goal:** Send both text and an image to the agent in a single message.

```csharp
var message = new ChatMessage(ChatRole.User,
[
    new TextContent("Here is the image of the San Diego area:"),
    new DataContent(imageBytes, "image/png")
]);
```

A `ChatMessage` is normally built from plain text, but `Microsoft.Extensions.AI` models message content as a list of `AIContent` parts. Here the message contains two parts:

- `TextContent` — the textual part of the user's message.
- `DataContent` — the raw image bytes together with their MIME type (`image/png`), which the model can interpret directly. This is what makes the prompt "multimodal": text and image travel together in the same message.

---

## Step 6: Run the agent and print the result

**Goal:** Send the message to the agent and observe its analysis of the map.

```csharp
var result = await agent.RunAsync(message);
Console.WriteLine(result);
```

`RunAsync` sends the message (instructions + text + image) to the model and returns the agent's response, which you print directly to the console.

---

## Step 7: Run the app

1. Run the app:

   ```powershell
   dotnet run --project module-01-exercise-03.csproj
   ```

2. You should see the configured model and endpoint printed first, followed by the agent's analysis of the map — a description of concerts and venues in the San Diego area with location details, based on the instructions you gave it in Step 4.

