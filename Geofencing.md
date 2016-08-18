## What is Geofencing ##

In this context, geofencing will allow you to tell PokeAlarm an geographical area in which you want to be notified of pokemon.  The area will be a series of latitude and coordinates to define a bounded area.  You can provide as many coordinates as you'd like that define your area of interest.

Create a text file with with a series of at least 3 *latitude,longitude* sets (at least a triangle).  Execute `runwebhook.py` with the `-gf` or `--geofencing` flag, along with the path of your file.

### Example:  Central Park, New York, New York ###

This file defines the northwest, southwest, southeast and northeast corners of central park.

file central-park-geofence.txt
```
40.796933,-73.948529
40.796933,-73.948529
40.767997,-73.982736
40.764023,-73.972865
```

To run PokeAlarm with geofencing enabled:
`python ./runwebhook.py -gf ./central-park-geofence.txt`
or
`python ./runwebhook.py --geofence ./central-park-geofence.txt`

**Note:** PokeAlarm will first check pokemon alert distance, *then* will check to see if the pokemon is located within your geofence.  See [Pokemon configuration](https://github.com/kvangent/PokeAlarm/wiki/Pokemon-Configuration) for distance details.