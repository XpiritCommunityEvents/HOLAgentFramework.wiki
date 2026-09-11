# Lab 0.3 - Inspecting GloboTicket

In this lab you are going to familiarize yourself with the existing GloboTicket application. It is a distributed .NET application coordinated by a .NET Aspire AppHost. Its main application projects are:

1. **Frontend:** an ASP.NET Core MVC web application that uses Razor views to build the UI.
2. **Catalog:** an ASP.NET Core Web API that provides the event catalog and connects to SQL Server.
3. **Ordering:** an ASP.NET Core Web API that processes orders submitted by the frontend.

The solution also contains the `AppHost` project, which starts and connects the application resources, and the `ServiceDefaults` project, which provides shared health checks, service discovery, resilience, and telemetry configuration. The AppHost provisions a SQL Server container and creates the `EventCatalogDb` database for the catalog service.

## Examine the Starter Application

Whichever environment you use, now is a good time to explore the starter application. Its source code is in `src/GloboTicket/`. Examine the projects and see how they work together.

## Running from GitHub Codespaces

If you followed the instructions in Lab 0.2, you should have a running Codespace. Once it has opened, you will see a browser-based IDE that closely resembles Visual Studio Code.

The GloboTicket application consists of a frontend and two backend services. The frontend obtains its event data from the catalog service, which connects to a SQL Server database running in a Docker container.

Docker is required because the Aspire AppHost runs SQL Server in a container. To confirm that Docker is available, open a terminal in the Codespace and execute:

```console
docker ps
```

The command may show no running containers yet. That is fine: the AppHost will start SQL Server when you start the application. You do not need to pull or run a custom database image yourself.

### Starting the Application

First, open the solution so that you can easily work with the GloboTicket application. In the File Explorer, locate `src/GloboTicket/GloboTicket.slnx`. Right-click the file and select **Switch Solution** from the context menu.

From the **Explorer** in the Visual Studio Code window, select the `src/GloboTicket/AppHost` project and select **Run > Run without Debugging** from the top menu. Start only the AppHost; it starts SQL Server, creates the catalog database, and starts the catalog, ordering, and frontend projects in the correct order. When asked, select C# and AppHost (default Configuration). The application will build and run. In the Debug Console, you should see 3 URL's that show how to launch the Aspire Dashboard.

```
Aspire Dashboard
      
            - Dashboard:  https://[codespace name]-x4p47549rvf6wg4-17238.app.github.dev
            - Login URL:  https://[codespace name]-x4p47549rvf6wg4-17238.app.github.dev/login?t=6b1e6f6a221465d2fea807001ed9f1e7
            - OTLP/gRPC:  https://[codespace name]-x4p47549rvf6wg4-21138.app.github.dev
```

Open the `Login URL`.

> 💡 If it does not work check if your C# Dev Kit extension is initialized. It requires a user account associated with an MSDN or Visual Studio license to work with C# .NET applications. Look in the lower-left corner of your Visual Studio Code window. The user profile icon may have a notification indicator. You may also have received a notification in the notification tray:

<img width="468" height="132" alt="C# Dev Kit sign-in notification" src="https://github.com/user-attachments/assets/5786e37d-cc82-404e-b1a9-a105087a32d3" />

> Click the user profile icon and select **Sign in with Microsoft to use C# Dev Kit**.

<img width="370" height="260" alt="Sign in with Microsoft menu option" src="https://github.com/user-attachments/assets/fa003c34-c6b4-40b8-82fd-434584419886" />

> Sign in with a user account—probably your company account—that is associated with an MSDN or Visual Studio license. After signing in, return to Visual Studio Code and allow C# Dev Kit to activate. The **Open Solution** option should now be available. This process is described in the [Visual Studio Code documentation](https://code.visualstudio.com/docs/csharp/signing-in).

The Aspire dashboard opens in your browser. Because it is the first run, you need to set a secret to start all the services. On top of the dashboard, there is a message `Unresolved parametersThere are unresolved parameters that need to be set. Please provide values for them.`

<img width="1914" height="263" alt="image" src="https://github.com/user-attachments/assets/8f4f7f14-69f7-47d0-82c4-f83927566511" />

This asks for a OpenAI key. We will provide this key during the workshop. Add the value and sav this to user secrets.

<img width="643" height="321" alt="image" src="https://github.com/user-attachments/assets/a6e78a72-e15d-498c-8c19-0354ed2638ae" />

Wait until the `catalog`, `ordering`, and `GloboTicketAssistant` resources are running and healthy. In the `GloboTicketAssistant` row, select the **Web UI** endpoint to open the webshop.

## Exploring the GloboTicket Application

The homepage of the GloboTicket webshop shows three available events.

<img src="https://user-images.githubusercontent.com/5504642/173662881-aa3f96ee-1cea-46a1-9427-6c80745dfbd9.png" width="700" />

Click around the website and examine the events. Add whichever you like to your shopping basket.

<img src="https://user-images.githubusercontent.com/5504642/173662993-6785a470-94e9-41bf-820e-49eab80e35fd.png" width="500" />

When you have selected the events you want, proceed to checkout.

<img src="https://user-images.githubusercontent.com/5504642/173663055-acd8ec97-5743-40e4-8d1c-f913b0a22ab4.png" width="500" />

Fill in the details for your order. You can use a fictitious card number that passes the number check, such as `1111222233334444`. Choose an expiry date in the future.

<img src="https://user-images.githubusercontent.com/5504642/173663097-8adf18a7-dc20-4c9c-acf1-30958bad82d4.png" width="500" />

After completing the order, you should see a confirmation page.

<img src="https://user-images.githubusercontent.com/5504642/173663153-547ef3b5-177b-471e-8116-b2099e844256.png" width="300" />

Finally, click the **Chat** button at the top of the homepage. This opens a simple chat window. The assistant only returns a placeholder response at the moment—there is no AI behind it yet. During the workshop, you will use Agent Framework to build up the assistant in focused exercises and then integrate that functionality into GloboTicket in the final lab.

## Finish Lab

You are all done. You have given the GloboTicket application a spin.

Stop the `AppHost` project before continuing. This also stops the application projects and the SQL Server container that it manages.
