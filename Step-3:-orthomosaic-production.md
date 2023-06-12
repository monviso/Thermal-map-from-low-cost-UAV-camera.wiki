Once vignetting corrected images (and eventually grayscale transformed) are produced, its time to leave R and move to Agisoft!
Thermal images (especially low resolution) are tricky to stitch. Here some precautions, step by step, to make the stitching procedure more likely to be successful! It is assumed here a prior basic knowledge of Agisof Metashape; check here for tutorials: https://www.agisoft.com/support/tutorials/

1- Import your raw\grayscale images. Note: Likely your images will appear all white. Just change raster setting: Tools -> Set raster transform -> double click on B1-> Palette -> click on "Update" and then auto (choose the colour palette you like).
Your images will be visible now!

<img src="https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/8e34e5f7-6d92-4f89-8dd2-ab9ecee163ec" width="650" height="400">


2- Metashape will try to estimate during the stitching process pixel size and focal length if unknown form images metadata. Sometimes is better to let Metashape do his job... but in case of stitching fails add the info manually (if known) at: Tools -> Camera calibration. In the same window click on 
"fixed parameters" then tick the f (fixed focal length).

3- Run Align photos command from the workflow menu with high accuracy setting, key point limit=40000, tie point limit= 4000. 
<img src="https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/e2f398aa-6659-486f-809f-39ff81932afa" width="650" height="400">

It is likely that only 1/3 of the images align in first instance. Once completed select only the non-aligned images, right click, and run "align selected images" command. At this point almost all images should be alinged. It's not time to import your GCPs and correct camera locations. Once done, run optimize camera locations (star icon in the reference panel).

4-Check the produced sparse point cloud. Easily, Metashape will produce some groups or sparse tie points that are largely biased (see following image arrows) due to thermal images noise/low detail and consequent uncertainty on tie point location. Exclude them from the sparse point cloud by reshaping the region of interest (gray area). Further proceed with delete the point through the gradual selection (Model-> Gradual selection) that has reprojection error >0.4\0.5. As well work on reconstruction uncertainty an projection accuracy; I dop not here a fixed threshold, but work on the cursor and select a satisfactory amount of points to be deleted. 

<img src="https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/7eeb6454-e39c-479a-934e-c51040208ca8)" width="650" height="400">

5- Proceed building the DEM on the sparse cloud and the orthomosaic on the DEM. Export the orthomosaic using a the "pixel value" option.  
