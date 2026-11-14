# Lab 1.2 - Inspecting the Raw HTTP Traffic to an LLM

In Lab 1.1 you called an Azure AI Foundry model through the `Azure.AI.Inference` SDK. That SDK hides a lot of detail: it builds the HTTP request, adds headers, serializes the messages to JSON, and parses the response for you. In this lab you will use plain `HttpClient` to inspect a separate OpenAI-compatible Chat Completions request — its headers, JSON payload, and raw JSON response.

This exercise intentionally sends a raw Chat Completions request to make that wire format observable. The separate Module 1 `demo04` also retains raw Chat Completions. These are protocol-inspection examples, not general application-integration patterns; follow the API and SDK choices described by the later Agent Framework exercises.

---

## Prerequisites

- You have completed Lab 1.1 and have a working `OpenAI:ApiKey` user secret.
- You have the Azure AI Foundry endpoint and model name from the proctors.
- The finished reference solution is available at `exercises/module1/completed/exercise-02` if you want to compare your result. There is no starter project for this exercise — you will build it from scratch, reusing what you learned in Lab 1.1.

---

## Step 1: Create the project

**Goal:** Set up a new console project for this exercise.

1. Open the `exercises/module1/start/exercise-02` folder. 


2. Update the appsettings.json file to point at the chat-completions REST endpoint.

The SDK in Lab 1.1 accepted a base endpoint and built the full request path internally. Because you are now calling the REST API yourself, `appsettings.json` needs to point directly at the `chat/completions` route:

```json
{
  "OpenAI": {
    "Model": "gpt-6-luna",
    "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com/openai/v1/chat/completions"
  }
}
```

## Step 2: Add a logging HTTP handler

**Goal:** See the exact request and response payloads that travel between your app and the model, without attaching a network sniffer.

1. Take a look at the new file `LoggingHandler.cs`.

A `DelegatingHandler` sits in the middle of the `HttpClient` pipeline. It reads and prints the outgoing request before forwarding it with `base.SendAsync(...)`, and it reads and pretty-prints the response body before returning it back up the call chain. Nothing about the actual request/response is altered . This handler is purely observational.

---

## Step 3: Build the HttpClient and add authentication

**Goal:** Wire the logging handler into an `HttpClient` and authenticate with the API key.

Add the following to `Program.cs`, right after the two `Console.WriteLine` calls:

```csharp
var httpClient = new HttpClient(new LoggingHandler(new HttpClientHandler()));

httpClient.DefaultRequestHeaders.Add("api-key", apiKey);
httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
```

- `new HttpClient(new LoggingHandler(new HttpClientHandler()))` wraps the default handler with your logging handler, so every request made through this client is logged.
- The Azure AI Foundry endpoint expects the API key on the `api-key` header rather than as a bearer token — this line adds it to every outgoing request.
- The `Accept` header tells the service you expect a JSON response.

---

## Step 4: Build the chat-completions request body by hand

**Goal:** Understand the shape of the JSON payload the REST API expects, since the SDK is no longer building it for you.

Add:

```csharp
var requestBody = new
{
    model,
    messages = new[]
    {
        new
        {
            role = "user",
            content = "What is the weather in San Diego?"
        }
    },
    max_completion_tokens = 500
};
```

This anonymous object mirrors the OpenAI-compatible chat-completions schema:

- `model` — which deployment/model to use.
- `messages` — an array of role/content pairs; `user` here represents the prompt from the caller.
- `max_completion_tokens` — caps how long the generated response can be.

---

## Step 5: Send the request and read the response

**Goal:** Serialize the request, post it to the endpoint, and read back the raw response body.

Add:

```csharp
using var content = new StringContent(
    JsonSerializer.Serialize(requestBody),
    Encoding.UTF8,
    "application/json");

using var response = await httpClient.PostAsync(endpoint, content);
var responseBody = await response.Content.ReadAsStringAsync();

response.EnsureSuccessStatusCode();
```

- `JsonSerializer.Serialize(requestBody)` turns the anonymous object into the JSON string that is actually sent on the wire.
- `httpClient.PostAsync(endpoint, content)` sends the POST request to the chat-completions URL — this is the call your `LoggingHandler` intercepts and prints.
- `response.Content.ReadAsStringAsync()` reads the raw JSON response body.
- `EnsureSuccessStatusCode()` throws if the service returned a non-success status code (for example, `401` for an invalid key), which is a quick way to fail loudly instead of silently swallowing errors.

---

## Step 6: Run the app and inspect the wire traffic

1. Run the app:

   ```powershell
   dotnet run --project module-01-exercise-02.csproj
   ```

2. You should see, in order:

   - `Model:` and `Endpoint:` printed from configuration.
   - An `HTTP REQUEST` block showing `POST` to the chat-completions URL and the exact JSON body that was sent, including the `model`, `messages`, and `max_tokens` fields.
   - An `HTTP RESPONSE` block showing the status code (`200 OK` on success) and the full, pretty-printed JSON response from the model, including the generated message content, token usage, and finish reason.

Unlike Lab 1.1, this request targets the OpenAI-compatible `/openai/v1/chat/completions` route, not the Azure AI Inference `/models` API. Comparing them is intentional: it makes the different provider/API surfaces visible. The Chat Completions request remains a protocol-inspection example; for new full-featured Azure OpenAI agents, follow the Responses API guidance in [Lab 1.3](Lab-1.3---Multimodal-Prompts-with-an-AI-Agent).

---

This concludes Lab 1.2.
