# Solid Edge MCP Learning Hub

A practical learning resource for connecting an LLM to Siemens Solid Edge through the Model Context Protocol (MCP).

This repository is for beginners, engineering students, engineers, developers and company teams who want to set up, use and understand MCP with Solid Edge.

## Learning pathway

| Stage | Learn | Outcome |
|---|---|---|
| 1. Foundations | MCP terminology, architecture and how MCP-assisted CAD differs from traditional CAD | Explain how a natural-language request reaches Solid Edge |
| 2. Setup and connection | Prepare the environment and connect a supported LLM client | Establish and verify a working connection |
| 3. Technical deep dive | Understand Python, MCP tools, COM/pywin32 and the Solid Edge API | Explain what happens behind each tool call |
| 4. Practical exercises | Create, modify and assemble CAD models | Complete engineering tasks using natural-language instructions |
| 5. Technical reference | Tool behaviour, troubleshooting and known limitations | Diagnose issues and understand current capabilities |
| 6. Testing and evaluation | Evidence-based tests and improvement opportunities | Evaluate reliability rather than relying only on tool messages |

Each lesson follows three questions: **What am I doing? Why am I doing it? What happens behind the scenes?** Practical checkpoints help learners confirm what they have understood.

## Start learning

### 1. Foundations
- [Introduction to MCP](Foundations/01_Introduction_to_MCP.md) — terminology, architecture, a Solid Edge request walkthrough and comparison with traditional CAD.

### 2. Setup and connection
Choose the guide for your LLM client:
- [Claude Desktop setup](Documentation/Claude_Setup.md)
- [ChatGPT Desktop setup](Documentation/ChatGPT_Desktop_Setup.md)
- [Gemini CLI setup](Documentation/Gemini_CLI_Setup.md)

The guides cover the supported client-specific setup paths. A local STDIO MCP server is not the same as a publicly hosted remote MCP URL.

### 3. Technical deep dive
- [Current MCP architecture and verified connection](Documentation/MCP_Architecture.md)

Further lessons will explain the Python implementation, MCP tool definitions, COM automation and Solid Edge API in more detail.

## Practical learning and reference

- **Practical exercises:** guided CAD tasks will progress from simple parts to more involved engineering challenges.
- **Technical reference:** tool explanations, setup notes, troubleshooting and known limitations.
- **Testing and evaluation:** recorded results, errors and suggestions provide evidence of what has and has not worked.

## Visual learning

Architecture and process diagrams are included where they make a concept easier to understand. Diagrams are maintained in the Markdown source where possible, so they can be reviewed and updated with the lessons.

## Important notes

- The LLM does not directly model geometry. It interprets a request and can call tools exposed by the MCP server.
- MCP defines the communication between the client and server; Python contains the automation logic in this implementation.
- The Python server communicates with Solid Edge through Windows COM automation.
- Solid Edge performs the CAD operation. Users must still inspect and validate the resulting model.
- Setup steps and available tools can vary by LLM client, server version and Solid Edge version. Follow the relevant guide and verify the versions in use.
- This learning repository is separate from the [upstream SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP). It documents how to learn and use the server; it does not modify the upstream project.

## Repository map

- `Foundations/` — MCP concepts and learning fundamentals.
- `Documentation/` — setup guides, architecture and known limitations.
- `Testing/` — test plan, results, errors and improvement suggestions.
- `Future_Development/` — potential improvements and future work.

**Learning principle:** understand the operation, understand the reason, then understand the code and communication behind it.
