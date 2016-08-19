#PokeAlarm

PokeAlarm is a third party extension of [PokemonGo-Map](https://github.com/PokemonGoMap/PokemonGo-Map) that allows you to received external notifications via the service of your choice.

We currently support the following services:
* [Pushbullet](https://github.com/kvangent/PokeAlarm/wiki/Pushbullet)
* [Slack](https://github.com/kvangent/PokeAlarm/wiki/Slack)
* [Telegram](https://github.com/kvangent/PokeAlarm/wiki/Telegram) 
* [Twilio (SMS)](https://github.com/kvangent/PokeAlarm/wiki/Twilio-(SMS))
* [Twitter](https://github.com/kvangent/PokeAlarm/wiki/Twitter)

**Note:** Pushbullet support will likely be discontinued after August 1st because of the change of services to premium. 

If you are experiencing issues with the alarm or would like to see new features, please open a ticket [here on github](https://github.com/kvangent/PokeAlarm/issues/new).

If you are experiencing trouble with setup or other user difficulties, please visit the reddit thread [here](https://www.reddit.com/r/pokemongodev/comments/4wl5my/pokealarm_v21_external_alerts_from_your_favorite).

##Execution

`python runserver.py`

##Command Line Arguments

'-H', '--host' - Set web server listening host, default is 127.0.0.1  

'-P', '--port' - Set web server listening port, default is 4000  

'-l', '--location' - Location, can be an address or coordinates. If no locations are set, distances will always calculate as 0.  

'-L', '--locale' - Locale for Pokemon names: default is en, check locale folder for more options 

'-d', '--debug', - Debug Mode, allows extra output to console  

'-gf', '--geofence', -Specify a file of coordinates, limiting alerts to within this area

## Common Problems

#### Unable to decode JSON object

Make sure you aren't using notepad to edit the files (Notepad++ on Windows or TextWrangler on Mac are good alternatives). Also, check to make sure your json formatting is correct. You can check your format [here] (http://www.jsoneditoronline.org/).

#### Problems with receiving in UTC time or Notifications not sending because 'time_left has passed'.

This error should now be corrected. Please make sure you have updated to the latest version of PokemonGo-Map. If you are still experiencing issues, please open a ticket. 

#### Windows: socket.error: [Errno 10053] An established connection was aborted by the software in your host machine OR Linux: socket.error: [Errno 32] Broken pipe

This error should now be corrected. Please make sure you have updated to the latest version of PokemonGo-Map. If you are still experiencing issues, please open a ticket.


