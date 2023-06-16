Step 4 is not mandatory for a successful production of the map. But if your purpose is to analyse water temperature, it is very likely that you'd like to get rid of all the pixel that are not covering water. Our approach use a Generalized Additive Model to classify pixel into wetted or non-wetted areas through the wet_area() function using radiometric information form the pixels. For a high performance of the classification, should be available a simple Visual RGB of the site; nowadays many camera implement RGB and thermal sensor, otherwise a separate RGB images collection should be performed to build a visual RGB orhtomosaic.
The classification requires two preliminary steps in GIS environment 

**STEP 4A: CO-REGISTRATION OF VISUAL RGB AND THERMAL ORTHOMOSAIC**
If an adequate number of GCPs has been placed in field and camera locations adjusted in Metashape for both Visual and Thermal orthomosaic, the two orthomosaics should already be pretty aligned. Nonetheless, it would be beneficial import thermal and RGB orthomosaics in GIS environment and verify the consistency of the alignment especially along the riverbank. In case add georeferencing point on recognisable features on\near the river bank and rectify the position the thermal orthomosaic (if using visual orthomosaic as reference). This step is particularly important if working at high resolutions.  

**STEP 4B: Digitalization of wetted\non-wetted polygons**
The classification model must be trained (and validated) using a shapefile dataframe containing a number of polygon covering wetted and non wetted areas in the dataset. An example is reported in the following figure where yellow polygons cover non-wetted areas and blue polygons wetted area. In addition is convenient (and required by the wet_area function), to digitialize a overall boundary polygon, used by the function to match the extents of thermal and rgb orthomosaic (that are likely to be different due to different camera FOV).
 
![wt](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/ac03b960-e8ba-4c11-a85c-eb1300725c93)


In GIS environment the shapefile should be structured as follow:

![wt_table](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/2e09fb75-d36c-495b-b34c-b5b743f86cba)

where the column named "wt" indicate if a particular polygon is watered ("w") or not ("t").

**NOTE:** The classification ca based on both rgb and thermal information, as shown in....., substantially improve the classification performance.

**STEP 4C: wetted area extraction**

Once the RGB and thermal data are rectified and the polygon shapefile are produced, we can move on running the wet_area() function that comes with several arguments to define:
```
wet_area(rgb_path, out_path, thermal_path=rgb_path, crop_path=rgb_path, wt_path=rgb_path, NAval=0,classID=c("w","t"),ref_crs=4326,lat_long=T)
  
   rgb_path: character. Complete path to the rgb orthomosaic (.tiff).
   out_path: character. Path (no file name) to the chosen location for output writing
   thermal_path: character. Complete path to the thermal orthomosaic (.tiff), if different to rgb path.
   crop_path: character. Complete path to the thermal orthomosaic (.tiff), if different to rgb path.
   wt_path: character. Complete path to the wetted\non-wetted shapefile,if different to rgb path.
   NAval= numeric. NA values of orthomosaic. Defalut=0
   classID= character. vector with names attribute to water polygons and non-water polygons. Default "w" and "t".
   ref_crs= numeric. projection in EPSG code shared between .tiff and .shp files.
   lat_long= boolean. Inclusion of latitude and longitude in the classification predictors. Default=T
```

The function extract for all the pixels within each polygon the R,G,B and thermal (grayscale/raw) values. The pixel values are then divided into a training and validation dataset. The training dataset is used to implement the model

                                                 logit(μ_i )=f(R,G,B)+f(Tk)+f(long,lat)

where the probability of each pixel to be water or non-watered is defined by its R,G,B and thermal characteristic plus its position. The addition of pixel position is an useful predictor in cases where water bodies are spatially well defined in the area of study. This predictor can be removed to reduce computational time if needed. 
The wet_area funcion produces 3 outputs: 
- Wetted area classification in raster format (geotif), with 1= water pixles, 0= non-watered pixels.
- Wetted area classification in .shp format (polygon)
- CSV file with classification performance indicator computed on the validation dataset with number of training pixels (tr_pixel), number of validation pixles (val_pixel), True Positives (Tp), False Negative (Fn), False Positives (Fp), Precision (P), Recall (R), and F1 index

