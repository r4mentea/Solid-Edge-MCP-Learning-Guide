# Think Like an Engineer: Ask Why Before You Build

**Goal:** Learn to turn an idea into a design that has a clear purpose, can work in real life, and can be checked against relevant engineering requirements.

A CAD model can look convincing without being functional, safe or legal to use. Engineers do more than create shapes: they understand the problem, make decisions using evidence, and test whether the solution works.

## 1. Use the What–Why–How questions

Keep asking questions until you can explain the purpose and prove that the design can meet it.

| Question | What you should understand |
|---|---|
| **What** am I making? | The product, system or component and its intended user. |
| **Why** is it needed? | The problem it solves and why the solution is useful. |
| **How** will it work? | The operating principle, parts, connections and materials. |
| **Why will that work?** | The engineering reason behind your choices, supported by calculations, standards or evidence. |
| **How will I prove it?** | The checks, calculations, tests or inspections needed. |

Do not stop at "it looks right". Ask what evidence would show that it works.

## 2. Turn the idea into requirements

Before modelling, write down what the design must achieve.

For example, for a water-tank support platform:

- **Function:** support the tank at its intended location.
- **Load:** identify the tank's full operating weight, including the water.
- **Stability:** consider tipping, movement and the supporting surface.
- **Materials:** choose materials suitable for the environment and expected load.
- **Access:** allow inspection, cleaning and maintenance.
- **Constraints:** available space, installation method, cost and relevant site conditions.

These are starting questions, not proof that a platform is safe. A qualified person must verify structural design where required.

## 3. Research before choosing a design

Ask the LLM to help investigate:

1. How do existing products or systems solve this problem?
2. What are the common failure points?
3. Which materials and manufacturing methods are suitable?
4. What calculations are needed?
5. Which requirements or standards apply?
6. What information is still missing?

Use reliable sources such as official regulators, standards bodies, technical documents and manufacturers' specifications. Ask the LLM to provide source links and distinguish confirmed facts from assumptions.

## 4. Check standards and Singapore regulations

A design may be subject to different requirements depending on what it is, how it is used, where it is installed, and whether it is supplied or sold.

Start with these questions:

- Is this a prototype, a product for sale, a building component or an installation?
- Is it used by the public, at home or in a workplace?
- Does it involve electricity, gas, water, pressure, lifting, fire safety or structural loads?
- Is it installed in or connected to an existing building or public utility?
- Which Singapore authority regulates this type of product or work?

Useful starting points:

- [Singapore Statutes Online](https://sso.agc.gov.sg/) — check current Acts and subsidiary legislation.
- [Enterprise Singapore: Standards, Technical References and Workshop Agreements](https://www.enterprisesg.gov.sg/grow-your-business/boost-capabilities/quality-and-standards/standards-technical-references-and-workshop-agreements) — learn about Singapore Standards (SS), Technical References (TR) and other standards.
- [Consumer Product Safety Office](https://www.consumerproductsafety.gov.sg/suppliers/overview/) — check consumer product safety requirements. Some household electrical, electronic and gas products are Controlled Goods under the CPSR; other general consumer goods may fall under the CGSR.
- [Building and Construction Authority](https://www1.bca.gov.sg/safety-and-standards/building-control-act/) — start here when the design involves building works or building-related requirements.

These are starting points, not a complete list. Identify the regulator and requirements that match your particular design. Do not assume that every standard is a law, or that following a standard automatically proves legal compliance. Some standards may be referenced by regulations, contracts or project specifications.

**Important:** An LLM's answer is not legal approval, engineering certification or regulatory clearance. Check the latest official requirements and consult a qualified professional or relevant authority when the design affects safety or requires approval.

## 5. Decide what to do next

Use this simple engineering workflow:

```mermaid
flowchart TD
    A["Identify the real problem"] --> B["Define what the design must do"]
    B --> C["Ask why each requirement matters"]
    C --> D["Research solutions, materials and requirements"]
    D --> E["Check standards and applicable Singapore regulations"]
    E --> F["Plan the design and calculations"]
    F --> G["Create the CAD model"]
    G --> H["Inspect, calculate and test"]
    H --> I{"Does the evidence meet the requirements?"}
    I -->|No| C
    I -->|Yes| J["Document the result and remaining risks"]
```

Do not jump straight from an idea to a detailed CAD model. Research and requirements help you decide what to model in the first place.

## 6. Ask the LLM to help you investigate

You can use this prompt as a starting point:

```text
I want to design: [describe your product or system].

Do not start modelling yet.

Help me think like an engineer:
1. What problem does this design solve, and who will use it?
2. Why is this solution suitable?
3. How should it work?
4. What functional, safety, material and environmental requirements should I consider?
5. What calculations or tests are needed to check that it will work?
6. Which standards may apply?
7. Which Singapore laws, regulations or authorities may be relevant?

Use current official Singapore sources where possible. Provide links for important claims. Separate confirmed requirements from assumptions and questions that still need verification.

Finish with the most important next steps before CAD modelling.
```

Do not accept an answer just because it sounds confident. Check the sources, challenge assumptions and ask follow-up questions.

## Knowledge checkpoint

1. What is the difference between a design that looks correct and one that has been shown to work?
2. Why should you identify requirements before modelling?
3. Why might two similar products have different regulatory requirements?
4. What evidence would you need before trusting your design?

**Try it:** Choose one of the engineering exercises in this repository. Before modelling, use the What–Why–How questions to identify its purpose, requirements, possible risks, relevant standards and the checks needed to validate it.

**Engineering mindset:** Do not only ask the LLM to make something. Ask it to help you understand why the design should work, how you can prove it, and what you need to check next.
