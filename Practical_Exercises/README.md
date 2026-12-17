# Practical Exercises

Learn Solid Edge MCP by completing small CAD tasks and checking the actual model.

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
    D --> E["Inspect and verify"]
```

## Exercise pathway

| Exercise | Task | Verified reference |
|---|---|---|
| 01 | Sketch and extrude a block | TC-016, TC-018 |
| 02 | Cut a centred through-hole | TC-020 |
| 03 | Apply a fillet or chamfer | TC-021, TC-022 |
| 04 | Create and pattern holes | TC-024, TC-025 |

All four exercises are based on operations completed and checked in Solid Edge 2026. The evidence comes from the project's private test records. A successful tool response alone is not proof that a model is correct.

## Before you start

- Use millimetres unless the exercise says otherwise.
- Save each exercise as a separate part file.
- If the result differs, stop and inspect the model before continuing.
- Tool names and availability can vary by server version. Describe the design task clearly; let the LLM identify the available tools.

## Exercises

- [01 — Sketch and extrude a block](01_Sketch_and_Extrude.md)
- [02 — Cut a centred through-hole](02_Cut_a_Through_Hole.md)
- [03 — Fillet and chamfer edges](03_Fillet_and_Chamfer.md)
- [04 — Create and pattern holes](04_Hole_Pattern.md)

## Verification principle

Check the geometry in Solid Edge. Where available, use model-query tools to confirm dimensions, volume, surface area or bounding box. Compare both the visual result and the reported geometry.
