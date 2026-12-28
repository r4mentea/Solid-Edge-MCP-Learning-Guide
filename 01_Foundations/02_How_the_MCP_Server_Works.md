# Module 02 — How the MCP Server Works

**Goal:** Understand how a chat request becomes a Solid Edge action.

You do not need to understand every Python file. Just learn the main flow.

## 1. Inside the server

Instead of repeating the full connection journey from Module 01, this view looks inside the Python server and shows what its main parts do.

![Inside the Solid Edge MCP server: tool functions, registration, COM worker and connection layer](../charts/03_Inside_the_MCP_Server.svg)

## 2. What is an MCP tool?

A **tool** is a function the LLM can request.

**Analogy:** Think of a tool as one service on a workshop's service menu. One service might create a sketch; another might inspect a document. The LLM can request a listed service, but it cannot request an operation the server does not provide.


For example, the Solid Edge server provides sketch tools such as `draw`. The tool receives the requested shape and coordinates, then passes the work to the Python sketch manager.

A simplified example:

```python
def draw(shape, x1, y1, x2, y2):
    if shape == "line":
        return sketch_manager.draw_line(x1=x1, y1=y1, x2=x2, y2=y2)
```

This is a simplified teaching example. The actual server supports more shapes and validates inputs.

## 3. How does the server make tools available?

The server uses FastMCP to register its tools. The project groups tool functions by task, such as sketching, documents and assemblies.

**Analogy:** Registering a tool is like adding a service to the workshop's menu. The service may exist as a Python function, but registration makes it available for the MCP server to offer to the client.


For example, the actual sketching module registers its tools like this:

```python
register_tool(mcp, draw, tags={"sketch"})
```

The registration helper also makes sure tool calls run on the server's COM worker thread and applies tool safety information.

## 4. How does Python reach Solid Edge?

The server uses **COM automation** through the Python package `pywin32`.

A useful way to picture the connection is:

- **Solid Edge API:** the official set of controls that software can use to ask Solid Edge to perform supported actions. Think of it as the control panel for the application.
- **COM:** the Windows communication technology this implementation uses to reach those controls. Think of it as the connection bridge between the Python program and Solid Edge.
- **pywin32:** the Python package that lets the server use Windows COM features. Think of it as an adapter that lets Python work with that bridge.

These comparisons are simplified. COM is a Windows software component technology, not a physical cable, and the API is a software interface, not a graphical control panel.


When connecting, it first tries to attach to an existing Solid Edge session. If needed, it can start a new one.

The connection code uses:

```python
win32com.client.GetActiveObject("SolidEdge.Application")
```

Python can then call Solid Edge API methods through the COM connection.

## 5. Where to look in the source code

You can explore these files in the [upstream SolidEdge-MCP repository](https://github.com/tylerwagler/SolidEdge-MCP):

- [`server.py`](https://github.com/tylerwagler/SolidEdge-MCP/blob/master/src/solidedge_mcp/server.py) — creates the MCP server.
- [`tools/sketching.py`](https://github.com/tylerwagler/SolidEdge-MCP/blob/master/src/solidedge_mcp/tools/sketching.py) — defines sketch tools.
- [`tools/_registry.py`](https://github.com/tylerwagler/SolidEdge-MCP/blob/master/src/solidedge_mcp/tools/_registry.py) — registers tools and prepares calls.
- [`backends/connection.py`](https://github.com/tylerwagler/SolidEdge-MCP/blob/master/src/solidedge_mcp/backends/connection.py) — connects Python to Solid Edge.

## 6. Important limitation: Solid Edge Simulation

The MCP server can only perform operations exposed through its registered tools. Its current toolset does not provide direct control over Solid Edge Simulation, so you should not assume the AI can set up, run or interpret an engineering simulation through MCP.

You can still use Solid Edge Simulation directly in the Solid Edge application. For tasks such as stress, displacement, deformation or factor-of-safety analysis, run the appropriate study in Solid Edge and review the results yourself.

**Remember:** Creating or modifying a 3D model is not the same as validating its engineering performance. A model generated through MCP is not automatically simulation-tested or verified.

## 7. Knowledge checkpoint

1. What is an MCP tool?
2. What does Python do between the LLM and Solid Edge?
3. What is COM used for?

**Remember:** the LLM chooses and requests a tool, Python runs the automation logic, and Solid Edge performs the CAD operation.
