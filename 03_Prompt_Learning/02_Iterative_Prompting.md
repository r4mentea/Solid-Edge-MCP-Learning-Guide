# Iterative Prompting

A first attempt may not produce the expected model. That is normal. Instead of restarting with a completely new request, use the conversation to inspect, understand and improve the result.

You do not need to know every detail before starting. A simple first prompt can give you something to react to. As you inspect the model, ask questions about unfamiliar parts, consider suggestions and decide what you want to develop next.

The earlier prompts provide context for later requests. You can build on that context rather than repeating the whole design every time. If an important requirement is misunderstood or no longer clear, explain it again.

## 1. Use a simple cycle

![The iterative prompting cycle](../charts/06_Iterative_Prompting_Cycle.svg)

A useful cycle is not only about correcting mistakes. It is also about learning what is possible:

1. **Prompt:** Start with an idea, even if it is broad.
2. **Inspect:** Look at what the LLM created in Solid Edge.
3. **Question:** Ask what unfamiliar features do, why they were chosen or what alternatives exist.
4. **Decide:** Choose what you want to keep, change or explore.
5. **Prompt again:** Give the next instruction using what you have learned.

You can ask questions after every important result, not just when something goes wrong. This helps you understand the design and make your own decisions.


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

## Real example: Developing a streetlight pole

This example is based on a real sequence of prompts used with Claude and the Solid Edge MCP server. The user's prompts are kept informal to show how a real design conversation can develop. Claude's questions and suggestions are shown separately so you can see how the AI can help guide the next step.

![Conceptual stages of the streetlight design](../charts/05_Streetlight_Design_Iterations.svg)

*The diagram is a simplified explanation of the design stages. It is not a screenshot of the user's CAD model.*

### 1. Start with a basic model

The first requests were short:

> can you craft a street light pole on solid edge

> make a base for this pole

The user then asked for lights and supplied street-lighting requirements, including stability and wind loading, materials and galvanising, a tapered octagonal column, double-arm poles, maintainable luminaires, earthing, an access door and sensors:

> yes please, and i want you to add lights as well, follow these guidelines, if cannot do some then tell me which ones cant be done and suggest whether it will be helpful

**What this teaches:** You do not need to write a perfect prompt at the beginning. The simple request created a starting point. The later message added context as the learner discovered which requirements mattered. That progression is part of learning, not a failure to prompt properly.

### 2. Choose the next modelling step

Claude suggested several possible improvements and asked the user which to do first:

- Rebuild the pole as a tapered octagon using a loft.
- Add an earth stud and a door panel.
- Split the model into an assembly containing the pole, bolts and luminaires so that different materials could be assigned.

Claude also asked:

> Want me to do the anchor bolts next?

The user sometimes chose from a list rather than describing the operation again. For example, one selected action was to tilt the luminaires toward the road and add a road and kerb to the ground slab.

**What this teaches:** An LLM can suggest a sensible order of work and offer options. You still need to decide which option matches your design intent. When documenting a choice, include the actual action—not just its option number.

### 3. Inspect the shape and refine it

As the model developed, the user gave follow-up instructions such as:

> is there a way to add lighting on it? test the luminosity and also give a platform ground for this street pole. what's the rectangular thing at the bottom of the pole?

> the base should be on the ground, not underneath. here is the lta street lighting guideline.

> could the lamp post be curved out instead of a perpendicular shape?

> the protrusion in the middle between the arms annoys me, either remove it or add a little detail to look it very smooth and appealing to look at

> as in remove it where there's nothing protruding and it's just a smooth transition into the arms as if the pole split into 2 arms

These prompts show how inspection leads to more specific design feedback. The user noticed the base position, the shape of the arms and an unwanted protrusion, then described the appearance they wanted instead.

**What this teaches:** Look at the actual CAD model and describe what you see. Explaining what looks wrong—and what you want instead—is more useful than simply asking the LLM to make it better.

### 4. Add internal details and electrical features

The user next explored how to add details inside the pole and arms:

> we can make the arms hollow, but also add the wires that connects to the light

> ok do 1,2 and 3, and then try to make the wires flexible

Claude later suggested three possible next steps:

1. Widen the median to 2.2 m for the 1,000 mm clearance.
2. Add 25 mm J-bolts and a bigger base plate.
3. Add a junction box or fuse at the door opening for the cable.

The user selected the second suggestion. In a later instruction, the user also asked for four M8 earth bolts inside the pole.

The user asked what the rectangular feature at the bottom was and whether it could be used to access the switch or wiring. The conversation then developed into an access-door feature with visible electrical components:

> ok then can you make it to where it is a door, and when it opens, it can see the fuse and terminals, add the fuse and wires

**What this teaches:** Build the main geometry first, then add details that serve a purpose. Ask the LLM to explain unfamiliar features before deciding whether to keep or modify them. When choosing from a list, repeat the selected action in your own words so the conversation remains clear.

### 5. Check visibility and connections

At one point, the user reported that the electrical details were not visible and clarified what was needed:

> i see nothing, if you could, patch a hole at the bottom of the pole for where the door panel connects, which shows the fuse/wires/terminal. this is to show that when you open the door panel, you can see what is inside.

The user also asked for mate constraints so that the separate parts would be properly connected.

**What this teaches:** A feature being created does not mean it is visible or correctly connected. Inspect the model in Solid Edge. If something is missing, explain what should be visible, where it should be and how it should relate to nearby parts.

### 6. What to learn from this example

- Begin with the main shape; add detail in stages.
- Give the LLM requirements and relevant reference material.
- Inspect the model and describe the specific change you want.
- Treat AI suggestions as options, not instructions you must accept.
- When choosing an option, repeat its meaning instead of replying only with a number.
- Ask what an unfamiliar feature is before modifying it.
- Check that parts are visible, positioned correctly and connected as intended.

**Engineering reminder:** A model that looks like a streetlight is not automatically safe or compliant. Structural strength, wind loading, materials, corrosion protection, electrical safety, earthing and lighting performance require appropriate engineering checks. A visual model alone does not prove these requirements are met.

### Try it yourself

Choose a simple object and develop it in stages. After each stage, inspect the Solid Edge model and write one follow-up prompt that describes a specific improvement. If the LLM offers several options, choose one and restate the action in your own words. Check that the change was made without damaging the parts that were already correct.

**Remember:** Prompting is a conversation. Start with an idea, inspect what is created, ask questions, make your own decisions and build on the context. Be precise when you know what matters, but do not let the pressure to write a perfect first prompt stop you from beginning.
