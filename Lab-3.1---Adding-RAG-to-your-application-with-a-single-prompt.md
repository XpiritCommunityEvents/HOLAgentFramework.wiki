# Lab 3.1 - Adding RAG to your application with a single prompt

In this lab you will build a simple Retrieval-Augmented Generation (RAG) flow with Agent Framework. The exercise starter creates its `AIAgent` directly from an OpenAI Responses API client. You will load one venue policy and add it to the messages sent to that agent. The model can then combine its language capabilities with the supplied policy to give an answer grounded in GloboTicket's data.

This first version deliberately uses one complete, known document. In the next two labs you will replace that manual choice with document chunking, embeddings, a vector store, and semantic search.

> The exercises in this module use the standalone starter project in `exercises/module3/start/`. The completed reference is in `exercises/module3/completed/`.

## Prepare the Module 3 project

### Steps

1. In the **Solution Explorer**, right-click `exercises/module3/start/module-rag-start.slnx` and select **Switch Solution**. This sets the context to use this solution and enables you to use the debug command on the project. 

2. Open `appsettings.json` and ensure that the `Endpoint` value contains the correct Azure OpenAI resource name supplied by your instructor. Keep the configuration keys spelled exactly as below:

    ```json
    {
      "OpenAI": {
        "EmbeddingModel": "text-embedding-3-small",
        "Model": "gpt-6-luna",
        "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com",
        "ApiKey": "<set this in your user secrets>"
      }
    }
    ```

3. Right click the project in the **Solution Explorer** and select **Manage User Secrets**. This will open the `secrets.json` file where you can store your API key securely:

    ```json
    {
      "OpenAI": {
        "ApiKey": "<your-api-key>"
      }
    }
    ```
    if all is well it should already show your key, since all projects in the solution share the same user secrets.

4. Review `Program.cs`. The starter already loads the configuration, creates an `OpenAIClient`, gets its Responses client, and creates an `AIAgent` directly from it. It also validates the three settings used in this lab. The configured endpoint is the Azure resource root; `Program.cs` appends `/openai/v1/` for the Responses and embedding clients:

    The pinned OpenAI SDK requires a file-scoped `OPENAI001` suppression where `GetResponsesClient()` is used. Keep the disable directive at the top of `Program.cs` and restore it at the end of the file.
    The optional Module 3 `demo01` chat helper intentionally retains Chat Completions. The exercise's Responses API client is separate from the embedding calls, which continue to use `EmbeddingClient`.

    ```csharp
    var model = config["OpenAI:Model"] ?? throw new InvalidOperationException("OpenAI:Model is not configured.");
    var endpoint = config["OpenAI:Endpoint"] ?? throw new InvalidOperationException("OpenAI:Endpoint is not configured.");
    var token = config["OpenAI:ApiKey"] ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");

    var client = new OpenAI.OpenAIClient(
        new ApiKeyCredential(token),
        new OpenAI.OpenAIClientOptions { Endpoint = new Uri(new Uri(endpoint), "openai/v1/") });

    AIAgent agent = client.GetResponsesClient().AsAIAgent(
        options: new ChatClientAgentOptions
        {
            Name = "GloboTicketAssistant",
            ChatOptions = new ChatOptions
            {
                Instructions = "You are a helpful GloboTicket assistant."
            }
        },
        model: model);
    ```

> 💡 Note: in this exercise, we are going to use the data that is available in the folder  `../../../../datasets/venue-policies`. That path is relative to the Debug output directory, `bin/Debug/net10.0`. Run the application with the debugger, or use the terminal commands in the **Run the application** section below.

## Build RAG with one document

### Steps

1. Create a file named `ChatWithRag.cs` in the starter project and add the class below:

    ```csharp
    using System.Reflection;
    using Microsoft.Agents.AI;
    using Microsoft.Extensions.AI;

    namespace modulerag;

    public class ChatWithRag
    {
        private string policyPath = "";

        public ChatWithRag()
        {
            //Make sure it works on Linux and Windows
            var path = Assembly.GetExecutingAssembly().Location;
            Console.WriteLine($"Assembly path: {path}");

            //Point to the datasets directory containing the venue policies
            policyPath = Path.Combine(Path.GetDirectoryName(path) ?? string.Empty, "../../../../datasets/venue-policies/");
            Console.WriteLine($"Venue policy path: {policyPath}");
        }
    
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

3. in the same function we are now implementing the download of the policy document,and then pass it to the LLM together with the question.  Start by implementing the load of the text from the file and then pass this data to a function that we don't have yet called `GetResponseOnQuestion` that we pass in the agent, the question, and the policy context:

    ```csharp
    //Make sure it works on Linux and Windows
    var path = Assembly.GetExecutingAssembly().Location;
    Console.WriteLine($"Assembly path: {path}");

    //Point to the datasets directory containing the venue policies
    var policyPath = Path.Combine(Path.GetDirectoryName(path) ?? string.Empty, "../../../../datasets/venue-policies/");
    Console.WriteLine($"Venue policy path: {policyPath}");

    var policyContext = File.ReadAllText(Path.Combine(policyPath, "AFAS_Live.md"));
    var response = await GetResponseOnQuestion(agent, question, policyContext);

    Console.WriteLine("******** RESPONSE WITH ONE POLICY ***********");
    Console.WriteLine(response);
    ```

    In this first RAG implementation, you see that your application performs the retrieval step itself and it is dedicated to the question. 

4. Add `GetResponseOnQuestion` function to the same class and give it the following signature and implementation:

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

start a Debug session for `module-rag-start.csproj` by right clicking it and selecting `Debug` `new instance` from the context menu in the File  Explorer in VSCode. This will automatically set the working directory to `bin/Debug/net10.0`.

3. Verify that the response refers to the supplied AFAS Live policy. Try a different question about that venue and see whether the answer remains grounded in the document.

You now have a small RAG flow, but it loads an entire policy by a hard-coded filename. In Lab 3.2 you will prepare all venue policies for semantic retrieval by splitting them into useful chunks and storing their embeddings in a vector store.
