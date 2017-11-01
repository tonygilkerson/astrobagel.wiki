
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
