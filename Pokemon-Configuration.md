## Pokemon Configuration

PokeAlarm allows you to to limit notifications to specific pokemon. Edit `alarms.json` and specify the name of the Pokemon and how you would like to be notified of it, either by `"True"` or by a numeric distance, in meters.

**Note:** In order for distances to work, you MUST have a location set with `-l LOCATION` (address or coordinates).

### Usage

* `"Bulbasaur":"True"` will notify you of the pokemon Bulbasaur, regardless of its distance away from your set location. T, True, Y, and Yes evaluate to true, regardless of casing.

* `"Bulbasaur":"1000"` will notify you of the pokemon Bulbasaur, if its distance is not greater then 1000 meters away. 

* `"Bulbasaur":"False"` will NEVER notify you of the pokemon Bulbasaur. (Note: Anything will evaluate to false -- `"blah"`, `"no way"`, `"rejected"` -- unless `"POKEMON_NAME:"` is assigned `True` statement or a float number.)

Pokemon names are permitted in any supported language, regardless of set locale. However, the alert will ONLY specify pokemon in the selected locale. Misspelled pokemon names will NOT be counted.

### Example Pokemon Config 
```json
"pokemon":{
		"Bulbasaur":"1000",
		"Ivysaur":"False",
		"Bisaflor":"50",
		"Charmander":"true",
		"Charmeleon":"T",
		"Charizard":"True",
		"Сквиртл":"False",
		"Wartortle":"False",
		"Blastoise":"WHAT",
}
```

This will notify you of Bulbasaur (within 1000m), Venusaur (within 50m), Charmander, Charmeleon, and Charizard.
