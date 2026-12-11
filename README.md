# False-Colour Analysis of Eaton and Palisades Burn Perimeters

A repositiory to house the work for EDS220: Working with Environmental Data - Final Assignment, Task 1

## About the Contents
In early January of 2025, the Eaton and Palisades fires burned through portions of Los Angeles county, destroying many residences and leaving communities realing in the aftermath. The first notebook looks at the fire perimeters of both fires, as well as a Landsat8 image captured on 23 February 2025. The fire perimeters, when combined with the Landsat8 image, show the burn scars of the two fires. A map is produced as a false-colour composite to better highlight the burn scars in comparision to the surrounding vegetation. The second notebook assesses land cover across the Eaton fire perimeter, using land cover statistics from 2023 that were accessed through the Microsoft Planetary Computer. 

## Repository Structure
    README.md
    eaton_palisades_analysis.ipynb
    false-colour.ipynb
    land_cover.ipynb
    LICENSE
    .gitignore
        data
            ca_state_boundary
                ca_state_boundary.cpg
                ca_state_boundary.dbf
                ca_state_boundary.prj
                ca_state_boundary.shp
                ca_state_boundary.shx
            Eaton_Perimeter_20250121
                Eaton_Perimeter_20250121.cpg
                Eaton_Perimeter_20250121.dbf
                Eaton_Perimeter_20250121.prj
                Eaton_Perimeter_20250121.shp
                Eaton_Perimeter_20250121.shx
                Eaton_Perimeter_20250121.xml
            Palisades_Perimieter_20250121
                Palisades_Perimieter_20250121.cpg
                Palisades_Perimieter_20250121.dbf
                Palisades_Perimieter_20250121.prj
                Palisades_Perimieter_20250121.shp
                Palisades_Perimieter_20250121.shx
                Palisades_Perimieter_20250121.xml
            io-lulc-9-class-labels.csv
            landsat8-2025-02-23-palisades-eaton.nc

## Data
The fire perimeters for the Eaton and Palisades fires can be found within this repository within the `data/` folders. Additionally, the perimeters can be found at: https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about 
The Landsat8 data was sourced from the Microsoft Planetary Computer, and can be accessed as landsat8-2025-02-23-palisades-eaton.nc via GoogleDrive here: https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP

## References
County of Los Angeles. (2025). _Palisades and Eaton Dissolved Fire Perimeters (2025)_[Dataset]. County of Los Angeles. https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about

Landsat Collection 2 Level-2. _Landsat 8_[Dataset]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2 