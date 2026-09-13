# Lab 2.1 - Inspecting Tool Calling

In this lab, we will inspect the raw request and response exchanged with the model when a tool is declared. The application will describe a weather function in the request, but it will not implement or execute that function yet.

This is an intentionally low-level exercise. The goal is to see the boundary between your application and the model:

- Your application declares what a tool can do.
- The model decides whether the tool is useful and proposes a call.
- Your application is responsible for executing the tool and sending the result back.

The completed sample is `demos/module-02/demo-01`.

> 💡 If you want to step through your program, set a breakpoint and run it by right-clicking the project in **Solution Explorer** and choosing **Debug > Start New Instance**.

## Run the request without a tool

### Steps

1. Open `demos/module-02/demo-01/Program.cs`. The program creates an OpenAI-compatible chat-completions request with the following user message:

    ```text
    What is the weather in San Diego?
    ```

2. From the repository root, run the demo:

    ```pwsh
    dotnet run --project .\demos\module-02\demo-01\module-02-demo-01.csproj
    ```

3. Inspect the **HTTP REQUEST** section written by `LoggingHandler`. The request contains the model and `messages`, but there is no `tools` property.

4. Inspect the **HTTP RESPONSE** section. Because the model has not been given a weather tool, it can only answer from its own knowledge. It may explain that it cannot provide current weather information, or it may provide an unreliable answer. The important observation is that no tool call can be returned when no tool has been declared.

## Declare a weather tool

**Goal:** Add a function declaration to the request body without adding an implementation.

### Steps

1. In `Program.cs`, locate the `requestBody` object. Uncomment the `tools` property with its function declaration:

    ```csharp
    tools = new[]
    {
        new
        {
            type = "function",
            function = new
            {
                name = "get_local_weather",
                description = "Get the current local weather in a specified location.",
                parameters = new
                {
                    type = "object",
                    properties = new
                    {
                        unit = new
                        {
                            type = "string",
                            description = "The temperature unit to use.",
                            @enum = new[] { "celsius", "fahrenheit" }
                        },
                        location = new
                        {
                            type = "string",
                            description = "The location to get the weather for.",
                        }
                    },
                    required = new[] { "unit", "location" }
                }
            }
        }
    },
    tool_choice = "auto",
    ```

    The declaration has four important parts:

    1. `type = "function"` tells the API that this is a callable function tool.
    2. `name` identifies the function in a future tool call.
    3. `description` tells the model when the function is useful.
    4. `parameters` describes the JSON arguments that the model may provide. The schema requires both a temperature `unit` and a `location`.

    `tool_choice = "auto"` allows the model to decide whether to call the tool. It does not force a call for every request.

2. Run the demo again:

    ```pwsh
    dotnet run --project .\demos\module-02\demo-01\module-02-demo-01.csproj
    ```

3. Inspect the request. It now contains `tools` and `tool_choice` in addition to `model` and `messages`. The function declaration is sent as JSON; no C# method was registered and no weather service was contacted.

4. Inspect the response. For a tool-relevant prompt, the assistant response will normally include a `tool_calls` entry similar to this:

    ```json
    {
      "choices": [
        {
          "message": {
            "role": "assistant",
            "content": null,
            "tool_calls": [
              {
                "type": "function",
                "function": {
                  "name": "get_local_weather",
                  "arguments": "{\"unit\":\"fahrenheit\",\"location\":\"San Diego\"}"
                }
              }
            ]
          },
          "finish_reason": "tool_calls"
        }
      ]
    }
    ```

    The exact argument values and the tool-call ID can vary. Focus on the shape of the response:

    - `content` may be `null` because the model is asking for a tool result instead of answering directly.
    - `function.name` matches the declared tool name.
    - `function.arguments` is a JSON string containing values that match the declared schema.
    - `finish_reason` is `tool_calls`, which signals that the application has more work to do.

5. Notice what did **not** happen. The model did not execute `get_local_weather`, and the program did not print a real weather result. A declaration is metadata, not an implementation.

## Change the prompt and observe the model's choice

**Goal:** See that `tool_choice = "auto"` lets the model choose between a normal answer and a tool call.

### Steps

1. Change the user message to a question that does not need weather data:

    ```csharp
    content = "What is the capital of France?"
    ```

2. Run the demo and inspect the response. The model will usually return ordinary assistant content instead of a `tool_calls` entry.

3. Change the message back to:

    ```csharp
    content = "What is the weather in San Diego?"
    ```

4. Run the demo again. The model should normally propose `get_local_weather`, because the request matches the function description.

> 💡 Model behavior is not deterministic. The exact wording, selected temperature unit, and argument formatting can vary. The declaration and prompt provide guidance; they are not a guarantee that the model will choose the tool.

## Understand the next step

This lab stops immediately after the first model response so that the tool-calling boundary is visible. A complete tool-calling flow would continue with these steps:

1. Parse the returned tool call.
2. Validate the function name and arguments.
3. Execute the corresponding application function.
4. Add a `tool` message containing the function result.
5. Send the conversation back to the model for a final natural-language answer.

Later labs use Agent Framework abstractions to register functions, invoke them, and manage the conversation. The raw HTTP request in this lab makes the underlying protocol explicit before those abstractions hide the details.

This concludes lab 2.1.