# Lab 1.1 - Validate User Secrets and LLM Connectivity

In this lab, the goal is simple: confirm that the OpenAI API key is stored in .NET user secrets and that the sample app in `module-01` can connect to the LLM successfully. This exercise is designed to validate the setup before moving on to more advanced prompt and agent work.

The key outcomes are:

- the API key is saved as a user secret (`OpenAI:ApiKey`)
- the app reads that secret without hardcoding it in source files
- the app sends a request to the model endpoint and receives a valid response
- the HTTP request and response are visible in the console so the class sees the payloads over the wire

---

## Prerequisites

- You have been given the OpenAI API key by the proctors.
- You are working from the repo root: `C:\repo\github\HOLAgentFramework`
- The project `demos/module-01/demo-01` is available and already contains the sample app.

> Important: do not paste the API key into source code or `appsettings.json`. The exercise is specifically validating that it is stored in user secrets.

---

## Step 1: Store the API key in user secrets

From the repo root, run:

```powershell
dotnet user-secrets set "OpenAI:ApiKey" "<api-key-from-proctors>" --project demos/module-01/demo-01/module-01-demo-01.csproj
```

This sets the value in the local .NET user-secrets store for the `module-01-demo-01` project. It is not checked into the repository and is the expected secure pattern for lab configuration.

If you want to confirm it was saved, you can run:

```powershell
dotnet user-secrets list --project demos/module-01/demo-01/module-01-demo-01.csproj
```

You should see `OpenAI:ApiKey` present in the list.

---

## Step 2: Run the sample app in module-01

Run the demo app:

```powershell
dotnet run --project demos/module-01/demo-01/module-01-demo-01.csproj
```

The app reads from:

- `appsettings.json` for model and endpoint
- user secrets for the API key
- environment variables if present

The project is configured to use the following values:

```json
{
  "OpenAI": {
    "Model": "gpt-4o",
    "Endpoint": "https://semantic-kernel-vslive.services.ai.azure.com/models"
  }
}
```

The app will attempt a simple completion request to the model and print the result.

---

## Step 3: Validate the app works and inspect the wire traffic

The sample app includes a custom `LoggingHandler` that prints the outbound HTTP request and the inbound HTTP response to the console. This is intentional: the lab is meant to let you see exactly what is sent to the model and what comes back.

When the app runs successfully, you should observe:

- an HTTP request with the model endpoint
- a JSON request body that includes the prompt
- a response status code indicating success
- a JSON response body containing the model output

This confirms two things:

1. the API key was successfully added to user secrets
2. the app can authenticate and communicate with the LLM over the network

---

## Expected success criteria

The lab is complete when all of the following are true:

- `dotnet user-secrets list` shows the `OpenAI:ApiKey` entry
- `dotnet run` completes without an exception
- the console shows the HTTP request payload and the model response
- the response includes a generated answer from the model

---

## Troubleshooting

If the app fails:

- Check that the API key is exactly the value provided by the proctors.
- Confirm you are running the project from the repo root and targeting the correct `.csproj` file.
- If the app reports a missing secret, rerun the `dotnet user-secrets set` command.
- If the app reports authorization or connectivity errors, verify the endpoint and key are valid and the service is reachable.

> This is the validation exercise: if the key is set correctly and the app can reach the model, the rest of the labs can proceed with confidence.

This concludes Lab 1.1.
