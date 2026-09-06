# Lab 3.3 - Using the vector store for semantic search

In Lab 3.2 you converted the venue policies into embedded `PolicyFilePart` records and loaded them into an in-memory vector store. Now you will use that store for retrieval: generate an embedding for a question, find the closest policy chunk, and pass that chunk to your Agent Framework agent as grounded context.

This is semantic search. The vector comparison is based on meaning rather than exact words, so a question about a "small bag" can retrieve a policy section that talks about a "mini backpack" even when the wording is different.

## Retrieve context for the question

### Steps

1. Continue with the `exercises/module3/start` project from Lab 3.2.

2. In `ChatWithRag.cs`, remove `RAG_with_single_prompt` and replace it with `RAG_with_memory`:

    ```csharp
    public async Task RAG_with_memory(
        AIAgent agent,
        VectorStoreCollection<ulong, PolicyFilePart> collection,
        IEmbeddingGenerator<string, Embedding<float>> embeddingGenerator)
    {
        var question =
            """
            I booked tickets for a concert tonight in venue AFAS Live!.
            I have this small black backpack, not big like for school, more like the mini
            festival type 😅. it just fits my wallet, a hoodie and a bottle of water.
            Is this allowed?
            """;

        var questionEmbedding = await embeddingGenerator.GenerateAsync(question);
        var searchResult = await collection.SearchAsync(questionEmbedding.Vector, top: 1).ToListAsync();
        var policyContext = searchResult.FirstOrDefault()?.Record?.Chunk ?? "No information found";
        var response = await GetResponseOnQuestion(agent, question, policyContext);

        Console.WriteLine("******** RESPONSE WITH MEMORY ***********");
        Console.WriteLine(response);
    }
    ```

    This method performs the complete RAG sequence:

    1. `GenerateAsync` converts the question into a vector using the same embedding model as the policy chunks.
    2. `SearchAsync` returns the closest record in the `venue-policies` collection.
    3. The retrieved `Chunk` becomes `policyContext`.
    4. `GetResponseOnQuestion` adds that context to the agent session and returns the agent's answer.

    When search returns no record, the fallback text makes the missing context explicit to the agent.

3. Keep the `GetResponseOnQuestion` implementation from Lab 3.1. Its final form should be:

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

## Ask a question across venues

The first search requests only the single best chunk because the question names AFAS Live. You can also retrieve more chunks when a question compares policies across venues.

### Steps

1. Add `AskVenueQuestion` to `ChatWithRag`:

    ```csharp
    public async Task AskVenueQuestion(
        AIAgent agent,
        VectorStoreCollection<ulong, PolicyFilePart> collection,
        IEmbeddingGenerator<string, Embedding<float>> embeddingGenerator)
    {
        const string question = "Which venue allows a backpack?";

        var questionEmbedding = await embeddingGenerator.GenerateAsync(question);
        var searchResult = await collection.SearchAsync(questionEmbedding.Vector, top: 50).ToListAsync();
        var policyContext = string.Join("\n\n", searchResult.Select(result => result.Record.Chunk));
        var response = await GetResponseOnQuestion(agent, question, policyContext);

        Console.WriteLine("******** RESPONSE WITH MEMORY ***********");
        Console.WriteLine(response);
    }
    ```

    This version joins the returned chunks so the agent can compare multiple venue policies. Increasing `top` also sends more context to the model, so choose that value carefully in a production application.

2. At the bottom of `Program.cs`, replace the Lab 3.2 calls with the final block:

    ```csharp
    var chat = new ChatWithRag();

    await chat.IngestDocuments(collection, embeddingGenerator);
    await chat.RAG_with_memory(agent, collection, embeddingGenerator);
    // await chat.AskVenueQuestion(agent, collection, embeddingGenerator);
    ```

    Keep the ingestion call. `InMemoryVectorStore` does not persist its collection between processes; `IngestDocuments` reloads the cached records and upserts them each time the application starts.

3. Build and run from the Debug output directory:

    ```pwsh
    dotnet build ./module-rag-start.csproj
    Push-Location ./bin/Debug/net10.0
    dotnet ./module-rag-start.dll
    Pop-Location
    ```

4. Verify that the console first reports imported or cached venue-policy records, followed by:

    ```text
    ******** RESPONSE WITH MEMORY ***********
    ```

    The answer should discuss the AFAS Live policy that was retrieved for the backpack question. The exact wording is model-generated and can vary.

5. Comment out `RAG_with_memory`, uncomment `AskVenueQuestion`, and run the application again. Inspect how the agent combines the chunks retrieved for the broader question. Restore the final call block shown above when you are finished.

## Check the completed state

Your starter project should now have the same functional end state as `exercises/module3/completed`:

- `Program.cs` creates the `AIAgent`, embedding client, `InMemoryVectorStore`, typed collection, and embedding generator. It ingests the records and calls `RAG_with_memory`.
- `PolicyFilePart.cs` defines the vector-store schema with a 1,536-dimensional embedding.
- `ChatWithRag.cs` contains `RAG_with_memory`, `AskVenueQuestion`, `IngestDocuments`, `GetResponseOnQuestion`, and `GetFileListOfPolicyDocuments`.
- The temporary `RAG_with_single_prompt` method from Lab 3.1 is removed.

This concludes Lab 3.3. You have built a complete Agent Framework RAG flow using Microsoft.Extensions.AI embeddings, structured Markdown chunking, semantic vector search, and retrieved context.
