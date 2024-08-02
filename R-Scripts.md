# R Scripts

The R scripts are the backbone of the analyses. While the generation of the images can be done with Google Earth Engine, and the reclassification and zonal histogram can be achieved in QGIS, statistical analyses have been carried out exclusively in R. 
The R scripts cover the entire process presented in the paper, from the images generation, to their reclassification and zonal histogram calculation. Moreover, the scripts will calculate the percentage of emerged area. A visualisation script to reproduce the paper figures is also provided.

## Requirements
- <u>R must be installed on your system</u>. The scripts use a variety of packages, which needs to be installed (we are planning to reduce some dependencies in the future) for them to work.
- RStudio or any "R-friendly" IDE will make everything easier (the analyses were originally run in Visual Studio Code).

## Description

- The scripts are numbered in the order they should be executed.
    - `01_rgee_image_collections.R` → an adaptation of the Google Earth Engine scripts in R, thanks to the [{rgee}](https://github.com/r-spatial/rgee) package.
    - `02_image_reclassification.R` → a small script to reclassify the NDWI images generated from the previous script.
    - `03_emerged_area_pct.R` → script that leverages the [{qgisprocess}](https://github.com/r-spatial/qgisprocess) package and R to extract water and non-water pixels inside polygons representing sites extent (using the [zonal histogram](https://docs.qgis.org/latest/en/docs/user_manual/processing_algs/qgis/rasteranalysis.html#zonal-histogram) output from QGIS). It also gathers all the outputs from the algorithm and merge them to create a single shapefile with readable percentages of emerged/submerged surface.
    - `04_quantitative_pct_info.R` → script that add some quantitative information to the output of the previous scripts, useful for wider interpretations.
    - `05_dataviz.R` → script to generate the figures present in the paper. 
    - a function folder with a `get_emerged_area.R` script. Here resides some functions that will be called from the other scripts (02, 03, 04).

## Customisation

In order to run the scripts successfully, a set folder structure must be followed (or you need to change the output and inputs of some data). This is why we advise cloning the repository. 
All the scripts are commented but the one that would require more customisation is the `01_rgee_image_collections.R`. In this script it is possible to tweak satellite images to be generated, the time-frame, and the processing type (NDWI or RGB). The script is commented with the lines of code that can be edited.

The other scripts, if the naming of the files and folders and their location is respected, should run without issues and without the need to tweak anything. So far all this has been tested on macOS. Windows users should have no issues, but Linux users might need to install additional dependencies for some packages.