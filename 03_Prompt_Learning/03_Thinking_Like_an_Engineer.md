# Thinking Like an Engineer: Question the Design

**Goal:** Learn to question whether a design is needed, useful, practical and suitable for the place where it will be used—and what evidence is needed to show that it works.

A CAD model can look convincing without being functional, safe or legal to use. Engineers do more than create shapes: they understand the problem, make decisions using evidence, and test whether the solution works.

**Analogy:** A 3D model of a chair can look comfortable and sturdy on screen, but that does not prove it can safely support a person. The model is like a drawing of the idea; verification is the checking, calculation or testing that provides evidence it will work. The same principle applies to engineering designs made with MCP.


## 1. Understand the problem and its purpose

Keep asking questions until you can explain the purpose and prove that the design can meet it.

| Question | What you should understand |
|---|---|
| **What** am I making? | The product, system or component and its intended user. |
| **Why** is it needed? | The problem it solves and why the solution is useful. |
| **How** will it work? | The operating principle, parts, connections and materials. |
| **Why will that work?** | The engineering reason behind your choices, supported by calculations, standards or evidence. |
| **How will I prove it?** | The checks, calculations, tests or inspections needed. |

Do not stop at "it looks right". Ask what evidence would show that it works.

## 2. Decide whether the solution is useful and practical

Before modelling, write down what the design must achieve.

For example, for a water-tank support platform:

- **Function:** support the tank at its intended location.
- **Load:** identify the tank's full operating weight, including the water.
- **Stability:** consider tipping, movement and the supporting surface.
- **Materials:** choose materials suitable for the environment and expected load.
- **Access:** allow inspection, cleaning and maintenance.
- **Constraints:** available space, installation method, cost and relevant site conditions.

These are starting questions, not proof that a platform is safe. A qualified person must verify structural design where required.

## 3. Check whether the design suits its intended location

Ask the LLM to help investigate:

1. How do existing products or systems solve this problem?
2. What are the common failure points?
3. Which materials and manufacturing methods are suitable?
4. What calculations are needed?
5. Which requirements or standards apply?
6. What information is still missing?

Use reliable sources such as official regulators, standards bodies, technical documents and manufacturers' specifications. Ask the LLM to provide source links and distinguish confirmed facts from assumptions.

## 4. Investigate local standards and regulations

A design that is suitable in one country may not be suitable in another. Requirements can differ depending on local laws, climate, infrastructure, intended users, installation conditions and how the product will be supplied or used.

Ask:
- Which country or region will use this design?
- Which authorities are responsible for this type of product or installation?
- Are there local standards, codes or regulations that apply?
- Are there restrictions on materials, dimensions, electrical systems or installation?
- Does the design need approval, certification or inspection?

For a Singapore-based project, useful starting points include:

- [Singapore Statutes Online](https://sso.agc.gov.sg/) — check current Acts and subsidiary legislation.
- [Enterprise Singapore: Standards, Technical References and Workshop Agreements](https://www.enterprisesg.gov.sg/grow-your-business/boost-capabilities/quality-and-standards/standards-technical-references-and-workshop-agreements) — learn about Singapore Standards (SS), Technical References (TR) and other standards.
- [Consumer Product Safety Office](https://www.consumerproductsafety.gov.sg/suppliers/overview/) — check consumer product safety requirements.
- [Building and Construction Authority](https://www1.bca.gov.sg/safety-and-standards/building-control-act/) — start here when the design involves building works or building-related requirements.

These are examples for Singapore, not a complete list and not a substitute for identifying the relevant authority in your own country. Do not assume that every standard is a law, or that following a standard automatically proves legal compliance.

An LLM can help you find possible requirements, but it can make mistakes or rely on outdated information. Check important claims against current official sources. Seek advice from a qualified professional or relevant authority when safety or approval is involved.

## 5. Identify risks and how to verify the design

Use this simple engineering workflow:

![Engineering workflow from problem identification to evidence-based verification](../charts/07_Engineering_Thinking_Workflow.svg)

Do not jump straight from an idea to a detailed CAD model. Research and requirements help you decide what to model in the first place.

## 6. Ask the LLM to help you evaluate the idea

You can use this prompt before detailed modelling:

```text
I want to design: [describe your product or system].
It will be used in: [country, location or environment].

Do not start modelling yet.

Help me evaluate the idea:
1. What problem does it solve, and who needs it?
2. Why is this solution useful?
3. Are there simpler or more suitable alternatives?
4. How would it work in its intended environment?
5. What local requirements, standards or regulations may apply?
6. What could go wrong, and what risks should I consider?
7. What calculations, tests or inspections would help verify it?

Use current official sources where possible and provide links.
Separate confirmed requirements from assumptions and items that still need checking.

Finish with the most important questions to answer before CAD modelling.
```

Do not accept an answer just because it sounds confident. Check the sources, challenge assumptions and ask follow-up questions.
## Knowledge checkpoint

1. What is the difference between a design that looks correct and one that has been shown to work?
2. Why should you identify requirements before modelling?
3. Why might two similar products have different regulatory requirements?
4. What evidence would you need before trusting your design?

**Try it:** Choose one of the engineering exercises in this repository. Before modelling, use the What–Why–How questions to identify its purpose, requirements, possible risks, relevant standards and the checks needed to validate it.

**Engineering mindset:** Do not only ask the LLM to make something. Ask it to help you understand why the design should work, how you can prove it, and what you need to check next.
