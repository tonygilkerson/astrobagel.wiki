
This document is based on the Nebulosity v4.1

# Initial Processing

I have taken my images and have gotten some sleep, it is now time to process the
images.

**The basic steps are as follows:**

* Decide on how you’ll deal with hot pixels (`Bad Pixel Mapping`  vs. `Dark subtraction`). I decided to go with `Bad Pixel Mapping` because:
  * hot pixels are removed effectively with no noise being injected.
  * I can use the same "master dark" from night to night and from exposure duration to exposure duration just by adjusting the slider and making new maps as needed
* Prepare and apply any sets of darks, flats or bias frames to remove hot pixels, vignetting, etc.
* Convert RAW images into color via Demosaic and square-up your pixels
* Normalize the images
* Grading and Removing Frames
* Stack the images (Align and Combine)
* Crop the image to clean it up
* (color only) Remove skyglow hue
* Stretch the image (Levels, DDP, etc)


## Make a "Bad Pixel Map"

To generate a `Bad Pixel Map` (`BPM`), you need a dark frame or an average of several dark frames. Ideally, this will be a combination of several frames taken at the longest exposure duration you expect to use.


* Take 10 dark frames at `1600 ISO` for `xxx` seconds
* **TODO** - I don't know what my longest exposure is yet so I am going to take a series of darks at different time intervals from 30 seconds to 300 seconds. Once I know the max I should adjust this section accordingly.
* **TODO** - Create several `BPM` one for my max exposure and others for smaller exposure times (see description below)

In Nebulosity, pull down `Batch -> Make Bad Pixel Map` menu and load the dark frame when prompted. A slider will now appear and the display will show you your hot pixels. Nebulosity attempts to come up with a reasonable position of the slider for you. Here, we have the default setting and display for creating the `Bad Pixel Map` using a sample dark frame.

At this point, you can adjust the slider and you'll see the number of bad pixels identified change. Currently flagged bad pixels are the black dots that are on the mostly gray background.  The white dots shown here are hot pixels that haven’t been marked as bad in this example.  Move the threshold slider to the left and more pixels get marked as bad and more black dots thus appear. Move it to the right and fewer black dots appear (more white dots should appear). What you are doing is moving a threshold - saying that anything above this intensity is a bad pixel (shows up as black) and anything below it is a good pixel.

When you like your map, click on `Done` and you will be prompted for a name to give this `Bad Pixel Map`. Give it a meaningful name, as you may well want to create several maps. If you used a 5-minute dark frame, you could use that dark frame to make several maps - one for ~5-minute exposures, one for ~1-minute exposures, and one for ~20-second exposures for example by using different values of the threshold (letting fewer hot pixels show for the shorter exposure maps). There is no "exact right value" here. You're simply telling Nebulosity which pixels not to trust.
