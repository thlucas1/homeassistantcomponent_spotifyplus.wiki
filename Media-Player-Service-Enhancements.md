The following enhancements were made to built-in services that are supported by the HA Media Player platform.  

- [SpotifyWebApiPython Library](#spotifywebapipython-library)
- [Player Status](#player_status)
- [Player Idling](#player-idling)
- [Play Media (Enqueue Support)](#play-media-enqueue)
  - [Play By Content Type](#play-media-content-types)
- [Turn On / Turn Off](#turn-on--turn-off)
* [Volume Set Step Level](#volume-set-step-level)
- [State Custom Variables](#state-custom-variables)

The integration also supports a number of custom services.  Check out the [Services Provided](./Services-Provided) wiki document for a complete list.

The following HA media player standard features are supported by this integration:
- BROWSE_MEDIA
- MEDIA_ENQUEUE
- NEXT_TRACK
- PAUSE
- PLAY
- PLAY_MEDIA
- PREVIOUS_TRACK
- REPEAT_SET
- SEEK
- SELECT_SOUND_MODE
- SELECT_SOURCE
- SHUFFLE_SET
- TURN_OFF
- TURN_ON
- VOLUME_MUTE
- VOLUME_SET
- VOLUME_STEP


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

Note that changes are NOT detected in near real-time if controlling the Spotify Connect Player from another non-HA device (e.g. Spotify Web App, Spotify Mobile App, etc).  In this case, changes will be detected within 30 seconds by the HA state machine.  For example, if you advance to the next track from the Spotify Web player, it will not show the change in HA for up to 30 seconds.  This is a limitation of the Spotify Web API, in that Spotify does not offer a websockets API that informs clients of Spotify Connect Player status and relies on client polling.

## Player Idling

If the integration is paused, the Spotify Connect Player service drops the connection to the player after about 10 minutes of inactivity.  You will notice this, as the media information disappears (e.g. album / artist / track title, covert art image, etc) in the HA UI.

The integration will detect this scenario, and automatically issue a Spotify Web API Transfer Playback command to the default device to re-establish the connection to the Spotify Connect Player service when you resume play.  This will also restore the media information (e.g. album / artist / track title, covert art image, etc).  Note that it re-establishes the connection to the default device associated with the integration instance, so if you selected a different source for playback it will no longer be playing on that device.  This is not a problem if you only have one device that you play Spotify content on.

Play should resume from where you left off, but to be honest I am not sure if that is always the case as it is controlled by the Spotify Connect Player service.  Play was successfully resumed in all tests I have performed with my SoundTouch speaker devices.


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

## Play Media (Content Types)
The following are some examples of playing various Spotify content.

* Album
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: album
    media_content_id: spotify:album:0LhYYU14RU6IPQ9vVMu3Yk
  ```

* Artist
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: artist
    media_content_id: spotify:artist:6kFLnclYFc3gzpNt13wim5
  ```

* Playlist
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: playlist
    media_content_id: spotify:playlist:5v5ETK9WFXAnGQ3MRubKuE
  ```

* Track
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: track
    media_content_id: spotify:track:6zd8T1PBe9JFHmuVnurdRp
  ```

* Show (aka. Podcast)
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: show
    media_content_id: spotify:show:6kAsbP8pxwaU2kPibKTuHE
  ```

* Episode (aka. Podcast Episode)
  ```
  service: media_player.play_media
  data:
    entity_id: media_player.spotifyplus_john_s
    media_content_type: episode
    media_content_id: spotify:episode:5h12bQsaYWkWP1ZBm05x6k
  ```


## Turn On / Turn Off

With the release of v1.0.12, the player supports the `turn_on` and `turn_off` media player services.  Please refer to the [Device Configuration Options - Integration Options](./Device-Configuration-Options#integration-options) wiki page for instructions on how to configure the power behavior.

> [!NOTE]
> The Spotify Web API will not be queried when the media player is powered off - this is by design.  It reduces traffic on your local network, as well as the extra load placed on Spotify Web API servers (and your Home Assistant instance) that service the request.

When powering on the integration, the previously selected source will resume play; if the previously selected source has been deactivated due to inactivity, then it will automatically be reactivated and play will resume.  In the case of a Home Assistant restart, there is no previously selected source which will cause the [configuration options Default Player Device ID](./Device-Configuration-Options#default-player-device-id) to be selected if one was configured.  If the Default Player Device ID option was not configured, then the player will be in an IDLE state with nothing playing.

You can transfer control to another Spotify Connect Device via the media player source list selection.

Spotify content can also be played via the HA media browser.  The selected content will be played on the Spotify Connect Device that is selected in the media player source list.  If the integration is powered off, then it will be powered on and the default device selected automatically.


## Volume Set Step Level

Set level used for volume step services.

A system log warning is issued if specified `level` value is less than 0.01 or greater than 1.0, and the level is defaulted to 0.10.

Note that some devices require certain step / increment levels in volume adjustments.  For example, the Bose SoundTouch devices require step increments of 10 percent and will raise exceptions if not specified in those increments.  Consult your device manufacturer for their limitations and adjust accordingly.

#### Parameters
All parameters are required unless otherwise noted.
- `entity_id` - Entity ID of the SpotifyPlus service that will process the request.  
- `level` - Level percentage to adjust the volume by. Default is 0.10 (e.g. 10 percent), range is 0.01 to 1.00 (e.g. 1 - 100 percent).
  
#### Example YAML
Set volume step level to 20 percent, and increase / decrease the volume.
```
action: spotifyplus.volume_set_step
data:
  entity_id: media_player.spotifyplus_todd_l
  level: 0.20

action: media_player.volume_up
data:
  entity_id: media_player.spotifyplus_todd_l

action: media_player.volume_down
data:
  entity_id: media_player.spotifyplus_todd_l
```


## State Custom Variables

The following custom state variables have been added (see [_Figure 1_](#state-enhancement-screenshot) below):

- `sp_context_uri`: Context URI  
  Spotify uri for the currently playing context (e.g. "spotify:album:5ovMagVMhha9qq0OYDzXFm"). 
- `sp_device_id`: Device ID  
  Spotify device identifier that is currently active (e.g. "5d4931f9d0684b625d702eaa24137b2c1d99539c").
- `sp_device_name`: Device Name  
  Spotify device name that is currently active (e.g. "Bose-ST10-2").  This _normally_ matches the `source` state attribute value, but can be different when the player is not playing active content.
- `sp_device_is_brand_sonos`: Device Brand Sonos Indicator  
  Denotes if the source device is a Sonos brand device (true) or not (false).
- `sp_device_is_chromecast`: Device Brand Chromecast Indicator  
  Denotes if the source device is a Google Chromecast device (true) or not (false).
- `sp_device_is_restricted`: Device Restricted Indicator  
  Denotes if the source device is considered a restricted device (true) or not (false) by the Spotify Web API.
- `sp_device_music_source`: Device Music Source  
  Music source currently selected on the source device; brand specific value.
- `sp_item_type`: Item Type  
  Denotes the type of item being played: `track`, `podcast`, or `audiobook`.
- `sp_play_time_remaining_est`: Play Time Remaining Estimate
  Contains the estimated number of seconds remaining to be played in the currently playing track or episode, or `null` if nothing is playing.  The value is only updated at every scan interval (e.g. 30 seconds) initially, but then reverts to updating every second for the final scan interval of the playing track.  This allows you to create automations that can reliably detect when the track is nearing (within 30 seconds of) end of play.  You should NOT check for specific seconds values, as sometimes it may skip a second or two depending on Spotify Web API response times during updates; always check for ranges (e.g. `< 10`, `< 20 or > 10`, etc).
- `sp_playing_type`: Currently Playing Type  
  The object type of the currently playing item, or null if nothing is playing.  If not null, it can be one of `track`, `episode`, `ad` or `unknown`.
- `sp_playlist_name`: Playlist Context Name  
  Playlist name being played, if the current context is a playlist (e.g. "DJ").  Note that this value will not be returned if the context is a Spotify Algorithmic playlist (e.g. "Daily Mix 1", etc).  
- `sp_playlist_uri`: Playlist Context URI  
  Playlist uri being played, if the current context is a playlist (e.g. "spotify:playlist:37i9dQZF1EYkqdzj48dyYq").
- `sp_source_list_hide`: List of device names to hide from the source list (colon delimited).
- `sp_track_is_explicit`: Explicit Lyrics Indicator  
  True if the track / episode has explicit content; otherwise, false.
- `sp_user_country`: User Country Code / Market  
  Country code for the active Spotify user account (e.g. "US").
- `sp_user_display_name`: User Display Name  
  Display name for the active Spotify user account (e.g. "Todd L").
- `sp_user_email`: User EMail Address  
  Email address for the active Spotify user account (e.g. "youremail@gmail.com").
- `sp_user_has_web_player_credentials`: User Has Spotify Web player Credentials Indicator
  True if user has Spotify Web player Credentials configured for their Spotify user account; otherwise, false.
- `sp_user_id`: User ID  
  User-id for the active Spotify user account (e.g. "31l77y75hfnhk79f7gk6jkk878mg").
- `sp_user_product`: User Product Level  
  Product code for the active Spotify user account (e.g. "premium", "free", "unknown").
- `sp_user_uri`: User URI  
  Uri for the active Spotify user account (e.g. "spotify:user:31l77y75hfnhk79f7gk6jkk878mg").
- `volume_step`: Volume Step Level
  Level percentage to adjust the volume by when using volume step services (e.g. 0.1). Default is 0.1, range is 0.1 to 1.0.

## State Enhancement Screenshot

_Figure 1 - Developer Tools, State Display_  
Unique values are hi-lited out for privacy.

<img src="images/MediaPlayerServices/state_enhancement.png?v01_20240421">   
