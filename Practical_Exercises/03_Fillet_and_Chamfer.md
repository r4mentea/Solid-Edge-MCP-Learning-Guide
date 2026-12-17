# Exercise 03 — Fillet and Chamfer Edges

**Level:** Beginner  
**Goal:** Change sharp edges to improve a part's shape and finish.

## Before you start

Use a fresh copy of the plain block from Exercise 01 for each task. Do not apply both operations to the same copy.

## Task A — Fillet

Ask your LLM:

> Apply a 2 mm fillet to all suitable edges of this block.

**Expected result:** The block has rounded edges.

Verify:
- [ ] The edges are visibly rounded.
- [ ] The fillet radius is 2 mm.
- [ ] The model remains a valid solid.

**Verified reference:** **PASS — TC-021.** The 2 mm all-edge fillet succeeded. The face count increased from 8 to 35 and the volume decreased.

## Task B — Chamfer

Start again with a fresh copy of the plain block.

Ask your LLM:

> Apply a 2 mm chamfer to all suitable edges of this block.

**Expected result:** The sharp edges are replaced with flat bevelled faces.

Verify:
- [ ] The edges are visibly bevelled.
- [ ] The chamfer distance is 2 mm.
- [ ] The model remains a valid solid.

**Verified reference:** **PASS — TC-022.** The 2 mm all-edge chamfer succeeded and the resulting volume matched the expected geometry.

## What is the difference?

- **Fillet:** creates a rounded edge.
- **Chamfer:** creates a flat angled edge.

**Think about it:** Which treatment would you choose for a part that needs a softer edge, and why?
