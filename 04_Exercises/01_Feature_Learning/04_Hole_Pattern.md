# Exercise 04 — Create and Pattern Holes

**Level:** Beginner to intermediate  
**Goal:** Create repeated features without modelling each one separately.

## Before you start

Open a fresh copy of the block from Exercise 01.

## Challenge

Ask your LLM:

> Create an 8 mm diameter hole, 20 mm deep, on the top face. Then create a rectangular pattern with 10 instances in total. Keep the holes evenly spaced and within the top face.

Let the LLM explain the pattern direction and spacing before it runs the operation. Check that the layout fits the part.

## Expected result

A block containing **10 repeated holes**.

## Verify in Solid Edge

- [ ] There are 10 holes in total.
- [ ] Each hole has an 8 mm diameter.
- [ ] Each hole is 20 mm deep.
- [ ] The holes are evenly spaced.
- [ ] All holes remain within the top face.
- [ ] The model remains a valid solid.

If geometry-query tools are available, compare the volume reduction with the expected removal for 10 cylindrical holes.

## Think about it

Where could a repeated-hole pattern be useful in an engineering design? Consider mounting plates, brackets or ventilation panels.

## Verified reference

**PASS — TC-024 and TC-025.** An 8 mm diameter, 20 mm deep hole was created and a rectangular pattern produced 10 holes. The total volume reduction matched the expected material removal.

*The exact spacing is a design choice in this exercise. Confirm the layout visually and ensure it fits the face.*
