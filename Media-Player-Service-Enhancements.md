The following enhancements were made to built-in services that are supported by the HA Media Player platform.  

- [SpotifyWebApiPython Library](#spotifywebapipython-library)
- [Player Status](#player_status)
- [play_media (enqueue support)](#play-media-enqueue)
- [Power On / Off](#power-on--off)

The integration also supports a number of custom services.  Check out the [Services Provided](./Services-Provided) wiki document for a complete list.


## SpotifyWebApiPython Library

The integration uses the [SpotifyWebApiPython library](https://github.com/thlucas1/SpotifyWebApiPython) to interface with the Spotify Web API for playback control and data gathering.  The [Spotipy library](https://github.com/spotipy-dev/spotipy) is no longer used.


## Player Status

With the release of v1.0.11, player status changes are detected in near real-time IF changes are made via Home Assistant (e.g. UI, service call, automation, etc).  

This was accomplished by changing the integration SCAN_INTERVAL from 30 seconds to 1 second, but also adding logic to the `update` method to only call the [underlying Spotify Web API](https://spotifywebapipython.readthedocs.io/en/latest/spotifywebapipython/spotifyclient.html#SpotifyClient.GetPlayerNowPlaying) at selected intervals:
- call every 30 seconds if no user or track change activity.
- call if a player command is issued: `set_volume_level`, `media_play`, `media_pause`, `media_previous_track`, `media_next_track`, `media_seek`, `play_media`, `select_source`, `set_shuffle`, and `set_repeat`.
- call every second for 5 seconds after a player command is issued.  This allows for extra time it may take for the Spotify Connect Player to update it's status after the command is processed.
- call if the nowplaying track position has less than 5 seconds remaining.  This is accomplished by subtracting the nowplaying DurationMS value (e.g. length of the track) from the nowPlaying track ProgressMS (e.g. current position of the track) value.  

This logic adds a few more calls to the Spotify Web API, but not many.  It's not perfect, but the acceptable trade-off is near real-time updates of Spotify Connect Player status.

Note that changes are NOT detected in near real-time if controlling the Spotify Connect Player from another non-HA service (e.g. Spotify Web App, Spotify Mobile App, etc).  In this case, changes will be detected within 30 seconds by the HA state machine.  For example, if you advance to the next track from the Spotify Web player, it will not show the change in HA for up to 30 seconds.  This is a limitation of the Spotify Web API, in that Spotify does not offer a websockets API that informs clients of Spotify Connect Player status and relies on client polling.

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

## Turn On / Off

With the release of v1.0.12, the player supports the `turn_on` and `turn_off` services.

TODO documentation
