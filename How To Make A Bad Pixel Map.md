I decided to go with `Bad Pixel Mapping` because:

  * hot pixels are removed effectively with no noise being injected.
  * I can use the same "master dark" from night to night and from exposure duration to exposure duration just by adjusting the slider and making new maps as needed


# Making a "Bad Pixel Map"

To generate a `Bad Pixel Map` (`BPM`), you need a dark frame or an average of several dark frames. Ideally, this will be a combination of several frames taken at the longest exposure duration you expect to use.


* Take `31` dark frames at various exposures `30,60,90,180 and 300 seconds`
* In Nebulosity, pull down `Batch -> Make Bad Pixel Map` menu and load the dark frame when prompted.
* A slider will now appear and the display will show you your hot pixels. Nebulosity attempts to come up with a reasonable position of the slider for you.
* At this point, you can adjust the slider and you'll see the number of bad pixels identified change.
