# App Name
The GREEN MACHINE


## Purpose
This will be a web app to measure carbon emission output and local environmental impact of construction projects. User will provide inputs such as project materials, quantities, and travel distances. The app will calculate the total emissions and environmental impacts and create a report for the user to see. The report will include recommendations to lower the environmental impact.

## Inputs
Project Information:
-Project Name, type: textbox
-Project Location (in Utah), type: dropdown (Salt Lake City, West Valley City, West Jordan, South Jordan, Sandy, Draper, Murray, Taylorsville, Herriman, Riverton, Lehi, American Fork, Pleasant Grove, Orem, Provo, Springville, Spanish Fork, Payson, Eagle Mountain, Saratoga Springs, Ogden, Layton, Clearfield, Bountiful, Farmington, Logan, Brigham City, Tooele, Heber City, Park City, Vernal, Price, Moab, Cedar City, St. George, Washington, Hurricane, Other)
-Project Description, type: textbox
-Material Information:
Users can add multiple materials to one project using an "Add Material" button.
-Each material will have its own quantity, emission factor, transportation distance, and transportation method.
-Added materials will appear in a list where users can edit or remove them.
-Material types and products will be selected from the built-in database. Only products with verified emission factors will be available for calculations.
-Required fields will be clearly marked.

-Material Type, type: dropdown (Concrete, Steel, Lumber, Asphalt, Brick, Insulation, Drywall, Aluminum, Glass, Roofing Materials, Other)
-Material/Product, type: dropdown (Ready-Mix Concrete, Precast Concrete, Concrete Blocks, Reinforcing Steel (Rebar), Structural Steel Beams, Steel Studs, Dimensional Lumber, Plywood, Oriented Strand Board (OSB), Asphalt Pavement, Asphalt Shingles, Clay Brick, Concrete Brick, Fiberglass Insulation, Mineral Wool Insulation, Foam Board Insulation, Gypsum Drywall, Aluminum Sheets, Aluminum Framing, Window Glass, Tempered Glass, Metal Roofing, Other)
-Material Quantity, type: number box
-Unit, type: dropdown list (Cubic Yards (yd³), Cubic Feet (ft³), Square Feet (ft²), Linear Feet (ft), Pounds (lbs), Tons (US short tons), Board Feet (BF), Pieces (each))
-Emission factor:
    -type: automatically filled based on the selected material/product using a built-in database of researched emission factors (kg CO₂e per unit) (read Construction_Material_Carbon_Calculator_Populated.csv for database with emission factors)
    -Each product will have a specified emission factor and unit
    -The database will use material emission factors from file Construction_Material_Carbon_Calculator_Populated.csv.
    -The app will automatically convert units when needed
    -If an emission factor is unavailable the app will notify the user and will not calculate emissions for that material
    -The "Other" option will allow users to enter a custom material name, emission factor, and unit

Transportation information:
-Entered seperately for each material
Material Weight(tons), type: numbr box, automatically calculated when a conversion factor is available; otherwise entered by user
-Distance material travels to site, type: number box
-Transportation Method, type: dropdown(Semi-Truck, Flatbed Truck, Dump Truck, Delivery Truck, Freight Train)

Local Environment information:
-Total Site Area, type: number box
-Area of Disturbed Land, type: number box
-Existing Land Type, type: dropdown (Previously Developed Land, Grassland, Forested Land, Agricultural Land, Desert/Shrubland, Wetland, Other)
-Is the project near a waterway or wetland?, type: dropdown (Yes, No, Unknown)
-Will trees or vegetation be removed?, type: dropdown (Yes, No, Unknown)

Additional Local Environment Inputs:
-Is the project within 300 feet of a waterway or wetland? type: dropdown (Yes, No, Unknown).

-Will erosion or sediment control measures be used? type: dropdown (Yes, No, Unknown).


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

Scoring Rules:
Environmental condition	, Points
-More than 50% of site disturbed,	+2
-Existing land is not previously developed, +1
-Project is within 300 ft of a waterway or wetland, +2
-Trees or vegetation will be removed,	+1

Then classify the total:
Total points,	Environmental concern
0–2,	Low
3–5,	Moderate
6–8,	High

If users select "Unknown" for an environmental question, the app will display a warning that additional information is needed. The score will be labeled provisional and will not assume that unknown conditions are safe.

This score is a simplified educational screening tool, not an official environmental impact assessment.

5. Recommendations

The app will generate recommendations based on the project's calculated emissions and environmental screening results.

Recommendations may include:
-Comparing lower-carbon alternatives for the highest-emission materials.
-Considering closer suppliers when transportation emissions are high.
-Reducing the amount of land disturbed during construction.
-Reviewing erosion and sediment control measures near waterways.
-Preserving existing trees and vegetation where possible.
-Reviewing environmental concerns when the project receives a moderate or high concern score.
-Recommendations will be generated using simple rules based on the user's inputs. They will not require artificial intelligence or external databases.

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

The report will show the emission factors and units

The report will separate material emissions, transportation emissions, and local environmental screening results.

The report will explain that carbon emissions are estimates and the local environmental score is not an official environmental assessment.

## Look and feel
The app will have a clean, modern design with a sustainability theme.
- Green, white, and neutral colors.
- Simple navigation and easy-to-use input forms.
- Charts and visual comparisons.
- Color-coded environmental impact indicators.
- A clear project report that is easy to read.
- add visual interest by using a plant that we try to "keep alive" as an incentive to make the projects enviornmentally friendly. For example: if the project has a poor environmental impact, we want the plant to look wilted and if it has a good environmental impact, we want it to be in full bloom
The goal is to make the app feel professional while keeping it simple enough for users without an environmental engineering background. The plant's appearance will change based on the local environmental concern score. Low concern will show a healthy plant, moderate concern will show a slightly wilted plant, and high concern will show a wilted plant.

The environmental concern level will also be displayed using text and a numerical score so users can understand the results without relying only on the plant's appearance.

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
The GREEN MACHINE will be a web app built with HTML, CSS, and JavaScript. It will use a single index.html file and be hosted on GitHub Pages. Material emission factors for the inputs will be referenced from the [Construction_Material_Carbon_Calculator_Populated.csv](./Construction_Material_Carbon_Calculator_Populated.csv) file. All calculations will be performed in JavaScript without requiring external databases or APIs.

## Users
The app is intended for construction managers, contractors, civil engineers, architects, and students.

Users should have a basic understanding of construction materials, quantities, and transportation distances. They do not need to know how to calculate carbon emissions or environmental impact scores.

The app will provide a simple way for users to estimate and understand the potential environmental impacts of their construction projects.

## Screens
- Home Screen:
    -Introduces The GREEN MACHINE and explains its purpose.
-   users click "Start New Project" to begin.

- Project Inputs:
    -Users enter project name, location, and description.
    -Users select materials, enter quantities, and provide transportation information.
    -Users click "Add Material to add each material to their project.
    -Users can edit or remove materials from the list
    -Users click "Next" to continue.

- Environmental Information:
    -Users enter site area, disturbed land area, existsing land type, and environmental conditions.
    -Users answer questions about nearby waterways and vegetation removal.
    -Users click "Generate Report" to calculate the results.
- Project Report:
    -Displays total carbon emissions
    -Shows material and transportation breakdowns.
    -Displays the local environmental concern score and animated plant
    -Provides recommendations based on project's results
    -Users can return to previous screens to change inputs and regenerate the report.