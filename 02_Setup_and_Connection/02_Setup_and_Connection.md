# Module 02 — Setup and Connection

**Goal:** Prepare your computer, connect an LLM application to the Solid Edge MCP server, and confirm that the connection works.

Follow the short overview here, then open the setup guide for your chosen LLM client. You do not need to read every client guide.

## 1. What you need

- Windows computer.
- Designcenter Solid Edge 2025 or later installed and working (including 2025, 2026 and 2027).
- An approved LLM application that supports local MCP servers.
- Permission to install software and run local MCP servers.
- Internet access to download the required tools and MCP project.

**Version compatibility:** The Solid Edge MCP server is compatible with Designcenter Solid Edge 2025 onwards, including Designcenter Solid Edge 2027. The original setup reference environment used Solid Edge 2026. Available operations may still depend on the MCP server's supported tools and the Solid Edge API.

For company computers, follow IT and cybersecurity requirements. Do not bypass software restrictions or expose the local CAD server to the internet.

## 2. The software you will use

| Software | Why it is needed |
|---|---|
| Python | Runs the MCP server's automation code. |
| Git | Downloads the MCP server project. |
| PowerShell | Recommended terminal for running setup commands. |
| uv | Sets up the Python environment and installs project packages. |
| LLM application | Provides the chat interface and MCP client. |
| Solid Edge | Performs the actual CAD operations. |

**In simple terms:** Git gets the project, uv prepares it, Python runs it, the LLM connects to it, and Solid Edge carries out the CAD work.

## 3. Setup process

Use **PowerShell as the primary terminal** for the commands in these guides. Command Prompt and the VS Code integrated terminal can also work, but some commands use different syntax in Command Prompt. VS Code is optional; another text editor can be used to view or edit configuration files.

```mermaid
flowchart TD
    A["1. Check requirements"] --> B["2. Install Python, Git and uv"]
    B --> C["3. Download the Solid Edge MCP project"]
    C --> D["4. Install project packages with uv"]
    D --> E["5. Configure your LLM application"]
    E --> F["6. Restart the LLM application"]
    F --> G["7. Check the MCP connection"]
    G --> H["8. Run a read-only test"]
```

The detailed instructions and configuration differ by LLM application. Use the matching guide below.

## 4. Choose your LLM setup guide

- [Claude Desktop — Windows setup](Claude_Setup.md)
- [ChatGPT Desktop — Windows setup](ChatGPT_Desktop_Setup.md)
- [Gemini CLI — Windows setup](Gemini_CLI_Setup.md)

These guides use the local Solid Edge MCP server over STDIO. Gemini CLI is not the same as the Gemini website. Check that your chosen client and account support the required MCP connection method.

## 5. Check that it works

After following your chosen guide:

1. Open Solid Edge manually.
2. Restart your LLM application.
3. Check that the `solidedge` MCP server is shown as connected and its tools are available.
4. Ask the LLM to connect to the existing Solid Edge instance and report its version and build. Tell it not to modify any documents.
5. Confirm the version in Solid Edge using **Help → About**.

Do not begin with a valuable or company-critical CAD file. Use a test document and inspect Solid Edge after every modelling operation.

## 6. If the connection fails

| Symptom | First thing to check |
|---|---|
| Server is not listed | Check the MCP configuration and restart the LLM application. |
| Server cannot start | Check the Python environment, uv path and project folder path. |
| Tools are listed but calls fail | Confirm Solid Edge is open and check the error returned by the tool. |
| Installation is blocked | Contact your IT team for an approved installation method. |

For more help, see the troubleshooting section in your chosen setup guide.

## Knowledge checkpoint

1. What does Python do in this setup?
2. Why do you need uv?
3. What is the purpose of the LLM configuration?
4. Which application actually performs the CAD operation?

**Practical checkpoint:** establish the connection and complete the read-only version check without modifying a document.
