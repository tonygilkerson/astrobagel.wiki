I decided to go with `Bad Pixel Mapping` because:

  * hot pixels are removed effectively with no noise being injected.
  * I can use the same "master dark" from night to night and from exposure duration to exposure duration just by adjusting the slider and making new maps as needed


# Procedure

**Summary**: take a bunch of `darks`, stack them, then use Nebulosity's `BPM` tool.

**Detail**: how to generate a `Bad Pixel Map` (`BPM`):

* Take 31 `dark` frames at various exposures; 30,60,90,180,240 and 300 seconds.
  * The temperature for the `darks` should match the `lights`.  I stuck my camera in the freezer.
  * The ISO for the darks should also match the lights, ISO `1600`  
* Align and combine the `darks`. Save stack as `stackaverage`. Settings:
  * **align**: None
  * **stacking function**: average
  * **fine-tune star**: off
* In Nebulosity, pull down `Batch -> Make Bad Pixel Map` menu and load the dark stack just created above.
* A slider will now appear and the display will show you your hot pixels. Nebulosity attempts to come up with a reasonable position of the slider for you.
* At this point, you can adjust the slider and you'll see the number of bad pixels identified change.


# Footnotes

My `BPM` library location:

    C:\aegmnt\astrobagel\media_library\LIBRARY\DARK
