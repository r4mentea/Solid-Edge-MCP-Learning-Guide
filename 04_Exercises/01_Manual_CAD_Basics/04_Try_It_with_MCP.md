# Exercise 04 — Try It with MCP

**Goal:** Build the same table through conversation and see how the experience differs.

## Before you start

- Finish the table by hand in Exercises 01 to 03.
- Connect your LLM to Solid Edge. See [Setup and connection](../../02_Setup_and_Connection/02_Setup_and_Connection.md).
- Create a separate folder for the MCP version so your original files are not overwritten. Tell the LLM where to save.

## Challenge

Ask your LLM to help you build the same table. Use your own words. There is no perfect prompt to copy.

| Part | Size |
|---|---|
| Leg | 10 mm diameter, 30 mm tall |
| Peg | 5 mm diameter, 3 mm tall |
| Tabletop | 100 × 60 × 3 mm |
| Holes | Four 5 mm holes, each 10 mm from the two nearest edges |
| Corners | Tabletop corners rounded to a 1 mm radius |

## Design questions

- Will you describe the whole table at once or one part at a time?
- What does the LLM need to know about how the parts fit together?
- How will you check that the result is correct?

## Build and check

Let each MCP operation finish before clicking in Solid Edge. Then compare the result with your manual table:

- Are the sizes correct?
- Are the holes in the right place?
- Do the legs fit and touch the tabletop?

If something is wrong, describe what you see and ask for a change. You can also finish a step by hand. Some assembly operations may not be available through your MCP server. See [Known Limitations](../../05_Limitations/Known_Limitations.md).

## What difference did you notice?

- Which steps were easier to describe than to do by hand?
- Which steps were easier to do yourself?
- How did your manual experience help you check the result?

**Improve it:** Ask MCP to make the tabletop corners rounder or change the leg height. How would you make the same change by hand?

[Need ideas for what to try next?](../Guiding_Prompts.md#exercise-04--try-it-with-mcp).
