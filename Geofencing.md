## Geofencing



### Introduction
Geofencing will restrict PokeAlarm alerts to a defined geographical area.  The area is defined by a list of at least 2 sets of latitude and longitude coordinates.  You may provide as many coordinates as you'd like to define your area of interest, provided that these sets are in the order that defines your polygon.

**Note:** PokeAlarm will first check pokemon alert distance, *then* will check to see if the pokemon is located within your geofence.  See [Pokemon configuration](https://github.com/kvangent/PokeAlarm/wiki/Pokemon-Configuration) on how to limit alerts based on distance.

### Instructions

Create a text file with with a series of at least 2 *latitude,longitude* sets and place this in the same folder as `runwebhook.py`.

**To define a rectangular geofence:**  Use 2 lat/lon sets, with the first set defining the top left of the rectangle, and the second defining the bottom right of the rectangle.

**To define a polygonal geofence:** Provide as many lat/lon sets as it takes to define your polygon.  Make sure that you provide the points **in order** to describe the polygon.

Execute `runwebhook.py` with the `-gf` or `--geofencing` flag, along with the path of your file.

### Example:  Central Park, New York, New York

This text file defines the northwest, southwest, southeast and northeast corners of central park.

file central-park-geofence.txt
```
40.801206,-73.958520
40.767827,-73.982835
40.763798,-73.972808
40.797343,-73.948385
```

![](geofence_central_park_640x640.png)

In the image above, each numbered marker 1-4 represents the lat,lon coordinates found in central-park-geofence.txt, respectively.

To run PokeAlarm with geofencing enabled, execute:

`python runwebhook -gf central-park-geofence.txt`

or

`python runwebhook --geofence central-park-geofence.txt`

If successful, you should receive a confirmation in your log:

```
2016-08-20 10:32:09,571 [          geofence] [   INFO] Creating geofence...
2016-08-20 10:32:09,710 [          geofence] [   INFO] Geofence established!
```