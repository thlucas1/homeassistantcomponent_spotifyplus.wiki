The following enhancements were made to built-in services that are supported by the HA Media Player platform.  

- [SpotifyWebApiPython Library](#spotifywebapipython-library)
- [Player Status](#player_status)
- [play_media](#play-media-enqueue)

The integration also supports a number of custom services.  Check out the [Services Provided](./Services-Provided) wiki document for a complete list.


## SpotifyWebApiPython Library

The integration uses the [SpotifyWebApiPython library](https://github.com/thlucas1/SpotifyWebApiPython) to interface with the Spotify Web API for playback control and data gathering.  The [Spotipy library](https://github.com/spotipy-dev/spotipy) is no longer used.


## Player Status

The integration is more responsive to player state changes.  For example, when you press the stop or play icon the icon switches immediately.  

There is still the 30 second SCAN_INTERVAL used to poll for Spotify Connect player status updates, but changes have been made to the underlying methods to update the HA UI when the change happens.  This only affects player status changes that are made by the user (e.g. play, resume, etc) and not changes that are made by Spotify (e.g. player plays next song, with cover art change).


## Play Media (Enqueue)

The integration supports limited enqueue functions via the `play_media` service.  

It's been my experience that the [Spotify.com Queue](https://open.spotify.com/queue) display does not reflect the same contents as a call to the [Spotify Web API Get Users Queue](https://developer.spotify.com/documentation/web-api/reference/get-queue) endpoint.  Something to be aware of when you are trying to troubleshoot Player Queue issues.

The following enqueue commands are supported.

* Play  

  This example will start playing the specified content immediately.
  ```
  service: media_player.play_media
  data:
    media_content_id: spotify:track:1nk99Y3YQlGOIf9xLiCZLP
    media_content_type: track
    enqueue: play
  target:
    entity_id: media_player.spotifyplus_john_s
  ```

* Play next  

  This example will start playing the next item in the Spotify Player Queue.  If there is no next item, then nothing is played.  Note that the `media_content_id` uri value is not referenced, though it is required for the `play_media` service call.
  ```
  service: media_player.play_media
  data:
    media_content_id: spotify:track:1nk99Y3YQlGOIf9xLiCZLP
    media_content_type: track
    enqueue: next
  target:
    entity_id: media_player.spotifyplus_john_s
  ```

* Add To Queue  

  This example will append the `media_content_id` uri value to the Spotify Connect Player Queue.  The currently playing media is not affected.
  ```
  service: media_player.play_media
  data:
    media_content_id: spotify:track:1nk99Y3YQlGOIf9xLiCZLP
    media_content_type: track
    enqueue: next
  target:
    entity_id: media_player.spotifyplus_john_s
  ```

* Play Now and Clear Queue  

  This example will start playing the specified content immediately.  Note that it does not clear the queue, as there is no equivalent Spotify Web API function to clear the Spotify Connect Player Queue.
  ```
  service: media_player.play_media
  data:
    media_content_id: spotify:track:1nk99Y3YQlGOIf9xLiCZLP
    media_content_type: track
    enqueue: replace
  target:
    entity_id: media_player.spotifyplus_john_s
  ```
