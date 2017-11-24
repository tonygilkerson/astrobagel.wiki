
This document is based on the Nebulosity v4.1

# Processing Overview

I have taken my images and have gotten some sleep, it is now time to process the
images.

**The basic steps are as follows:**

1. How to deal with hot pixels - Decide on how you’ll deal with hot pixels (Bad Pixel Mapping  vs. Dark subtraction).
2. Prepare and apply calibration frames - Prepare and apply any sets of darks, flats or bias frames to remove hot pixels, vignetting, etc.
3. Convert RAW images - Convert RAW images into color via Demosaic and square-up your pixels
4. Normalize the images
5. Grading and Removing Frames
6. Stack the images (Align and Combine)
7. Crop the image to clean it up
8. Remove skyglow hue
9. Stretch the image (Levels, DDP, etc)


# 1. How to deal with hot pixels

Decide on how you’ll deal with hot pixels.

I decided to go with `Bad Pixel Mapping` because:

  * hot pixels are removed effectively with no noise being injected.
  * I can use the same "master dark" from night to night and from exposure duration to exposure duration just by adjusting the slider and making new maps as needed

[See How To Make A Bad Pixel Map](How-To-Make-A-Bad-Pixel-Map)

# 2. Prepare and apply calibration frames

Prepare and apply ~~darks~~, flats and bias frames to remove hot pixels, vignetting, etc.

* see [How To Take Flats](How-To-Take-Flats)
* see [How To Take Bias Frames](How-To-Take-Bias-Frames)

# 3. Convert RAW images

Convert RAW images into color via Demosaic and square-up your pixels


# 4. Normalize the images


# 5. Grading and Removing Frames


# 6. Stack the images (Align and Combine)


# 7. Crop the image to clean it up


# 8. Remove skyglow hue


# 9. Stretch the image (Levels, DDP, etc)



# Appendix A

My workflow is mostly based on [this Astronomyshed youtube video](https://www.youtube.com/watch?v=OMhLYg-xPuc).  [Here](http://firstlight.azurewebsites.net/?p=651) is a summary in writing of that video. I cut/past the summary below for my convenience:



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
