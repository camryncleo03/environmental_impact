# App Name
The GREEN MACHINE


## Purpose
This will be a web app to measure carbon emission output and local environmental impact of construction projects. User will provide inputs such as project materials, quantities, and travel distances. The app will calculate the total emissions and environmental impacts and create a report for the user to see. The report will include recommendations to lower the environmental impact.

## Inputs
### Project information

- Project name: text
- Project location in Utah: dropdown (Salt Lake City, West Valley City, West Jordan, South Jordan, Sandy, Draper, Murray, Taylorsville, Herriman, Riverton, Lehi, American Fork, Pleasant Grove, Orem, Provo, Springville, Spanish Fork, Payson, Eagle Mountain, Saratoga Springs, Ogden, Layton, Clearfield, Bountiful, Farmington, Logan, Brigham City, Tooele, Heber City, Park City, Vernal, Price, Moab, Cedar City, St. George, Washington, Hurricane, Other)
- Project description: text

### Material information

- Users can add multiple materials with an "Add Material" button. Each material can be edited or removed and has its own quantity and transportation details.
- Material type, product, emission factor, and reference unit are loaded from `Construction_Material_Carbon_Calculator_Populated.csv`. The available material and product choices must match CSV rows; there is no "Other" material, custom material, or user-entered emission factor.
- The unit selector only offers units dimensionally compatible with the selected product and its CSV reference unit. The selected CSV reference unit is shown next to the factor.
- Convert compatible length, area, and volume quantities through feet-based units before converting to the CSV reference unit: 1 yd = 3 ft, 1 yd² = 9 ft², 1 yd³ = 27 ft³, and 1 board foot = 1/12 ft³. Convert mass only to mass (1 US short ton = 2,000 lb), and count only to count. Mass and piece quantities cannot be converted to feet without product-specific density or dimensions, which are not provided; do not guess or allow incompatible conversions.
- Material quantity must be non-negative. A missing material or missing quantity is invalid and must be identified to the user. A quantity of zero is valid and adds zero emissions.

### Transportation information

- Each material has a transportation weight, round-trip distance, and transportation method.
- Transportation weight is entered in US short tons. Calculate it from quantity only when a documented product-specific weight conversion is available; otherwise require the user to enter it. Do not infer mass from length, area, volume, or piece count without a documented conversion.
- Round-trip distance is entered in miles. The entered distance already includes the return trip and must not be doubled again.
- Transportation methods: Semi-Truck, Flatbed Truck, Dump Truck, Delivery Truck, Freight Train.
- The validation factor of 0.2 kg CO₂e per metric tonne-kilometer converts to 0.2919944636 kg CO₂e per US short-ton-mile:
  `0.2 × 0.90718474 metric tonnes per US short ton × 1.609344 kilometers per mile`.
- Use 0.2919944636 kg CO₂e per US short-ton-mile as the app's generic screening factor for the listed methods. The selected method is shown in the report but does not change the calculation because this specification does not define method-specific factors. Label the factor as a generic estimate, not a measured carrier value.
- Transportation emissions = weight (US short tons) × round-trip distance (miles) × transportation factor (kg CO₂e per US short-ton-mile).
- Distance must be non-negative. A distance of zero is valid and adds zero transportation emissions.

### Local environment information

- Total site area: number in square feet; must be greater than zero.
- Area of disturbed land: number in square feet; must be between zero and the total site area. If it exceeds the site area, mark the form invalid and show an error.
- Existing land type: dropdown (Previously Developed Land, Grassland, Forested Land, Agricultural Land, Desert/Shrubland, Wetland, Other).
- Is the project within 300 feet of a waterway or wetland?: dropdown (Yes, No, Unknown).
- Will trees or vegetation be removed?: dropdown (Yes, No, Unknown).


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
- Estimated transportation emissions.
- A breakdown of which materials contribute the most emissions.
- A local environmental screening score.
- Potential environmental concerns identified.
- Recommendations for reducing environmental impacts.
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
- Charts and visual comparisons.
- Color-coded environmental impact indicators.
- A clear project report that is easy to read.
- Include a plant visual as a supplementary incentive: healthy for low concern, slightly wilted for moderate concern, and wilted for high concern.
- Respect the user's reduced-motion preference; the plant animation must not be required to understand the result.
- Keep the app professional and understandable to users without an environmental engineering background. Use responsive layouts, keyboard-accessible controls, visible field labels, and clear text errors. Do not rely on color alone to convey meaning.

## Validation

### Test 1: Materials without transportation

- Ready-Mix Concrete: 10 cubic yards × 0.13 kg CO₂e per cubic yard = 1.30 kg CO₂e.
- Structural Steel Beams: 2 US short tons = 4,000 pounds; 4,000 pounds × 1.9 kg CO₂e per pound = 7,600.00 kg CO₂e.
- Dimensional Lumber: 500 board feet × 0.11 kg CO₂e per board foot = 55.00 kg CO₂e.
- Expected total material emissions: 7,656.30 kg CO₂e. No transportation emissions are added.

### Test 2: Materials with transportation

- Ready-Mix Concrete: 5 cubic yards × 0.13 kg CO₂e per cubic yard = 0.65 kg CO₂e.
- Structural Steel Beams: 1 US short ton = 2,000 pounds; 2,000 pounds × 1.9 kg CO₂e per pound = 3,800.00 kg CO₂e.
- Concrete transportation weight: 2 metric tonnes per cubic yard × 5 cubic yards = 10 metric tonnes = 11.023113 US short tons.
- Steel transportation weight: 1 US short ton.
- Enter a 50-mile round-trip distance and select Semi-Truck. The validation-only factor is 0.2 kg CO₂e per metric tonne-kilometer, equivalent to 0.2919944636 kg CO₂e per US short-ton-mile using the conversions in Transportation information.
- Expected concrete transportation emissions: 160.93 kg CO₂e. Expected steel transportation emissions: 14.60 kg CO₂e. Expected total transportation emissions: 175.53 kg CO₂e.
- Expected total project emissions: 3,976.18 kg CO₂e.
- Transportation is 4.41% of the Test 2 total, so the high-transportation recommendation is not triggered.

### Input and update checks

- Reject negative material quantities, transportation weights, distances, site areas, or disturbed areas.
- Show an error if a required material or quantity is missing.
- Reject a disturbed area greater than the total site area; the total site area must be greater than zero.
- A quantity or distance of zero is valid and must not create emissions for that input.
- Changing a valid material quantity or round-trip distance updates material, transportation, and total emissions.
- A disturbed-land share of exactly 50% adds 2 environmental points.
- Environmental scores must remain within 0–6 points and map to the stated Low, Moderate, and High ranges.
- A transportation share below 20% does not trigger the high-transportation recommendation; a share at or above 20% does. A zero-emissions project does not trigger it.
- If the CSV cannot be loaded or parsed, display exactly: "CSV file cannot load. Try reloading the file again."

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

The CSV is the source of truth for material types, products, reference units, and emission factors. The app reads the `Material Type`, `Material/Product`, `Unit`, and `Emission Factor (kg CO2e/unit)` columns by header name, validates that the required headers and rows exist, and populates the material controls from those rows. The app does not load the companion Excel workbook. If the file is missing, unavailable, malformed, or missing required columns, display exactly: "CSV file cannot load. Try reloading the file again."

All calculations run in JavaScript without external databases or APIs. Both companion files must be included in the GitHub Pages deployment.

## Users
The app is intended for construction managers, contractors, civil engineers, architects, and students.

Users should have a basic understanding of construction materials, quantities, and transportation distances. They do not need to know how to calculate carbon emissions or environmental impact scores.

The app will provide a simple way for users to estimate and understand the potential environmental impacts of their construction projects.

## Screens
- **Home:** Introduces The GREEN MACHINE and offers a "Start New Project" action.
- **Project inputs:** Collects project details and material rows. Users can add, edit, or remove material rows, then continue.
- **Environmental information:** Collects site area, disturbed area, existing land type, waterway proximity, and vegetation removal. Users can generate the report.
- **Project report:** Displays total, material, and transportation emissions; the environmental score and supplementary plant; and recommendations. Users can return to earlier screens, edit inputs, and regenerate the report.