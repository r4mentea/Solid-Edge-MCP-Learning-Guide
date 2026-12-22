# Solid Edge MCP Learning Hub

A practical learning resource for connecting an LLM to Siemens Solid Edge through the Model Context Protocol (MCP).

For beginners, engineering students, engineers, developers and company teams who want to understand, set up and apply MCP with Solid Edge.

## Learning pathway

| Stage | Learn | Outcome |
|---|---|---|
| 1. Foundations | What MCP is, why it is useful and how the server works | Understand how a request reaches Solid Edge |
| 2. Setup and connection | Prepare the environment and connect an LLM client | Establish a working connection |
| 3. Prompt learning | Give clear instructions, refine requests and think through engineering decisions | Communicate design intent and plan a workable solution |
| 4. Exercises | Practise CAD features and apply them to assemblies and engineering objects | Use MCP in practical design tasks |

Lessons stay concise and use diagrams and practical checkpoints. Each topic answers: **What am I doing? Why does it matter? What happens behind the scenes?**

> **Our learning principle:** Start with what you know, ask about what you don't know, and build towards what you imagine.

## Start learning

### 1. Foundations
- [Module 01 — Introduction to MCP](01_Foundations/01_Introduction_to_MCP.md)
- [Module 02 — How the MCP server works](01_Foundations/02_How_the_MCP_Server_Works.md)

### 2. Setup and connection
- [Module 02 — Setup and connection](02_Setup_and_Connection/02_Setup_and_Connection.md)
- [Download and install Designcenter Solid Edge](02_Setup_and_Connection/Solid_Edge_Download_and_Installation.md) — skip this if the Windows desktop version is already installed.
- Choose the detailed guide for your LLM client:
  - [Claude Desktop setup](02_Setup_and_Connection/Claude_Setup.md)
  - [ChatGPT Desktop setup](02_Setup_and_Connection/ChatGPT_Desktop_Setup.md)
  - [Gemini CLI setup](02_Setup_and_Connection/Gemini_CLI_Setup.md)

These guides cover local setup paths. A local STDIO MCP server is different from a remotely hosted MCP server URL.

### 3. Prompt learning
- [Prompting: clear instructions and useful techniques](03_Prompt_Learning/01_Prompting_Basics_and_Techniques.md) — learn how to write clear prompts and guide the LLM.
- [Iterative prompting](03_Prompt_Learning/02_Iterative_Prompting.md) — inspect a result and improve it through focused follow-up prompts.
- [Think like an engineer](03_Prompt_Learning/03_Engineering_Thinking.md) — ask What–Why–How questions, define requirements, and investigate functionality, standards and relevant Singapore regulations before modelling.

### 4. Exercises
- [Exercises summary](04_Exercises/SummaryEx.md) — overview of the learning activities.
- [Feature Learning summary](04_Exercises/01_Feature_Learning/SummaryFL.md) — learn one Solid Edge feature at a time.
- [Assembly Learning summary](04_Exercises/02_Assembly_learning/SummaryAL.md) — combine components and understand how parts fit together.

## Important notes

- The LLM does not directly create geometry. It can request tools exposed by the MCP server.
- MCP handles communication; Python implements the automation logic in this project.
- The Python server communicates with Solid Edge through Windows COM automation.
- Solid Edge performs the CAD operation. Users must still inspect and validate the model.
- Setup and tool availability vary by LLM client, server version and Solid Edge version.
- This learning repository is separate from the [upstream SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP). It explains how to learn and use the server; it does not modify the upstream project.

## Repository map

- `01_Foundations/` — MCP concepts, architecture and how the server works.
- `02_Setup_and_Connection/` — Solid Edge installation, setup module and detailed Claude, ChatGPT and Gemini connection guides.
- `03_Prompt_Learning/` — clear prompting, iterative refinement and engineering thinking.
- `04_Exercises/01_Feature_Learning/` — individual CAD feature exercises.
- `04_Exercises/02_Assembly_learning/` — assembly and engineering design exercises.
- `charts/` — all SVG diagrams used throughout the learning lessons.

Testing records, errors, known limitations and internal improvement tracking are maintained separately in a private repository.

**Learning principle:** understand the operation, communicate the design intent, then use it to create something useful.
