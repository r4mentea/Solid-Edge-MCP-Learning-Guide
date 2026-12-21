# Module 03 — Prompting: Clear Instructions and Useful Techniques

**Goal:** Learn how to explain your design intent so the LLM can choose suitable MCP tools and make changes that you can check.

A prompt is an instruction or question you give the LLM. It does not need to be long. It needs to be clear about what you want and what matters.

## 1. What should a good prompt include?

For a Solid Edge task, consider these details:

- **Task:** What do you want to create or change?
- **Dimensions:** What sizes, values and units should be used?
- **Position:** Where should the feature or component be placed?
- **Requirements:** What must the design do? What must stay unchanged?
- **Expected result:** What should the finished model look like or do?
- **Verification:** How should the result be checked?

You do not need every detail for every task. Include the information that affects the result.

## 2. Make a vague prompt clearer

**Too vague**

> Make a block.

**Clearer**

> Create a rectangular block that is 100 mm long, 50 mm wide and 20 mm high.

**More complete**

> In a new part, create a rectangular block measuring 100 mm × 50 mm × 20 mm. Use millimetres and centre the block around the origin. After creating it, report the dimensions and wait for me to check the model.

The extra details reduce guesswork.

## 3. Useful prompting techniques

### Give exact dimensions and units

Avoid descriptions such as "make it quite large".

> Create a plate that is 120 mm long, 80 mm wide and 5 mm thick.

### Describe position and orientation

Do not only describe the size. Explain where a feature belongs.

> Add a 10 mm diameter hole at the centre of the plate, passing through its full thickness.

For multiple features, describe their spacing or reference edges.

### State what must not change

When editing an existing model, identify the geometry to preserve.

> Add four mounting holes to the plate. Keep the outside dimensions and thickness unchanged.

### Ask the LLM to plan before acting

For a task with several operations, ask for a short plan first.

> Before modifying the model, outline the modelling steps and identify which MCP tools you expect to use. Wait for my approval before making changes.

This gives you a chance to catch misunderstandings early.

### Ask for checks

Tell the LLM how to report the result.

> After creating the feature, report its dimensions and position. Do not assume the operation is correct; I will inspect it in Solid Edge.

## 4. Combine the techniques

**Example challenge:**

> Create a rectangular mounting plate in a new part. Use dimensions of 120 mm × 80 mm × 5 mm. Add four 8 mm diameter through-holes, one near each corner, with each hole centre 10 mm from the two nearest edges. Keep the plate centred around the origin. First explain your planned steps and identify the tools you will use. After modelling, report the dimensions and any operations that could not be completed.

## 5. A simple prompt structure

Use this as a starting point and adjust it to your task:

```text
Task:
[What should be created or changed?]

Dimensions and units:
[Give the required measurements.]

Position:
[Describe the location or orientation.]

Requirements:
[State what the design must do and what must stay unchanged.]

Expected result:
[Explain what should be checked or reported.]
```

For a complex design, start with the main shape, check it, then add details. You can build the design in stages rather than asking for everything at once.

## Quick checklist

Before sending a prompt, ask yourself:

- Is the task clear?
- Have I included important dimensions and units?
- Have I described the position and orientation?
- Have I stated what the design must do?
- Have I explained what must stay unchanged?
- Have I said how the result should be checked?

## Knowledge checkpoint

1. Why is "make a block" not a very clear instruction?
2. Which details help the LLM understand your design intent?
3. Why should you ask for a plan before a complex modelling task?
4. Why is it important to inspect the result in Solid Edge?

**Try it:** Rewrite "make a lamp" with its purpose, approximate dimensions, main components and expected result.

**Remember:** the LLM may misunderstand a request or choose an unsuitable tool. Review its plan and inspect the model after important operations.
