# Exercises

Learn Solid Edge MCP in two stages: first practise individual features, then combine components and apply them to engineering designs.

## 1. Feature Learning

Learn one operation at a time, such as sketching, extrusion, cutting, fillets, chamfers and patterns.

[Open Feature Learning](01_Feature_Learning/README.md)

## 2. Assembly Learning

Explore how separate parts fit and work together. Practise placing components, arranging an assembly and considering fit, clearances and design intent.

[Open Assembly Learning](02_Assembly_learning/README.md)

## How to use an exercise

1. Open Solid Edge and connect your LLM to the MCP server.
2. Use a new test part or assembly, or a copy. Keep original files unchanged.
3. Give the challenge prompt to your LLM.
4. Watch which MCP tools it selects and asks to run.
5. Inspect the model in Solid Edge and complete the verification checklist.

```mermaid
flowchart LR
    A["Your instruction"] --> B["LLM selects MCP tools"]
    B --> C["MCP server runs the operation"]
    C --> D["Solid Edge model or assembly"]
    D --> E["Inspect and improve"]
```

The feature exercises are based on operations previously tested in Solid Edge 2026. Assembly learning activities are starter challenges, not verified finished assemblies. Always inspect the actual model; a successful tool response alone does not prove the geometry or assembly is correct.

## Before you start

- Use millimetres unless the exercise says otherwise.
- Save each exercise as a separate part or assembly file.
- If the result differs, stop and inspect the model before continuing.
- Tool names and availability can vary by server version. Describe the design task clearly; let the LLM identify the available tools.
- Review [Prompt Learning](../03_Prompt_Learning/01_Introduction_to_Prompting.md) if you need help writing or improving your instructions.
