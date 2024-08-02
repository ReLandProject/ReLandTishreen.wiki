# Google Earth Engine Scripts

The two scripts are provided as a way of reproducing the generation of images part of the analyses. 

## How to use the Scripts

There are two ways to use the scripts.

- Using the links and opening the Google Earth Engine interface
- Copying and pasting the code into Google Earth Engine Code Editor

Both are rather simple and do not offer any real advantage over the other. If unsure, we recommend using the first method.

### Using the links and opening the Google Earth Engine interface

We provide two links:
- [Landsat images](https://code.earthengine.google.com/1aac43bc982b2822975d5d2f7b933db5?noload=true)
- [Sentinel images](https://code.earthengine.google.com/56957a9fee40065064c4b69278b4e198?noload=true)

Click on the link (autorun is disable) to open the google earth engine code editor. You will  need to [register your Google account in Google Earth Engine](https://signup.earthengine.google.com/), i.e. login with your Google account. Unfortunately something changed recently and without a Google account someone is not even able to just look at the code. 

Each script is extensively commented and should provide all the instructions to run the code. After customizing the options you can choose which images you want to export by inspecting them on the map and the clicking `Run` in the respective image in the `Tasks` panel on the right.

Note that the window might freeze for a few seconds (depending on how many images the script is processing) due to the batch adding images to the map and generating the task.

### Copy-pasting the code into Google Earth Engine Code Editor

Open a new empty script in Google Earth Engine [Code Editor](https://code.earthengine.google.com) and past the relevant script (only one, **do not** paste both scripts).
This is the only change between the two scripts, after that what is written in the previous section applies here too.

### Customize options for desired output

The scripts load with some default options, that most likely will need to be changed. At the beginning of each script there is a detailed description of all the variables that can be edited, with their precise line number.
When changing the satellite in the Landsat script, pay attention to change the respective cloud function, NDWI bands, RGB bands, and so on.
You can generate RBG images by tweaking the `yearmap` function, commenting out the code to get NDWI images and uncommenting the one related to RGB images.