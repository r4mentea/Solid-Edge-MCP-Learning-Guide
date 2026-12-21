# Module 03 — Introduction to Prompting

**Goal:** Learn how to describe a CAD task clearly so the LLM can choose suitable MCP tools.

Prompting is the way you communicate your task and design intent to the LLM. A useful prompt does not need to be long. It needs to be clear.

## 1. What should a good prompt include?

For a Solid Edge task, try to state:

- **Task:** What do you want to create or change?
- **Dimensions:** What sizes, values and units should be used?
- **Position:** Where should the feature or component be placed?
- **Expected result:** What should the finished model look like or do?
- **Constraints:** What must stay unchanged or be avoided?

## 2. Improve a basic prompt

**Too vague**

> Make a block.

**Clearer**

> Create a rectangular block that is 100 mm long, 50 mm wide and 20 mm high.

**More complete**

> In a new part, create a rectangular block measuring 100 mm × 50 mm × 20 mm. Use millimetres and centre the block around the origin. After creating it, report the dimensions and wait for me to check the model.

The extra details reduce guesswork.

## 3. A simple prompt structure

```text
Task:
[What should be created or changed?]

Dimensions and units:
[Give the required measurements.]

Position:
[Describe the location or orientation.]

Requirements:
[State important constraints or details.]

Expected result:
[Explain what should be checked or reported.]
```

You do not need every heading for every task. Include the details that matter.

## 4. Start small

For a complex design, do not ask for everything at once. Begin with the main shape, check it, then add details.

For example:
1. Create the base.
2. Add the required holes or cut-outs.
3. Add connecting components.
4. Inspect and refine the design.

## Knowledge checkpoint

1. Why is "make a block" not a very clear instruction?
2. Which details help the LLM understand your design intent?
3. Why can breaking a large task into smaller steps be useful?

**Try it:** Rewrite "make a lamp" with a purpose, approximate dimensions, main components and expected result.
