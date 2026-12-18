# Module 01 — Introduction to MCP

**Purpose:** Understand what MCP is, how it connects an LLM to Solid Edge, and how this differs from a traditional CAD workflow.

**Audience:** Beginners, engineering students, engineers, developers and teams learning MCP for Solid Edge.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain MCP in simple terms.
2. Identify the main parts of an MCP connection.
3. Describe how a request travels from an LLM client to Solid Edge and back.
4. Distinguish MCP communication from the Python automation code.
5. Explain how MCP-assisted CAD differs from traditional CAD.

## 1. What is MCP?

**MCP** stands for **Model Context Protocol**. It is an open protocol that standardises how an AI application connects to external tools and sources of information.

In this project, MCP provides a structured way for an LLM application to discover and call tools made available by the Solid Edge MCP server.

A short terminology guide:

| Term | Meaning in this project |
|---|---|
| LLM | The language model that interprets the user's request and decides what assistance or tool call is needed. |
| MCP host | The AI application the user works in, such as Claude Desktop. |
| MCP client | The part of the host application that communicates with an MCP server. |
| MCP server | The program that exposes available tools to the client. |
| MCP tool | A defined action the model can request, such as creating a sketch or querying model information. |
| Python | The language used by this server to implement automation logic. |
| COM / pywin32 | Windows technology and Python bindings used by this implementation to communicate with Solid Edge. |
| Solid Edge API | The application programming interface through which supported Solid Edge operations can be accessed. |

**Keep these ideas separate:** MCP is the communication protocol. The MCP server is the program that implements the server side of that protocol. Python is used to write the server and its automation functions. Solid Edge is the CAD application being controlled.

## 2. Understanding the architecture

The following diagram shows the main components and the direction of communication.

```mermaid
flowchart TD
    U["User<br/>Natural-language request"]
    H["MCP host<br/>LLM application"]
    C["MCP client<br/>Inside the host"]
    S["Solid Edge MCP server<br/>Python"]
    P["Automation functions<br/>Tool implementation"]
    COM["Windows COM / pywin32"]
    SE["Siemens Solid Edge"]

    U --> H
    H --> C
    C <-->|"MCP messages"| S
    S --> P
    P --> COM
    COM <-->|"Solid Edge API calls"| SE
    SE -->|"Operation result"| COM
    COM --> P
    P --> S
    S -->|"Tool result via MCP"| C
    C --> H
    H --> U
```

### What each component does

1. **User:** describes the intended design operation.
2. **MCP host:** provides the conversation interface and uses its LLM to interpret the request.
3. **MCP client:** manages the MCP communication with the server.
4. **MCP server:** makes supported Solid Edge operations available as tools.
5. **Python automation functions:** contain the instructions for carrying out each operation.
6. **COM / pywin32:** provides the Windows automation connection used by this implementation.
7. **Solid Edge:** receives the supported API operations and changes or reports on the CAD document.

The LLM does not directly draw geometry. It requests available tools; the server's implementation carries out the work through Solid Edge's automation interface.

### A connection example

With the Claude Desktop setup in this learning hub, Claude Desktop launches the MCP server locally and communicates with it over **STDIO**. The Python server then uses **Windows COM automation** to communicate with Solid Edge. Other LLM clients may use a different connection setup; follow the relevant client guide in Section 2.

## 3. What happens when you make a CAD request?

Imagine asking:

> Create a 100 mm × 50 mm rectangle and extrude it by 20 mm.

This is a simplified example of the workflow. The exact tools and number of calls depend on the server's available capabilities and the LLM's plan.

```mermaid
sequenceDiagram
    actor User
    participant LLM as LLM application
    participant Client as MCP client
    participant Server as Python MCP server
    participant SE as Solid Edge via COM

    User->>LLM: Create a rectangle and extrude it
    LLM->>Client: Request an appropriate MCP tool
    Client->>Server: Send tool call
    Server->>SE: Execute supported CAD operation
    SE-->>Server: Return operation result
    Server-->>Client: Return tool result
    Client-->>LLM: Provide result
    LLM-->>User: Explain outcome or next step
```

In a real modelling task, the LLM may need several tool calls—for example, to create a sketch, add geometry, close the sketch and create an extrusion. A successful tool response is not proof that the final model is correct. Inspect the geometry in Solid Edge.

## 4. MCP-assisted CAD versus traditional CAD

MCP does not replace Solid Edge. It adds another way to request and perform supported operations.

| Traditional CAD workflow | MCP-assisted CAD workflow |
|---|---|
| User navigates menus, commands and feature tools. | User describes the intended operation in natural language. |
| User selects geometry and enters parameters manually. | The LLM interprets parameters and passes them to available tools. |
| User performs each operation through the CAD interface. | The LLM can coordinate multiple supported tool calls. |
| User decides the sequence of commands. | The LLM can propose or manage a sequence, subject to available tools and model context. |
| User checks the result. | User must still check the result and validate the design. |

### What changes—and what does not?

**What changes**
- The interaction can begin with natural language.
- Repetitive supported operations can be requested through tools.
- Multiple operations may be coordinated in a conversation.
- The LLM can help explain errors and suggest next steps.

**What does not change**
- Solid Edge remains the CAD system that creates and stores the model.
- The server can only perform operations for which it has suitable tools and implementation.
- Geometry, dimensions, constraints, material choices and engineering requirements still need validation.
- The user remains responsible for checking design intent, manufacturability, safety and correctness.

## 5. Why learn what happens behind the scenes?

Understanding the architecture helps you troubleshoot problems.

For example:
- If the LLM cannot see a tool, check the client-server connection and tool discovery.
- If a tool is visible but fails, the issue may be in the server function, its inputs or the Solid Edge API call.
- If the tool reports success but the model is wrong, inspect the actual CAD document and verify the geometry.

This is why later modules explore the Python code, MCP tool definitions, COM and the Solid Edge API.

## 6. Knowledge checkpoint

Try answering these questions without looking back:

1. What does MCP stand for, and what problem does it solve?
2. What is the difference between the MCP client and MCP server?
3. Does the LLM directly create the CAD geometry?
4. What role does Python play in this Solid Edge MCP implementation?
5. Why must a user inspect the final model even if a tool reports success?

**Practical checkpoint:** Explain the journey of the rectangle-and-extrusion request from the user's message to Solid Edge, then back to the LLM.

You are ready for the next module when you can describe the roles of the host, client, server, Python automation and Solid Edge without confusing them.
