# Visual Studio to Visual Studio Code: Cheat Sheet

## Install once

You need:

1. [Visual Studio Code](https://code.visualstudio.com/)
2. The [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) required by [Lab 0.2](Lab-0.2---Preparing-your-machine)
3. [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) by Microsoft

Install C# Dev Kit from the command line:

```powershell
code --install-extension ms-dotnettools.csdevkit
```

C# Dev Kit supplies the Visual Studio-like **Solution Explorer**, project system, testing integration, and C# debugging experience.

> This is all already present in the GitHub Codespace that we provide for the workshop.

## The important mental-model change

| Full Visual Studio | Visual Studio Code |
| --- | --- |
| Open a `.sln` | Open the **folder** containing the solution |
| Solution Explorer is built in | Solution Explorer is supplied by **C# Dev Kit** |
| One IDE window normally contains one solution | One VS Code window contains one **folder or workspace** |
| Set Startup Project | Right-click a project file(csproj) and choose a run/debug action |
| Tools/options dialogs | Settings, the Command Palette, and JSON files |
| Package Manager Console | Integrated terminal with the `dotnet` CLI |

> **Best habit:** open the repository root, not just the `.sln` file. This gives VS Code, Git, terminals, tasks, tests, and extensions the correct workspace context.

## Open a solution

### From VS Code

1. Select **File > Open Folder...**.
2. Select the repository or solution folder.
3. C# Dev Kit automatically loads the solution when the folder contains one `.sln` file.
4. If the folder contains several solutions, select the one to load when prompted.

### From PowerShell or Command Prompt

```powershell
# Open the current folder in the current/reused VS Code window
code -r .

# Open a repository in a new VS Code window
code -n C:\Source\MyApplication

# Open a repository and wait until its window is closed
code --wait C:\Source\MyApplication
```

Do not rely on `code MySolution.sln` as your normal workflow: it opens the file, while opening the containing folder establishes the full workspace.

## Switch solutions

### Another solution in the same folder

1. Press `Ctrl+Shift+P` to open the **Command Palette**.
2. Run **.NET: Switch Solution**.
3. Or .. Right click a `.sln` or `.slnx` file and choose **Switch Solution**.

## Build, run, debug, and start another instance

| Goal | VS Code action 
| --- | --- |
| Build solution/project | Right-click csproj on Explorer > **Build** |
| Start debugging | Set Breakpoint, select the `csproj` file and right-click the project > **Start New Instance** |

You can also use the debugger option and F5, but then you need to configure a launch file first.

## Integrated terminal

| Action | Shortcut |
| --- | --- |
| Show or hide terminal | `Ctrl` + backtick (`` ` ``) |
| Create another terminal | `Ctrl+Shift` + backtick (`` ` ``) |
| Open an external terminal | `Ctrl+Shift+C` |
| Split the active terminal | `Ctrl+Shift+5` |
| Next terminal | `Ctrl+PageDown` |
| Previous terminal | `Ctrl+PageUp` |
| Find in terminal output | `Ctrl+F` |

Useful .NET commands:

```powershell
dotnet restore
dotnet build
dotnet test
dotnet run --project .\src\MyApp\MyApp.csproj
dotnet watch --project .\src\MyApp\MyApp.csproj
dotnet add .\src\MyApp package Package.Name
dotnet clean
```

Right-click any folder in the normal Explorer and choose **Open in Integrated Terminal** to start in that directory.

## Navigation and editing essentials

| Action | Shortcut |
| --- | --- |
| Command Palette — find any command | `Ctrl+Shift+P` or `F1` |
| Quick Open — find a file | `Ctrl+P` |
| Go to definition | `F12` |
| Peek definition | `Alt+F12` |
| Find all references | `Shift+F12` |
| Rename symbol | `F2` |
| Quick fix/refactoring | `Ctrl+.` |
| Go to symbol in current file | `Ctrl+Shift+O` |
| Go to symbol in workspace | `Ctrl+T` |
| Navigate back/forward | `Alt+Left` / `Alt+Right` |
| Search across files | `Ctrl+Shift+F` |
| Format document | `Shift+Alt+F` |
| Toggle line comment | `Ctrl+/` |
| Open Settings | `Ctrl+,` |
| Open Keyboard Shortcuts | `Ctrl+K Ctrl+S` |

Power-user Quick Open prefixes:

```text
Ctrl+P, then type:
  filename       open a file
  @symbol        find a symbol in the current file
  #symbol        find a symbol in the workspace
  :42            go to line 42
  >command       run a command
```


## Official references

- [VS Code 1.137 release notes](https://code.visualstudio.com/updates/v1_137)
- [Getting started with C# in VS Code](https://code.visualstudio.com/docs/csharp/get-started)
- [C# project and solution management](https://code.visualstudio.com/docs/csharp/project-management)
- [C# debugging](https://code.visualstudio.com/docs/csharp/debugging)
- [Configuring C# debugging](https://code.visualstudio.com/docs/csharp/debugger-settings)
- [Integrated terminal basics](https://code.visualstudio.com/docs/terminal/basics)
- [VS Code command-line interface](https://code.visualstudio.com/docs/configure/command-line)
- [Keyboard shortcuts](https://code.visualstudio.com/docs/configure/keybindings)

---