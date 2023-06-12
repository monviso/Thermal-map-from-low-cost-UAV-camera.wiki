Each non-radiometric thermal senor need ad-hoc calibration equation to convert thermal images Digital Number (DN) into actual values of temperature. Each platform can have its own peculiarity in the thermal image output format: they can be .jpg images in RGB colour palette (as for the DJI M2ED), grayscale values or .tif images with arbitrary DN (depending on camera manufacturer). Contact me for any data format you would have implemented!

The denomination of "0" to this step is due to the fact that, **following our procedure**, it must be performed just once, in easy lab condition, without the necessity of in-filed calibration operations. Meaning that the calibration equation is valid for that camera regardless of the conditions at which we will collect images. Step 5 will be responsible to "bring back" to lab conditions any images collected in field.

Being water our target land cover, calibration equation were built using a water bath. 

PICTURE

To cover the range of temperatures expected at our field sites, the initial and final temperatures used for calibration were of the water was set at 15°C and raised in 0.2 °C increments up to 45°C respectively. Temperature was increased in increments of 0.2 °C (i.e., 155 increments over the range. Water temperature was maintained constant for a 5-minute period at each of the 155 increment. For each increment 2 images were taken and averaged to obtain single raster for each increment. In the following image is visible the sequence of images of the water bath from 15 °C to 45°C for each 0.2°C increment. A said DJI M2ED return RGB images; we transformed them into grayscale in order to have a single predictor in the radiometric calibration equation (see the "step 2" wiki page  and code "RGBtoraw.R" for the script if you need it).

![sequence](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/33cef181-10dc-4c56-b309-eca0fcb26cc7)

Each raster was cropped to a 350 x 264 sub-raster to exclude the temperature loggers from the scene (following image -A) . Pixel values of each cropped raster were were then averaged to obtain a single intensity value for each temperature increment.; this was done, separately for each of the two thermal ranges. The intensity values are then regressed against the absolute temperature of the water bath using a linear regression (following image -B) 

![Fig2](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/042a8cc1-59e6-40bc-a406-30a452995370)


The "rad_cal.csv" file include all the data used to produce the calibration equation for DJI M2ED. Must be underlined the importance of a crosscalibration between water bath temperatures and logger temperatures. The radiometric calibration equation is easily produced through a linear regression here (see the "RC_map.r").
```
model<-read.csv("~/rad_cal.csv")

head(model) 
   bath       gray img
1 15.4 0.09549314   2
2 16.1 0.11623158   4
3 16.3 0.12882720   6
4 16.5 0.12406395   7
5 16.7 0.12597300  10
6 17.1 0.13133729  12

#radiometric calibration
RC<-lm(bath~gray,data = model)
```

consider to explore more flexible modelling frameworks (e.g., GAM in "mgcv" package) if a simple lm is not satisfactory in your case.