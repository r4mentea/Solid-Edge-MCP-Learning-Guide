# Module 03 — Prompting: Clear Instructions and Useful Techniques

**Goal:** Learn how to communicate with the LLM, explore design ideas and improve a Solid Edge model through conversation.

You do not need to know exactly what to build before you begin. A prompt can be as simple as:

> make a street light

That is a valid starting point. The LLM can help create an initial model, and you can decide what to do next after seeing the result.

## 1. Start simple and build on the conversation

Think of prompting as a conversation, not a one-time instruction. Each prompt gives the LLM more context about your idea and preferences.

For example:

1. **Start with an idea:** "make a street light"
2. **Look at the result:** Notice its shape, parts and anything you do not understand.
3. **Ask questions:** "What is the rectangular part at the bottom for?" or "What other base designs could work?"
4. **Choose what you want:** Ask the LLM to make a change or explore one of its suggestions.
5. **Continue developing:** Inspect the updated model and decide what to improve next.

Your first prompt does not have to contain every dimension, component or engineering requirement. You may not know those details yet. Discovering them as you explore is part of learning.

## 2. Ask questions, not just for changes

After an important modelling step, take a moment to understand what was created. Useful questions include:

- What is this component for?
- Why did you choose this shape or arrangement?
- What other ways could we design this?
- What would happen if I changed this feature?
- Is anything important missing from the design?
- Which parts or details should I check in Solid Edge?

You can also ask the LLM to suggest possible next steps. Treat those suggestions as ideas to consider, not instructions you must accept. You decide which direction the design should take.

## 3. Become more precise when you know what you want

Being exact does not automatically make a prompt better. Precision makes your design intention clearer, but it is difficult to specify details you do not yet understand.

As you learn more about the design, add the details that matter. For example:

- **Starting idea:** "Make a street light."
- **After exploring:** "Can you make the pole tapered and add two curved arms?"
- **After understanding the shape:** "Make the pole a tapered octagonal column and ensure both arms transition smoothly from the main body."

The later prompts are more specific because the learner has developed a clearer idea—not because every beginner should start with that level of detail.

Research, reference images and technical guidance can help you discover requirements. Experience also helps you judge which details matter and what is practical to build.

## 4. Useful details to include when they matter

When you know the requirements, these details can help the LLM understand your design:

- **Task:** What do you want to create or change?
- **Dimensions and units:** What sizes or measurements are important?
- **Position:** Where should a feature or component be placed?
- **Requirements:** What must the design do? What must stay unchanged?
- **Expected result:** What should the finished model look like or do?
- **Verification:** What should be checked or reported?

You do not need to include every item in every prompt. Use the details that are relevant to the change you are making.

### Give exact dimensions and units

When a measurement matters, state it clearly.

> Create a plate that is 120 mm long, 80 mm wide and 5 mm thick.

### Describe position and orientation

> Add a 10 mm diameter hole at the centre of the plate, passing through its full thickness.

### State what must not change

When editing an existing model, identify the geometry to preserve.

> Add four mounting holes to the plate. Keep the outside dimensions and thickness unchanged.

### Ask the LLM to plan before a complex task

For a task with several operations, you can ask for a short plan before allowing changes.

> Before modifying the model, outline the modelling steps and identify which MCP tools you expect to use. Wait for my approval before making changes.

### Ask for checks

> After creating the feature, report its dimensions and position. I will inspect the model in Solid Edge.

## 5. Use a prompt structure when it helps

For a complex task, this structure can help you organise your instructions. It is a guide, not a form you must complete for every prompt.

```text
Task:
[What should be created or changed?]

Dimensions and units:
[Include important measurements, if known.]

Position:
[Describe the location or orientation, if relevant.]

Requirements:
[What must the design do? What must stay unchanged?]

Expected result:
[What should be checked or reported?]
```

For a complex design, start with the main shape, inspect it and add details in stages. You can use this structure whenever it makes the task easier to explain.

## Quick checklist

Before sending a prompt, consider:

- Have I explained what I want to do?
- Is there an important detail the LLM needs to know?
- Would a question help me understand the current model?
- Should I ask for a plan before a complex change?
- How will I inspect or verify the result?

It is fine if you cannot answer every question yet. Ask the LLM to help you explore what you do not know.

## Knowledge checkpoint

1. Why is it okay to begin with a simple prompt?
2. How can earlier messages help the LLM understand a follow-up request?
3. Why might asking questions after a modelling step help you learn?
4. When should you include exact dimensions or other precise requirements?
5. Why must you still inspect the result in Solid Edge?

**Try it:** Start with a simple request such as "make a desk lamp". After seeing the first result, ask the LLM two questions about the design before deciding what to change.

**Remember:** Clear details are useful when you know what matters. You do not need to know everything at the beginning. Start with an idea, ask questions, explore the result and let your understanding guide the next prompt.
