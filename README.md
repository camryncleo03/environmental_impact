# THE GREEN MACHINE

## About the App

The GREEN MACHINE is a web application designed to help users understand the environmental impact of construction projects. It estimates carbon emissions from construction materials and their transportation, screens local environmental conditions, and provides recommendations for reducing a project's environmental impact.

The app is intended for construction managers, contractors, civil engineers, architects, and students. It is designed to make environmental impact estimates easier to understand without requiring users to calculate emissions or environmental screening scores themselves.

## Features

- Estimate carbon emissions from construction materials.
- Calculate estimated emissions from material transportation.
- Evaluate potential local environmental concerns based on site conditions.
- View a project report with emission totals, material breakdowns, and environmental screening results.
- Receive recommendations for reducing environmental impacts.

## How to Use the App

1. **Start a Project:** Open the homepage and select "Start New Project" to begin.
2. **Enter Project Information:** Provide the project name, location, and description.
3. **Add Construction Materials:** Select materials and products, enter quantities, and provide transportation information such as material weight and round-trip distance.
4. **Enter Environmental Information:** Provide details about the project site, including total area, disturbed area, existing land type, proximity to waterways or wetlands, and vegetation removal.
5. **Generate Your Report:** Review the estimated material and transportation emissions, environmental screening score, potential concerns, and recommendations.

## Screenshots

### Homepage
![THE GREEN MACHINE Homepage](Screenshots/homescreen.png)

### Project Inputs
![THE GREEN MACHINE Tell Us About Your Project](Screenshots/tell%20us%20about%20your%20project.png)
![THE GREEN MACHINE Project Information](Screenshots/materials.png)


### Project Report
![THE GREEN MACHINE Project Report](Screenshots/report.png)


## How to Run the App

THE GREEN MACHINE is hosted on GitHub Pages and can be accessed through the link below:

[Open THE GREEN MACHINE](https://camryncleo03.github.io/environmental_impact/)

The application runs directly in a web browser and does not require any additional software or package installation. The index.html file and Construction_Material_Carbon_Calculator_Populated.csv file must remain in the same deployed directory for the application to load its material data correctly.



## Team Contributions

- Camryn: Developed the introduction screen and project-start flow. Contributed to the validation, platform, and out-of-scope sections of the project specification.

- Megan: Developed the project input screen, including adding and editing construction material entries. Contributed to the inputs and calculations sections of the project specification.

- Annie: Developed the project report screen and report display. Contributed to the look and feel and outputs sections of the project specification.


## Data Sources and Resources

- Construction Material Emissions Data: The Construction_Material_Carbon_Calculator_Populated.csv file was created by our team and contains the construction material types, products, units, and emission factors used by the application.

- Transportation Emissions: The application uses an estimated transportation emission factor to calculate emissions associated with delivering construction materials.

- Environmental Screening Criteria: The environmental screening score is based on simplified criteria developed for this educational project.

## Technologies Used

- HTML
- CSS
- JavaScript
- CSV for storing construction material data
- GitHub Pages for hosting the application

## Disclaimer

The emissions calculations are estimates intended for educational purposes. The environmental screening score is a simplified evaluation and is not a substitute for a certified life-cycle assessment or official environmental review.