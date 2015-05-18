# ReactiVISion Settings

Fiducial Only Mode:
* finger size := 0
* gradient gate :~ 35
* tile size := 3


Fiducial + Finger Mode:
* finger size := 24
* finger sensitivity := 200
* gradient gate := 35
* tile size := 10

# Tangible Recognition
So far tangible recognition works well with the default amoeba fiducials (https://github.com/mkalten/reacTIVision/blob/master/symbols/amoeba/default.pdf).

In combination with wooden cubes acting as carrier as well as weights, fiducials with a bounding square of 40x40 mm size could be recognized reliably. We tested 12 "positive" (white fill with black inlays), as well as 6 "negative" fiducials (black fill with white inlays).

Slightly more downscaled versions of the amoeba marker were shown to work unreliably or not at all.

The marker were recognized by an infrared layer of resolution 960x540 pixel evenly distributed over an area of 88.5x50cm (Microsoft Surface). 

![40x40 cm Tangible with Fiducial](https://github.com/Nyran/tangible-tablet-tabletop/blob/master/WikiPictures/Tangible_w_Fiducial.png)


