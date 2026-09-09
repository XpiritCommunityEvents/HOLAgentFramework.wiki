# Lab 3.1 - Adding RAG to your application with a single prompt

In this lab you will build a simple Retrieval-Augmented Generation (RAG) flow with Agent Framework. You will load one venue policy and add it to the messages sent to an agent. The model can then combine its language capabilities with the supplied policy to give an answer grounded in GloboTicket's data.

This first version deliberately uses one complete, known document. In the next two labs you will replace that manual choice with document chunking, embeddings, a vector store, and semantic search.

> The exercises in this module use the standalone starter project in `exercises/module3/start/`. The completed reference is in `exercises/module3/completed/`.

## Prepare the Module 3 project

### Steps

1. In the **Solution Explorer**, right-click `exercises/module3/start/module-rag-start.slnx` and select **Open Solution**.

2. Open `appsettings.json` and replace `[[foundryname]]` with the Azure OpenAI resource name supplied by your instructor. Keep the configuration key spelled exactly as `Endpoint`:

    ```json
    {
      "OpenAI": {
        "EmbeddingModel": "text-embedding-3-small",
        "Model": "gpt-4o",
        "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com",
        "ApiKey": "<set this in your user secrets>"
      }
    }
    ```

3. From the starter project directory, store the API key in .NET User Secrets. Replace `<key>` with the value supplied to you:

    ```pwsh
    cd exercises/module3/start
    dotnet user-secrets set "OpenAI:ApiKey" "<key>" --project ./module-rag-start.csproj
    ```

    Do not put the real key in `appsettings.json` or commit it to version control.

4. Review `Program.cs`. The starter already loads the configuration, creates an OpenAI `ChatClient`, adapts it to `IChatClient`, and then creates an `AIAgent`. It also validates the three settings used in this lab:

    ```csharp
    var model = config["OpenAI:Model"] ?? throw new InvalidOperationException("OpenAI:Model is not configured.");
    var endpoint = config["OpenAI:Endpoint"] ?? throw new InvalidOperationException("OpenAI:Endpoint is not configured.");
    var token = config["OpenAI:ApiKey"] ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");
    ```

> 💡 The code in the checked-in exercise uses `../../../../datasets/venue-policies`. That path is relative to the Debug output directory, `bin/Debug/net10.0`. Run the application with the debugger, or use the terminal commands in the **Run the application** section below.

## Build RAG with one document

### Steps

1. Create a file named `ChatWithRag.cs` in the starter project and add the class below:

    ```csharp
    using Microsoft.Agents.AI;
    using Microsoft.Extensions.AI;

    namespace modulerag;

    public class ChatWithRag
    {
    }
    ```

2. Add a method named `RAG_with_single_prompt` to `ChatWithRag`. Start with a question whose correct answer requires a venue policy:

    ```csharp
    public async Task RAG_with_single_prompt(AIAgent agent)
    {
        var question =
            """
            I booked tickets for a concert tonight in venue AFAS Live!.
            I have this small black backpack, not big like for school, more like the mini
            festival type 😅. it just fits my wallet, a hoodie and a bottle of water.
            Is this allowed?
            """;
    }
    ```

    A model can produce a plausible answer to this question from its general knowledge, but that answer is not necessarily based on the current AFAS Live policy.

3. Still inside `RAG_with_single_prompt`, load the relevant Markdown document and pass it to a helper method together with the question:

    ```csharp
    var policyContext = File.ReadAllText("../../../../datasets/venue-policies/AFAS_Live.md");
    var response = await GetResponseOnQuestion(agent, question, policyContext);

    Console.WriteLine("******** RESPONSE WITH ONE POLICY ***********");
    Console.WriteLine(response);
    ```

    In this first RAG implementation, your application performs the retrieval step itself: it selects and reads the complete `AFAS_Live.md` file.

4. Add `GetResponseOnQuestion` to the same class:

    ```csharp
    private static async Task<string> GetResponseOnQuestion(AIAgent agent, string question, string policyContext)
    {
        var systemMessage = $"""
            You are a helpful assistant that answers questions from people that go to a concert and have questions about the venue.
            Always use the policy information provided in the prompt.
            ### Venue Policy
            {policyContext}
            """;

        var session = await agent.CreateSessionAsync();
        session.SetInMemoryChatHistory(
        [
            new ChatMessage(ChatRole.System, systemMessage),
            new ChatMessage(ChatRole.User, question)
        ]);

        var result = await agent.RunAsync(session);
        return result.Text;
    }
    ```

    The policy is placed in a system message and the question in a user message. `SetInMemoryChatHistory` supplies both messages to the new agent session, and `RunAsync` returns the grounded response.

5. Add the Module 3 namespace at the top of `Program.cs`:

    ```csharp
    using modulerag;
    ```

6. Replace the starter comment at the end of `Program.cs` with this call:

    ```csharp
    await new ChatWithRag().RAG_with_single_prompt(agent);
    ```

## Run the application

### Steps

1. Build the project from `exercises/module3/start`:

    ```pwsh
    dotnet build ./module-rag-start.csproj
    ```

2. Start it from the Debug output directory so the dataset path resolves exactly as written:

    ```pwsh
    Push-Location ./bin/Debug/net10.0
    dotnet ./module-rag-start.dll
    Pop-Location
    ```

    Alternatively, start a Debug session for `module-rag-start.csproj` in the Solution Explorer with its working directory set to `bin/Debug/net10.0`.

3. Verify that the response refers to the supplied AFAS Live policy. Try a different question about that venue and see whether the answer remains grounded in the document.

You now have a small RAG flow, but it loads an entire policy by a hard-coded filename. In Lab 3.2 you will prepare all venue policies for semantic retrieval by splitting them into useful chunks and storing their embeddings in a vector store.
