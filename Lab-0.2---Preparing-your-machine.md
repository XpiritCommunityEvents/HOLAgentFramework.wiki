# Lab 0.2 - Preparing Your Machine

In this lab you are going to prepare a development environment for the workshop.

The labs are designed to run in your browser using GitHub Codespaces. We run the workshop in a GitHub organization that allows you to use Codespaces at our expense. We have preconfigured the Codespace with all required tools and extensions, so we highly recommend using it for the labs.

## Running from GitHub Codespaces

GitHub Codespaces provides your development machine in the cloud. You do not need to set up anything on your development machine other than a modern browser.

Go to your personal repository, replacing `<your-github-username>` with your actual GitHub username:

```text
https://github.com/XpiritCommunityEvents/attendee-workshopAF-<your-github-username>
```

From now on, you will complete all labs in this repository.

On the repository page, open the **<> Code** menu and select the **Codespaces** tab.

<img src="./images/hol0-1.newcodespace.png" width="300" />

To have more control over the options, open the menu by clicking the ellipsis on the right side of the dialog. Choose **New with options...** from the menu.

<img src="./images/hol0-1.newcodespacewithoptions.png" width="300" />

A new dialog appears that allows you to specify the details of your Codespace.

<img src="./images/hol0-newwithoptions.png" width="300" />

Under **Machine type**, select **4-core, 8GB RAM**. If needed, change the region to one near your location. Click **Create codespace** to create your private development environment in the cloud.

If you return to the workshop later, select your existing Codespace to continue where you left off. You can manage your Codespaces in more detail by following the **Manage All** link shown in the first screenshot.

<img src="./images/hol0-1.manage-cs.png" width="300" />

You can also remove instances, change the machine type later, or export changes inside the Codespace to a branch.

<img src="./images/hol0-1.removecs.png" width="800" />

The Codespace has all the extensions and tooling you need preinstalled. Wait for its setup to finish before continuing to the next lab.

---

## Using Visual Studio Code on Your Local Machine

After the Codespace is created, you can also use your locally installed Visual Studio Code to connect to the remote environment.

Visual Studio Code is available for Windows, Linux, and macOS. Download it from the [Visual Studio Code website](https://code.visualstudio.com/) and install it on your machine.

To connect, return to your personal repository, open the **Code** menu, select the **Codespaces** tab, and open your Codespace in Visual Studio Code.

<img src="./images/hol0-1.openincs.png" width="300" />

## Running from your own machine
You can also choose to run the workshop on your own machine in either Visual Studio IDE or Visual Studio Code. In that case, clone the repository to your local machine and open it in your preferred development environment.

For people that never worked with Visual Studio Code before, we created this short [[VS Code Cheatsheet|VS Code Cheatsheet]].

Make sure you have installed the following prerequisites on your local machine:

- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), version 10.0.404 or a later compatible .NET 10 SDK
- [Python](https://www.python.org/downloads/)

## Check the .NET SDK

In the terminal, run the following command from the root of your workshop repository, whether you are using Codespaces or your own machine:

```shell
dotnet --version
```

The command should report 10.0.404 or a later compatible 10.0 SDK. The repository's `global.json` selects .NET SDK 10.0.404 and permits roll-forward within .NET 10. If a compatible SDK is missing on your own machine, install one ((download link)[https://dotnet.microsoft.com/en-us/download/dotnet/10.0]and check again from the repository root. If you have trouble in the provided Codespace, ask a workshop instructor.

## Finish Lab

You are all done. If you are using a Codespace, leave it running for use in the next labs.
