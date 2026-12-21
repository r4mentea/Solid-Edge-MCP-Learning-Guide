# Module 01 — Introduction to MCP

**Purpose:** Understand what MCP is, why it is useful with Solid Edge, and how an MCP connection differs from a traditional CAD workflow.

**Audience:** Beginners, engineering students, engineers, developers and teams learning MCP for Solid Edge.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain MCP in simple terms.
2. Identify the main parts of an MCP connection.
3. Describe how a request travels from an LLM client to Solid Edge and back.
4. Explain why MCP can be useful in a CAD workflow.
5. Distinguish MCP-assisted CAD from traditional CAD.

## 1. What is MCP?

**MCP** stands for **Model Context Protocol**. It is an open protocol that standardises how an AI application connects to external tools and sources of information.

In this project, MCP provides a structured way for an LLM application to discover and call tools made available by the Solid Edge MCP server.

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

## 2. Why use MCP with Solid Edge?

Traditional CAD usually requires users to navigate the interface and perform each operation themselves. With MCP, an LLM can interpret a natural-language request and call supported Solid Edge tools on the user's behalf.

MCP can help users:
- Request supported CAD operations using natural language.
- Coordinate several supported operations in a sequence.
- Explore design ideas and make changes through conversation.
- Reduce repetitive interaction for tasks the server can automate.

**MCP does not automatically make every task faster or easier.** Its usefulness depends on the available tools, the quality of the instructions and the complexity of the model.

## 3. Understanding the architecture

The diagram shows the main components and direction of communication.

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
3. **MCP client:** manages MCP communication with the server.
4. **MCP server:** makes supported Solid Edge operations available as tools.
5. **Python automation functions:** contain the instructions for carrying out each operation.
6. **COM / pywin32:** provides the Windows automation connection used by this implementation.
7. **Solid Edge:** receives supported API operations and changes or reports on the CAD document.

The LLM does not directly draw geometry. It requests available tools; the server's implementation carries out the work through Solid Edge's automation interface.

## 4. What happens when you make a CAD request?

Imagine asking:

> Create a 100 mm × 50 mm rectangle and extrude it by 20 mm.

This is a simplified example. The exact tools and number of calls depend on the server's available capabilities and the LLM's plan.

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

The LLM may need several tool calls—for example, to create a sketch, add geometry, close the sketch and create an extrusion. A successful tool response is not proof that the final model is correct. Inspect the geometry in Solid Edge.

## 5. MCP-assisted CAD versus traditional CAD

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

## 6. Knowledge checkpoint

1. What does MCP stand for, and what problem does it solve?
2. What is the difference between the MCP client and MCP server?
3. How can MCP change the way a user interacts with Solid Edge?
4. Why must a user inspect the final model even if a tool reports success?

**Remember:** MCP provides another way to interact with supported Solid Edge operations. It does not replace Solid Edge, CAD knowledge or engineering judgement.
