# Known Limitations

The following issues were observed while testing the Solid Edge MCP server. They are included so you know what may happen when using certain operations.

The behaviour and possible causes may vary with the Solid Edge version, server version and setup. Some causes have not been confirmed.

## Reading and matching part colours

**What may happen:** The MCP may be unable to read the colour of a reference part, so it cannot reliably match that colour on another part.

**Why it might happen:** The queries tested did not return colour information. The underlying reason is not yet known.

## Creating a 3D part from a 2D drawing

**What may happen:** The MCP may retrieve dimensions as numerical values but not the shapes or geometry of the drawing views. This may leave it without enough information to create the 3D part.

**Why it might happen:** The tested server code reads sheet-level drawing data, rather than the geometry of the individual drawing views.

## Creating a new part with `gen_py` errors

**What may happen:** Creating a new part may fail with `gen_py` errors.

**Why it might happen:** The generated Python helper files used for Solid Edge automation may be outdated or inconsistent. This was considered a possible issue after changing from Solid Edge 2026 to 2027, but the cause has not been confirmed.

## Plane selection during an operation

**What may happen:** A plane reference may not select the intended plane, which can cause a feature to be created in the wrong location.

**Why it might happen:** During testing, Solid Edge may have been clicked or otherwise interacted with while an extrusion was still running. This could have changed the active selection or modelling context. The cause has not been confirmed.

**What to take note of:** Allow the MCP operation to finish before clicking or making changes in Solid Edge.

## Deleting a feature

**What may happen:** A delete operation may appear to complete, but the feature's geometry may remain in the model.

**Why it might happen:** The solid body may not update or recompute as expected after the feature is removed. The exact cause has not been confirmed.
