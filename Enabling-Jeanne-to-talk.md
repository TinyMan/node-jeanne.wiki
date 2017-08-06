Jeanne has a voice extension allowing her to talk to you. She uses voice samples classified in categories (`idle`, `welcome`, `stop`, `goodbye`, ...). When an event occur (someone enters the channel, or someone stops the streaming), she chose a random sample from the category and plays it.

Jeanne reads a file called `map.json` (or anything you chose in `config.json` file) to know which category is associated with each sample.

## Config file
Example config file for voice extension to work:
```
{
	"operator": "!",
	"mumble": {
		...
	},
	"locale": "fr",
	"extensions": {
		...
		"voice": {
			"map": "/path/to/your/map.json",
			"folder": "/path/to/your/samples/folder",
			"idle_timer": {
				"min": 300,
				"max": 1800
			},
			"gain": 0.1
		}
	}
}
```
* `map`
    Path to the `map.json` file
* `folder`
    Path to the folder containing voice samples
* `idle_timer`
    Timing for idle pun in seconds. When idle, Jeanne will play a sample from the category `idle` every `min`-`max` seconds


## Map file
#### Minimal map file:
```json
{
	"idle": [],
	"welcome": [],
	"stop": [],
	"failure": [],
	"goodbye": [],
	"laugh": [],
	"special": {}
}
```
With this file Jeanne would not play anything ofc.

## Voice sample format
To avoid some unnecessary computations for Jeanne, files must be prepared with the right format:
* `S16LE`
* `48000 Hz`
* `1 channel`

Assuming you have a file `hello.mp3`, you can prepare it with:
`ffmpeg -i hello.mp3 -f s16le -ac 1 -ar 48000 hello.raw`

