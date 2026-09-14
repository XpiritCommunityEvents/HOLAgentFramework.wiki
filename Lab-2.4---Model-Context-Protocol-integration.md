# Lab 2.4 - Model Context Protocol integration

Model Context Protocol (MCP) servers expose tools through a standard protocol. Because MCP client tools implement the `Microsoft.Extensions.AI` tool abstraction, Agent Framework can offer them alongside the local tools from the previous labs.

Continue from the previous lab. The completed state is `exercises/module2/completed/exercise-04`.

## Set up authentication

The hosted GitHub MCP server accepts a GitHub token. Keep the token in .NET User Secrets rather than in source control.

1. Sign in with the GitHub CLI:

    ```pwsh
    gh auth login
    ```

    Complete the sign-in process using **Login with a web browser**.

2. Retrieve the token:

    ```pwsh
    gh auth token
    ```

3. Store it as a user secret:

    ```pwsh
    dotnet user-secrets set "GitHubToken" "<token>" -p .\module-02-exercise-04.csproj
    ```

## Connect the GitHub MCP server

1. Add the client package:

    ```pwsh
    dotnet add package ModelContextProtocol.Core
    ```

2. Add `using ModelContextProtocol.Client;` to `Program.cs`.
3. Read `GitHubToken` from configuration and create an `McpClient` using GitHub's endpoint:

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

4. List the tools advertised by the server and append them to the existing local tool list:

    ```csharp
    tools.AddRange(await mcpClient.ListToolsAsync());
    ```

`McpClientTool` is already an `AITool`, so no plugin conversion is needed. Keep the MCP client alive for the duration of the chat loop with `await using`.

## Use the MCP tools

Add an instruction telling the agent to use the GitHub tools for repository and issue requests. Run the application and ask it to list the open issues in your workshop repository:

```text
List the open issues in XpiritCommunityEvents/attendee-workshopAF-<your GitHub handle>.
```

If the repository is disposable, ask the assistant to create an issue with a title and description. Explicitly request no labels and no assignees, then verify the returned URL in GitHub.

The local discount, current-time, and PDF tools remain available alongside the GitHub tools. Agent Framework routes MCP calls through the same tool-calling and approval flow.

This concludes lab 2.4.
