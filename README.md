# Solid Edge MCP Learning Hub

A practical learning resource for connecting an LLM to Siemens Solid Edge through the Model Context Protocol (MCP).

Designed for beginners, engineering students and engineers who want to understand MCP, connect it to Solid Edge and explore what they can create with it.

## Learning pathway

| Stage | What you will learn | What you will be able to do |
|---|---|---|
| 1. Foundations | What MCP is and how it connects an LLM to Solid Edge | Understand the basic architecture and see MCP in action |
| 2. Setup and connection | Install the required software and connect an LLM client | Establish a working local connection |
| 3. Prompt learning | Start conversations, refine models and question design decisions | Communicate ideas and develop them through iteration |
| 4. Exercises | Build a simple table by hand, then use MCP to create multi-part designs | Understand basic CAD steps and apply MCP to practical modelling and assembly challenges |
| 5. Limitations | Learn about issues observed during Solid Edge MCP testing | Know what to watch out for when using certain operations |

> **Our learning principle:** Start with what you know, ask about what you don't know, and build towards what you imagine.

## Start learning

### 1. Foundations
- [Introduction to MCP](01_Foundations/01_Introduction_to_MCP.md) — understand MCP and see a short Solid Edge demonstration.
- [How the MCP server works](01_Foundations/02_How_the_MCP_Server_Works.md) — follow how a request travels from the LLM to Solid Edge.

### 2. Setup and connection
- [Setup and connection overview](02_Setup_and_Connection/02_Setup_and_Connection.md)
- [Download and install Designcenter Solid Edge](02_Setup_and_Connection/Solid_Edge_Download_and_Installation.md) — skip this if the Windows desktop version is already installed.
- Choose the detailed guide for your LLM client:
  - [Claude Desktop setup](02_Setup_and_Connection/Claude_Setup.md)
  - [ChatGPT Desktop setup](02_Setup_and_Connection/ChatGPT_Desktop_Setup.md)

These guides use a local MCP server over STDIO. The available connection methods and features depend on the LLM client, account and organisation settings.

### 3. Prompt learning
- [Prompting Basics](03_Prompt_Learning/01_Prompting_Basics_and_Techniques.md) — start with an idea and learn how to continue a conversation.
- [Refining Your Model](03_Prompt_Learning/02_Refining_Your_Model.md) — inspect results, make focused changes and learn from unsuccessful operations.
- [Thinking Like an Engineer](03_Prompt_Learning/03_Thinking_Like_an_Engineer.md) — consider purpose, practicality, local requirements and validation.

### 4. Exercises
- [Exercises overview](04_Exercises/SummaryEx.md)
- [Manual CAD Basics](04_Exercises/01_Manual_CAD_Basics/SummaryMC.md) — build a small table by hand, then try it with MCP.
- [Assembly Exercises](04_Exercises/02_Assembly_Exercises/SummaryAE.md) — explore products made from separate parts.
- [Guiding Prompts](04_Exercises/Guiding_Prompts.md) — optional ideas to help you explore each exercise.

### 5. Limitations
- [Known Limitations](05_Limitations/Known_Limitations.md) — review issues observed during testing and what to take note of.

## Important notes

- The LLM does not directly create geometry. It requests operations through tools made available by the MCP server.
- MCP handles communication; Python implements the automation logic in this project.
- The Python server communicates with Solid Edge through Windows COM automation.
- Solid Edge performs the CAD operations. Always inspect and validate the resulting model yourself.
- MCP does not replace engineering knowledge, CAD judgement, calculations or design validation.
- Setup instructions and available tools may change with client, server and Solid Edge versions. Check the relevant software documentation when needed.
- This learning repository is separate from the [upstream SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP). It teaches you how to understand and use the server; it does not modify the upstream project.

## Repository map

- `01_Foundations/` — MCP concepts, introduction and server architecture.
- `02_Setup_and_Connection/` — Solid Edge installation and LLM client setup guides.
- `03_Prompt_Learning/` — prompting, model refinement and engineering thinking.
- `04_Exercises/01_Manual_CAD_Basics/` — manual modelling and assembly, then the same task with MCP.
- `04_Exercises/02_Assembly_Exercises/` — product and engineering assembly exercises.
- `04_Exercises/Guiding_Prompts.md` — optional prompt ideas for the exercises.
- `05_Limitations/` — known issues observed while using the Solid Edge MCP server.
- `charts/` — SVG diagrams used throughout the learning materials.

Detailed testing records and internal improvement tracking are maintained separately in a private repository.
