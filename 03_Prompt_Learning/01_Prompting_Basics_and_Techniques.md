# Prompting Basics: Starting and Continuing a Conversation

**Goal:** Learn how to start a useful conversation with an LLM, understand its response and decide what to do before sending your next prompt.

You do not need to know exactly what to build before you begin. Start with what you know and use the conversation to explore the rest.

## 1. Start with your idea

Tell the LLM what you want to create or explore. Your first prompt can be simple:

> make a street light

You can add more information if you already know what you want, but do not let the pressure to write a perfect prompt stop you from starting.

The first result gives you something to look at and discuss. It is a starting point, not necessarily the finished design.

## 2. Understand the response

After the LLM replies or makes a change, take a moment before sending another prompt.

- Read the response. What did the LLM say it has done?
- Open or check the model in Solid Edge.
- Look at the shape, features, positions and components.
- Compare the result with what you had in mind.
- Notice anything unfamiliar, missing or unexpected.

Do not rely only on the LLM's description. Check the actual CAD model as well.

## 3. Decide what to do before your next prompt

You have several options. You do not always need to ask for another modelling change immediately.

- **Ask a question:** Find out what a feature is for or why it was created.
- **Explore an idea:** Ask about alternatives or possible improvements.
- **Request an explanation:** Ask the LLM to explain a result in simpler terms.
- **Check a reference:** Look for an image, drawing, specification or other information that helps clarify your idea.
- **Make a decision:** Choose what you want to keep, remove, change or investigate.
- **Give it more thought:** Decide what you actually want before asking the LLM to modify the model.

For example:

> What is the rectangular feature at the bottom of the pole for?

> What are some other ways to design the base?

The LLM can suggest options, but you decide which direction to take.

## 4. Continue the conversation

Treat prompting as an ongoing conversation rather than a series of unrelated instructions.

If the LLM has already created a streetlight pole, you can say:

> Make the pole tapered and add two curved arms.

You do not need to describe the entire streetlight again if the earlier context is still clear.

However, repeat important information when:
- The LLM has misunderstood a requirement.
- A detail is important to the next change.
- The conversation has become long and the earlier instruction may no longer be clear.
- You need to correct an assumption.

A short reference to the existing model is usually enough when the context is clear.

## 5. Add detail when you know what matters

As your idea becomes clearer, give the LLM more specific instructions.

For example:

- **Initial idea:** "Make a street light."
- **After exploring:** "Make the pole tapered and add two curved arms."
- **More specific:** "Make the pole a tapered octagonal column and ensure both arms transition smoothly from the main body."

Precision helps communicate your intention, but a more detailed prompt is not automatically a better prompt. Include details when they help the LLM understand what you want.

Useful details may include:
- **Task:** What should be created or changed?
- **Dimensions and units:** Which measurements matter?
- **Position:** Where should a feature or component go?
- **Requirements:** What must the design do or preserve?
- **Expected result:** What should the LLM report or what will you inspect?

For complicated changes, you can ask the LLM to outline a short plan before modifying the model.

## 6. Use a prompt structure when it helps

This optional structure can help organise a complicated instruction. You do not need to complete every part for every prompt.

```text
Task:
[What should be created or changed?]

Dimensions and units:
[Important measurements, if known.]

Position:
[Location or orientation, if relevant.]

Requirements:
[What must the design do? What must stay unchanged?]

Expected result:
[What should be created, checked or reported?]
```

## Quick checklist

Before sending your next prompt, consider:

- Have I checked the LLM's response and the model in Solid Edge?
- Do I understand what was created?
- Would a question or reference help me?
- Have I decided what I want to do next?
- Is there an important detail I need to explain?

You do not need to know every answer. If you are unsure, ask the LLM to help you explore.

## Try it yourself

Start with a simple request such as:

> make a desk lamp

After the first response, do not immediately ask for another modelling change. Inspect the result in Solid Edge, ask the LLM two questions about the design, and then decide what you want to do next.

**Remember:** Start with what you know, ask about what you do not know, and use what you learn to guide the conversation.
