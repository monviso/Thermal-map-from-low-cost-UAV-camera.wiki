PRELIMIARY STEP: the following step require the installation of "exiftool.exe" (https://exiftool.org/); best is to palce it into "C:/User/username/Documents/exiftool.exe".

Images are affected by vignetting , that is a reduction of brightness and or saturation towards the edges of the image itself. This is mainly due to camera lens distortion and incidence angle of the incoming reflected\emitted radiation on the camera sensor. In thermal images this is returned as a reduction of pixel temperature. Thus, the vignetting effect is a source of bias (i.e., pixel values alteration) at the images stitching stage and thus in the estimation of absolute temperature. Following a thermal image strongly affected by vignetting. 

![image](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/8e420a2f-1561-4a17-903b-e6588c9c91cb)

In Abolt et al. (2018), is presented an easy an fast method to correct (partially, see below) for the vignetting effect. Before the flight take a few images of a thermally uniform source (e.g., camera cap or plastic sheet placed in front of the camera). Through the function vign_matrix(), you will obtain your vignetting correction matrix. The assumption is that the brighter pixel in the image (usually near the centre, is not affect by vignetting). The function compute difference in DN or grayscale between that pixel and all the others in order to compensate for the reduction of brightness due to vignetting.  Averaging multiple images of the camera cap allows to reduce images noise.

```
vign_matrix(path="path to folder with camera cap images",dest_pt="path to folder where to save correction matrix")
```

Here following an example of vignetting correction matrix produced by the function. Note that the cap images must be in a 1 layer format (i.e., grayscale or raw). If not, they must be grayscale transformed by using the UAVtoraw() function (see below).



![corr_matrix](https://github.com/monviso/Thermal-map-from-low-cost-UAV-camera/assets/58711375/91d23639-2807-4fcb-bccb-53875487cb34)

**NOTE: Vignetting effect has been shown to change with environmental condition and flight setting (i.e., altitude). We are working to provide a more flexible and reliable vignetting correction method. 

The correction matrix is added to each frame through the function UAVtoraw. The function UAVtoraw(), other than applying the vignetting correction to each frame, transform RGB images to grayscale if needed (depending on UAV thermal images format) and extract-rewrite form the original images metadata  information that are crucial at the image stitching step (basically camera yaw, pitch and roll, images centroid coordinates and reference system). 
```
UAVtoraw(pt, rgb=T, gamma=F, pt.vign.corr, pt.dest, pt.exif)
  pt: character. Path to original UAV images folder
  rgb: boolean. Are original images rgb and thus requiring grayscale transformation? T(default) or F(already single layer images, solely vignetting 
  correction)
  gamma: Boolean. Are RGB images gamma compressed? T or F(default)
  pt.ving.corr: character. Path to vignetting correction matrix produced with the vign_matrix function.
  pt.dest:  character. Path to transformed and vignetting corrected images folder.
  pt.exif: character. Path to exiftool, usually "C:/User/username/Documents/exiftool"
```

**NOTE: not all camera and UAV platform provide same metadata, or metadata structure is the same for all camera. Contact me for any specific implementation**

