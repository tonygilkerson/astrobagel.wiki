The purpose of this page is to record somee guiding results over time so I can see what works and what doesn't.



# Guiding Session 2017-11-30

This was a good session. It is one of my initial sessions were I am reading up on PHD2.  The only issue is that I had no big issues to correct so not much to learn.

_Process:_

* Did a normal setup and balance in the **Kelsey Observatory** with
  * Orion 8" Newtonian Astrograph
  * EOS Rebel 700D-T5i
  * Orion StarShoot AutoGuider (50mm guide scope)
  * Telrad Finder
* Slew to location required for the drift align procedure starting from home position (no alignment yet)
* Force guiding calibration before starting the drift align process
* Complete the drift align process

_Takeaways:_

I don't have any big takeaways at this time. I am new to this and my tracking results were good (as best as I know) and so I am not sure I need to change anything.  I think what I should do is try to make this repeatable.  I saved the PHD2 log file for future comparison.

The one thing I want to try is to guide the Dec in only one direction. I tried and it did not work.  I had to set things back to `Auto` but I think I just did something wrong. 

_References:_
* [The PHD2 Guide Log](docs/phd/PHD2_GuideLog_2017-11-30_192821.txt) for this session
* [This blog post](http://astrobagel.bagelwarehouse.com/2017/11/a-good-start-to-phd2-guiding.html) contains some screen captures of the **PHD2 Log Viewer**
* The section heading text for quick reference:

        Guiding Begins at 2017-11-30 21:07:12
        Dither = RA only, Dither scale = 1.000, Image noise reduction = 2x2 mean, Guide-frame time lapse = 0, Server enabled
        Pixel scale = 6.62 arc-sec/px, Binning = 1, Focal length = 162 mm
        Search region = 30 px, Star mass tolerance = 50.0%
        Equipment Profile = Orion Sirius EQ-G StarShoot EQMOD
        Camera = StarShoot Autoguider, gain = 95, full size = 1280 x 1024, no dark, no defect map, pixel size = 5.2 um
        Exposure = 2000 ms
        Mount = EQMOD HEQ5/6,  connected, guiding enabled, xAngle = -153.2, xRate = 0.346, yAngle = -63.2, yRate = 0.759, parity = +/+,
        X guide algorithm = Hysteresis, Hysteresis = 0.100, Aggression = 0.700, Minimum move = 0.120
        Y guide algorithm = Resist Switch, Minimum move = 0.100 Aggression = 100% FastSwitch = enabled
        Backlash comp = enabled, pulse = 100 ms
        Calibration step = phdlab_placeholder, Max RA duration = 2500, Max DEC duration = 2500, DEC guide mode = Auto
        RA Guide Speed = 4.5 a-s/s, Dec Guide Speed = 4.5 a-s/s, Cal Dec = 5.0, Last Cal Issue = None, Timestamp = 11/30/2017 7:38:20 PM
        Dec = 61.6 deg, Hour angle = 1.79 hr, Pier side = East, Rotator pos = N/A
        Lock position = 928.155, 387.827, Star position = 928.155, 387.827, HFD = 3.69 px


# Resources
* https://openphdguiding.org/
* [PHD2 Log Viewer]( http://adgsoftware.com/phd2utils/)
