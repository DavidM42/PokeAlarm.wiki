## Custom Alert Messages

You can now customize your alarms to give any message you prefer, based on what you would like to see. For example, a Pushbullet notification text might be `<pkmn> is <dist> away!`. This would send the alert
>"Bulbasaur is XXm away!"

when a Bulbasaur is detected.

The templates for the individual services are located in the alarms folder and use the file structure &lt;service_name&gt;_alarm.py.  

For what fields (title, message, etc) you have the option to change, please see the file for the specific service.  A list of text substitutions available are below:

| text           | Description                            |
| -------------- |----------------------------------------|
| `<id>`         | ID of the alerted pokemon              |
| `<pkmn>`       | Name of the alerted pokemon            |
| `<addr>`       | Nearest street address of the pokemon  |
| `<postal>`     | Postal code of of the pokemon location |
| `<loc>`        | Latitude, Longitude of the pokemon     |
| `<gmaps>`      | Gmaps link to a pin of the pokemon     |
| `<dist>`       | *Distance from set location in meters  |
| `<time_left>`  | Time remaining for the pokemon         |
| `<12h_time>`   | Dissapear time in 12hour format        |
| `<24h_time>`   | Dissapear time in 24hour format        |
| `<dir>`        | Cardinal direction from set location   |
* If no location has been set, dist will always return 0m



### Example: Custom alert messages for Slack

Below is notification template for Slack.  In this example of `alarm.json`, we want one active alarm, Slack.  Let's say that a dratini spawns nearby.  You'd like PokeAlarm to post to your Slack #general channel with the format below:

>Dratini (#147) at 830 5th Avenue 10065 (328m SW) until 17:40:37 (13m 57s remaining)!

In other words, there is a dratini, pokemon number 147, at the given address, 328 meters southwest of your stated location when you launched `runwebhook.py` _(assuming you ran with the `-l` argument and provided an address or coordinates)_.  It will be there until 17:40:37 (5:40pm), and you have 13 minutes and 57 seconds to catch it.

To use this format, edit the beginning of your **alarms.json** like so, near the top where `"alarms"` is:

```json
    "alarms":[
        {
            "active": "True",
            "type":"slack",
            "api_key":"YOUR_SLACK_API_KEY_GOES_HERE",
            "channel":"#general",
            "title":"<pkmn> (#<id>) at <addr> <postal>",
            "url":"<gmaps>",
            "body":"(<dist> <dir>) until <24h_time> (<time_left> remaining)!"
			"map": { 
				"enabled":"true",
				"width":"250",
				"height":"125",
				"maptype":"roadmap",
				"zoom": "15"
			}
        }
    ],
```

From above, we've taken advantage of the `<pkmn>`, `<id>`, `<addr>`, `<postal>`, `<gmaps>`, `<dist>`, `<dir>`, `<24h_time>`, and `<time_left>` variables to customize our notification message of the nearby dratini.

* Add your own [Slack API Key](https://get.slack.help/hc/en-us/articles/215770388-Creating-and-regenerating-API-tokens) after `"api_key"`.
* Change "general" in `"Channel":"#general"` to whatever channel you'd like PokeAlarm to post to.
* Edit the` "title"` key to whatever you'd like, using the above text substitutions to customize your messages.
* The `"url"` key will hyperlink your title to google maps directions.
* The `"body"` key contains additional text in slack that will not be hyperlinked.
* Be midnful of json formatting - double quotes, colons and commas
