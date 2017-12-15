I intend to refine this process over time but let's start here.

# Method 1 - from MVAS

Summary: Secret sauce is ISO 800-1600 and 120 seconds (or less)

John Graham - Everybody has their own recipe. My approach is to:

* never drop below unity gain on deepsky objects, which for Canon's runs about ISO 800-1600. I use the olde rule of thumb of setting the peak of the histogram at around 20-25%, but since I almost always bin my images 2x2 I can go a lot lower, as low as 10-15%, but I like to see it up closer to 20%.
* After fiddling with all this, I have found that ISO 800 and 120 second exposures works pretty well unless the object gets close to saturation;
* DSLRs are linear for about 90% of their dynamic, so I like to keep the peak RGB values in my target below about 230 on a scale of 0-256 in my source images.
* Soooo, my secret sauce is ISO 800-1600 and 120 seconds (or less). For really bright objects like the moon I may drop the gain down to ISO 400, but that's rare.
* I am limited to imaging on the east side of the meridian, so I'll start a sequence when the target reaches an altitude of about 30 degrees, and continue until it reaches the meridian, catching a nap while it does. Developing your own secret sauce will come with experience.
* I mean about 25% from the left edge (black). (Histograms are usually normalized to 100% on the vertical scale.) The idea is that the peak of the histogram represents the background sky as this is the largest part of your image, the stars and object usually occupy a relatively small part of the total area and are tough to see in the histogram. (In BYEOS you can use the local histogram tool to look at the histogram of small regions.)
* Once the peak is fully separated from the left edge it means that you are capturing everything down to your skyglow limit, and imaging longer or with higher gain does nothing but make the background brighter and consume dynamic range.
* Soooo, the overall guideline is to set your gain and exposure time to get clear separation between the peak of the histogram and the black point so that you are capturing as faint as you can, and then capture as many subs as you can to reduce random noise.
* For me, that is generally ISO 800, 120 seconds, take subs until my target reaches the meridian, repeat.
* These are just guidelines and not hard & fast rules. Lots o'options, but at then end of this process is an image that _you_ are happy with


# Method 2 - something I got from a book

In a perfect world we want to shoot a target as close to zenith as possible. And let's assume the target is close enough to the celestial equator that it stays up for a good long time.  Now I don't really want to stay up all night so let's time box this to two hours before and two hours after it reaches the meridian for a total of four hours.

My goal is 31 frames to average out noise, bad pixels, aircraft trails etc.

    exposure = (4hr shooting time * 60) / 31 frames
             = 7.7 minutes/frame

    It takes time to download and dither each frame so let make it

    exposure = 6.5 minutes/frame

Next, assuming my mount has no problem guiding for this long we need to find out what the skyfog will do on 6.5 min exposure.  Where I live I am almost sure I can't track for that long without the entire background going to a very light greay.  If the black of space turns to a medium or light gray in our image then lower the ISO untill the background is dark gray.  
