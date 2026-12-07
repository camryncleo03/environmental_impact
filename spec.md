# App Name
The GREEN MACHINE


## Purpose
This will be a web app to measure carbon emission output and local environmental impact of construction projects. User will provide inputs such as project materials, quantities, and travel distances. The app will calculate the total emissions and environmental impacts and create a report for the user to see. The report will include recommendations to lower the environmental impact.

## Inputs
### Project information

- Project name: text
- Project location in Utah: dropdown (American Fork, Bountiful, Brigham City, Cedar City, Clearfield, Draper, Eagle Mountain, Farmington, Heber City, Herriman, Hurricane, Layton, Lehi, Logan, Moab, Murray, Ogden, Orem, Other, Park City, Payson, Pleasant Grove, Price, Provo, Riverton, Salt Lake City, Sandy, Saratoga Springs, South Jordan, Spanish Fork, Springville, St. George, Taylorsville, Tooele, Vernal, Washington, West Jordan, West Valley City)
- Project description: text

### Material information

- Users can add multiple materials with an "Add Material" button. Each material can be edited or removed and has its own quantity and transportation details.
- Material type, product, emission factor, and reference unit are loaded from `Construction_Material_Carbon_Calculator_Populated.csv`. The available material and product choices must match CSV rows; there is no "Other" material, custom material, or user-entered emission factor.
- Display every dropdown's choices in alphabetical order, with its instructional placeholder (if any) remaining first. This applies to CSV-backed material types and products, compatible quantity units, transportation methods, project locations, land types, and environmental answers.
- The unit selector only offers units dimensionally compatible with the selected product and its CSV reference unit. The selected CSV reference unit is shown next to the factor.
- Convert compatible length, area, and volume quantities through feet-based units before converting to the CSV reference unit: 1 yd = 3 ft, 1 yd² = 9 ft², 1 yd³ = 27 ft³, and 1 board foot = 1/12 ft³. Convert mass only to mass (1 US short ton = 2,000 lb), and count only to count. Mass and piece quantities cannot be converted to feet without product-specific density or dimensions, which are not provided; do not guess or allow incompatible conversions.
- Material quantity must be non-negative. A missing material or missing quantity is invalid and must be identified to the user. A quantity of zero is valid and adds zero emissions.

### Transportation information

- Each material has a transportation weight, round-trip distance, and transportation method.
- Transportation weight is entered in US short tons. Calculate it from quantity only when a documented product-specific weight conversion is available; otherwise require the user to enter it. Do not infer mass from length, area, volume, or piece count without a documented conversion.
- Round-trip distance is entered in miles. The entered distance already includes the return trip and must not be doubled again.
- Transportation methods: Delivery Truck, Dump Truck, Flatbed Truck, Freight Train, Semi-Truck.
- The validation factor of 0.2 kg CO₂e per metric tonne-kilometer converts to 0.2919944636 kg CO₂e per US short-ton-mile:
  `0.2 × 0.90718474 metric tonnes per US short ton × 1.609344 kilometers per mile`.
- Use 0.2919944636 kg CO₂e per US short-ton-mile as the app's generic screening factor for the listed methods. The selected method is shown in the report but does not change the calculation because this specification does not define method-specific factors. Label the factor as a generic estimate, not a measured carrier value.
- Transportation emissions = weight (US short tons) × round-trip distance (miles) × transportation factor (kg CO₂e per US short-ton-mile).
- Distance must be non-negative. A distance of zero is valid and adds zero transportation emissions.

### Local environment information

- Total site area: number in square feet; must be greater than zero.
- Area of disturbed land: number in square feet; must be between zero and the total site area. If it exceeds the site area, mark the form invalid and show an error.
- Existing land type: dropdown (Agricultural Land, Desert/Shrubland, Forested Land, Grassland, Other, Previously Developed Land, Wetland).
- Is the project within 300 feet of a waterway or wetland?: dropdown (No, Unknown, Yes).
- Will trees or vegetation be removed?: dropdown (No, Unknown, Yes).


## Calculations
The app will perform the following calculations:

1. Material Carbon Emissions

Calculate the estimated carbon emissions associated with producing each construction material.

Material Emissions = Material Quantity × Material Emission Factor

Convert the entered quantity to the material's CSV reference unit before applying its emission factor. Do not calculate a material if its product, quantity, or unit is invalid or if the CSV does not provide a factor.

2. Transportation Carbon Emissions

Estimate emissions from transporting materials to the construction site.

Transportation Emissions = Material Weight (US short tons) × Round-Trip Distance (miles) × Transportation Emission Factor (kg CO₂e per US short-ton-mile)

3. Total Project Carbon Emissions

Add the emissions from material production and transportation to estimate the project's total carbon footprint.

Total Emissions = Material Emissions + Transportation Emissions

4. Local Environmental Impact

Use the defined scoring rules to screen for potential concerns associated with site disturbance, existing land type, proximity to waterways or wetlands, and vegetation removal.

This will be a screening score based on available project information, not an exact measurement of environmental damage.

Scoring rules:

| Environmental condition | Points |
| --- | ---: |
| At least 50% of the site area is disturbed | +2 |
| Existing land is not previously developed | +1 |
| Project is within 300 feet of a waterway or wetland | +2 |
| Trees or vegetation will be removed | +1 |

The maximum possible score is 6 points. Classify the total as follows:

| Total points | Environmental concern |
| ---: | --- |
| 0–2 points | Low |
| 3–5 points | Moderate |
| 6 points | High |

Exactly 50% disturbed land earns 2 points. If the user selects "Unknown" for a scored environmental condition, calculate and show only the known points, display a warning, and label the result provisional because the score may increase when the condition is known. Treat "Other" existing land as not previously developed for this conservative screening score.

This score is a simplified educational screening tool, not an official environmental impact assessment.

5. Recommendations

The app will generate recommendations based on the project's calculated emissions and environmental screening results.

Recommendations use deterministic rules based on project inputs; they do not require artificial intelligence or external databases.

- Recommend comparing lower-carbon alternatives for the material with the highest emissions.
- Calculate transportation share as transportation emissions divided by total material plus transportation emissions. Transportation is a high contributor when this share is at least 20%; this is an internal screening threshold, not a regulatory standard. If total emissions are zero, do not classify transportation as high. When high, recommend reviewing closer suppliers or consolidating deliveries.
- Recommend reducing disturbed land when at least 50% of the site is disturbed.
- Recommend preserving existing trees and vegetation when removal is selected.
- Recommend reviewing environmental concerns when the project receives a moderate or high score.

## Outputs
The app will generate a project environmental report containing:
- Total estimated carbon emissions (kg CO₂e).
- Carbon emissions from each material.
- A pie chart displaying material emissions by proportion, showing how total emissions are allocated across materials.
- Estimated transportation emissions.
- A breakdown of which materials contribute the most emissions.
- A local environmental screening score.
- Potential environmental concerns identified.
- Recommendations for reducing environmental impacts.
- A report-page tab listing past projects by name. Selecting a project displays a short summary of its results and its saved inputs for later reference.
- At the bottom of the past project inputs tab, include a section for comparing project outputs. Visually separate this section from the past-project list with a slightly different background, consistent with the background treatment used for the report's potential concerns and recommendations sections.
The report will include charts and color-coded results to make the information easy to understand.

- Show each emission factor and its reference unit.
- Separate material emissions, transportation emissions, and local environmental screening results.
- Label every displayed quantity with its unit. Display emissions to two decimal places without rounding intermediate calculations.
- Explain that carbon emissions are estimates and that the environmental score is not an official assessment.
- Show score text as well as color. The plant is supplementary and must not be the only way to understand a score.

## Look and feel
The app will have a clean, modern design with a sustainability theme.
- Green, white, and neutral colors.
- Simple navigation and easy-to-use input forms.
- Charts and visual comparisons must include clear titles, labels, legends, and units so users can understand what each chart shows.
- Pair color-coded environmental impact indicators with text labels or icons so color is never the only way to understand an impact level.
- Keep the project report clear and easy to read. Emphasize total estimated emissions, keep each value and its unit together, and use consistent number formatting. Arrange related report sections in a consistent card layout with clear headings. Format the data on the report page so there is as little white space as possible without compromising readability.
- On the report page, use a slightly different background for the "Potential environmental concerns" and "Recommendations" sections so they appear separate from the quantitative report details.
- Use a sprout icon in a circular pale-green badge beside the GREEN MACHINE wordmark. Match its silhouette, leaf colors, and soil detail to the home-screen plant animation, replacing unrelated symbols such as the clover. Keep the logo static and independent of the project's concern score.
- Include a plant visual as a supplementary incentive: healthy for low concern, slightly wilted for moderate concern, and wilted for high concern.
- Respect the user's reduced-motion preference; the plant animation must not be required to understand the result.
- Keep optional site-preview overlays in reserved landscape areas so water and vegetation do not obscure land-type features. Do not display a text caption for the illustration; provide its current description to assistive technology.
- Keep the landscape-oriented site illustration compact, beside the vegetation question, and below the waterway question.
- Show one land-type-colored foreground ridge in the site illustration; omit the lighter rear hill.
- Give each land type clear identifying details in the center of the illustration, separated from the side areas reserved for optional water and vegetation overlays.
- Keep the app professional and understandable to users without an environmental engineering background. Use readable text, sufficient contrast, responsive layouts, keyboard-accessible controls with visible focus states, visible field labels, and clear text errors. Do not rely on color alone to convey meaning. Stack report cards into a single column on narrow screens, and keep buttons and controls consistently styled and clearly labeled.

## Validation plan

Run these checks against the app in a browser served over HTTP, both locally and from GitHub Pages. Opening the page with a `file://` URL is not a supported test. A check passes only when the observed result matches the expected result and no uncaught error, `NaN`, or infinite value appears.

### How to run and record the checks

- Run every applicable test below against both the local HTTP version and the deployed GitHub Pages version. Use the same test inputs in both environments. Do not treat a successful deployment as evidence that the app passed its validation checks.
- Before testing, record the date and time with time zone, app commit or version, URL, browser and version, and device or operating system. Confirm that the deployed version corresponds to the commit being validated.
- Use a fresh browser profile or private window for tests that could be affected by saved browser data. Use clearly identified test projects, and do not clear or overwrite a user's saved project history.
- Execute each test as written. Check the visible result and, where relevant, the browser console and network requests for uncaught errors, failed CSV loads, `NaN`, or infinite values.
- Keep a persistent validation-results record in the project. For every test, record its name, environment, setup and actions, expected result, actual result, status (`Pass`, `Fail`, or `Blocked`), and a link or reference to supporting evidence or a related issue. Capture screenshots for important visible results without including personal data.
- Mark a test `Pass` only when its observed result matches the expected result and no applicable error condition occurs. Mark tests that were not run or could not be completed as `Blocked`, with the reason; do not report the full validation plan as passed while any applicable test is failed or blocked.
- When a test fails, preserve the failed result and evidence, record the issue, and after the fix rerun that test and related regression checks in both environments. Record the final outcome separately from the initial failure.
- At the end, summarize the tests that passed, failed, or were blocked, along with any unresolved issues and the environments tested.

### Calculation fixtures

| Test | What to do | Expected result and pass evidence |
| --- | --- | --- |
| Materials without transportation | Enter 10 cubic yards of Ready-Mix Concrete, 2 US short tons of Structural Steel Beams, and 500 board feet of Dimensional Lumber. Leave transportation at zero. | Material emissions are 1.30 kg CO₂e, 7,600.00 kg CO₂e, and 55.00 kg CO₂e respectively. Total emissions are 7,656.30 kg CO₂e and transportation emissions are zero. |
| Materials with transportation | Enter 5 cubic yards of Ready-Mix Concrete and 1 US short ton of Structural Steel Beams. Use 2 metric tonnes per cubic yard for concrete transport weight, 1 US short ton for steel, and a 50-mile round-trip Semi-Truck distance. | Material emissions total 3,800.65 kg CO₂e. Transportation emissions are 160.93 kg CO₂e for concrete and 14.60 kg CO₂e for steel, totaling 175.53 kg CO₂e. Project emissions total 3,976.18 kg CO₂e. Transportation is 4.41% of the total, so the high-transport recommendation does not appear. |
| Unit equivalence | Compare Ready-Mix Concrete entered as 1 cubic yard and as 27 cubic feet. Compare Structural Steel Beams entered as 1 US short ton and as 2,000 pounds. Compare Dimensional Lumber entered as 12 board feet and as 1 cubic foot. | Each pair produces the same material emissions after conversion to the CSV reference unit. |
| Transportation conversion and round trip | Enter 1 US short ton and a 10-mile round-trip distance. Check the transport calculation using 0.2919944636 kg CO₂e per US short-ton-mile. | Transportation emissions are 2.92 kg CO₂e. The app does not double the entered round-trip distance. |

### Input, scoring, and update behavior

| Test | What to do | Expected result and pass evidence |
| --- | --- | --- |
| Multiple material rows | Add two rows for the same product, change one quantity, then remove that row. | Rows remain independent; emissions and totals update after each edit or removal. |
| Missing required values | Try to add a row without a product or quantity. | The row is not silently calculated; a clear error identifies the missing field. |
| Zero values | Enter zero for a material quantity or transportation distance. | Zero is accepted and contributes zero emissions for that input. |
| Negative values | Try negative material quantity, transportation weight, distance, site area, and disturbed area. | Each value is rejected with a field-level error; no negative emissions or score are reported. |
| Malformed numeric values | Attempt blank, text, `NaN`, infinity, and values large enough to overflow an emissions calculation. | Invalid inputs and non-finite calculations are rejected with a clear error; the app remains usable and does not display `NaN` or infinity. |
| Site-area boundaries | Try a zero site area, disturbed area greater than site area, disturbed area equal to site area, and exactly 50% disturbed area. | Zero site area and disturbed area above site area are invalid. Equal areas are valid. Exactly 50% earns 2 points. |
| Environmental score boundaries | Test known-condition combinations that produce 0, 2, 3, 5, and 6 points; set each scored question that offers Unknown (waterway proximity and vegetation removal) to Unknown in turn. | Scores map to Low (0–2 points), Moderate (3–5 points), or High (6 points). Unknown conditions show a warning and provisional score based only on known conditions. |
| Transportation recommendation boundary | Test a project with zero total emissions, one where transportation is below 20% of total emissions, one exactly at 20%, and one above 20%. | Zero total does not trigger the recommendation; below 20% does not trigger it; 20% and above do. |
| Recalculation and navigation | Generate a report, return to inputs, change quantity or distance, then regenerate. | The report reflects the changed values and does not retain stale totals. |
| Live site landscape preview | On the environmental-information screen, select each existing land type, then change waterway proximity and vegetation removal between Yes and No. Also select Unknown for both questions. | The land-type and waterway dropdowns use their original side-by-side layout, with vegetation and the compact landscape-oriented illustration on the next form row; the preview is beside vegetation, below the waterway question, and does not make the information panel unnecessarily tall. It reflects the selected land type with one foreground ridge and distinctive identifying details in the center, clear of the side overlays; water and additional vegetation appear only for Yes and disappear for No or Unknown. No visible description text accompanies the image; its accessible name describes the current scene. |
| Saved project history and comparison | Generate reports for two projects with different names and inputs, open Past project inputs, reload the app, select each project, then use the comparison section. | Both projects remain listed after reload. Selecting a project name displays a short results summary and saved inputs. A comparison section at the bottom lets the user compare project outputs and is visually separated from the project list with a slightly different background consistent with the report's other separated sections. |

### CSV, failure, and accessibility checks

| Test | What to do | Expected result and pass evidence |
| --- | --- | --- |
| CSV companion loading | Load the app locally over HTTP and from its GitHub Pages path. Compare available products, reference units, and factors with the CSV. | CSV loads from the relative path in both environments; material options and factors match the CSV, and the Excel workbook is not required. |
| Missing CSV | Rename or temporarily make the CSV unavailable, then reload the app. | The exact message `CSV file cannot load. Try reloading the file again.` appears, and calculations cannot proceed using stale or fallback data. |
| Broken CSV | Test a CSV with a missing required header, malformed row, blank factor, or non-numeric factor. | The same exact error message appears; invalid rows are not presented as usable factors and the app does not crash. |
| No custom material path | Inspect material controls and try to select or enter an unlisted material or custom factor. | Only products listed in the CSV are available; no custom-material or custom-factor controls are present. |
| Accessibility and layout | Navigate using only a keyboard, inspect labels and errors with a screen reader, review chart titles, labels, legends, and units, resize to a narrow viewport, and enable reduced motion. Check report typography, contrast, focus visibility, card layout, use of white space, concern and recommendation backgrounds, and control styling. | All fields and actions are operable, consistently styled, clearly labeled, and show visible keyboard focus; text is readable with sufficient contrast; errors and scores are understandable without color or animation; charts clearly explain their data and units; report values stay with their units and cards stack in one column on narrow screens; report space is used efficiently without compromising readability; concern and recommendation sections are visually distinct from quantitative details; layout remains usable and plant motion is reduced or disabled. |

## Out of Scope
- Certified full life-cycle assessments.
- Exact measurement of ecological damage.
- Detailed habitat or wildlife analysis.
- Live connections to external material databases.
- Automated construction material takeoffs.
- User accounts or multi-user collaboration.
- Operational energy use of completed buildings.


## Platform and structure

The GREEN MACHINE is a web app built with HTML, CSS, and JavaScript and hosted on GitHub Pages. The app consists of `index.html` and its companion `Construction_Material_Carbon_Calculator_Populated.csv` in the same deployed directory. JavaScript loads the CSV with a relative URL so it works under a GitHub Pages project path as well as on a local HTTP server; opening `index.html` directly with a `file://` URL is not supported.

The CSV is the source of truth for material types, products, reference units, and emission factors. The app reads the `Material Type`, `Material/Product`, `Unit`, and `Emission Factor (kg CO2e/unit)` columns by header name, validates that the required headers and rows exist, and populates the material controls from those rows. Resolve the CSV from the app's own directory, including when a GitHub Pages project URL lacks a trailing slash or includes `index.html`. Revalidate cached data and retry transient network errors, HTTP 429 responses, and server errors up to two times after the first request. Do not retry invalid CSV contents, treat a missing CSV as success, or use stale data as a fallback. The app does not load the companion Excel workbook. If the file is missing, unavailable, malformed, or missing required columns, display exactly: "CSV file cannot load. Try reloading the file again."

All calculations run in JavaScript without external databases or APIs. Both companion files must be included in the GitHub Pages deployment.

The `.github/workflows/deploy-pages.yml` workflow publishes only `index.html` and the companion CSV. It runs on pushes to `main` that change either file or the workflow itself. For the first deployment, set the repository's Pages build and deployment source to **GitHub Actions** in Settings > Pages.

## Users
The app is intended for construction managers, contractors, civil engineers, architects, and students.

Users should have a basic understanding of construction materials, quantities, and transportation distances. They do not need to know how to calculate carbon emissions or environmental impact scores.

The app will provide a simple way for users to estimate and understand the potential environmental impacts of their construction projects.

## Screens
- **Home:** Introduces The GREEN MACHINE and offers a "Start New Project" action.
- **Project inputs:** Collects project details and material rows. Users can add, edit, or remove material rows, then continue.
- **Environmental information:** Collects site area, disturbed area, existing land type, waterway proximity, and vegetation removal. Users can generate the report.
- **Project report:** Displays total, material, and transportation emissions; the environmental score and supplementary plant; and recommendations. Users can return to earlier screens, edit inputs, and regenerate the report.

## Team workflow
- **Camryn:** Introduction screen and project-start flow; validation, platform, and out-of-scope sections of the spec.
- **Megan:** Project inputs screen for adding and editing materials; inputs and calculations sections of the spec.
- **Annie:** Report screen and report display; look and feel and outputs sections of the spec.
