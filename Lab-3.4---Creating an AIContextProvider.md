# Lab 3.4 - Creating an AIContextProvider

In Lab 3.3 you built a working RAG flow by embedding the user question, retrieving the most relevant policy chunk, and manually injecting that text into the prompt. In this lab, you will refactor that pattern to use an `AIContextProvider` so the agent fetches the relevant policy context itself at runtime.

This lab starts from the completed solution in `exercises/module3/completed/exercise-01`. The ingestion and vector-store setup from that solution are already in place, so the focus here is on the actual refactor.

The chat agent uses the OpenAI Responses API directly through `OpenAIClient.GetResponsesClient().AsAIAgent(...)`. The Azure endpoint in this module is the resource root, so client construction appends `/openai/v1/`. Embeddings continue to use their separate `EmbeddingClient`; do not change that flow as part of this refactor.

## What changes

Instead of this flow:

1. Build a question embedding.
2. Search the vector store manually.
3. Compose a prompt with the retrieved policy text.
4. Send it to the agent.

you will move the retrieval logic into an `AIContextProvider` that runs as part of the agent pipeline. The agent still receives the user’s question, but the provider injects the correct policy information automatically.

## Create a context provider

### Steps

1. Add a new file named `RagContextProvider.cs`.

2. Implement a class that derives from `AIContextProvider` and overrides `ProvideAIContextAsync`.

    ```csharp
    using Microsoft.Agents.AI;
    using Microsoft.Extensions.AI;
    using Microsoft.Extensions.VectorData;

    namespace modulerag;

    internal sealed class RagContextProvider(
        VectorStoreCollection<ulong, PolicyFilePart> collection,
        IEmbeddingGenerator<string, Embedding<float>> embeddingGenerator,
        int topK = 5) : AIContextProvider
    {
        protected override async ValueTask<AIContext> ProvideAIContextAsync(InvokingContext context, CancellationToken cancellationToken = default)
        {
            var question = context.AIContext.Messages?.LastOrDefault(m => m.Role == ChatRole.User)?.Text;
            if (string.IsNullOrWhiteSpace(question))
            {
                return new AIContext();
            }

            var questionEmbedding = await embeddingGenerator.GenerateAsync(question, cancellationToken: cancellationToken);
            var searchResults = await collection.SearchAsync(questionEmbedding.Vector, top: topK, cancellationToken: cancellationToken).ToListAsync(cancellationToken);

            var policyContext = searchResults.Count > 0
                ? string.Join("\n\n", searchResults.Select(r => r.Record.Chunk))
                : "No information found";

            return new AIContext
            {
                Instructions = $"""
                    Always use the following venue policy information to answer the user's question.
                    ### Venue Policy
                    {policyContext}
                    """
            };
        }
    }
    ```

    This is the key refactor. The provider:

    - reads the latest user message from `context.AIContext.Messages`
    - creates an embedding for that message
    - searches the venue-policy vector store
    - returns the matching policy chunks as `AIContext.Instructions`

    The agent then sees those instructions as part of its runtime context without the application code manually composing the prompt.

## Wire the provider into the agent

### Steps

1. In `Program.cs`, create the provider after the vector store and embedding generator are initialized:

    ```csharp
    var ragContextProvider = new RagContextProvider(collection, embeddingGenerator);
    ```

2. Register it when creating the agent with `ChatClientAgentOptions`:

    The pinned OpenAI SDK requires a file-scoped `OPENAI001` suppression in `Program.cs`, from the top of the file through the final statement.

    ```csharp
    AIAgent agent = new OpenAI.OpenAIClient(
        new ApiKeyCredential(token),
        new OpenAI.OpenAIClientOptions
        {
            Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
        })
        .GetResponsesClient()
        .AsAIAgent(
            options: new ChatClientAgentOptions
            {
                Name = "Assistant",
                AIContextProviders = [ragContextProvider],
                ChatOptions = new ChatOptions
                {
                    Instructions = """
                        You are a digital assistant for GloboTicket, a concert ticketing company. You help customers with their ticket purchasing.
                        Tone: warm and friendly, but to the point. Do not make things up when you don't know the answer. Just tell the user that
                        you don't know the answer based on your knowledge.
                        Always use the venue policy information provided in your context.
                        """
                }
            },
            model: model);
    ```

    `AIContextProviders` tells the agent to invoke the retrieval logic before answering. This keeps the conversation code simpler and moves policy lookup into the agent model lifecycle.

## Simplify the chat method

### Steps

1. Update `ChatWithRag.RAG_with_memory` so it only asks the question and lets the provider do the retrieval.

    ```csharp
    public async Task RAG_with_memory(AIAgent agent)
    {
        var question =
            """
            I booked tickets for a concert tonight in venue AFAS Live!.
            I have this small black backpack, not big like for school, more like the mini
            festival type 😅. it just fits my wallet, a hoodie and a bottle of water.
            Is this allowed? 
            """;

        var response = await GetResponseOnQuestion(agent, question);

        Console.WriteLine("******** RESPONSE WITH MEMORY ***********");
        Console.WriteLine(response);
    }
    ```

2. Keep the helper method lightweight:

    ```csharp
    private async Task<string> GetResponseOnQuestion(AIAgent agent, string question)
    {
        AgentSession session = await agent.CreateSessionAsync();
        var result = await agent.RunAsync(question, session);
        return result.Text;
    }
    ```

    You no longer manually build a system message with policy text. The `AIContextProvider` adds that text at the right time in the agent pipeline.

## Final program flow

Your final `Program.cs` should look like this:

```csharp
#pragma warning disable OPENAI001
using CommunityToolkit.VectorData.InMemory;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.VectorData;
using modulerag;
using System.ClientModel;

var config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
    .AddUserSecrets<Program>()
    .AddEnvironmentVariables()
    .Build();

var model = config["OpenAI:Model"] ?? throw new InvalidOperationException("OpenAI:Model is not configured.");
var endpoint = config["OpenAI:EndPoint"] ?? throw new InvalidOperationException("OpenAI:EndPoint is not configured.");
var token = config["OpenAI:ApiKey"] ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");

var client = new OpenAI.Embeddings.EmbeddingClient(
    "text-embedding-3-small",
    new ApiKeyCredential(token),
    new OpenAI.OpenAIClientOptions
    {
        Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
    });

VectorStore vectorStore = new InMemoryVectorStore();
var collection = vectorStore.GetCollection<ulong, PolicyFilePart>("venue-policies");
await collection.EnsureCollectionExistsAsync();

var embeddingGenerator = client.AsIEmbeddingGenerator(defaultModelDimensions: 1536);

var chat = new ChatWithRag();
await chat.IngestDocuments(collection, embeddingGenerator);

var ragContextProvider = new RagContextProvider(collection, embeddingGenerator);

AIAgent agent = new OpenAI.OpenAIClient(
    new ApiKeyCredential(token),
    new OpenAI.OpenAIClientOptions
    {
        Endpoint = new Uri(new Uri(endpoint), "openai/v1/")
    })
    .GetResponsesClient()
    .AsAIAgent(
        options: new ChatClientAgentOptions
        {
            Name = "Assistant",
            AIContextProviders = [ragContextProvider],
            ChatOptions = new ChatOptions
            {
                Instructions = """
                    You are a digital assistant for GloboTicket, a concert ticketing company. You help customers with their ticket purchasing.
                    Tone: warm and friendly, but to the point. Do not make things up when you don't know the answer. Just tell the user that
                    you don't know the answer based on your knowledge.
                    Always use the venue policy information provided in your context.
                    """
            }
        },
        model: model);

await chat.RAG_with_memory(agent);
#pragma warning restore OPENAI001
```

## Run and verify

### Steps

1. Build and run the app.
2. Confirm the venue policies are still ingested and the question is answered.
3. Check that the answer references the retrieved venue policy, even though the code no longer manually injects the text into the prompt.

The important change is not the model output itself; it is that retrieval is now part of the agent’s execution flow through `AIContextProvider`.

