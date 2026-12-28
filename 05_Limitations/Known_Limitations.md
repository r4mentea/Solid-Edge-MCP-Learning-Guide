# Known Limitations

The following issues were observed while testing the Solid Edge MCP server. They are included so you know what may happen when using certain operations.

The behaviour and possible causes may vary with the Solid Edge version, server version and setup. Some causes have not been confirmed.

| Operation or test | What may happen | Why it might happen / what to take note of |
|---|---|---|
| Tube assembly (TC-011) | The MCP may be unable to read a reference part's colour, so it cannot reliably match that colour on another part. | The queries tested did not return colour information. The underlying reason is not yet known. |
| 2D drawing to 3D part (TC-027) | Dimensions may be retrieved as numerical values without the shapes or geometry of the drawing views. There may not be enough information to create the 3D part. | The tested server code reads sheet-level drawing data rather than the geometry of individual drawing views. |
| Creating a new part (Clock test) | Creating a new part may fail with `gen_py` errors. | The generated Python helper files used for Solid Edge automation may be outdated or inconsistent. This was considered a possible issue after changing from Solid Edge 2026 to 2027, but the cause has not been confirmed. |
| Plane selection (Tiger and street light pole tests) | A feature may be created on an unintended face or plane. | During testing, Solid Edge may have been clicked or otherwise interacted with while an extrusion was still running. This may have interrupted or changed the active modelling context. **Let the MCP operation finish before clicking or making changes in Solid Edge.** |
| Deleting a feature (Tiger and street light pole tests) | A delete operation may appear to complete, but the feature's geometry may remain in the model. | The solid body may not update or recompute as expected after the feature is removed. The exact cause has not been confirmed. |
