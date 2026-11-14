# Lab 2.4 - Model Context Protocol integration

Model Context Protocol (MCP) servers expose tools through a standard protocol. Because MCP client tools implement the `Microsoft.Extensions.AI` tool abstraction, Agent Framework can offer them alongside the local tools from the previous labs.

Continue from the previous lab. The completed state is `exercises/module2/completed/exercise-04`.

The agent continues to be created from the `responsesClient` of the OpenAI Responses API, as configured in Lab 2.1. The local and remote MCP tools are added through Agent Framework's tool abstractions; the GitHub MCP server itself is independent of the model API.

## Set up authentication

**Goal:** Get a GitHub token into the app the same safe way you stored the API key in Lab 1.1 — through .NET User Secrets, never in source control.

The hosted GitHub MCP server accepts a GitHub token. Keep the token in .NET User Secrets rather than in source control.

1. Sign in with the GitHub CLI:

    ```pwsh
    gh auth login
    ```


    Complete the sign-in process using **Login with a web browser**.

    If you are running from the codespace, you are already logged in and you can skip this step.

2. Retrieve the token:

    ```pwsh
    gh auth token
    ```

3. Store it as a user secret. Run this from the exercise directory:

    ```pwsh
    dotnet user-secrets set "GitHubToken" "<token>"
    ```

Do not paste the token into `appsettings.json`, `Program.cs`, or the wiki.

## Connect the GitHub MCP server

The `exercises/module2/start` project does not reference `ModelContextProtocol.Core` yet (the completed `exercise-04` project does). Add it to your project (the version is managed centrally in `Directory.Packages.props`):

```pwsh
dotnet add package ModelContextProtocol.Core
```

Add this using directive to `Program.cs`:

```csharp
using ModelContextProtocol.Client;
```

Underneath the creation of the `tools` list (and before the agent is created), add the MCP client. Read the secret and create the client after the existing local tools have been created:

```csharp
var githubToken = configuration["GitHubToken"]
    ?? throw new InvalidOperationException("Set GitHubToken in user secrets.");

await using McpClient mcpClient = await McpClient.CreateAsync(
    new HttpClientTransport(new HttpClientTransportOptions
    {
        Name = "GitHub",
        Endpoint = new Uri("https://api.githubcopilot.com/mcp/"),
        AdditionalHeaders = new Dictionary<string, string>
        {
            ["Authorization"] = $"Bearer {githubToken}"
        }
    }));
```

List the server tools and append them to the existing local tool list:

```csharp
tools.AddRange(await mcpClient.ListToolsAsync());
```

`McpClientTool` is already an `AITool`, so no plugin conversion is needed. Keep the MCP client alive for the duration of the chat loop with `await using`.

Optionally, add this sentence to the agent instructions (it is not part of the completed project, but helps the model prefer the GitHub tools):

```text
Use the GitHub tools for repository and issue requests when they are relevant.
```

## Use the MCP tools

Run the application and ask it to list the open issues in your workshop repository:

```text
List the open issues in XpiritCommunityEvents/attendee-workshopAF-<your GitHub handle>.
```

If the repository is disposable, ask the assistant to create an issue with a title and description. Explicitly request no labels and no assignees, then verify the returned URL in GitHub. Approve the tool call if the approval loop asks for confirmation.

The local discount, current-time, and PDF tools remain available alongside the GitHub tools. Agent Framework routes MCP calls through the same tool-calling and approval flow.

This concludes lab 2.4.
