Images are affected by vignetting , that is a reduction of brightness and or saturation towards the edges of the image itself. This is mainly due to camera lens distortion and incidence angle of the incoming reflected\emitted radiation on the camera sensor. In thermal images this is returned as a reduction of pixel temperature. Thus, the vignetting effect is a source of bias (i.e., pixel values alteration) at the images stitching stage and thus in the estimation of absolute temperature. Following a thermal image strongly affected by vignetting. 

![image](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/8e420a2f-1561-4a17-903b-e6588c9c91cb)

In Abolt et al. (2018), is presented an easy an fast method to correct (partially, see below) for the vignetting effect. Before the flight take a few images of a thermally uniform source (e.g., camera cap or plastic sheet placed in front of the camera). Through the function corr_matrix(), you will obtain your vignetting correction matrix. The assumption is that the brighter pixel in the image (usually near the centre, is not affect by vignetting. The function compute difference in DN or grayscale between that pixel and all the others in order to compensate for the reduction of brightness due to vignetting.  

```
vign_matrix(path="path to folder with camera cap images",dest_pt="path to folder where to save correction matrix")
```