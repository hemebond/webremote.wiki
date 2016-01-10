Welcome to the webremote wiki!

# REST API

## GET /
Returns a collection of all MPRIS-enabled media applications currently running.

### Example Request
`curl -X GET -H "Accept: application/json" "http://localhost:5000/"`

### Example Result
	[
		{
			"bus": "org.mpris.MediaPlayer2.rhythmbox",
			"name": "rhythmbox",
			"player": {
				"url": "/rhythmbox/player/",
				"PlaybackStatus": "Playing"
			},
			"url": "/rhythmbox/",
			"Identity": "Rhythmbox"
		},
		{
			"bus": "org.mpris.MediaPlayer2.Noise",
			"name": "Noise",
			"player": {
				"url": "/Noise/player/",
				"PlaybackStatus": "Paused"
			},
			"url": "/Noise/",
			"Identity": "Music"
		},
		{
			"bus": "org.mpris.MediaPlayer2.pithos",
			"name": "pithos",
			"player": {
				"url": "/pithos/player/",
				"PlaybackStatus": "Paused"
			},
			"url": "/pithos/",
			"Identity": "pithos"
		}
	]

## GET /:application/
Returns information for a media application.

### Example Request
`curl -X GET -H "Accept: application/json" "http://localhost:5000/rhythmbox/"`

### Example Result
	{
		"CanQuit":true,
		"CanRaise":true,
		"DesktopEntry":"rhythmbox",
		"_bus":"org.mpris.MediaPlayer2.rhythmbox",
		"Identity":"Rhythmbox",
		"SupportedMimeTypes":[
			"application/ogg",
			"audio/x-vorbis+ogg",
			"audio/x-flac",
			"audio/mpeg"
		],
		"SupportedUriSchemes":[
			"file",
			"http",
			"cdda",
			"smb",
			"sftp"
		],
		"HasTrackList":false
	}

## POST /:application/:action
Call a method on the media application.

### Example Request
`curl -X POST -H "Content-Type: application/json" -d "{}" "http://localhost:5000/rhythmbox/Raise"`

### Example Result
None

## GET /:application/player/
Returns information and metadata for a media application.

### Example Request
`curl -X GET -H "Accept: application/json" "http://localhost:5000/rhythmbox/player/"`

### Example Result
	{
		"MaximumRate": 1,
		"MinimumRate": 1,
		"Volume": 1,
		"CanSeek": true,
		"Metadata": {
			"xesam:discNumber": 1,
			"xesam:trackNumber": 7,
			"xesam:useCount": 21,
			"xesam:url": "file:///home/user/Music/Artist/Album/Song.mp3",
			"xesam:audioBitrate": 220160,
			"xesam:audioBPM": 91,
			"xesam:artist": [
				"Artist"
			],
			"xesam:comment": [
				"Comment"
			],
			"xesam:genre": [
				"heavy metal"
			],
			"xesam:userRating": 0.4,
			"xesam:lastUsed": "2015-08-25T21:07:12Z",
			"xesam:album": "Album",
			"mpris:artUrl": "/rhythmbox/art/00000316",
			"xesam:title": "Song",
			"mpris:length": 382000000,
			"mpris:trackid": "/org/mpris/MediaPlayer2/Track/2900",
			"xesam:contentCreated": "2007-01-01T00:00:00Z",
			"xesam:albumArtist": [
				"Artist"
			]
		},
		"CanGoNext": true,
		"PlaybackStatus": "Paused",
		"url": "/rhythmbox/player/",
		"CanControl": true,
		"CanGoPrevious": true,
		"Rate": 1,
		"LoopStatus": "Playlist",
		"Shuffle": true,
		"Position": 0.0549738219895288,
		"CanPlay": true,
		"CanPause": true
	}

## POST /:application/player/:action
Call a method on the media application player interface.

### Example Request
`curl -X POST -H "Content-Type: application/json" -d '{"Volume":"0.3"}' "http://localhost:5000/rhythmbox/player/"`

### Example Result
None

## GET /:application/playlists/
Returns a collection of available playlists.