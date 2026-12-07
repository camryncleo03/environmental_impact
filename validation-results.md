# Validation Results

## Site landscape preview

- **Run time:** 2026-12-07 09:23 MST
- **App version:** Working tree based on commit `3c3761d`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=20261207b`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Live site landscape preview | Opened the app over local HTTP, entered the environmental-information screen, selected each of the seven existing land types, then tested Yes, No, and Unknown for waterway proximity and vegetation removal. Checked control and preview layout, accessible description, and a 360-pixel-wide viewport. | Each land type selects its matching landscape; water and additional trees appear only for Yes; No and Unknown add neither. The waterway control is on a different row from land type, the preview is below it, and the layout has no horizontal overflow. | All seven land-type features switched correctly. Water and tree overlays showed for Yes and hid for No and Unknown. The description tracked the selected conditions. The water selector and preview followed the land selector in the layout; the document width was 345 pixels at a 360-pixel viewport. No page errors were observed during interaction. | Pass | Browser screenshot captured in this session showing the agricultural landscape with water and trees. |
| Environmental-screening regression | Generated a clearly named local test report with a 100-square-foot site and 50-square-foot disturbed area, Agricultural Land, and No for waterway proximity and vegetation removal. | Exactly 50% disturbed earns 2 points; with the land-type point, the result is 3 points and Moderate. The report remains usable. | Report generated successfully: Moderate concern, 3 points; total emissions displayed as 0.13 kg CO₂e. No environmental validation errors appeared. | Pass | Local browser report snapshot from this session. |

### Remaining validation

GitHub Pages validation is pending deployment of the updated `index.html`. The other calculation, input-edge, history, CSV-failure, and accessibility cases in `spec.md` were not rerun in this task; this record does not claim the full validation plan passed.
