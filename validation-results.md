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
| Deployed site landscape preview | At 2026-12-07 09:24 MST, opened the deployed Pages URL in a new browser tab, confirmed material data loaded, entered the environmental-information screen, selected all seven land types, and tested Yes, No, and Unknown for both environmental answers. Did not generate a report or modify saved project history. | The deployed version matches local behavior: each land type is reflected, overlays appear only for Yes, controls are on separate lines, the preview follows the waterway selector, and no browser errors occur. | All seven land-type selections and Yes/No/Unknown overlay states behaved as expected. The layout and accessible description were correct, material data loaded, no page errors occurred, and no report was generated. | Pass | Screenshot captured in this session from the deployed site showing the agricultural landscape with water and trees. |

### Remaining validation

The other calculation, input-edge, history, CSV-failure, and accessibility cases in `spec.md` were not rerun in this task; this record does not claim the full validation plan passed.

## Overlay placement and caption removal

- **Run time:** 2026-12-07 09:27 MST
- **App version:** Working tree based on commit `890822a`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=132204b-followup`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Overlay separation and caption removal | Opened the app over local HTTP, entered the environmental-information screen, selected all seven land types with both overlay answers set to Yes, and checked SVG feature bounds and visible text. Then set both answers to No and Unknown, and checked a 360-pixel-wide viewport. | Trees and water remain in separate reserved areas and do not overlap each land type's defining details. No visible caption text appears; the SVG keeps an accessible name reflecting current conditions. No overlays appear for No or Unknown, and the layout has no horizontal overflow. | For each of the seven land types, the tree and water feature bounds did not overlap its defining feature; the overlays did not overlap each other. The preview contained no visible text, while its accessible name updated. No overlays showed for No or Unknown. At 360 pixels wide, the document width was 345 pixels. No page errors occurred. | Pass | Browser screenshot captured in this session showing the illustration without a caption and with clear side overlays. |

## Accessible side-placement retest

- **Run time:** 2026-12-07 09:32 MST
- **App version:** Working tree based on commit `2b2214d`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=deployment-retry`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Side-placement accessible label | Selected all seven land types with waterway and vegetation set to Yes, checked SVG geometry and visible text, then tested No and Unknown for both questions. | Added features stay in clear side areas; no visible caption appears; the screen-reader label identifies water on the right and vegetation on the left. No overlays appear for No or Unknown; no browser errors occur. | All seven scenes had no overlapping feature bounds. No visible text appeared. The accessible name identified the right-side water and left-side trees. No/Unknown removed both overlays; there were no page errors or horizontal overflow at a 630-pixel viewport. | Pass | Browser screenshot captured in this session showing the revised layout without visible description text. |
| Deployed side-placement and caption check | At 2026-12-07 09:33 MST, confirmed the Pages version matched commit `752f099`, opened the environmental-information screen, selected all seven land types with both overlay answers Yes, then tested No and Unknown. Did not generate a report or alter saved project history. | Deployed behavior matches local: overlays stay clear of land-type details, no caption text is visible, accessible name states the side placements, No/Unknown remove overlays, and there are no browser errors. | All seven scenes retained separate land-type, tree, and water bounds. The visible caption was empty; the accessible name named water on the right and trees on the left. No/Unknown removed overlays, material data loaded, no errors or horizontal overflow occurred, and no report was generated. | Pass | Browser screenshot captured in this session from the deployed site. |

## Restored question layout and compact preview

- **Run time:** 2026-12-07 09:36 MST
- **App version:** Working tree based on commit `c3c22af`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=compact-layout`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Restored question layout and compact preview | At a 1280-pixel viewport, entered the environmental-information screen, checked the land-type and waterway question positions, selected all seven land types, and tested Yes, No, and Unknown for waterway proximity and vegetation removal. Checked preview dimensions, visible text, accessible name, page errors, and a 360-pixel viewport. | Land type and waterway questions appear side by side, vegetation follows on the next row, and a compact centered illustration appears below the questions without a visible caption. Land-type scenes update; overlays appear only for Yes; No/Unknown show none. The layout has no horizontal overflow or page errors. | The land and water controls shared the same row; vegetation and the 576-pixel-wide preview followed below. The centered SVG was 512 pixels wide. All seven land-type scenes updated, overlays showed only for Yes, the visible caption was empty, and the accessible name identified the side placements. At 360 pixels, document width was 345 pixels. No page errors occurred. | Pass | Browser screenshot captured in this session showing the compact preview beneath the form. |
| Deployed restored question layout and compact preview | At 2026-12-07 09:37 MST, confirmed the Pages deployment completed for commit `9488c71`, then opened the deployed app in a new browser tab and repeated the same layout, seven land-type, overlay, caption, accessible-name, page-error, and 360-pixel viewport checks. Did not generate a report or alter saved project history. | Deployed behavior matches the local checks. | Land type and waterway controls shared a row; vegetation and the 576-pixel-wide preview followed below. The centered SVG was 512 pixels wide. All seven land-type scenes updated, overlays showed only for Yes, the visible caption was empty, the accessible name identified the side placements, document width remained 345 pixels at a 360-pixel viewport, and no page errors occurred. Material data loaded; no report was generated. | Pass | [Pages deployment workflow run 47868698309](https://github.com/camryncleo03/environmental_impact/actions/runs/47868698309); browser screenshot captured in this session. |

## Square site-preview layout

- **Run time:** 2026-12-07 09:45 MST
- **App version:** Working tree based on commit `ee6e5ff`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=square-layout`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Square preview beside vegetation | At a 1280-pixel viewport, entered the environmental-information screen, selected all seven land types, and tested Yes, No, and Unknown for waterway proximity and vegetation removal. Checked control and preview positions, square dimensions, scene-feature bounds, visible text, accessible name, page errors, and a 360-pixel viewport. | Land type and waterway questions share a row. The square preview is below waterway and shares the next row with vegetation. Land-type features remain clear of optional overlays, which appear only for Yes. There is no visible caption, accessible description remains current, the narrow layout has no horizontal overflow, and no page errors occur. | Land and water fields shared a row. The preview shared the next row with vegetation, below the waterway field. The preview frame was 288 by 288 pixels and its SVG was 255 by 255 pixels. All seven scenes updated; optional feature bounds stayed separate and overlays hid for No and Unknown. Visible text was empty, the accessible name identified left-side trees and right-side water, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. | Pass | Browser screenshot captured in this session showing the questions and square preview. |
| Deployed square preview beside vegetation | At 2026-12-07 09:46 MST, confirmed the Pages deployment succeeded for commit `2473cb8`, then opened the deployed app in a new browser tab and repeated the same layout, seven land-type, overlay, caption, accessible-name, page-error, and 360-pixel viewport checks. Did not generate a report or alter saved project history. | Deployed behavior matches the local checks. | Land type and waterway fields shared a row. The 288-by-288-pixel square preview shared the next row with vegetation and was below the waterway question; its SVG was 255 by 255 pixels. All seven scenes updated, optional feature bounds stayed separate, overlays hid for No and Unknown, visible text was empty, the accessible name identified left-side trees and right-side water, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. Material data loaded; no report was generated. | Pass | [Pages deployment workflow run 47870372172](https://github.com/camryncleo03/environmental_impact/actions/runs/47870372172); browser screenshot captured in this session. |

## Short rectangular site preview

- **Run time:** 2026-12-07 09:49 MST
- **App version:** Working tree based on commit `4004697`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=rectangular-preview`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Short rectangular preview beside vegetation | At a 1280-pixel viewport, entered the environmental-information screen, selected all seven land types, and tested Yes, No, and Unknown for waterway proximity and vegetation removal. Checked control and preview positions, preview dimensions, scene-feature bounds, visible text, accessible name, page errors, and a 360-pixel viewport. | The land-type and waterway controls remain side by side. The shorter rectangular preview stays beside vegetation below the waterway question and no longer makes the information panel extend far below the questions. Land-type details remain clear of optional overlays, which appear only for Yes. There is no visible caption, accessible description remains current, the narrow layout has no horizontal overflow, and no page errors occur. | The controls remained side by side. The preview stayed beside vegetation in the same row below the waterway question; its frame measured 288 by 144 pixels, half the previous square preview height, and the SVG measured 263 by 115 pixels. All seven scenes updated; optional feature bounds stayed separate and overlays hid for No and Unknown. Visible text was empty, the accessible name identified left-side trees and right-side water, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. | Pass | Browser screenshot captured in this session showing the shorter preview and its original placement. |
| Deployed short rectangular preview beside vegetation | At 2026-12-07 09:52 MST, confirmed the Pages deployment succeeded for commit `6932b35`, then opened the deployed app in a new browser tab and repeated the same layout, seven land-type, overlay, caption, accessible-name, page-error, and 360-pixel viewport checks. Preserved the existing in-progress project draft and did not generate a report or alter saved project history. | Deployed behavior matches the local checks. | The land-type and waterway controls remained side by side. The 288-by-144-pixel preview stayed beside vegetation below the waterway question, and its SVG measured 263 by 115 pixels. All seven scenes updated; optional feature bounds stayed separate, overlays hid for No and Unknown, visible text was empty, the accessible name identified left-side trees and right-side water, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. Material data loaded. | Pass | [Pages deployment workflow run 47871331653](https://github.com/camryncleo03/environmental_impact/actions/runs/47871331653); browser screenshot captured in this session. |

## Single foreground ridge

- **Run time:** 2026-12-07 09:56 MST
- **App version:** Working tree based on commit `1d78d48`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=single-ridge`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Single foreground ridge and site-preview regression | At a 1280-pixel viewport, entered the environmental-information screen, selected all seven land types, and tested Yes, No, and Unknown for waterway proximity and vegetation removal. Checked the number of hill paths, layout, feature bounds, visible text, accessible name, page errors, and a 360-pixel viewport. | Only the darker foreground ridge remains; the lighter rear hill is absent. Existing control and preview placement, land-type details, optional overlays, accessible description, and responsive layout remain correct. No page errors occur. | The SVG had no rear-hill path and one foreground ridge for all seven land types. The preview remained beside vegetation below the waterway question and measured 288 by 144 pixels. Optional feature bounds stayed separate; overlays hid for No and Unknown. Visible text was empty, the accessible name remained current, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. | Pass | Browser screenshot captured in this session showing the single ridge. |
| Deployed single foreground ridge | At 2026-12-07 09:57 MST, confirmed the Pages deployment succeeded for commit `0551bb9`, then opened the deployed app in a new browser tab and repeated the same layout, seven land-type, overlay, hill-count, caption, accessible-name, page-error, and 360-pixel viewport checks. Did not generate a report or alter saved project history. | Deployed behavior matches the local checks. | The SVG had no rear-hill path and one foreground ridge for all seven land types. The preview remained beside vegetation below the waterway question and measured 288 by 144 pixels. Optional feature bounds stayed separate; overlays hid for No and Unknown. Visible text was empty, the accessible name remained current, the document width was 345 pixels at a 360-pixel viewport, and no page errors occurred. Material data loaded; no report was generated. | Pass | [Pages deployment workflow run 47872625149](https://github.com/camryncleo03/environmental_impact/actions/runs/47872625149); browser screenshot captured in this session. |

## Distinctive land-type features

- **Run time:** 2026-12-07 10:05 MST
- **App version:** Working tree based on commit `92d1cee`
- **Environment:** Local HTTP, `http://127.0.0.1:8766/?sitePreviewValidation=distinctive-features-v2`
- **Browser:** VS Code browser, Chromium 150.0.7871.250 (Code 1.149.0)
- **Operating system:** Windows

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Initial local distinctive-feature check | At a 1280-pixel viewport, selected Agricultural Land with water and vegetation overlays enabled, then checked the furrows and added crop details. | Both the original farmland features and added crop details are visible. | Initial check failed because the crop-detail group was hidden by the app's single-active-feature logic. The test identified this issue; the crop details were nested inside the Agricultural Land feature group and the full local test was rerun. | Fail | Initial browser check output in this session. |
| Local distinctive-landscape retest | At a 1280-pixel viewport, selected all seven land types with both overlays Yes, checked feature bounds and colors, then tested No and Unknown for both overlays and a 360-pixel viewport. | Each land type has visible identifying details distinct from the others; details stay between and do not overlap the side overlays. Existing one-ridge layout, accessible name, no-caption behavior, and responsive layout remain correct. | The seven center groups displayed distinct details: crop rows/seedlings, cactus/rocks, conifers, grasses/seed heads, mixed scrub/rocks/flowers, buildings/road/sign, and wetland pools/reeds. All seven land fills differed, the feature bounds stayed outside the overlay areas, and no overlays appeared for No or Unknown. No visible caption or page errors occurred; the document width was 345 pixels at a 360-pixel viewport. | Pass | Browser screenshots captured in this session for the landscape scenes. |
| Deployed distinctive-landscape check | At 2026-12-07 10:07 MST, confirmed the Pages deployment succeeded for commit `6d95c57`, then opened the deployed app in a new browser tab and repeated the same all-land-type, overlay, hill-count, caption, accessible-name, page-error, and mobile checks. Did not generate a report or alter saved project history. | Deployed behavior matches the local retest. | The seven central feature groups and colors matched local behavior, with distinct crops, desert plants/rocks, forest pines, grassland heads, scrub/flowers, building/road details, and wetland pools/reeds. Features remained separate from the overlays. No overlays appeared for No or Unknown. There was no visible caption; the accessible name remained current; the mobile document width was 345 pixels at a 360-pixel viewport; and no page errors occurred. Material data loaded; no report was generated. | Pass | [Pages deployment workflow run 47874680173](https://github.com/camryncleo03/environmental_impact/actions/runs/47874680173); browser screenshot captured in this session. |

### Deployment status

The deployment attempt for commit `6246cb4` failed in GitHub's Pages deploy action because artifact metadata lookup returned zero artifacts, despite successful artifact upload. See [workflow run 47866809483](https://github.com/camryncleo03/environmental_impact/actions/runs/47866809483). A subsequent deployment for commit `752f099` succeeded; see [workflow run 47867810032](https://github.com/camryncleo03/environmental_impact/actions/runs/47867810032). The compact-preview layout deployment for commit `9488c71` succeeded; see [workflow run 47868698309](https://github.com/camryncleo03/environmental_impact/actions/runs/47868698309). The square-preview layout deployment for commit `2473cb8` succeeded; see [workflow run 47870372172](https://github.com/camryncleo03/environmental_impact/actions/runs/47870372172). The shorter rectangular-preview layout for commit `6932b35` succeeded; see [workflow run 47871331653](https://github.com/camryncleo03/environmental_impact/actions/runs/47871331653). The single-ridge landscape for commit `0551bb9` deployed successfully; see [workflow run 47872625149](https://github.com/camryncleo03/environmental_impact/actions/runs/47872625149). The distinctive-landscape update for commit `6d95c57` also deployed successfully; see [workflow run 47874680173](https://github.com/camryncleo03/environmental_impact/actions/runs/47874680173). GitHub Pages now serves `6d95c57`.

The other calculation, input-edge, history, CSV-failure, and accessibility cases remain unrerun; the full validation plan is not claimed as passed.

## Look-and-feel accessibility and layout

- **Run time:** 2026-12-07 10:21 MST
- **App version:** Local commit `1d78d48`; deployed version not confirmed
- **Browser:** Integrated browser, Chromium version not available in the tool output
- **Operating system:** macOS

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Accessibility and layout (local HTTP) | Opened `http://127.0.0.1:8768/`, confirmed the app and material data loaded, and attempted to enter the project flow to inspect the report and responsive/accessibility requirements. | Fields and actions are operable, consistently styled, clearly labeled, and show visible keyboard focus; text has sufficient contrast; errors and scores are understandable without color or animation; charts explain data and units; values stay with units; report cards stack in one column on narrow screens; concerns and recommendations are visually distinct; reduced motion is respected. | The app loaded, but browser automation timed out when attempting to interact with form fields. The report, chart, keyboard, reduced-motion, and narrow-screen requirements could not be checked. | Blocked | Local browser snapshot and screenshot captured in this session. |
| Accessibility and layout (GitHub Pages) | Opened the deployed app. The page contained an existing saved project draft; did not edit or overwrite it. The deployed commit was not confirmed against the local commit. | Same expectations as the local HTTP check, with the deployed version confirmed to match the version under test. | A saved draft was present and the deployment version was unconfirmed, so report-specific and interaction checks were not run to avoid changing user data. | Blocked | Deployed browser snapshot captured in this session. |

### Report whitespace detail

- **Run time:** 2026-12-07 10:35 MST
- **App version:** No app code changed; deployment version not confirmed
- **Browser:** Integrated browser
- **Operating system:** macOS

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Report whitespace and layout (local HTTP) | The report-spacing acceptance criterion was clarified in the spec. The local browser flow remains unavailable for safely reaching a report: form interaction previously timed out. | Report data uses space efficiently with as little white space as possible without compromising readability, and the existing accessibility/layout requirements remain satisfied. | Not verified in the browser; the report screen could not be reached through the local browser flow. | Blocked | Prior local browser snapshot and screenshot; see the Accessibility and layout result above. |
| Report whitespace and layout (GitHub Pages) | Did not interact with the deployed project because an existing saved draft was present and the deployed version was not confirmed. | Same result as the local check, on the matching deployed app version. | Not verified to avoid changing saved user data; deployment version remains unconfirmed. | Blocked | Prior deployed browser snapshot; see the Accessibility and layout result above. |

### Saved-project outputs comparison

- **Run time:** 2026-12-07 10:42 MST
- **App version:** No app code changed; deployed version not confirmed
- **Browser:** Integrated browser
- **Operating system:** macOS

| Test | Setup and actions | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| Saved project history and comparison | Updated the specification and its validation case to compare project outputs. Did not generate or overwrite project history. | Saved projects remain listed and their report outputs can be compared in the visually separated comparison section. | Not verified in a browser: local form interaction previously timed out, and the deployed browser contained an existing saved project draft. | Blocked | Prior local and deployed browser snapshots referenced in the Accessibility and layout results above. |
