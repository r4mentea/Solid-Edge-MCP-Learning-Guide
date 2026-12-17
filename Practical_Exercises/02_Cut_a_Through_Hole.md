# Exercise 02 — Cut a Centred Through-Hole

**Level:** Beginner  
**Goal:** Modify an existing block by removing material.

## Before you start

Open a copy of the block from Exercise 01. Do not overwrite your original.

## Challenge

Ask your LLM:

> On the top face of this block, create a circular cut at the centre. The hole diameter should be 20 mm and it must go completely through the 20 mm thickness.

## Expected result

A block with one centred, circular through-hole.

## Verify in Solid Edge

- [ ] There is one circular hole.
- [ ] The hole is centred on the top face.
- [ ] Diameter = 20 mm.
- [ ] The hole passes through the full block.
- [ ] The original block dimensions remain unchanged.

If geometry-query tools are available, check that the volume has decreased. A point-inside check at the centre of the hole should report that the point is outside the solid.

| Check | Expected value |
|---|---:|
| Starting volume | 100,000 mm³ |
| Material removed | About 6,283 mm³ |
| Remaining volume | About 93,717 mm³ |

## Think about it

Why is a through-hole different from a blind hole?

## Verified reference

**PASS — TC-020.** A centred 20 mm through-cut was completed. The remaining volume matched the expected cylindrical cut, and the hole centre was confirmed empty.
