# Summary — Assembly Learning

This folder contains starter challenges for exploring how separate parts can be combined into useful products and engineering designs.

## How to work through these challenges

Use the [Iterative Prompting lesson](../../03_Prompt_Learning/02_Iterative_Prompting.md) as a reference while completing an exercise. It shows how to develop a model through a series of prompts instead of trying to create everything in one request.

A useful approach is:

1. **Start with the main design.** Describe the product and its purpose.
2. **Add the components.** Ask the LLM to create the separate parts needed.
3. **Assemble the parts.** Explain how the components should be positioned and connected.
4. **Inspect and refine.** Check the model in Solid Edge and describe any specific problems or changes.
5. **Verify the result.** Check dimensions, alignment, fit, clearances and connections where applicable.

You do not have to follow these stages in exactly the same order for every project. Adapt them to the product and its assembly requirements. Keep prompts focused, inspect each change and avoid restarting the whole model when only one part needs correction.

## Starter projects

- [Design a cup](01_Cup.md)
- [Design a water bottle](02_Water_Bottle.md)
- [Design a computer mouse](03_Computer_Mouse.md)
- [Design a desk lamp](04_Desk_Lamp.md)
- [Design a water-tank platform](05_Water_Tank_Platform.md)

The challenges encourage users to identify components, describe how they should connect, prompt the LLM to create or modify the design, and inspect the result in Solid Edge.

These are starter challenges, not verified finished models or assemblies. Available assembly operations depend on the MCP server version. If an operation is unsupported, users can identify that limitation and complete the step manually in Solid Edge.

For help writing clear instructions, see [Prompting Basics and Techniques](../../03_Prompt_Learning/01_Prompting_Basics_and_Techniques.md).
