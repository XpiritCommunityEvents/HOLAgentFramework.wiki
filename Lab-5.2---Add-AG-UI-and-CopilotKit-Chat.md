# Lab 5.2 - Add AG-UI and CopilotKit Chat

This optional extension exposes the Agent Framework assistant through the standard
[AG-UI protocol](https://docs.ag-ui.com/) and renders it with CopilotKit's prebuilt chat.
Keep the existing SignalR implementation in place: using both paths makes it possible to
compare application-specific hub events with AG-UI's HTTP request and Server-Sent Events
(SSE) contract. Both paths must resolve the same `AIAgent`, so the assistant instructions,
model, and catalog tools remain unchanged.

> [!NOTE]
> The Microsoft Agent Framework AG-UI integration is currently in Preview. Keep its package
> version aligned with the Agent Framework packages used by the solution and re-check the
> linked documentation when updating dependencies.

## 1. Add the ASP.NET Core hosting package

Add the AG-UI hosting adapter to `frontend/frontend.csproj`:

```xml
<PackageReference Include="Microsoft.Agents.AI.Hosting.AGUI.AspNetCore" />
```

This repository manages versions centrally. Add the matching preview version to
`Directory.Packages.props` if it is not already present:

```xml
<PackageVersion Include="Microsoft.Agents.AI.Hosting.AGUI.AspNetCore"
                Version="1.20.0-preview.260831.1" />
```

## 2. Expose the existing agent through AG-UI

Import the hosting namespace in `frontend/Program.cs`:

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Hosting.AGUI.AspNetCore;
```

Register AG-UI services alongside SignalR:

```csharp
builder.Services.AddSignalR();
builder.Services.AddAGUIServer();
```

After the app is built, map an AG-UI endpoint to the already registered singleton agent:

```csharp
app.MapHub<ChatHub>("/chatHub");
app.MapAGUIServer("/ag-ui", app.Services.GetRequiredService<AIAgent>());
```

Do not construct another agent for this endpoint. Resolving `AIAgent` from dependency
injection guarantees that SignalR and AG-UI use the same assistant and catalog tools.
`MapAGUIServer` accepts AG-UI run requests and translates the streamed Agent Framework
updates into protocol events over SSE.

## 3. Install the browser client and UI

From the solution directory that contains `package.json`, install the versions used by
this lab:

```powershell
npm install --save-exact `
  @ag-ui/client@0.0.59 `
  @copilotkit/react-core@1.70.1 `
  react@19.2.8 `
  react-dom@19.2.8
npm install --save-dev --save-exact esbuild@0.28.2
```

AG-UI defines the protocol and supplies `HttpAgent`; it is intentionally headless.
CopilotKit supplies the ready-made message UI, Markdown rendering, run state, tool-call
activity, and development inspector.

## 4. Create the AG-UI React entry point

Create `frontend/ClientApp/agui-chat.jsx`:

```jsx
import React from "react";
import { createRoot } from "react-dom/client";
import { HttpAgent } from "@ag-ui/client";
import { CopilotChat, CopilotKit } from "@copilotkit/react-core/v2";
import "@copilotkit/react-core/v2/styles.css";

const agentId = "GloboTicketAssistant";
const threadStorageKey = "globoticket.chat.agui.thread";

let threadId = sessionStorage.getItem(threadStorageKey);
if (!threadId) {
    threadId = crypto.randomUUID();
    sessionStorage.setItem(threadStorageKey, threadId);
}

const agent = new HttpAgent({
    agentId,
    threadId,
    url: "/ag-ui"
});

function AgUiChat() {
    return (
        <CopilotKit
            agents__unsafe_dev_only={{ [agentId]: agent }}
            enableInspector={true}
        >
            <CopilotChat
                agentId={agentId}
                threadId={threadId}
                labels={{
                    chatInputPlaceholder: "Ask the GloboTicket agent anything…",
                    welcomeMessageText: "I can help you discover concerts, dates, venues, and ticket options.",
                    chatDisclaimerText: "AG-UI streams messages, lifecycle events, and tool calls over SSE."
                }}
            />
        </CopilotKit>
    );
}

const root = document.getElementById("agUiChatRoot");
if (root) {
    createRoot(root).render(<AgUiChat />);
}
```

The `threadId` is deliberately different from the SignalR conversation ID. It identifies
the AG-UI conversation across runs, but it is not an authorization mechanism. A production
application must associate threads with an authenticated user or tenant on the server.

## 5. Bundle the React client

Add this script to `package.json`:

```json
{
  "scripts": {
    "build:ag-ui": "esbuild frontend/ClientApp/agui-chat.jsx --bundle --minify --target=es2022 --format=iife --define:process.env.NODE_ENV=\"'development'\" --loader:.ttf=file --loader:.woff=file --loader:.woff2=file --asset-names=agui-assets/[name]-[hash] --outfile=frontend/wwwroot/js/agui-chat.js"
  }
}
```

Run the build and check in the generated JavaScript, CSS, and font assets if the lab
environment does not build frontend assets during application startup:

```powershell
npm run build:ag-ui
```

The development build is intentional here because the inspector is a workshop feature.
CopilotKit and its rich renderers produce a much larger bundle than the custom SignalR
client, so load these assets only when the learner selects the AG-UI experience.

## 6. Mount the prebuilt chat in the Razor page

Add a dedicated mount point to the chat view:

```html
<section aria-labelledby="agui-title">
    <h2 id="agui-title">CopilotKit on AG-UI</h2>
    <div id="agUiChatRoot" style="height: 620px">
        <p role="status">Loading the AG-UI client…</p>
    </div>
</section>
```

Load the generated stylesheet and script when that section becomes active:

```javascript
const stylesheet = document.createElement("link");
stylesheet.rel = "stylesheet";
stylesheet.href = "/js/agui-chat.css";
document.head.appendChild(stylesheet);

const script = document.createElement("script");
script.src = "/js/agui-chat.js";
document.body.appendChild(script);
```

For a page that only hosts AG-UI, ordinary `<link>` and `<script>` tags are sufficient.
For the side-by-side comparison, use separate workspaces and lazy-load the AG-UI bundle;
do not reuse the SignalR DOM renderer or make the two implementations differ only by
transport.

## 7. Build and verify both paths

Start the Aspire AppHost, open the frontend, and verify the following:

1. The existing SignalR chat connects to `/chatHub` and still streams the placeholder or
   completed assistant response.
2. The AG-UI chat sends a request to `/ag-ui` and receives an SSE event stream.
3. Asking both chats about an upcoming event reaches the same catalog tools and produces
   equivalent factual results.
4. CopilotKit renders rich content and tool activity, and **View in Inspector** shows the
   AG-UI run in the development build.
5. Refreshing the page keeps the AG-UI `threadId` for the current browser session.

## Production note

`agents__unsafe_dev_only` is suitable for this local workshop because it connects the
browser's `HttpAgent` directly to the ASP.NET Core endpoint. For production, protect the
endpoint and use an authenticated Copilot Runtime, or CopilotKit's supported
`selfManagedAgents` deployment option. Also add durable, user-scoped conversation storage
if threads must survive browser sessions or multiple frontend replicas.

## References

- [AG-UI .NET SDK abstractions](https://docs.ag-ui.com/sdk/dotnet/abstractions/overview)
- [AG-UI JavaScript `HttpAgent`](https://docs.ag-ui.com/sdk/js/client/http-agent)
- [AG-UI client guidance](https://docs.ag-ui.com/quickstart/clients)
- [Microsoft Agent Framework AG-UI integration](https://learn.microsoft.com/agent-framework/integrations/by-component/ui/ag-ui/)
- [Microsoft Agent Framework AG-UI getting started](https://learn.microsoft.com/agent-framework/integrations/by-component/ui/ag-ui/getting-started)
- [CopilotKit v2 `CopilotChat`](https://docs.copilotkit.ai/reference/v2/components/CopilotChat)
- [CopilotKit self-managed agents](https://docs.copilotkit.ai/claude-sdk-python/backend/self-managed-agents)
