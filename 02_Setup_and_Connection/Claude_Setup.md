# Solid Edge MCP Setup Guide — Claude Desktop (Windows)

This guide walks a beginner through setting up the local Solid Edge MCP server on Windows, from installing the required software to checking that an LLM can connect to Solid Edge.

The steps are based on a working Windows setup. Your software versions or installation paths may differ. Use the paths shown on your own computer rather than copying example paths blindly.

> **Important:** This guide sets up the existing upstream MCP server. It does not require you to edit the server's source code.

## 1. Understand what you are setting up

MCP (Model Context Protocol) allows an LLM application to communicate with an external tool. In this project, the LLM sends a request to the local Solid Edge MCP server, and the server communicates with Solid Edge through Windows COM automation.

```text
Claude Desktop (LLM application)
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

- A Windows 10 or Windows 11 computer.
- Designcenter Solid Edge 2025 or later installed, licensed and able to open (including 2025, 2026 and 2027).
- Permission to create and save a test part in Solid Edge.
- Internet access to download the required software and clone the GitHub repository.
- Claude Desktop installed, with access to local MCP servers.
- Approval from your organisation to use the application and local MCP servers, if applicable.

This project’s reference environment used:

| Software | Reference version |
|---|---|
| Windows | Windows 11 |
| Solid Edge | 2026 (build 226.00.08.04; reference environment) |
| Python | 3.11.9 |
| Git | 2.56.1.windows.1 |
| Visual Studio Code (optional editor) | 1.147.0 |
| uv | 0.13.10 |
| Claude Desktop 6.28899.6 |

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

You should see a Git version number.

### 3.3 Optional: Install Visual Studio Code

VS Code is an optional editor for viewing project files. You do not need it to run the setup commands. You can use Notepad or another text editor to view and edit configuration files instead. Using VS Code is **recommended** when checking for errors after editing the files.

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

You should see a uv version number. If the command is not recognised, reopen PowerShell and check that uv's installation directory is included in PATH.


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

You are now inside the local MCP project folder. **You should see the SolidEdge-MCP project files when you list the folder contents.** If you have already cloned the repository, do not clone it again; navigate into the existing folder.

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

Wait for the command to finish. The first installation may take a little time. Do not manually create a .venv folder first; let uv manage it. **When it completes successfully, PowerShell returns to the prompt without showing an error.**

### 5.3 Check that the environment works

Enter:

```powershell
uv run python --version
```

**You should see Python 3.11 followed by its version number.**

You can also check that the project's tests are discoverable:

```powershell
uv run pytest --collect-only -q
```

This checks test discovery only. It does **not** execute tests or prove that Solid Edge automation works.

If uv sync fails, read the first error message carefully. Check Python, internet access and whether your organisation blocks package downloads.

## 6. Connect the server to Claude Desktop

Claude Desktop needs to know how to start the local MCP server. This is configured in a file named `claude_desktop_config.json`.

### 6.1 Find the full path to uv.exe

Open PowerShell and enter:

```powershell
where.exe uv
```

Copy the full path ending in `uv.exe`. For example:

```text
C:\Users\YourWindowsUsername\.local\bin\uv.exe
```

Your actual path may be different. Use the path shown on your computer.

### 6.2 Find and open the configuration file

1. Open Claude Desktop.
2. Open **Settings**.
3. In the older settings layout, select **Developer**, then choose **Edit Config**.
4. If your version uses a different layout, check **Settings → Desktop app → Manage** beside Extensions for local MCP server management. The labels may vary by version.
5. If you cannot find **Edit Config**, open this location in File Explorer:

```text
%APPDATA%\Claude\claude_desktop_config.json
```

If the file does not exist, create a new file with that exact name inside the Claude folder.

Open the file in **VS Code** (recommended) or Notepad. In VS Code, you can use **File → Open File** and paste the file location above. VS Code helps highlight JSON formatting errors, but it is not required.

### 6.3 Edit the configuration

The configuration tells Claude which program to run and where the Solid Edge MCP project is stored.

In the example below, you only need to replace these paths:

- **uv.exe path:** Replace the example path after `"command"` with the full path you copied in Step 6.1.
- **Project folder path:** Replace the example path after `"--directory"` with the location of your `SolidEdge-MCP` folder. If you followed this guide, it will normally be inside your Windows user's `GitHub` folder.

Use forward slashes (`/`) in the JSON paths, as shown below.

**If this is a new or empty configuration file**, use the complete example below. Replace `YOUR_NAME` with your Windows username and check both paths against your computer:

```json
{
  "mcpServers": {
    "solidedge": {
      "command": "C:/Users/YOUR_NAME/.local/bin/uv.exe",
      "args": [
        "--directory",
        "C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP",
        "run",
        "solidedge-mcp"
      ],
      "env": {
        "SOLIDEDGE_MCP_LOG_LEVEL": "WARNING"
      }
    }
  }
}
```

**If the file already contains other MCP servers**, keep them. Add the `"solidedge"` entry inside the existing `"mcpServers"` object, separated from other entries with a comma. Do not create a second `"mcpServers"` object or replace your existing settings.

Before saving, check that:

- The `uv.exe` path points to the actual file on your computer.
- The project folder path points to the `SolidEdge-MCP` folder.
- Every opening brace has a matching closing brace.
- Property names and text values use double quotation marks.
- Entries are separated by commas, but there is no comma after the final entry.

Save the file. If VS Code shows a red underline or error indicator, check the nearby JSON punctuation.

## 7. Restart Claude Desktop and check the connection

1. Save the configuration file.
2. Fully quit Claude Desktop. Closing its window may leave it running in the system tray.
3. Find the Claude icon in the Windows system tray, right-click it and choose **Quit**.
4. Open Claude Desktop again.
5. Return to its local MCP server settings.
6. Check that solidedge appears and is running. **You should see `solidedge` listed as running in Claude's MCP server settings.**

A restart is important because the LLM application needs to reload its MCP configuration and launch the local server.

## 8. Test the connection with Solid Edge

1. Open Solid Edge manually.
2. Open a new chat or session in Claude Desktop.
3. Ask:

```text
Connect to the existing Solid Edge instance without starting another one.
Report the Solid Edge version and build. Do not modify any documents.
```

4. If the application asks permission to use an MCP tool, choose **Allow once** while learning.
5. Verify the reported version yourself in Solid Edge using **Help → About**. **The version and build reported by the LLM should match the details shown in Solid Edge.**

After the read-only test succeeds, try these prompts one at a time:

1. Run a diagnostic on the API connection.
2. Create one blank part, but do not save it.
3. Sketch a simple rectangle and extrude it.
4. Ask for the part's mass properties.

Inspect Solid Edge after every CAD action. A successful tool response does not automatically prove that the resulting geometry is correct.

## 9. Common errors and how to fix them

| Problem | Why it may happen | How to fix it |
|---|---|---|
| py is not recognised | Python or the Python launcher is not on PATH. | Reinstall Python 3.11 with the Python launcher enabled, or ask IT to install it. Open a new PowerShell window and retry py -3.11 --version. |
| git is not recognised | Git is not installed or PowerShell has not refreshed PATH. | Install Git, close and reopen PowerShell, then retry git --version. |
| uv is not recognised | uv is not installed or its folder is not on PATH. | Reopen PowerShell. Run where.exe uv. If no path appears, follow uv's Windows installation instructions or ask IT for an approved installation. |
| git clone says the folder already exists | The repository was already downloaded. | Do not clone it again. Run cd "$HOME\GitHub\SolidEdge-MCP" to enter the existing folder. |
| uv sync --all-extras fails | Python version, internet access, package download or dependency issue. | Check py -3.11 --version, confirm you are in the SolidEdge-MCP folder, then retry. If the error mentions network access or permissions, ask IT; do not bypass company controls. Keep the full error message. |
| Claude does not show solidedge | Configuration file location, JSON syntax or server path may be wrong. | Confirm the file is %APPDATA%\Claude\claude_desktop_config.json. Check commas, quotation marks and braces. Confirm the uv.exe and project paths are real. |
| Claude shows the server as disconnected or fails to start | Claude cannot launch uv, or the project path/configuration is incorrect. | Run where.exe uv, use that full path in the command field, check the project path, save the JSON, then fully quit Claude from the system tray and reopen it. |
| Claude cannot find the configuration option | Claude's settings layout may differ by version. | Check Settings → Developer or the local MCP/Extensions management area. You can open the standard config file path directly in Notepad. |
| Solid Edge connection or COM error | Solid Edge may not be open, licensed, or available to the server. | Open Solid Edge manually, wait until it is ready, then retry the read-only test. Check that the installed version is supported. |
| Software installation is blocked | Company device policy may restrict installation or downloads. | Contact IT for an approved installation method. Do not bypass company security controls. |

If the server still fails, run this from PowerShell while in the project folder:

```powershell
uv --directory "$HOME\GitHub\SolidEdge-MCP" run solidedge-mcp
```

If it starts and remains running, stop it with **Ctrl+C**. If it fails, save the complete error message. A manual start helps separate a server/environment problem from a Claude configuration problem.

## 10. Keep your files organised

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

## 11. References

- Claude Desktop: https://claude.ai/download
- Upstream MCP server: https://github.com/tylerwagler/SolidEdge-MCP
- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads/win
- Visual Studio Code (optional): https://code.visualstudio.com/
- uv installation: https://docs.astral.sh/uv/getting-started/installation/

