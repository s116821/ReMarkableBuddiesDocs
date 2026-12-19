## Decisions

Use the stock page UUID, ordered cPages table and unique original index. Capture bounded original PDF bytes and saved ink before leaving the source. Require portrait best fit and exact full-screen aspect with coincident, zero-origin PDF boxes and zero rotation. Derive the uniform scale from the matching PDF box and render the selected original page with Hayro into the fixed stock viewport. Verify the raster size before compositing it below saved ink with the existing scene renderer. Both storage modes use the same acquisition and rasterization paths. Open and confirm the adjacent Buddy page before rendering or recognition.

The RM1 reference verified printed-layer placement at three pixels per point for a 468 × 624 pt box. It supplies no RM2 ink registration evidence. The default build continues refusing this stock PDF path. The candidate keeps the existing final-page append and bound-neighbor rules. It does not create a middle page through a new stock action.

Writer uses the same qualified capture. Check the addressed original document,
page, PDF redirect and layout, original PDF bytes, and saved ink at export
admission and immediately before a destination write. Once the bound
destination has been opened, checking the source does not require it to remain
in the foreground. Use the existing configured export and, for selected
documents, its Worker acknowledgment and write-ownership checks.
