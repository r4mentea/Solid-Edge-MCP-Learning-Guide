# Exercise 01 — Make a Table Leg

**Goal:** Turn a 2D sketch into a 3D part.

## Before you start

- Create a folder for your files. See [Set up your project folder](../SummaryEx.md#set-up-your-project-folder).
- These steps use **Synchronous** mode, where you select a shape and pull it into a solid. Check that Synchronous is active in **PathFinder**, the feature list beside your model. If Ordered is active, right-click an empty area and switch to Synchronous.

| Term | Meaning |
|---|---|
| Sketch | A flat 2D shape used to start a 3D part. |
| Plane | A flat surface to sketch on. |
| Extrude | Pull a 2D shape into a 3D solid. |

## Challenge

Make a small table leg with a **peg** on top. The peg will fit into the tabletop later.

- **Leg:** 10 mm diameter, 30 mm tall
- **Peg:** 5 mm diameter, 3 mm tall, centred on top of the leg

<img src="images/leg_11_finished.png" alt="Finished table leg with a smaller peg on top" width="150">

## Design questions

- Why is the peg narrower than the leg?
- What would change if you extruded the circle further?

## Build and check

### 1. Sketch the leg

Click the **File** tab at the top left, then click **New**. You will see the options for creating a new **ISO Metric Part** or **ISO Metric Assembly**.

<img src="images/file_new_menu.png" alt="File tab with New selected, showing ISO Metric Part and ISO Metric Assembly" width="420">

Choose **ISO Metric Part**, then choose the **Circle by Center Point** tool.

<img src="images/new_iso_metric_part.png" alt="ISO Metric Part template" width="380"> <img src="images/leg_02_circle_tool.png" alt="Circle by Center Point tool" width="90">

Hover over the **Top (xy)** plane and press **F3** to lock it. Locking keeps your sketch on that plane.

<img src="images/leg_03_lock_top_plane.png" alt="Top plane highlighted with the F3 lock symbol" width="420">

Click to place the circle, type **10** in the **diameter** box and press **Enter**. The other box shows the radius, which is half the diameter.

<img src="images/leg_04_circle_10mm.png" alt="Circle with 10 typed as the diameter" width="280">

The circle can go anywhere on the plane. Its position does not change the leg's shape.

### 2. Extrude the leg

Select the inside of the circle, then click the arrow that points up.

<img src="images/leg_05_select_circle.png" alt="Selected circle with the extrude arrow" width="220">

Set the direction to **one side** and the extent type to **Finite**, as highlighted below. Finite means the solid stops at the distance you type.

<img src="images/leg_06_extrude_settings.png" alt="Extrude settings with one-sided direction and Finite extent selected" width="230">

Type **30** and press **Enter**. The preview may not match the number until you press Enter.

<img src="images/leg_07_extrude_30mm.png" alt="Leg extrusion with 30 typed as the height" width="280">

### 3. Add the peg

Choose the circle tool again. Hover over the **top face** of the leg and press **F3**.

<img src="images/leg_08_lock_top_face.png" alt="Top face of the leg highlighted with the F3 lock symbol" width="420">

Draw a **5 mm diameter** circle from the centre of the face.

<img src="images/leg_09_circle_5mm.png" alt="Smaller circle with 5 typed as the diameter" width="380">

Select only the **inner circle**, then extrude it **3 mm** upwards with the same settings.

<img src="images/leg_10_select_inner_circle.png" alt="Inner circle on the top face of the leg" width="380">

### 4. Check and save

Check that the peg is centred and the total height is **33 mm**. Save the part as `leg.par` in your project folder.

**Improve it:** Save a copy and try a different leg height. Keep the original `leg.par` for Exercise 03.

Next: [Make the tabletop](02_Tabletop.md).
