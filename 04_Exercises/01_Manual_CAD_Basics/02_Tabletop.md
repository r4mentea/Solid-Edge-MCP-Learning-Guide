# Exercise 02 — Make the Tabletop

**Goal:** Add holes to a part, place them accurately and round its corners.

## Before you start

Finish [Exercise 01](01_Table_Leg.md). Stay in **Synchronous** mode.

## Challenge

Make a tabletop with four holes for the table legs and rounded corners.

- **Tabletop:** 100 × 60 mm, 3 mm thick
- **Holes:** 5 mm diameter, all the way through
- **Position:** each hole centre is 10 mm from its two nearest edges
- **Corners:** 1 mm radius

<img src="images/top_17_hole_positions.png" alt="Tabletop with four holes, each 10 mm from the edges" width="480">

This picture shows the hole positions before the corners are rounded.

## Design questions

- Which part of the leg must fit into each hole?
- Why is the tabletop the same thickness as the peg's height?
- Why pattern a hole instead of making four separate ones?

## Build and check

### 1. Make the board

Go to **File** > **New** and choose **ISO Metric Part**. Then choose the **Rectangle by Center** tool.

<img src="images/new_iso_metric_part.png" alt="ISO Metric Part template" width="380"> <img src="images/top_02_rectangle_tool.png" alt="Rectangle by Center tool icon">

Lock the **Top (xy)** plane with **F3**. Draw a rectangle **100 mm** long and **60 mm** wide.

<img src="images/top_03_rectangle_100x60.png" alt="Rectangle measuring 100 by 60 mm" width="420">

Select the inside of the rectangle and click the upward arrow. Use the same extrude settings as the leg, type **3** and press **Enter**.

<img src="images/top_04_select_rectangle.png" alt="Selected rectangle with the extrude arrow" width="360"> <img src="images/top_05_extrude_3mm.png" alt="Tabletop extrusion with 3 typed as the thickness" width="360">

### 2. Add the first hole

Choose the **Hole** tool and open its settings.

<img src="images/top_06_hole_tool.png" alt="Hole tool">

Use a simple hole with a **5 mm** diameter that goes all the way through. Check the diameter in the diagram, because the **Size** list may show a different number.

<img src="images/top_07_hole_settings.png" alt="Hole settings with a 5 mm diameter" width="420">

Place the hole near one corner. It does not need to be exact yet.

<img src="images/top_08_first_hole.png" alt="First hole near a corner of the tabletop" width="420">

### 3. Position the hole

Use **Smart Dimension** to measure and set distances. Click an edge, then the hole, and place the dimension.

<img src="images/top_09_smart_dimension_tool.png" alt="Smart Dimension tool"> <img src="images/top_10_pick_edge.png" alt="Tabletop edge selected for the dimension" width="260">

Type **10** and press **Enter**. Repeat with the other nearby edge. The green arrows control which side moves, so choose the one that moves the **hole**, not the edge of the tabletop.

<img src="images/top_11_hole_position.png" alt="Hole centre positioned 10 mm from both edges" width="380">

### 4. Pattern the hole

A **pattern** copies a feature into evenly spaced positions. Select the hole, then choose the **rectangular pattern** tool.

<img src="images/top_12_pattern_tool.png" alt="Rectangular pattern tool icon">

Lock the top face with **F3** if needed. Draw the pattern rectangle from the first hole towards the opposite corner.

<img src="images/top_13_draw_pattern.png" alt="Pattern rectangle drawn from the first hole" width="420">

Set **X Count** and **Y Count** to **2**, then press **Enter**. The preview may show more holes until the values are confirmed.

<img src="images/top_14_pattern_count.png" alt="Pattern with X Count and Y Count set to 2" width="420">

Use **Smart Dimension** on the hole in the opposite corner. Change both distances to **10 mm**. Your starting values may differ from the pictures.

<img src="images/top_15_adjust_vertical.png" alt="Changing the first edge distance to 10 mm" width="400"> <img src="images/top_16_adjust_horizontal.png" alt="Changing the second edge distance from 8.9 to 10 mm" width="400">

### 5. Round the corners

The **Round** tool turns a sharp edge into a smooth curve. This is also called a **fillet**.

<img src="images/top_18_round_tool.png" alt="Round tool">

Set the radius to **1 mm**.

<img src="images/top_19_round_radius.png" alt="Radius set to 1.00 mm">

Select the **four short edges** at the corners of the tabletop, then press **Enter**.

<img src="images/top_20_round_corners.png" alt="Four corner edges selected with a 1 mm radius" width="260">

### 6. Check and save

Check that:

- the tabletop is still **100 × 60 × 3 mm**
- all four holes go through the tabletop
- each hole centre is **10 mm** from its two nearest edges
- all four corners are rounded

Save the part as `table_body.par` in your project folder.

**Improve it:** Save a copy and see what happens when you change the pattern counts. Keep the original for Exercise 03.

Next: [Assemble the table](03_Assemble_the_Table.md).
