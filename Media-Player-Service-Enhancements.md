The following enhancements were made to built-in services that are supported by the HA Media Player platform.  

- [SpotifyWebApiPython Library](#spotifywebapipython-library)
- [Player Status](#player_status)

## SpotifyWebApiPython Library

The integration uses the [SpotifyWebApiPython library](https://github.com/thlucas1/SpotifyWebApiPython) to interface with the Spotify Web API for playback control and data gathering.  The [Spotipy library](https://github.com/spotipy-dev/spotipy) is no longer used.

## Player Status

The integration is more responsive to player state changes.  For example, when you press the stop or play icon the icon switches immediately.  

There is still the 30 second SCAN_INTERVAL used to poll for Spotify Connect player status updates, but changes have been made to the underlying methods to update the HA UI when the change happens.  This only affects player status changes that are made by the user (e.g. play, resume, etc) and not changes that are made by Spotify (e.g. player plays next song, with cover art change).

## Custom Services

The integration supports a number of custom services.  Check out the [Services Provided](./Services-Provided) wiki document for a complete list.