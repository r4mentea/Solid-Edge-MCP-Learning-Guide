# Exercise 02 — Cut a Centred Through-Hole

**Level:** Beginner  
**Goal:** Modify an existing block by removing material.

## Before you start

Open a copy of the block from Exercise 01. Do not overwrite your original.

## Challenge

Ask your LLM:

> On the top face of this block, create a circular cut at the centre. The hole diameter should be 20 mm and it must go completely through the block.

## Expected result

A block with one centred, circular through-hole.

## Verify in Solid Edge

- [ ] There is one circular hole.
- [ ] The hole is centred on the top face.
- [ ] Diameter = 20 mm.
- [ ] The hole passes through the full block.
- [ ] The original outer dimensions remain unchanged.
- [ ] The model remains a valid solid.

If geometry-query tools are available, confirm that the volume has decreased. A point-inside check at the centre of the hole should report that the point is outside the solid.

## Think about it

Why is a through-hole different from a blind hole?

## Verified reference

**PASS — TC-020.** A centred 20 mm hole was created by sketch and cut. The body volume decreased, and a point-inside check confirmed that the hole centre was empty.

*Check the hole diameter and through condition directly in Solid Edge. Do not rely only on a successful tool response.*
