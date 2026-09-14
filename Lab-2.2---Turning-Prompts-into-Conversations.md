# Lab 2.2 - Tools and Function Calling

In this lab, you will give the GloboTicket agent application functions it can call. You will add a discount-code function, protect it with middleware, and add a tool that requires explicit user approval.

Continue from the project in `exercises/module2/start`. The starter project contains the conversation loop, context provider, skills, and support code from Lab 2.1. The completed state is `exercises/module2/completed/exercise-02`.

## Add a discount-code tool

1. Add an `Application:UserId` setting to `appsettings.json`. Leave it empty initially.
2. Create a `DiscountTools` class with a `GetDiscountCode` method. Use `AIFunctionFactory.Create` to expose the method as an `AITool` named `get_globoticket_discount_code`.
3. Add the tool to the `Tools` collection in `ChatOptions`.
4. Run the application with a test user ID and ask for a discount code. The model should discover the function from its name, description, and generated parameter schema.

## Block anonymous calls with middleware

1. Create a `UserSessionContext` from `Application:UserId`.
2. Create an `AnonymousUserFilter` that checks the trusted user context when the discount function is invoked.
3. Return a sign-in message without calling the function when the user is anonymous.
4. Wrap the agent with `.AsBuilder().Use(anonymousUserFilter.InvokeAsync).Build()`.

Run once with an empty user ID and once with a test identity. Anonymous requests should be blocked; authenticated requests should produce a code whose prefix is based on the configured identity. Clear the test identity when finished.

## Require approval for a tool call

Add a local `GetCurrentUtcTime` function and wrap it in `ApprovalRequiredAIFunction`. Add it to the same tools list.

Update the streaming loop so that it:

1. Collects `ToolApprovalRequestContent` items from the streamed updates.
2. Prompts the user to approve or reject each requested call.
3. Creates approval responses with `CreateResponse`.
4. Sends those responses through the same `AgentSession` until the agent no longer requests approval.

Ask for the current UTC time, deny the call, and then repeat it while approving the call. Discount-code requests should still be governed by the anonymous-user middleware.

This concludes lab 2.2.
