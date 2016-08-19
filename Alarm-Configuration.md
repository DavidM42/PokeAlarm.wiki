To add, edit, or remove alarms, edit the `alarms.json` file in the root directory of your PokeAlarm installation. If you haven't created an `alarms.json` file before, you can make a copy of `alarms.json.{locale}.default` and rename is appropriately.

You can have as many or as few alarms as you want, of any combination of services. 

## Example Alarms Config

The `alarm.json` below will activate Slack and post to the `#general` channel.

```json
"alarms":[

		{
			"active": "True",
			"type":"slack",
			"api_key":"YOUR_API_KEY",
			"channel":"#general"
		}
	]
```

The `alarms.json` below will activate Slack and post two Slack channels, `#general` and any room that is named after a pokemon, in one Slack team.

It will *not* post to Telegram.

```json
"alarms":[
		{
			"active": "True",
			"type":"slack",
			"api_key":"YOUR_API_KEY",
			"channel":"#<pkmn>"
		},
		{
			"active": "True",
			"type":"slack",
			"api_key":"YOUR_API_KEY",
			"channel":"#general"
		},
		{
			"active": "False",
			"type":"telegram",
			"bot_token":"YOUR_BOT_TOKEN",
			"chat_id":"YOUR_CHAT_ID"
		}
	]
```

The `alarms.json` below will activate and post to both Slack and Twitter. 

```json
"alarms":[
		{
			"active": "True",
			"type":"slack",
			"api_key":"YOUR_API_KEY",
			"channel":"#general"
		},

		{
			"active": "True",
			"type": "twitter",
			"access_token": "YOUR_ACCESS_TOKEN",
			"access_secret": "YOUR_ACCESS_SECRET",
			"consumer_key": "YOUR_CONSUMER_KEY",
			"consumer_secret": "YOUR_CONSUMER_SECRET"
        }
]
```