# About

Welcome to the wiki! In here we will collect all the documentation related to the reproducibility of the analyses.

The use everything more conveniently and to leverage the project folder structure (on which the scripts rely on), it is recommended to download this repository. To do so, head to the [Repo's Homepage](https://github.com/ReLandProject/ReLandTishreen) and click on the green `Code` button.

If you don't use git or if you are unfamiliar with it, select `Download ZIP`. 
If you use git you can either copy the _https_ and _ssh_ code and use `git clone` or pasting this directly in your terminal 

```
git clone https://github.com/ReLandProject/ReLandTishreen.git
```

# Structure of this Wiki

The sidebar is already self-explanatory, but the wiki is organised as follows:

- [How to use the Google Earth Engine Scripts](https://github.com/ReLandProject/ReLandTishreen/wiki/Google-Earth-Engine-Scripts)
- [How to use the R scripts](https://github.com/ReLandProject/ReLandTishreen/wiki/R-Scripts)
- [How to use the QGIS models](https://github.com/ReLandProject/ReLandTishreen/wiki/QGIS-Models)

# How to reproduce the analysis

If you can use R, downloading the images from [figshare](https://figshare.com/s/a3bdd14642cb41888b4d) and running the entire analysis using the scripts is the recommended and more convenient way of reproducing all the steps.

1. Download/clone the repo
2. Download the NDWI composites from [figshare](https://figshare.com/s/a3bdd14642cb41888b4d),  **OR** Generate NDWI composites with the `01_rgee_image_collections.R` or with the two Google Earth Engine Scrips. 
3. Run the `02_image_reclassification.R` and the `03_emerged_area_pct.R` scripts to reclassify the images, generate new shapefiles with quantitative information using the zonal histogram algorithm, and then obtain two shapefiles for min and max water level with percentage of resurfaced area per month. **OR** run the `Reclassify and Get Zonal Histogram (Run as Batch).model3` in QGIS to reclassify the images and generate new shapefiles with quantitative information using the zonal histogram algorithm, and after run the second half of the `03_emerged_area_pct.R` script to obtain the shapefiles with percentages.
4. Run the `04_quantitative_pct_info.R` to add quantitative information to the data.
5. (optional) run the `05_dataviz.R` script to generate the figures presented in the paper.

## R scripts vs Google Earth Engine

There are advantages and disadvantages in both approaches.
- The R scripts are more flexible and require less moving around the script for the customisation options
- However, there is currently no way of interactively exporting only a subset of the selected images. Thus the script will download all the generated images to Google Drive. This should be taken into account before running the script which will otherwise fail to export some images if there is not enough space (we are investigating ways to at least apply a predefined filter)
- Google Earth Engine is less flexible and the code has to be separated in two different scripts, one for Landsat and one for Sentinel images. The code require also to move around a bit more for customising the output, especially for RGB images.
- On the other hand, with Google Earth Engine every image has its own export task. Which means that we can export only the images that are needed without cluttering the Drive. Google Earth Engine is also generally more interactive than R.