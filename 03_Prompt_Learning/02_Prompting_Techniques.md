# Prompting Techniques

Use these techniques to make your Solid Edge instructions clearer and easier to verify.

## 1. Give exact dimensions and units

Avoid unclear descriptions such as "make it quite large".

Instead, state the measurement and unit:

> Create a plate that is 120 mm long, 80 mm wide and 5 mm thick.

## 2. Describe position and orientation

Do not only describe the size. Explain where a feature belongs.

> Add a 10 mm diameter hole at the centre of the plate, passing through its full thickness.

For multiple features, describe their spacing or reference edges.

## 3. State what must not change

When editing an existing model, identify the geometry to preserve.

> Add four mounting holes to the plate. Keep the outside dimensions and thickness unchanged.

## 4. Ask the LLM to plan before acting

For a task with several operations, ask for a short plan first.

> Before modifying the model, outline the modelling steps and identify which MCP tools you expect to use. Wait for my approval before making changes.

This gives you a chance to catch misunderstandings early.

## 5. Ask for checks

Tell the LLM how to report the result.

> After creating the feature, report its dimensions and position. Do not assume the operation is correct; I will inspect it in Solid Edge.

## 6. Combine the techniques

**Example challenge:**

> Create a rectangular mounting plate in a new part. Use dimensions of 120 mm × 80 mm × 5 mm. Add four 8 mm diameter through-holes, one near each corner, with each hole centre 10 mm from the two nearest edges. Keep the plate centred around the origin. First explain your planned steps and identify the tools you will use. After modelling, report the dimensions and any operations that could not be completed.

## Quick checklist

Before sending a prompt, check:

- Is the task clear?
- Have I included important dimensions and units?
- Have I described the position and orientation?
- Have I stated what must stay unchanged?
- Have I explained how I want the result checked?

**Remember:** the LLM may misunderstand a request or choose an unsuitable tool. Review its plan and inspect the model after each important operation.
