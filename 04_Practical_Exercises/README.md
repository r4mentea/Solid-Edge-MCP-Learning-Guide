# Practical Exercises

Learn Solid Edge MCP in two stages: first practise individual features, then combine them to create useful objects.

## 1. Feature Learning

Learn one operation at a time, such as sketching, extrusion, cutting, fillets, chamfers and patterns.

[Open Feature Learning](01_Feature_Learning/README.md)

## 2. Engineering Projects

Apply what you have learned to practical designs such as a cup, water bottle, computer mouse, desk lamp and water-tank platform.

[Open Engineering Projects](02_Engineering_Projects/README.md)

## How to use an exercise

1. Open Solid Edge and connect your LLM to the MCP server.
2. Use a new test part or a copy. Keep original files unchanged.
3. Give the challenge prompt to your LLM.
4. Watch which MCP tools it selects and asks to run.
5. Inspect the model in Solid Edge and complete the verification checklist.

```mermaid
flowchart LR
    A["Your instruction"] --> B["LLM selects MCP tools"]
    B --> C["MCP server runs the operation"]
    C --> D["Solid Edge model"]
    D --> E["Inspect and improve"]
```

The four feature exercises are based on operations completed and checked in Solid Edge 2026. The engineering projects are starter challenges, not verified finished models. Always inspect the actual model; a successful tool response alone does not prove the geometry is correct.

## Before you start

- Use millimetres unless the exercise says otherwise.
- Save each exercise as a separate part file.
- If the result differs, stop and inspect the model before continuing.
- Tool names and availability can vary by server version. Describe the design task clearly; let the LLM identify the available tools.
