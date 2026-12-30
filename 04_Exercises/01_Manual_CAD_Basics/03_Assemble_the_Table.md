# Exercise 03 — Assemble the Table

**Goal:** Bring separate parts together and connect them.

## Before you start

You need `leg.par` and `table_body.par` in your project folder.

| Term | Meaning |
|---|---|
| Assembly | A file that brings separate parts together. |
| Relationship | A rule that controls how parts line up or touch. |
| Axis | The centre line running through a round shape. |

## Challenge

Attach one leg to the tabletop, then pattern it to complete the table.

<img src="images/asm_17_upright.png" alt="Finished table standing upright" width="480">

You will build the table **upside down**, because the legs are easier to attach from above. You will turn the view around at the end.

## Design questions

- What needs to line up for the peg to enter the hole?
- Which two faces should touch?
- How can the hole pattern from Exercise 02 save you work?

## Build and check

### 1. Add the parts

Go to **File** > **New** and choose **ISO Metric Assembly**.

<img src="images/asm_01_new_assembly.png" alt="ISO Metric Assembly template" width="380">

Open the **Parts Library** tab. If you cannot see it, type "Parts library" in the search box at the top right.

<img src="images/asm_02_find_parts_library.png" alt="Searching for Parts Library">

In Parts Library, go to **the folder where you saved your parts**. The other files in this picture will not match yours. Drag `table_body.par` into the assembly.

<img src="images/asm_03_parts_library.png" alt="table_body.par selected in Parts Library" width="220"> <img src="images/asm_04_tabletop_placed.png" alt="Tabletop placed in the assembly" width="420">

Then drag in `leg.par`.

<img src="images/asm_05_leg_added.png" alt="Leg added beside the tabletop" width="420">

### 2. Make the faces touch

Click the **ring-shaped face** around the peg, then click the **large face of the tabletop**.

<img src="images/asm_06_leg_face.png" alt="Ring-shaped face around the peg selected" width="150"> <img src="images/asm_07_tabletop_face.png" alt="Large face of the tabletop highlighted" width="420">

If the peg points away from the tabletop, click **Flip**.

<img src="images/asm_08_flip.png" alt="Flip button in the Direction settings">

### 3. Line up the peg and hole

Click the **axis of the peg**, then the **axis of a corner hole**.

<img src="images/asm_09_peg_axis.png" alt="Axis of the peg highlighted" width="420"> <img src="images/asm_10_hole_axis.png" alt="Axis of the hole highlighted">

The peg should now sit inside the hole.

<img src="images/asm_11_first_leg.png" alt="First leg attached to the tabletop" width="420">

### 4. Pattern the leg

Choose the **Pattern** tool in the assembly.

<img src="images/asm_12_pattern_tool.png" alt="Assembly pattern tool icon">

If Solid Edge asks which part to copy, select the **leg** and accept it. Then click these in order:

1. The **tabletop**, because it contains the hole pattern.
2. The **other holes**, to select the hole pattern.
3. The **hole that already has the first leg**, as the starting position.

<img src="images/asm_13_select_tabletop.png" alt="Selecting the tabletop" width="400"> <img src="images/asm_14_select_hole_pattern.png" alt="Selecting the hole pattern" width="400"> <img src="images/asm_15_reference_hole.png" alt="Selecting the hole with the first leg" width="280">

Finish the pattern. The other three legs should appear.

<img src="images/asm_16_finished.png" alt="Table assembled upside down with four legs" width="480">

### 5. Check and save

Check that:

- all four legs touch the tabletop
- each peg sits inside its hole and is level with the other side of the tabletop

Rotate the view to see your table standing upright, as shown in the challenge. Save the assembly as `table.asm` in the same folder as your parts.

**Improve it:** Change the leg height in `leg.par`, then return to the assembly. What happens to all four legs?

Next: [Try it with MCP](04_Try_It_with_MCP.md).
