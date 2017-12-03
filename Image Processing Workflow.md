
This document is based on the Nebulosity v4.1

# Processing Overview

I have taken my images and have gotten some sleep, it is now time to process the
images.

**The basic steps are as follows:**

1. Prepare calibration frames
2. Pre-process image sets
3. Normalize the images
4. Convert RAW images to Color and/or Pixel Squaring
5. Grading and Removing Frames
6. Stack the images (Align and Combine)
7.  Crop off the edges
99. Remove skyglow hue
99. Stretch the image (Levels, DDP, etc)

Reference: [Processing HowTo Craig Stark](https://www.stark-labs.com/help/nebulositytutorials/files/Processing_HowTo.pdf)

# 1. Prepare calibration frames

Prepare ~~darks~~`BPM` and `bias` frames to remove hot pixels, vignetting, etc.

You should already have master calibration frames for 'BPM' and 'Bias'. The master calibration frames can be found here: `C:\aegmnt\astrobagel\media_library\Master_Calibration_Frames`:

* see [How To Make A Bad Pixel Map](How-To-Make-A-Bad-Pixel-Map)
* see [How To Take Bias Frames](How-To-Take-Bias-Frames)

The `flats` must be taken each session:

* see [How To Take Flats](How-To-Take-Flats) - must be taken each session.

Now that you have a good set of `flats` we need to stack them to create a `maser-flat` image.

* select `Batch->Align and Combine Images`
  * Output mode: **Save stack**
  * Alignment method: **None (fixed)**
  * Stacking function: **Average / default**
  * Fine-tune star location: **false**
* Name the resulting stack `master_flat_stackaverage_<original file name>`


# 2. Pre-process image sets

Pre-process image sets to apply calibration frames.  

* select `Batch->Pre-process image sets`
  * Dark 1: **BPM RAW color**, select `bpm_` file
  * Bias 1: select `master_bias` file
  * Flat 1: **No bias, No dark, 3x3 median**, select  `master_flat` file
  * Light 1: **Bias 1, Dark 1, Flat 1**,  select light sub files
  * Stack method for biases, darks, and flats?: **Average**
* when done you will have a set of files called `pproc_<original file name>`


# 3. Normalize the images

To get all frames to have roughly the same brightness we need to normalize our `pproc_` set.  I am using the newer feature called `Match histograms`

* select `Batch->Match histograms`
  * select the reference `pproc_` image
  * then select all the `pproc_` image set
 * when done you will have a set of files called `histm_pproc_<original file name>`

# 4. Convert RAW images to Color and/or Pixel Squaring

Convert RAW images into color via Demosaic and square-up your pixels

* select `Batch->Batch Demosaic+Square RAW color`
  * select the reference `pproc_` image
  * then select all the `histm_pproc_` image set
 * when done you will have a set of files called `recon_histm_pproc_<original file name>`


# 5. Grading and Removing Frames

To remove "bad" frames select `File->Preview Files` and select the `recon_histm_pproc_` image set.

# 6. Stack the images (Align and Combine)

This is a two step process to first **align** the images then secondly to **combine** them:

## Step A - Align:

* select `Batch->Align and Combine Images`
  * Output mode: **Save each file**
  * Alignment method: **Translation**
  * Fine-tune star location: **true**
  * then select all the `recon_histm_pproc_` image set
* Name the resulting stack `align_recon_histm_pproc_<original file name>`

## Step B - Combine:

* select `Batch->Align and Combine Images`
  * Output mode: **save stack**
  * Alignment method: **None**
  * Stacking function: **Std. Dev. filter (1.5 - typical)**
  * Fine-tune star location: **true**
  * then select all the `align_recon_histm_pproc_` image set
* Name the resulting stack `stackedstd15_align_recon_histm_pproc__<original file name>`


# 7. Crop off the edges

* make image selection
* select `image->Crop`

# 8. Remove skyglow hue

* select `Image->Adjust Color Background (Offset)`

# x. Stretch the image (Levels, DDP, etc)

* If you use `Digitial Development Processing` (`DDP`) do it first before using the Levels tool.


# Appendix A

My workflow is mostly based on [this Astronomyshed youtube video](https://www.youtube.com/watch?v=OMhLYg-xPuc).   [Here](http://firstlight.azurewebsites.net/?p=651) is a summary in writing of that video. I cut/past the summary below for my convenience:


* Dark frames first. Choose Batch – align and combine. Save stack. Align: None. Stacking function: Average. fine-tune star: Off. Use odd numbers of calibration frames. Save as Master dark.

* Now Bias frames: Batch – Align and combine. Save stack. Align: None. Stacking function: Average. fine-tune star: Off
Use add numbers of calibration frames. Save as Master Bias.

* Now the flat frames: Batch – Pre-process image sets. Bias 1: Select Master Bias, for Light 1 (yes, light, not flat): Select all *FLATS* (not light) and make the following settings: @light1: Bias1, no dark, no flat. Choose Stack method: average. This gives a stack of pproc_* flat frames.

* Continuing with the preprocessed flat frames: Batch – Align and combine. Save stack. Align: None. Stacking function: Average. fine-tune star: Off. Select all the flat pproc_* flat frames. Save as Master Flat.

* Go through your light frames, remove any bad frames. This can be done via File- preview files, but any previewing will do.

* Finally time for the first light frames: Batch – Pre-process image sets. Dark1: Master Dark. Flat1: Master Flat. Light1: Select all light frames. Apply settings @light1: No bias, Dark1, Flat1. Set stacking to Average, and choose pproc_* as prefix.

* Now do a Normalize intensities on the pproc_* light frames from last step.

* Batch – Batch Demosaic + Spare RAW color. Select all norm_pproc_* files.

* Batch – Align and Combine images. Save each file. Align: Translation (or T+R, if meridian flipped). Fine tune star location selected. Select all recon_norm_pproc_* files. Select suitable star, one that’s not blown out too much.

* Batch – Align and Combine – save stack. alignment none. stack srd. dev. 1.5 fine tune on. Select all align_recon_norm_pproc_* files. Save as ‘Processed’.
