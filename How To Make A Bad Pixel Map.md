I decided to go with `Bad Pixel Mapping` because:

  * hot pixels are removed effectively with no noise being injected.
  * I can use the same "master dark" from night to night and from exposure duration to exposure duration just by adjusting the slider and making new maps as needed
# Makeing a "Bad Pixel Map"

To generate a `Bad Pixel Map` (`BPM`), you need a dark frame or an average of several dark frames. Ideally, this will be a combination of several frames taken at the longest exposure duration you expect to use.


* Take 10 dark frames at `1600 ISO` for `xxx` seconds
* **TODO** - I don't know what my longest exposure is yet so I am going to take a series of darks at different time intervals from 30 seconds to 300 seconds. Once I know the max I should adjust this section accordingly.
* **TODO** - Create several `BPM`s, one for my max exposure and others for smaller exposure times. For example if it shows 1,000 bad pixels a 5-minute exposure the adjust the slider unitil it shows 500 bad pixels and name that 2.5-minute flat, etc..

In Nebulosity, pull down `Batch -> Make Bad Pixel Map` menu and load the dark frame when prompted. A slider will now appear and the display will show you your hot pixels. Nebulosity attempts to come up with a reasonable position of the slider for you. Here, we have the default setting and display for creating the `Bad Pixel Map` using a sample dark frame. At this point, you can adjust the slider and you'll see the number of bad pixels identified change.
