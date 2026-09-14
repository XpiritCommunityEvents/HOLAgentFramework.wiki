# Lab 2.1 - Turning Prompts into Conversations

In this lab, you will replace a one-shot model call with an Agent Framework agent. You will create a session so the agent can remember earlier turns, stream its responses, and provide additional context through an `AIContextProvider`.

The starter project is `exercises/module2/start`. It already contains the application setup and supporting files used by later steps. Add your work to `Program.cs`; use `exercises/module2/completed/exercise-01` to compare the finished result.

## Create an agent

1. Create an `AIAgent` from the `IChatClient` that is already initialized in the starter project.
2. Give the agent the GloboTicket role and instructions:

   - Help customers with concert tickets.
   - Be warm, concise, and honest when information is unavailable.
   - Load an available skill when its description matches the request.

3. Create an `AgentSession` with `agent.CreateSessionAsync()`.
4. Add a console loop that reads a prompt and sends it to the agent.

Start with `RunAsync` and print `response.Text`. Ask:

```text
My name is <your name>
Tell me my name
```

Without a shared session, the second request is independent. Pass the same `AgentSession` to every call and repeat the test. The agent should now retain the earlier turn.

## Add run options

Create a `ChatClientAgentRunOptions` containing a few run-specific `ChatOptions`, such as temperature, top-p, and maximum output tokens. Pass it to `RunAsync` and observe how it affects an individual call without changing the agent configuration. Remove the temporary options when you are done.

## Stream the response

Replace the non-streaming call with `RunStreamingAsync`. Write each `AgentResponseUpdate` as it arrives, then print a newline after the stream completes. The session must continue to be reused for each prompt.

## Provide application context

Create a `MyContextProvider` and register it in `ChatClientAgentOptions.AIContextProviders`. The provider demonstrates that application-controlled instructions and messages can be added to an agent run. Try a music-related request and observe how the context influences the answer.

The starter project also contains the `music-recommender` Agent Skill. Configure an `AgentSkillsProvider` for the `skills` folder and add it to the agent's context providers. Ask for music recommendations and verify that the skill is loaded when its description matches the request.

## Optional: request a typed response

The project includes `TicketSummary` as a response model. Temporarily call `agent.RunAsync<TicketSummary>(prompt, session)` and print its properties instead of streaming free-form text. Restore the streaming loop afterward so the completed exercise remains conversational.

This concludes lab 2.1.
