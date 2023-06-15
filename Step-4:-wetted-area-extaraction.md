Step 4 is not mandatory for a successful production of the map. But if your purpose is to analyse water temperature, it is very likely that you'd like to get rid of all the pixel that are not covering water. Our approach use a Generalized Additive Model to classify pixel into wetted or non-wetted areas through the wet_area() function using radiometric information form the pixels. For a high performance of the classification, should be available a simple Visual RGB of the site; nowadays many camera implement RGB and thermal sensor, otherwise a separate RGB images collection should be performed to build a visual RGB orhtomosaic.
The classification requires two preliminary steps in GIS environment 

**STEP 4A: CO-REGISTRATION OF VISUAL RGB AND THERMAL ORTHOMOSAIC**
If an adequate number of GCPs has been placed in field and camera locations adjusted in Metashape for both Visual and Thermal orthomosaic, the two orthomosaics should already be pretty aligned. Nonetheless, it would be beneficial import thermal and RGB orthomosaics in GIS environment and verify the consistency of the alignment especially along the riverbank. In case add georeferencing point on recognisable features on\near the river bank and rectify the position the thermal orthomosaic (if using visual orthomosaic as reference). This step is particularly important if working at high resolutions.  

**STEP 4B: Digitalization of wetted\non-wetted polygons
The classification model must be trained (and validated) using a shapefile dataframe containing a number of polygon covering wetted and non wetted areas in the dataset. An example is reported in the following figure where yellow polygons cover non-wetted areas and blue polygons wetted area.
![wt](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/ac03b960-e8ba-4c11-a85c-eb1300725c93)


In GIS environment the shapefile should be structured as follow:

![wt_table](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/2e09fb75-d36c-495b-b34c-b5b743f86cba)

where the column named "wt" indicate if a particular polygon is watered ("w") or not ("t").

**NOTE**: The classification ca based on both rgb and thermal information, as shown in....., substantially improve the classification performance.

**STEP 4C: wetted area extraction

Once the RGB and thermal data are rectified and the polygon shapefile are produced, we can move on running the wet_area() function that comes with several arguments to define:


 