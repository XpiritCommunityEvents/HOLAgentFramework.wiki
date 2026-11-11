# Lab 1.1 - Connect to an LLM

In this lab, you will take the starter project in `exercises/module1/start/exercise-01` and turn it into a working console application that connects to an Azure AI Foundry model using the Azure AI Inference SDK's `ChatCompletionsClient`. You will store your API key securely with .NET User Secrets, load configuration from `appsettings.json`, and send your first request to the model.

This exercise intentionally demonstrates the Azure AI Inference SDK and its `/models` API using `ChatCompletionsClient`. Keep this provider-specific example as-is for comparison; later full-featured Azure OpenAI agent exercises use the Responses API instead.


> the API key is saved as a user secret (`OpenAI:ApiKey`) and never committed to source control

---

## Prerequisites

- You have been given the Azure AI Foundry endpoint name and API key by the proctors.
- The starter project is available at `exercises/module1/start/exercise-01`.
- The finished reference solution is available at `exercises/module1/completed/exercise-01` if you want to compare your result.

> Important: never paste the API key into source code or `appsettings.json`.

---

## Step 1: Open the starter project

**Goal:** Get familiar with the starter code before making changes.

1. Open the folder `exercises/module1/start/exercise-01` in Visual Studio Code or Visual Studio.
2. Open `Program.cs`. You will see that the starter project already builds a configuration object and reads the model and endpoint values.

A few things worth noticing:

- The `ConfigurationBuilder` stacks three sources: `appsettings.json`, .NET User Secrets, and environment variables. Each source can override the previous one, which is why the API key does not need to live in `appsettings.json` at all. It is layered in from user secrets at run time.

3. Open `appsettings.json`. It already contains the model and endpoint for the workshop; only the API key is missing:

   ```json
   {
     "OpenAI": {
       "Model": "gpt-6-luna",
       "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com/models"
     }
   }
   ```

---

## Step 2: Store the API key in user secrets

**Goal:** Make the API key available to the app without ever writing it to a file that could be committed to git.

Here you can find the API key for the Azure AI Foundry endpoint. https://go.xebia.ms/vslive-key-af

1. In your terminal window open the `exercises/module1/start/exercise-01` folder, and then run:

   ```powershell
   dotnet user-secrets set "OpenAI:ApiKey" "<api-key-from-proctors>" --project module-01-exercise-01.csproj
   ```

   This stores the key in the local .NET user-secrets store, keyed off the `UserSecretsId` in the `.csproj` file. It never touches source control.

   > Note: We did a "sneaky" trick here. User secrets are set on a project level. Because we have many different projects in both starter and completed sections, this means that you have to do this each and every time. We avoided this by giving the CSProjects the same guid. This way, all projects share the same user secrets store. This is **NOT RECOMMENDED** for production scenarios.

2. Confirm the secret was saved:

   ```powershell
   dotnet user-secrets list --project module-01-exercise-01.csproj
   ```

   You should see `OpenAI:ApiKey = <api-key-from-proctors>` in the output.

---

## Step 3: Run the starter app to validate configuration

**Goal:** Confirm configuration loads correctly before adding the call to the model.

1. Run the app:

   ```powershell
   dotnet run --project module-01-exercise-01.csproj
   ```

2. You should see the model name and endpoint printed to the console, for example:

   ```text
   Model: gpt-6-luna
   Endpoint: https://semantic-kernel-vslive.services.ai.azure.com/models
   ```

   If you see an exception instead, re-check the previous step — the most common cause is a missing or misspelled user secret.

---

## Step 4: Create the Azure AI client

**Goal:** Send a real chat completion request to the model.

1. Add the following code to the bottom of `Program.cs`, right after the two `Console.WriteLine` calls:

   ```csharp
   var client = new ChatCompletionsClient(
       new Uri(endpoint),
       new AzureKeyCredential(apiKey),
       new AzureAIInferenceClientOptions());
   ```

   This creates a `ChatCompletionsClient` from the `Azure.AI.Inference` package, pointed at your Azure AI Foundry endpoint and authenticated with the API key from user secrets.

2. Next, build the request. Add:

   ```csharp
   var requestOptions = new ChatCompletionsOptions()
   {
       Model = model,
       Messages =
       [
           new ChatRequestUserMessage("What are concerts and artists that are popular in San Diego. Make it short and concise")
       ]
   };
   ```

   `ChatCompletionsOptions` describes the request: which model to call and the list of messages in the conversation. Here there is a single user message, but this same `Messages` collection is what you will extend into multi-turn conversations in later labs.

3. Finally, send the request and print the result:

   ```csharp
   var response = await client.CompleteAsync(requestOptions);
   Console.WriteLine(response.Value.Content);
   ```

   `CompleteAsync` sends the request over the wire and awaits the model's response. `response.Value.Content` contains the generated text.

Your completed `Program.cs` should now match the file in `exercises/module1/completed/exercise-01/Program.cs`.

---

## Step 5: Run the app and verify the model responds

1. Run the app again:

   ```powershell
   dotnet run --project module-01-exercise-01.csproj
   ```

2. You should see the model and endpoint printed first, followed by a short, concise answer about concerts and artists popular in San Diego, generated by the model.

---

This concludes Lab 1.1.
