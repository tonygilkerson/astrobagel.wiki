
**Summary**: Take an image and determine the field of view. From that we can calculate the exact focal length and focal ratio.

# Procedure

* Take an image and then upload to http://nova.astrometry.net/upload
* After some time, ~10 min you will get results that can be used in the formulas below.


    FOV Method
    Focal Length = 57.3 / (Field of View in degrees / sensor size in mm)

    or

    Pixel Scale Method
    Focal Length = 206.265 * (pixel size in microns / pixel scale in arcsec/pixel)



# Examples


## 8in Astrograph Scope + `700D-T5i`

**Given**:
* Results from `astrometry.net`
  * size: 1.39 x 0.93 deg (83.7 x 55.8 arcmin)
  * pixel scale:	0.964 arcsec/pixel
* `700D-T5i` info
  * chip size (mm):	22.29 x 14.84
  * pixel size (micron): 4.3 X 4.3
* Orion 80 mm ED Scope Manufacture info:
  * fl = 800 mm
  * aperture = 203 mm
  * f/3.9


    FOV Method
    FL = 57.3 / (Field of View in degrees / sensor size in mm)
    FL = 57.3 / (1.39/ 22.29)
    FL = 594 mm


    Pixel Scale Method
    FL = 206.265 * (pixel size in microns / pixel scale in arcsec/pixel)
    FL = 206.265 * 4.3 / 1.48
    FL = 599.28


Looks like the **pixel scale method** is more accurate when compared to the manufacture info for the scope.


## Orion 80 mm ED Scope + `700D-T5i`

**Given**:
* Results from `astrometry.net`
  * size: 2.14 x 1.43 deg
  * pixel scale:	1.48 arcsec/pixel
* `700D-T5i` info
  * chip size (mm):	22.29 x 14.84
  * pixel size (micron): 4.3 X 4.3
* Orion 80 mm ED Scope Manufacture info:
  * fl = 600 mm
  * aperture=80 mm
  * f/7.5


    FOV Method
    FL = 57.3 / (Field of View in degrees / sensor size in mm)
    FL = 57.3 / (2.14 / 22.29)
    FL = 594 mm


    Pixel Scale Method
    FL = 206.265 * (pixel size in microns / pixel scale in arcsec/pixel)
    FL = 206.265 * 4.3 / 1.48
    FL = 599.28 mm


Looks like the **pixel scale method** is more accurate when compared to the manufacture info for the scope.


## 50 mm Finder Scope modified with 2x barlow  + `700D-T5i`

**Given**:
* Results from `astrometry.net`
  * size: 72.4 x 57.9 arcmin (1.21 x 0.965 degrees)
  * pixel scale:	3.4 arcsec/pixel
* Orion StarShoot AutoGuider info
  * chip size (mm):	6.78 x 5.33
  * pixel size (micron): 5.2 x 5.2
* 50 mm Finder Scope modified Manufacture info:
  * aperture=50mm


    FOV Method
    FL = 57.3 / (Field of View in degrees / sensor size in mm)
    FL = 57.3 / (1.21 / 6.78)
    FL = 321 mm

    Pixel Scale Method
    FL = 206.265 * (pixel size in microns / pixel scale in arcsec/pixel)
    FL = 206.265 * 5.2 / 3.4
    FL = 315 mm


References:
* http://www.astropix.com/wp/2016/03/30/what-is-your-scopes-real-focal-length-and-focal-ratio/
* http://nova.astrometry.net
