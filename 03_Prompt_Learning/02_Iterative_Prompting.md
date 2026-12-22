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


## Real example: Developing a streetlight pole

This example follows a real sequence of prompts used with Claude and the Solid Edge MCP server. The prompts were informal and often depended on what the user could see in the CAD model. That is normal in iterative design.

![Conceptual stages of the streetlight design](../charts/05_Streetlight_Design_Iterations.svg)

*The diagram is a simplified explanation of the design stages. It is not a screenshot of the user's CAD model.*

### 1. Start with the main shape

The first requests focused on creating the streetlight pole and its base, then adding the lights. The user also supplied street-lighting guideline points and asked the LLM to report which requirements it could not carry out.

**What this teaches:** Start with the overall object, then introduce important design requirements. Supplying requirements gives the LLM more context than simply asking it to make a streetlight.

### 2. Inspect and correct the structure

As the model developed, the user asked the LLM to:
- Carry out the requested modelling steps in order.
- Check the lighting and ground/platform arrangement.
- Identify an unexpected rectangular feature near the bottom.
- Move the base so it sat correctly on the ground.
- Change the straight arms into curved arms.
- Improve the shape where the two arms branched from the pole.

Some follow-up prompts were very short, such as **“Do number 2”** and **“So 2.”** These worked because they referred to options or steps already discussed.

**What this teaches:** Short prompts can work when the conversation has clear context. If the reference is unclear, name the feature or repeat the intended change.

### 3. Add details and functionality

The next requests asked for hollow arms, internal wires and flexible wire routing. The user then asked about the rectangular feature again and explored whether it could provide access to switches or wiring.

The design was refined to include an access door, a visible opening, a fuse, wires and terminals.

**What this teaches:** Develop the main geometry first. Add internal details after the overall structure is in place, and ask the LLM to explain unfamiliar features before deciding whether to keep them.

### 4. Check what actually changed

At one point, the user reported **“I see nothing”** and clarified that the pole needed a visible hole or door opening so the electrical components could be seen.

**What this teaches:** Do not assume that a successful tool response means the requested feature is visible or correct. Inspect the model in Solid Edge. If the result is missing, explain exactly what should be visible and where.

### 5. What to learn from this example

- Build the main form before adding small details.
- Give the LLM requirements and relevant reference material.
- Use follow-up prompts to correct one design issue at a time.
- Ask what an unfamiliar feature is before modifying it.
- Be specific about visibility, position and connection when a feature is not clear.
- Inspect the CAD model after every important change.

**Engineering reminder:** A model that looks like a streetlight is not automatically safe or compliant. Structural strength, wind loading, materials, corrosion protection, electrical safety, earthing and lighting performance require appropriate engineering checks. A visual model alone does not prove these requirements are met.

### Try it yourself

Choose a simple object and develop it in stages. After each stage, inspect the Solid Edge model and write one follow-up prompt that describes a specific improvement. Check that the change was made without damaging the parts that were already correct.
