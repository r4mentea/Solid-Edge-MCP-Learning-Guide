# Module 01 — Introduction to MCP

**Purpose:** Understand what MCP is, why it is useful with Solid Edge, and how an MCP connection differs from a traditional CAD workflow.

**Audience:** Beginners, engineering students, engineers, developers and teams learning MCP for Solid Edge.

> **Start with what you know, ask about what you don't know, and build towards what you imagine.**

## Learning outcomes

By the end of this module, you should be able to:

1. Explain MCP in simple terms.
2. Identify the main parts of an MCP connection.
3. Describe how a request travels from an LLM client to Solid Edge and back.
4. Explain why MCP can be useful in a CAD workflow.
5. Distinguish MCP-assisted CAD from traditional CAD.

## 1. What is MCP?

**MCP** stands for **Model Context Protocol**. It is an open protocol that standardises how an AI application connects to external tools and sources of information. Think of it as a translator between the AI and external tools.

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

### A simple analogy: asking a workshop to do a job

Imagine asking a workshop to make something for you. You explain what you need, the workshop coordinator works out the request, and a communication desk passes it to the specialist team. The team can then use the services available in that workshop.

The parts of the MCP connection have similar roles:

| MCP concept | Workshop analogy |
|---|---|
| **LLM** | The coordinator who understands your request and works out what needs to happen. |
| **MCP host** | The workspace where you talk to the coordinator, such as Claude Desktop. |
| **MCP client** | The communication desk inside that workspace that sends and receives MCP messages. |
| **MCP protocol** | The agreed rules and format used to communicate. |
| **MCP server** | The specialist workshop that makes certain services available. |
| **MCP tools** | The individual services the workshop can perform, such as creating a sketch or checking model information. |
| **Solid Edge** | The actual CAD workbench where the model is created or changed. |

This is only an analogy to help you picture the roles. In the actual setup, the host contains the MCP client, and the client communicates with the server using the MCP protocol.

**Keep these ideas separate:** MCP is the communication protocol. The MCP server is the program that implements the server side of that protocol. Python is used to write the server and its automation functions. Solid Edge is the CAD application being controlled.

## 2. Why use MCP with Solid Edge?

Traditional CAD usually requires users to navigate the interface and perform each operation themselves. With MCP, an LLM can interpret a natural-language request and call supported Solid Edge tools on the user's behalf.

MCP can help users:
- Request supported CAD operations using natural language.
- Coordinate several supported operations in a sequence.
- Explore design ideas and make changes through conversation.
- Reduce repetitive interaction for tasks the server can automate.

**MCP does not automatically make every task faster or easier.** Its usefulness depends on the available tools, the conversation and the complexity of the model.

### Start with an idea, then develop it

You do not need to be an experienced CAD user or know every design detail before you begin. A simple request such as:

> make a street light

is a reasonable starting point. The LLM can help create an initial concept. You can then inspect it, ask what unfamiliar features are for, explore alternatives and decide what you want to change.

Each prompt adds to the conversation. The LLM can use the earlier context to understand follow-up requests, so you do not have to describe the entire design again every time. If an important detail is unclear or may have been lost, restate it.

The aim is not to write the perfect prompt on the first attempt. It is to use the conversation to discover, understand and gradually develop your design.

**Remember:** You can start with limited knowledge. Your questions, observations and design decisions are part of the learning process.

## See MCP in action

Before looking at the technical details, watch this short demonstration of Solid Edge MCP being used through Claude.

https://github.com/user-attachments/assets/1c8edd01-47c5-4822-b178-4567c3f08c26

In this example, a natural-language request is used to plan and create door-handle components, add the required hardware to an assembly, and check the result in Solid Edge. It gives you an idea of what you will learn to do as you work through this hub.

The video is a demonstration of one workflow, not a promise that every design task can be automated in the same way. Available operations depend on the MCP server's tools and the model being worked on.

## 3. Understanding the architecture

The illustration below shows the main components and how they connect.

![MCP architecture: from user request to Solid Edge](../charts/01_MCP_Architecture.svg)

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

![Request journey: from chat message to CAD result](../charts/02_Request_to_CAD_Action.svg)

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
