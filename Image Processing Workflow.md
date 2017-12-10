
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
8. Remove skyglow hue
9. Stretch the image (Levels, DDP, etc)

Reference: [Processing HowTo Craig Stark](https://www.stark-labs.com/help/nebulositytutorials/files/Processing_HowTo.pdf)


**Filename Example**

I am trying to do what I can to make the process self documenting. For example, I pack a lot into the initial file name, BackyardEOS makes this easy.  Then as I process the image with Nebulosity I tack on the last action taken to the front of the filename.   In this way you can see my entire workflow just by looking at the filename.

Following the process outlined below you will end up with an image file named like this:

`curves_levels_ddp_adjcoloroffset_crop_stackedstd15_align_recon_histm_raw_pproc_M81_LIGHT_152s_1600iso_700DT5i+55f_8inAstroGraph_SkyGlow_20171130.jpg`

Everytime I peformed an action I save a new copy of the image(s) and tac on a descriptive prefix:

* *M81_LIGHT_152s_1600iso_700DT5i+55f_8inAstroGraph_SkyGlow_20171130* - About 17 to 30 subs named like this:
 `<target>_<frametype>_<duration>_<iso>_<cameraname>_<tempetature>_<scope>_<filter>_<timestamp>`
* *pproc*  - Preprocess subs by applying the calibration frames; flats, darks and bias
* *histm* - Normalize subs by matching their histograms
* *recon* - Convert RAW subs to color and pixel squaring
* *align* -  Align subs but do not combine yet
* *stackedstd15* - Combine the stack using a “std dev filter (1.5 - typical)” stacking function
* *crop* - Crop the stacked image
* *adjcoloroffset* - Adjust Color Background (Offset) to remove skyglow hue
* *ddp* - Digital Development Processing
* *levels* - Stretch with the levels tool
* *curves* - Touch up with the curves tool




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
  * **Filename:** `master_flat_stackaverage_<original file name>`


# 2. Pre-process image sets

Pre-process image sets to apply calibration frames.  

* select `Batch->Pre-process image sets`
  * Dark 1: **BPM RAW color**, select `bpm_` file
  * Bias 1: select `master_bias` file
  * Flat 1: **Bias 1, No dark, 2x2 median**, select  `master_flat` file
  * Light 1: **No Bias, Dark 1, Flat 1**,  select light sub files
  * Stack method for biases, darks, and flats?: **Average**
  * **Filename:** `pproc_<original file name>`


# 3. Normalize the images

To get all frames to have roughly the same brightness we need to normalize our `pproc_` set.  I am using the newer feature called `Match histograms`

* select `Batch->Match histograms`
  * select the reference `pproc_` image
  * select the `pproc_` image set
  * **Filename:** `histm_pproc_<original file name>`

# 4. Convert RAW images to Color and/or Pixel Squaring

Convert RAW images into color via Demosaic and square-up your pixels

* select `Batch->Batch Demosaic+Square RAW color`
  * select the reference `hist_pproc_` image
  * select the `histm_pproc_` image set
  * **Filename:** `recon_histm_pproc_<original file name>`


# 5. Grading and Removing Frames

To remove "bad" frames select `File->Preview Files` and select the `recon_histm_pproc_` image set.

# 6. Stack the images (Align and Combine)

This is a two step process to first **align** the images then secondly to **combine** them:

## Step A - Align:

* select `Batch->Align and Combine Images`
  * Output mode: **Save each file**
  * Alignment method: **Translation**
  * Fine-tune star location: **true**
  * Star field fine-tune alignment: **true**
  * select the `recon_histm_pproc_` image set
  * **Filename:** `align_recon_histm_pproc_<original file name>`

## Step B - Combine:

* select `Batch->Align and Combine Images`
  * Output mode: **save stack**
  * Alignment method: **None**
  * Stacking function: **Std. Dev. filter (1.5 - typical)**
  * Fine-tune star location: **true**
  * Star field fine-tune alignment: **true**
  * select the `align_recon_histm_pproc_` image set
  * **Filename:** `stackedstd15_align_recon_histm_pproc_<original file name>`


# 7. Crop off the edges

* make image selection
* select `image->Crop`
* **Filename:**  `crop_stackedstd15_align_recon_histm_pproc_<original file name>`

# 8. Remove skyglow hue

* select `Image->Adjust Color Background (Offset)`
* **Filename:** `adjcoloroffset _crop_stackedstd15_align_recon_histm_pproc_<original file name>`


# 9. Stretch the image (Levels, DDP, etc)

* If you use `Digitial Development Processing` (`DDP`) do it first before using the Levels tool.
* Strech, strech and strech using the levels tool
* Touch up with the curves tool
* **Filename:**  `curves_levles_ddp_adjcoloroffset _crop_stackedstd15_align_recon_histm_pproc_<original file name>` according to what was actually done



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
