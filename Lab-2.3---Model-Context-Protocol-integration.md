# Lab 2.3 - Model Context Protocol integration

Model Context Protocol (MCP) servers expose tools through a standard protocol. Because MCP client tools implement the `Microsoft.Extensions.AI` tool abstraction, Agent Framework can offer them to an agent alongside the .NET tools from the previous lab.

In this lab, we will temporarily connect the GloboTicket assistant to GitHub's hosted MCP server and use its issue tools.

## Set up authentication

GloboTicket wants to use GitHub issues for customer requests. The hosted GitHub MCP server accepts a GitHub token, which we will keep in .NET User Secrets.

### Steps

1. Open a terminal and sign in with the GitHub CLI:

    ```pwsh
    gh auth login
    ```

    Complete the sign-in process using **Login with a web browser**.

2. Ask the CLI for the token associated with that login:

    ```pwsh
    gh auth token
    ```

3. Copy the output and add it to the project's user secrets:

    ```pwsh
    dotnet user-secrets set "GitHubToken" "<token>" -p .\HolAgentFramework.csproj
    ```

    Do not add the token to `appsettings.json` or commit it to source control.

## Connect the GitHub MCP server

The [`ModelContextProtocol.Core` package](https://www.nuget.org/packages/ModelContextProtocol.Core) provides the .NET client. GitHub hosts its remote MCP endpoint at `https://api.githubcopilot.com/mcp/`.

### Steps

1. Add the package to the application:

    ```pwsh
    dotnet add package ModelContextProtocol.Core
    ```

2. Add this namespace to `Program.cs`:

    ```csharp
    using ModelContextProtocol.Client;
    ```

3. After creating `chatClient` and before creating the `tools` list, read the token and connect to the server:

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

    `await using` keeps the connection alive while the chat loop runs and disposes it cleanly when the application stops.

4. After the existing `tools` list has been created, list the tools advertised by the server and append them:

    ```csharp
    IList<McpClientTool> githubTools = await mcpClient.ListToolsAsync();
    tools.AddRange(githubTools);
    ```

    No Semantic Kernel conversion or plugin import is required. `McpClientTool` is already an `AITool`, so it can be added directly to the same list as the functions created by `AIFunctionFactory`.

5. Extend the agent instructions with a short hint about when to use the new tools:

    ```txt
    Use the available GitHub tools when the user asks you to work with a GitHub repository or its issues.
    ```

    Make these changes before constructing the agent. `ChatOptions.Tools` receives the list when `AsAIAgent` is called.

6. Run the application and ask it to list the issues in your workshop repository:

    ```txt
    List the open issues in XpiritCommunityEvents/attendee-workshopAF-<your GitHub handle>.
    ```

7. If this is a disposable workshop repository, ask the assistant to create an issue with a title and description. Be explicit that it should add no labels and no assignees. Verify the returned URL in GitHub.

The model chooses a tool from the schemas returned by the MCP server. Agent Framework routes the tool call through the same function-calling pipeline used by local tools.

This concludes lab 2.3.
