# Solid Edge MCP Learning Hub

A practical learning resource for connecting an LLM to Siemens Solid Edge through the Model Context Protocol (MCP).

For beginners, engineering students, engineers, developers and company teams who want to set up, use and understand MCP with Solid Edge.

## Learning pathway

| Stage | Learn | Outcome |
|---|---|---|
| 1. Foundations | MCP terminology, architecture and MCP-assisted CAD | Explain how a request reaches Solid Edge |
| 2. Setup and connection | Prepare the environment and connect an LLM client | Establish a working connection |
| 3. Technical deep dive | Python, MCP tools, COM and Solid Edge API | Understand what happens behind a tool call |
| 4. Practical exercises | Learn individual CAD features, then build engineering objects | Apply modelling skills to practical designs |
| 5. Reference and guides | Architecture and troubleshooting | Find supporting information and understand limitations |

Lessons stay concise and use diagrams and practical checkpoints. Each topic answers: **What am I doing? Why does it matter? What happens behind the scenes?**

## Start learning

### 1. Foundations
- [Module 01 — Introduction to MCP](01_Foundations/01_Introduction_to_MCP.md)

### 2. Setup and connection
- [Module 02 — Setup and connection](02_Setup_and_Connection/02_Setup_and_Connection.md)
- Choose the detailed guide for your LLM client:
  - [Claude Desktop setup](02_Setup_and_Connection/Claude_Setup.md)
  - [ChatGPT Desktop setup](02_Setup_and_Connection/ChatGPT_Desktop_Setup.md)
  - [Gemini CLI setup](02_Setup_and_Connection/Gemini_CLI_Setup.md)

These guides cover local setup paths. A local STDIO MCP server is different from a remotely hosted MCP server URL.

### 3. Technical deep dive
- [Module 03 — How the MCP server works](03_Technical_Deep_Dive/03_How_the_MCP_Server_Works.md)
- [MCP architecture and verified connection](05_Reference_and_Guides/MCP_Architecture.md)

### 4. Practical exercises
- [Feature Learning](04_Practical_Exercises/01_Feature_Learning/README.md) — learn one Solid Edge feature at a time.
- [Engineering Projects](04_Practical_Exercises/02_Engineering_Projects/README.md) — combine features to create useful objects and solve design challenges.

### 5. Reference and guides
- [Known limitations](05_Reference_and_Guides/Known_Limitations.md)
- [Flaws and MCP limitations](FLAWS_AND_MCP_LIMITATIONS.md)

Detailed test plans, results, errors and improvement suggestions are maintained in a separate private repository.

## Important notes

- The LLM does not directly create geometry. It can request tools exposed by the MCP server.
- MCP handles communication; Python implements the automation logic in this project.
- The Python server communicates with Solid Edge through Windows COM automation.
- Solid Edge performs the CAD operation. Users must still inspect and validate the model.
- Setup and tool availability vary by LLM client, server version and Solid Edge version.
- This learning repository is separate from the [upstream SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP). It explains how to learn and use the server; it does not modify the upstream project.

## Repository map

- `01_Foundations/` — MCP concepts.
- `02_Setup_and_Connection/` — setup module and detailed Claude, ChatGPT and Gemini connection guides.
- `03_Technical_Deep_Dive/` — how the Python MCP server works.
- `04_Practical_Exercises/01_Feature_Learning/` — individual CAD feature exercises.
- `04_Practical_Exercises/02_Engineering_Projects/` — guided object-design challenges.
- `05_Reference_and_Guides/` — architecture and known limitations.
- Testing records and internal improvement tracking are maintained separately in a private repository.

**Learning principle:** understand the operation, understand why it is needed, then use it to create something useful.
