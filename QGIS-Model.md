# QGIS Model Usage

At the [respective folder](https://github.com/ReLandProject/ReLandTishreen/tree/main/code/QGIS) there are:
- A qgis model as .Model3 file

## Usage
*A description of the model with more information can be found in the model help text (on the right tab when launching the model not as batch)*. 
**Load the rasters into the QGIS project for the model to work as intended.**

### QGIS Model

In order to use the model:  
- Open QGIS and create a new project. Load the rasters to reclassify and the archaeological sites shapefile.
- At the top of the processing toolbox, click the "Models" icon -> either `Open Existing model` or `Add model to toolbox`.  
- **Use the `Reclassify and Get Zonal Histogram` model as batch process** to generate shapefiles for more than one raster input (**RECOMMENDED**).

This model reclassify a series of rasters with a 2x3 table, and then count each unique reclassified value within different polygons in a shapefile, using the zonal histogram algorithm.
The model takes two input paramaters: a raster image, and a polygon shapefile. 
It outputs a shapefile with two columns appended, named with the year of the input raster filename.
When selecting the output name, chose the "calculate by expression" option and insert the following to programmatically name the output of the model:
Windows
```
'C:/YOUR/PROJECT/DIRECTORY/output/shp/zonal_histogram_output/' ||  substr(@inputsitespolygon, 1,4) || '_' || substr(@RastertoReclassify, 11, 11) || '.shp'
```

MacOS
```
'Users/username/YOUR/PROJECT/DIRECTORY/output/shp/zonal_histogram_output/' ||  substr(@inputsitespolygon, 1,4) || '_' || substr(@RastertoReclassify, 11, 11) || '.shp'
```

These two expressions ensure that the output shapefiles will have a naming e.g. `MDAS_1993-07_max.shp`.

#### Input parameters

##### Raster to Reclassify

_MAKE SURE TO LOAD THE RASTERS INTO THE PROJECT FOR THE MODEL TO WORK AS INTENDED_

The `raster` parameter, as used in this model, is an NDWI image with values between -1 to 1. 
When running this model as a batch process, a series of rasters can be selected.
The rasters will of course need to cover the area of the sites we want to analyse, otherwise the result will be a series of NULL values. 

##### Input Sites Polygon
The `Input Sites Polygon` parameter, as used in this model, is a shapefile containing a series of polygons representing the extension of an archaeological site. 
We would suggest to use one shapefile at the time when running the model in batch process. 
However, more than one shapefile can be selected in the batch interface, just be careful to used it coupled with the correct rasters.

When using the batch process interface, add as many lines as the rasters inside the project and select the correct raster for each line. In the input site polygons column only the first line can be filled, after click on the dropdown menu under `Autofill` and select `Fill Down` option, to fill all the inputs with the same value.

#### Results

##### Polygons Zonal Histogram

The algorithm outputs a polygon shapefile with the columns of the original shp, and two more columns from the zonal histogram algorithm.
The files will be named with the name of the project (MDAS) and the year and month, subset from the raster name (load the rasters into the project or the subset will use the entire file path, resulting in wrong names)
These two columns will contain the count of each unique pixels values (i.e. two categories) within each polygon features. 
The columns will be named using a subset of the original raster filename (load the rasters into the project or the subset will use the entire file path, resulting in wrong column names).
The "_0" column will have the count of non-water pixels, while the "_1" column will have the count of water pixels. 