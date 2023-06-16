Grayscale\raw values collected in filed must be reported to a "laboratory condition" to correctly calibrate them into absolute temperaures. In fact the thermal radiation intensity received by the sensor (then translated into raw or grayscale\RGB values) is different (usually lower) than the  values expected in lab condition for the same temperature. This is due to a combination of environmental condition (e.g., emissivity, sun reflection, humidity, air temperature), flight operations (e.g., flight altitude) and sensor bias (e.g., thermal shift). While with radiometric sensor can explicitly compensate for those factor (al least for flight and environmental conditions), with non-radiometric sensor we propose an implicit overall correction method based on field measured data during the flight. 

The correction itself it's simply the offset between the recorded value in filed and the one expected for the same temperature in lab condition (where calibration equations were developed); it can be formalized as: 

                                                            CV=V_lab-V_f

where CV is the Correction value, V_lab is the value (grayscale\raw) in lab for a certain temperature and V_f is the value in filed. We can compute the CV based on the field observation (i.e., water temperature loggers) collected in filed during flight. Arguably, the CV is not homogeneous due to the likely spatial variability of environmental condition  and sensor induced bias within the study area. 
Thus, part of the filed measurement are used to implement a spatial GAM (soap film smoothing) to predict the distribution of the CV values in the area of interest (watered area). The remaining observation will be used to validate the calibrated and corrected data.
In our example the logger were separated in training and validation in the following way:

<img src="https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/e8bac911-bd47-42a1-b30a-f346521a10f7" width="400" height="700">


Practically the production of a corrected version 