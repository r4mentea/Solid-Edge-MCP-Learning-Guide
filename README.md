# Solid Edge MCP Learning Hub

A practical learning resource for connecting an LLM to Siemens Solid Edge through the Model Context Protocol (MCP).

For beginners, engineering students, engineers, developers and company teams who want to set up, use and understand MCP with Solid Edge.

## Learning pathway

| Stage | Learn | Outcome |
|---|---|---|
| 1. Foundations | MCP terminology, architecture and MCP-assisted CAD | Explain how a request reaches Solid Edge |
| 2. Setup and connection | Prepare the environment and connect an LLM client | Establish a working connection |
| 3. Technical deep dive | Python, MCP tools, COM and Solid Edge API | Understand what happens behind a tool call |
| 4. Practical exercises | Create, modify and assemble CAD models | Complete engineering tasks with MCP |
| 5. Technical reference | Tool behaviour and troubleshooting | Understand capabilities and limitations |
| 6. Testing and evaluation | Apply a structured test process | Evaluate results reliably (records are stored separately) |

Lessons stay concise and use diagrams and practical checkpoints. Each topic answers: **What am I doing? Why does it matter? What happens behind the scenes?**

## Start learning

### 1. Foundations
- [Module 01 — Introduction to MCP](Foundations/01_Introduction_to_MCP.md)

### 2. Setup and connection
- [Module 02 — Setup and connection](02_Setup_and_Connection/02_Setup_and_Connection.md)
- Choose the detailed guide for your LLM client:
  - [Claude Desktop setup](Documentation/Claude_Setup.md)
  - [ChatGPT Desktop setup](Documentation/ChatGPT_Desktop_Setup.md)
  - [Gemini CLI setup](Documentation/Gemini_CLI_Setup.md)

These guides cover local setup paths. A local STDIO MCP server is different from a remotely hosted MCP server URL.

### 3. Technical deep dive
- [Module 03 — How the MCP server works](03_Technical_Deep_Dive/03_How_the_MCP_Server_Works.md)
- [MCP architecture and verified connection](Documentation/MCP_Architecture.md)

## Practical learning and reference

- [**Practical exercises**](Practical_Exercises/README.md): guided, verified CAD tasks, from simple parts to engineering challenges.
- **Technical reference:** tool explanations, setup notes and known limitations.
- **Testing and evaluation:** detailed test plans, results, errors and suggestions are maintained in a separate private repository.

## Important notes

- The LLM does not directly create geometry. It can request tools exposed by the MCP server.
- MCP handles communication; Python implements the automation logic in this project.
- The Python server communicates with Solid Edge through Windows COM automation.
- Solid Edge performs the CAD operation. Users must still inspect and validate the model.
- Setup and tool availability vary by LLM client, server version and Solid Edge version.
- This learning repository is separate from the [upstream SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP). It explains how to learn and use the server; it does not modify the upstream project.

## Repository map

- `Foundations/` — MCP concepts.
- `02_Setup_and_Connection/` — setup learning module.
- `03_Technical_Deep_Dive/` — how the Python MCP server works.
- `Documentation/` — detailed client setup guides, architecture and known limitations.
- Testing records are maintained separately in a private repository and are not included here.
- `Future_Development/` — potential improvements.

**Learning principle:** understand the operation, understand why it is needed, then explore the technology behind it.
