# App Name
The GREEN MACHINE


## Purpose
This will be a web app to measure carbon emission output and local environmental impact of construction projects. User will provide inputs such as project materials, quantities, and travel distances. The app will calculate the total emissions and environmental impacts and create a report for the user to see. The report will include recommendations to lower the environmental impact.

## Inputs
Project Information:
-Project Name, type: textbox
-Project Location (in Utah), type: dropdown (Salt Lake City, West Valley City, West Jordan, South Jordan, Sandy, Draper, Murray, Taylorsville, Herriman, Riverton, Lehi, American Fork, Pleasant Grove, Orem, Provo, Springville, Spanish Fork, Payson, Eagle Mountain, Saratoga Springs, Ogden, Layton, Clearfield, Bountiful, Farmington, Logan, Brigham City, Tooele, Heber City, Park City, Vernal, Price, Moab, Cedar City, St. George, Washington, Hurricane, Other)
-Project Description, type: textbox

Material Information:
-Material Type, type: dropdown (Concrete, Steel, Lumber, Asphalt, Brick, Insulation, Drywall, Aluminum, Glass, Roofing Materials, Other)
-Material/Product, type: dropdown (Ready-Mix Concrete, Precast Concrete, Concrete Blocks, Reinforcing Steel (Rebar), Structural Steel Beams, Steel Studs, Dimensional Lumber, Plywood, Oriented Strand Board (OSB), Asphalt Pavement, Asphalt Shingles, Clay Brick, Concrete Brick, Fiberglass Insulation, Mineral Wool Insulation, Foam Board Insulation, Gypsum Drywall, Aluminum Sheets, Aluminum Framing, Window Glass, Tempered Glass, Metal Roofing, Other)
-Material Quantity, type: number box
-Unit, type: dropdown list (Cubic Yards (yd³), Cubic Feet (ft³), Square Feet (ft²), Linear Feet (ft), Pounds (lbs), Tons (US short tons), Board Feet (BF), Pieces (each))
-Emission factor: type: automatically filled based on the selected material/product using a built-in database of researched emission factors (kg CO₂e per unit).

Transportation information:
-Distance material travels to site, type: number box
-Transportation Method, type: dropdown(Semi-Truck, Flatbed Truck, Dump Truck, Delivery Truck, Freight Train)

Local Environment information:
-Total Site Area, type: number box
-Area of Disturbed Land, type: number box
-Existing Land Type, type: dropdown (Previously Developed Land, Grassland, Forested Land, Agricultural Land, Desert/Shrubland, Wetland, Other)
-Is the project near a waterway or wetland?, type: dropdown (Yes, No, Unknown)
-Will trees or vegetation be removed?, type: dropdown (Yes, No, Unknown)


## Calculations
The app will perform the following calculations:

1. Material Carbon Emissions

Calculate the estimated carbon emissions associated with producing each construction material.

Material Emissions = Material Quantity × Material Emission Factor

2. Transportation Carbon Emissions

Estimate emissions from transporting materials to the construction site.

Transportation Emissions = Material Weight × Travel Distance × Transportation Emission Factor

3. Total Project Carbon Emissions

Add the emissions from material production and transportation to estimate the project's total carbon footprint.

Total Emissions = Material Emissions + Transportation Emissions

4. Local Environmental Impact

Use a simple scoring system to identify potential environmental concerns associated with the project. Factors may include proximity to waterways or natural habitats and the types of materials being used.

This will be a screening score based on available project information, not an exact measurement of environmental damage.

5. Recommendations

Use the results to provide simple recommendations for reducing the project's environmental impact. Recommendations may include:
- Choosing materials with lower carbon emission factors.
- Using locally sourced materials when appropriate.
- Reducing material waste.
- Considering recycled or reclaimed materials.
- Reviewing project locations near sensitive environmental areas.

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

## Look and feel
The app will have a clean, modern design with a sustainability theme.
- Green, white, and neutral colors.
- Simple navigation and easy-to-use input forms.
- Charts and visual comparisons.
- Color-coded environmental impact indicators.
- A clear project report that is easy to read.
- add visual interest by using a plant that we try to "keep alive" as an incentive to make the projects enviornmentally friendly. For example: if the project has a poor environmental impact, we want the plant to look wilted and if it has a good environmental impact, we want it to be in full bloom
The goal is to make the app feel professional while keeping it simple enough for users without an environmental engineering background.

## Validation
Test 1:
Materials without transportation

Materials:
Concrete - 10 cubic yards
Steel - 2 tons
Lumber - 500 ft

Test 2:
Materials with transportation

Materials:
Concerete - 5 cubic yards
Steel - 1 ton

For this test, the hypothetical transportation factor is 0.2 kg CO2e per ton-km, and the concrete is assumed to weigh 2 metric tons per yd³. The steel is assumed to weigh 1 metric ton. They wil travel and estimated distance of 50 miles for delivery.


- The program should not allow negative quantities or distances.

- The program should alert users if a required material or quantity is missing.

- A quantity or distance of zero should not create additional emissions.

- Changing a material quantity or transportation distance should update the results correctly.

## Out of Scope
- Certified full life-cycle assessments.
- Exact measurement of ecological damage.
- Detailed habitat or wildlife analysis.
- Live connections to external material databases.
- Automated construction material takeoffs.
- User accounts or multi-user collaboration.
- Operational energy use of completed buildings.


## Platform and structure
Web app built with HTML, CSS, and JavaScript. It will be a single index.html file hosted on GitHub Pages. Material emission factors for the inputs will be referenced from the [Construction_Material_Carbon_Calculator_Populated.csv](./Construction_Material_Carbon_Calculator_Populated.csv) file.

## Users
The app will be a web app built with HTML, CSS, and JavaScript. It will use one index.html file and be hosted on GitHub Pages. Material emission factors will be stored directly in the program.

## Screens
- Home Screen: Introduces The GREEN MACHINE and allows users to start a new project.
- Project Inputs: Users enter project information, select materials from dropdown menus, enter quantities, and provide transportation distances.
- Environmental Information: Users enter basic information about nearby sensitive environmental areas.
- Project Report: Displays total emissions, material and transportation breakdowns, environmental screening results, and recommendations.