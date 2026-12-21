# Exercise 01 — Sketch and Extrude a Block

**Level:** Beginner  
**Goal:** Create a simple 3D block from a 2D rectangle.

## Challenge

Ask your LLM:

> Create a new part. On the Top plane, sketch a rectangle that is 100 mm long and 50 mm wide. Extrude it 20 mm to create a solid block. Save it as Exercise_01_Block.par.

## Expected result

A rectangular block measuring **100 × 50 × 20 mm**.

## Verify in Solid Edge

- [ ] A solid block is visible.
- [ ] Length = 100 mm.
- [ ] Width = 50 mm.
- [ ] Height = 20 mm.
- [ ] The part is saved as a new file.

If a geometry-query tool is available, check the bounding box and volume.

| Check | Expected value |
|---|---:|
| Bounding box | 100 × 50 × 20 mm |
| Volume | 100,000 mm³ |

## What happened?

The MCP server requested a sketch and extrusion operation. Solid Edge created the geometry.

**Think about it:** What would happen to the block if you changed the extrusion distance to 30 mm?

## Verified reference

**PASS — TC-016 and TC-018.** The rectangle was created and successfully extruded. The resulting body query confirmed a 100 × 50 × 20 mm block and a volume of 0.0001 m³.

*Note: the sketch-close call returned a validation code during testing, but the profile was usable and the extrusion succeeded. Verify the final solid rather than relying only on an intermediate tool message.*
