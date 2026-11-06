# Lab 1.1 — Connect to an LLM

## 1. Purpose

This lab establishes the baseline configuration required to connect a .NET console application to an Azure AI Foundry model by using the `ChatCompletionsClient`. The objective is to secure the API key in .NET User Secrets, load configuration from `appsettings.json`, and issue a first successful model request.

> The API key must be stored as a user secret (`OpenAI:ApiKey`) and must not be committed to source control.

## 2. Scope

This procedure applies to the starter project located at `exercises/module1/start/exercise-01` and the corresponding reference solution at `exercises/module1/completed/exercise-01`.

This lab covers:

- configuration loading
- secure secret management
- Azure AI Foundry client creation
- request construction
- response validation

This lab does not cover production secret management, deployment, or advanced conversation handling.

## 3. Prerequisites

The following items are required before beginning this procedure:

- Azure AI Foundry endpoint details and API key provided by the proctors
- access to the starter project at `exercises/module1/start/exercise-01`
- Visual Studio Code or Visual Studio installed
- .NET SDK available on the local machine

> Important: never paste the API key into source code or into `appsettings.json`.

## 4. Required Configuration

The starter project already builds a configuration object and reads the model and endpoint values from the local configuration sources.

The `ConfigurationBuilder` loads values from the following sources in order:

1. `appsettings.json`
2. .NET User Secrets
3. environment variables

This layered approach allows the API key to be provided at runtime without being written to a file that could be committed to Git.

Open `appsettings.json` and confirm that it contains the model and endpoint values:

```json
{
  "OpenAI": {
    "Model": "gpt-6-luna",
    "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com/models"
  }
}
```

## 5. Procedure

### 5.1 Open the starter project

1. Open the folder `exercises/module1/start/exercise-01` in Visual Studio Code or Visual Studio.
2. Open `Program.cs`.
3. Review the existing code to confirm that the startup configuration is already present.

The application should already be preparing for the model connection by reading configuration values for the endpoint and model.

### 5.2 Store the API key in user secrets

1. Open a terminal in the `exercises/module1/start/exercise-01` folder.
2. Run the following command:

   ```powershell
   dotnet user-secrets set "OpenAI:ApiKey" "<api-key-from-proctors>" --project module-01-exercise-01.csproj
   ```

3. Confirm that the secret was written successfully:

   ```powershell
   dotnet user-secrets list --project module-01-exercise-01.csproj
   ```

Expected result: the output includes `OpenAI:ApiKey = <api-key-from-proctors>`.

> Note: user secrets are stored per project using the `UserSecretsId` from the project file. This workshop intentionally reuses the same GUID across multiple projects so the same local secret can be shared across exercises. This is not recommended for production scenarios.

### 5.3 Validate the configuration

1. Run the application:

   ```powershell
   dotnet run --project module-01-exercise-01.csproj
   ```

2. Confirm that the output includes the model name and endpoint.

Example output:

```text
Model: gpt-6-luna
Endpoint: https://semantic-kernel-vslive.services.ai.azure.com/models
```

If an exception is raised, review the previous step and confirm that the user secret is present and spelled correctly.

### 5.4 Create the Azure AI client

Add the following code to the end of `Program.cs`, immediately after the two `Console.WriteLine` statements:

```csharp
var client = new ChatCompletionsClient(
    new Uri(endpoint),
    new AzureKeyCredential(apiKey),
    new AzureAIInferenceClientOptions());
```

This creates a `ChatCompletionsClient` from the `Azure.AI.Inference` package and authenticates it to the Azure AI Foundry endpoint by using the API key stored in User Secrets.

### 5.5 Construct the request

Add the following request object to the application:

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

The `ChatCompletionsOptions` object describes the model to call and the list of messages in the conversation. In this lab there is a single user message, but the same `Messages` collection can be extended to multi-turn conversations in later labs.

### 5.6 Send the request and display the result

Add the following final code:

```csharp
var response = await client.CompleteAsync(requestOptions);
Console.WriteLine(response.Value.Content);
```

This sends the request to the model and prints the generated response to the console.

The completed `Program.cs` should match the reference file at `exercises/module1/completed/exercise-01/Program.cs`.

## 6. Validation

Run the app again:

```powershell
dotnet run --project module-01-exercise-01.csproj
```

The expected result is:

1. the model name and endpoint are printed first
2. a short, concise answer about concerts and artists popular in San Diego is printed by the model

If the application completes without error and the response is returned, the lab is complete.

## 7. Completion Criteria

The task is complete when all of the following conditions are satisfied:

- the API key is held only in .NET User Secrets
- the application loads the model and endpoint values successfully
- a `ChatCompletionsClient` is created with the Azure AI Foundry endpoint
- a request is sent to the model
- the generated response is printed to the console

## 8. Outcome

This lab confirms that the application can successfully authenticate to Azure AI Foundry and issue an LLM completion request. The resulting configuration pattern is the foundation for subsequent labs that extend the app with multi-turn conversations, tool calling, and retrieval-augmented generation.

---

This concludes Lab 1.1.
