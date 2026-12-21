# Iterative Prompting

A first attempt may not produce the expected model. Instead of restarting with a completely new request, use follow-up prompts to inspect and improve the result.

## 1. Use a simple cycle

```mermaid
flowchart TD
    A["Describe the task"] --> B["LLM plans and uses MCP tools"]
    B --> C["Inspect the Solid Edge result"]
    C --> D{"Is it correct?"}
    D -->|"Yes"| E["Verify and save"]
    D -->|"No"| F["Describe the difference"]
    F --> G["Ask for a focused correction"]
    G --> C
```

## 2. Describe what is wrong

Avoid saying only:

> It is wrong. Fix it.

Instead, identify the difference:

> The hole is too close to the left edge. Move its centre 5 mm to the right. Keep the plate dimensions and the other three holes unchanged.

## 3. Change one thing at a time

When possible, make one focused change per prompt. This makes it easier to understand what changed and identify the cause if another error occurs.

## 4. Ask before repeating a failed operation

If a tool fails, do not repeatedly ask the LLM to run the same command without understanding the error.

Try:

> Explain the error in simple terms. Check whether the operation is supported and whether the input values are valid. Suggest the next step before trying again.

## 5. Keep track of the result

For a larger design, check each stage before continuing:

- Main shape created and dimensions checked.
- Features added and positions checked.
- Components placed and fit checked.
- Final model reviewed and saved.

## Practice

Ask the LLM to create a simple plate with a hole. Inspect the result and then give it one deliberate change, such as changing the hole diameter or moving its position.

Compare the result with your request. Did the LLM understand the change? Did it preserve the rest of the model?

**Remember:** prompting is a conversation. Give clear instructions, inspect the result, explain what needs changing and verify the correction.
