# Solid Edge MCP Setup Guide — Gemini CLI (Windows)

This guide walks a beginner through setting up the local Solid Edge MCP server on Windows, from installing the required software to checking that an LLM can connect to Solid Edge.

The steps are based on a working Windows setup. Your software versions or installation paths may differ. Use the paths shown on your own computer rather than copying example paths blindly.

> **Important:** This guide sets up the existing upstream MCP server. It does not require you to edit the server's source code.

## 1. Understand what you are setting up

MCP (Model Context Protocol) allows an LLM application to communicate with an external tool. In this project, the LLM sends a request to the local Solid Edge MCP server, and the server communicates with Solid Edge through Windows COM automation.

```text
Gemini CLI (LLM application)
          |
          | MCP over local STDIO
          v
Solid Edge MCP server (Python)
          |
          | Windows COM automation
          v
Siemens Solid Edge
```

The MCP server runs on your Windows computer. Solid Edge must be installed on that computer, and you should have permission to create or edit test CAD files.

## 2. Check the requirements

Before starting, make sure you have:

- A Windows 11 computer.
- Designcenter Solid Edge 2025 or later installed, licensed and able to open (including 2025, 2026 and 2027).
- Permission to create and save a test part in Solid Edge.
- Internet access to download the required software and clone the GitHub repository.
- Node.js (a recent LTS version), including npm.
- A Google account.
- Approval from your organisation to use Gemini CLI and local MCP servers, if applicable.

This project’s reference environment used:

| Software | Reference version |
|---|---|
| Windows | Windows 11 |
| Solid Edge | 2026 (build 226.00.08.04; reference environment) |
| Python | 3.11.9 |
| Git | 2.56.1.windows.1 |
| Visual Studio Code (optional editor) | 1.147.0 |
| uv | 0.13.10 |
| Gemini CLI (current release) |

**Solid Edge compatibility:** The MCP server is compatible with Designcenter Solid Edge 2025 onwards, including Designcenter Solid Edge 2027. The 2026 version above is the reference environment used for this guide, not the minimum required version. Available operations may still depend on the MCP server's supported tools and the Solid Edge API.

The other software versions listed are reference versions, not a guarantee that every version combination is supported.

## 3. Install the required software

If your company manages software installation, follow its IT approval process. You may need an administrator or IT team to install some applications.

### 3.1 Install Python 3.11

1. Open https://www.python.org/downloads/
2. Download a Python 3.11 Windows installer.
3. Run the installer.
4. If the installer shows **Add python.exe to PATH**, select it.
5. Complete the installation.

Open PowerShell (press the Windows key, type PowerShell, and open it). Enter:

```powershell
py -3.11 --version
```

You should see Python 3.11 followed by a version number, for example Python 3.11.9. If py is not recognised, check the installation or ask your IT team for help.

### 3.2 Install Git

Git downloads the MCP project from GitHub.

1. Open https://git-scm.com/downloads/win
2. Download and run the Windows installer.
3. The default installation options are suitable unless your IT team specifies otherwise.
4. Finish the installation.

Close and reopen PowerShell, then enter:

```powershell
git --version
```

A Git version should appear.

### 3.3 Optional: Install Visual Studio Code

VS Code is an optional editor for viewing project files. You do not need it to run the setup commands. You can use Notepad or another text editor to view and edit configuration files instead.

If you want to use VS Code:

1. Open https://code.visualstudio.com/
2. Download and run the Windows installer.
3. Open Visual Studio Code.

**Terminal recommendation:** Use the regular Windows PowerShell application for the commands in this guide. You can also use Command Prompt or the VS Code integrated terminal, but some commands have different syntax in Command Prompt. If you use the VS Code terminal, select PowerShell.

### 3.4 Install uv

uv is a Python project and package manager. The MCP project uses it to create a virtual environment and install dependencies.

1. Open https://docs.astral.sh/uv/getting-started/installation/
2. Follow the Windows installation instructions.

For a personal Windows installation, the PowerShell installer is:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

If your organisation blocks this method, do not bypass company security controls. Ask IT for an approved installation method.

Close and reopen PowerShell, then check:

```powershell
uv --version
```

A uv version should appear. If the command is not recognised, reopen PowerShell and check that uv's installation directory is included in PATH.

### 3.5 Install Node.js

Gemini CLI requires Node.js and npm.

1. Open https://nodejs.org/
2. Download and install a recent LTS version of Node.js.
3. Open a new PowerShell window.
4. Check that Node.js and npm are available:

```powershell
node --version
npm --version
```

Both commands should display version numbers. If either is not recognised, reopen PowerShell or check the Node.js installation.


## 4. Download the Solid Edge MCP project

The MCP server used in this project is maintained in a separate upstream repository:

https://github.com/tylerwagler/SolidEdge-MCP

You will download a local copy. This does not modify the original GitHub repository.

### 4.1 Create a folder for GitHub projects

Open PowerShell and enter:

```powershell
New-Item -ItemType Directory -Force "$HOME\GitHub"
cd "$HOME\GitHub"
```

This creates a folder called GitHub inside your Windows user folder. For example, it may be C:\Users\YourWindowsUsername\GitHub.

### 4.2 Clone the repository

Make sure PowerShell is currently inside the GitHub folder. Enter:

```powershell
git clone https://github.com/tylerwagler/SolidEdge-MCP.git
```

When it finishes, enter:

```powershell
cd "$HOME\GitHub\SolidEdge-MCP"
```

You are now inside the local MCP project folder. If you have already cloned the repository, do not clone it again; navigate into the existing folder.

### 4.3 (Optional) View the project files

You can open the SolidEdge-MCP folder in VS Code if you want to browse the files. This is optional; you can complete the setup without opening the project in VS Code. Use Notepad or another text editor when you need to edit a configuration file.

## 5. Set up the Python environment

A virtual environment keeps this project's Python packages separate from other Python projects on your computer.

### 5.1 Open PowerShell in the project folder

1. Open **Windows PowerShell** from the Start menu.
2. Enter the command below to move into the MCP project folder:

```powershell
cd "$HOME\GitHub\SolidEdge-MCP"
```

The commands in this guide are written for PowerShell. Command Prompt and the VS Code integrated terminal can also be used, but Command Prompt may require different command syntax. If you use the VS Code terminal, select PowerShell.

### 5.2 Install the project dependencies

Enter:

```powershell
uv sync --all-extras
```

This reads the project's dependency files, creates a local virtual environment (normally in a folder named .venv), and installs the Python packages required by the project.

Wait for the command to finish. The first installation may take a little time. Do not manually create a .venv folder first; let uv manage it.

### 5.3 Check that the environment works

Enter:

```powershell
uv run python --version
```

Confirm that it reports Python 3.11.

You can also check that the project's tests are discoverable:

```powershell
uv run pytest --collect-only -q
```

This checks test discovery only. It does **not** execute tests or prove that Solid Edge automation works.

If uv sync fails, read the first error message carefully. Check Python, internet access and whether your organisation blocks package downloads.

## 6. Install Gemini CLI and configure the server

Gemini CLI is Google's terminal-based AI tool. It runs in PowerShell and can launch the Solid Edge MCP server locally. The Gemini website and mobile app are not the same as Gemini CLI and cannot start this local server on your computer.

### 6.1 Install Gemini CLI

Open PowerShell and enter:

```powershell
npm install -g @google/gemini-cli
```

When installation finishes, start Gemini CLI:

```powershell
gemini
```

Follow the on-screen instructions to sign in with your Google account. Once signed in, exit Gemini CLI while you configure the MCP server.

If the installation command has changed, refer to https://github.com/google-gemini/gemini-cli.

### 6.2 Open or create settings.json

Gemini CLI reads MCP server settings from settings.json. For this guide, use the all-projects location:

```text
%USERPROFILE%\\.gemini\\settings.json
```

You can also use .gemini\\settings.json inside one project folder. The global location lets Gemini CLI access the server from any working directory.

1. Open File Explorer.
2. Enter %USERPROFILE%\\.gemini in the address bar.
3. Create the .gemini folder if it does not exist.
4. Create settings.json if it does not already exist.
5. Open the file in Notepad or VS Code.

Make sure Windows has not named it settings.json.txt. In File Explorer, enable **View → Show → File name extensions** to check.

### 6.3 Add the MCP server configuration

Add this configuration:

```json
{
  "mcpServers": {
    "solidedge": {
      "command": "uv",
      "args": [
        "--directory",
        "C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP",
        "run",
        "solidedge-mcp"
      ]
    }
  }
}
```

Replace YOUR_NAME with your Windows username.

- Use forward slashes in the project path.
- Check that every opening brace has a matching closing brace.
- Check commas and quotation marks; a JSON syntax error can stop the file loading.
- If the file already contains settings, keep them and add mcpServers alongside them.
- If Gemini CLI cannot find uv, run where.exe uv and use the full path to uv.exe as the command value.

Save the file.

## 7. Start Gemini CLI and check the connection

1. Open a new PowerShell window.
2. Start Gemini CLI by entering:

```powershell
gemini
```

3. At the Gemini CLI prompt, enter:

```text
/mcp
```

4. Press Enter.
5. Check that solidedge appears and its tools are listed.

If the server appears as disconnected, check whether Gemini CLI considers your current working folder trusted. Gemini CLI only starts local STDIO servers from trusted folders. Only trust a folder if you have reviewed its contents and are comfortable running its code. In the Gemini CLI session, use:

```text
/mcp
```

You can also exit Gemini CLI and check the configured server from PowerShell:

```powershell
gemini mcp list
```

If needed, navigate to the folder you intend to work in, review its contents, and use `gemini trust` to trust that folder. Do not trust folders containing code you do not trust.

A restart is important because the LLM application needs to reload its MCP configuration and launch the local server.

## 8. Test the connection with Solid Edge

1. Open Solid Edge manually.
2. Open a new chat or session in Gemini CLI.
3. Ask:

```text
Connect to the existing Solid Edge instance without starting another one.
Report the Solid Edge version and build. Do not modify any documents.
```

4. If the application asks permission to use an MCP tool, choose **Allow once** while learning.
5. Verify the reported version yourself in Solid Edge using **Help → About**.

After the read-only test succeeds, try these prompts one at a time:

1. Run a diagnostic on the API connection.
2. Create one blank part, but do not save it.
3. Sketch a simple rectangle and extrude it.
4. Ask for the part's mass properties.

Inspect Solid Edge after every CAD action. A successful tool response does not automatically prove that the resulting geometry is correct.

## 9. Expected results — are you on the right track?

Use this checklist as you work through the guide. If your result is different, stop at that step and troubleshoot before continuing.

| Stage | What you should see |
|---|---|
| Software installed | py -3.11 --version, git --version and uv --version each display a version number. |
| Project downloaded | A SolidEdge-MCP folder exists inside your GitHub folder and contains the project files. |
| Python environment ready | uv sync --all-extras finishes without an error, and uv run python --version reports Python 3.11. |
| MCP configuration saved | The client configuration contains a solidedge entry, with the correct uv.exe and project folder paths. |
| MCP server connected | Your LLM application shows solidedge as running or connected, and its MCP tools are listed. |
| Solid Edge test passed | The LLM can report the version/build of the already-open Solid Edge instance without changing a document. The result matches Help → About in Solid Edge. |

**Important:** Seeing the MCP tools listed confirms that the client can discover the tools. The read-only test in Step 8 is still needed to check communication with Solid Edge.

## 10. Common errors and how to fix them

| Problem | Why it may happen | How to fix it |
|---|---|---|
| py is not recognised | Python or the Python launcher is not on PATH. | Reinstall Python 3.11 with the Python launcher enabled, or ask IT to install it. Open a new PowerShell window and retry py -3.11 --version. |
| git is not recognised | Git is not installed or PowerShell has not refreshed PATH. | Install Git, close and reopen PowerShell, then retry git --version. |
| uv is not recognised | uv is not installed or its folder is not on PATH. | Reopen PowerShell. Run where.exe uv. If no path appears, follow uv's Windows installation instructions or ask IT for an approved installation. |
| node, npm or gemini is not recognised | Node.js/Gemini CLI is not installed or PATH has not refreshed. | Install Node.js LTS, close and reopen PowerShell, then check node --version and npm --version. Reinstall Gemini CLI with npm install -g @google/gemini-cli. |
| git clone says the folder already exists | The repository was already downloaded. | Do not clone it again. Run cd "$HOME\GitHub\SolidEdge-MCP" to enter the existing folder. |
| uv sync --all-extras fails | Python version, internet access, package download or dependency issue. | Check py -3.11 --version, confirm you are in the SolidEdge-MCP folder, then retry. If the error mentions network access or permissions, ask IT; do not bypass company controls. Keep the full error message. |
| Gemini CLI does not install | npm cannot download the package or global installation is blocked. | Check npm --version and your internet connection. If permissions or company policy block installation, ask IT for help. |
| Gemini CLI does not list solidedge | The settings file may be in the wrong location or its JSON may be invalid. | Check %USERPROFILE%\.gemini\settings.json. Confirm the file is named settings.json, not settings.json.txt. Check commas, quotation marks and braces. |
| Gemini lists the server as disconnected | The folder may not be trusted, or the command/path may be incorrect. | Run gemini mcp list, check the uv command and project path, and review the project folder. Only if you trust the folder contents, use gemini trust from that folder. |
| Gemini cannot find uv | uv is not on the PATH available to Gemini CLI. | Run where.exe uv in PowerShell and use the full path to uv.exe as the command value in settings.json. |
| Tools are listed but the Solid Edge test fails | The MCP client can see the tools, but Solid Edge communication may not be ready. | Open Solid Edge manually, wait until it is ready, then retry the read-only test. Check the exact tool error. |
| Software installation is blocked | Company device policy may restrict installation or downloads. | Contact IT for an approved installation method. Do not bypass company security controls. |

If the server still fails, run this from PowerShell:

```powershell
uv --directory "$HOME\GitHub\SolidEdge-MCP" run solidedge-mcp
```

If it starts and remains running, stop it with **Ctrl+C**. If it fails, save the complete error message. This helps identify whether the issue is with the server environment or Gemini configuration.

## 11. Keep your files organised

| Problem | What to check |
|---|---|
| Python command is not recognised | Check Python 3.11 and the Python launcher. Reopen PowerShell. |
| git is not recognised | Check the Git installation, then close and reopen PowerShell. |
| uv is not recognised | Reopen PowerShell and check uv's installation directory and PATH. |
| You do not have VS Code | No problem. VS Code is optional; use Notepad or another text editor for configuration files. |
| uv sync --all-extras fails | Check Python, internet access and whether package downloads are restricted. |
| MCP server is not listed or shows disconnected | Check the configuration syntax, uv path and repository folder path. Check the current folder trust status with `gemini mcp list`; only trust folders whose contents you have reviewed. |
| Server fails to start | Run the manual server command in Step 6 and read the error message. |
| Solid Edge only flashes in the taskbar | The connection may have succeeded. Click Solid Edge in the taskbar. |
| COM or connection errors | Open Solid Edge manually, confirm it is licensed and retry. |
| Software installation is blocked | Follow your organisation's IT and cybersecurity approval process. Do not bypass company restrictions. |

To test the server outside the LLM application, open PowerShell and run:

```powershell
uv --directory "$HOME\GitHub\SolidEdge-MCP" run solidedge-mcp
```

A startup banner followed by a process that remains running and waits for input indicates that the server started. Press **Ctrl+C** to stop it. Keep the complete error message if it fails.

## 12. Keep your files organised

Keep the upstream MCP server separate from your own test files. For example:

```text
C:\Users\YourWindowsUsername\GitHub\
    ├── SolidEdge-MCP\
    │     └── Upstream MCP server clone
    │
    └── SE_MCP_Tests\
          └── Your test CAD files
```

This helps avoid accidentally saving test parts or drafts inside the upstream server folder. Only use CAD files and company data in systems approved by your organisation.

## 13. References

- Gemini CLI: https://github.com/google-gemini/gemini-cli
- Node.js: https://nodejs.org/
- Upstream MCP server: https://github.com/tylerwagler/SolidEdge-MCP
- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads/win
- Visual Studio Code (optional): https://code.visualstudio.com/
- uv installation: https://docs.astral.sh/uv/getting-started/installation/

