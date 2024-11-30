Welcome to the SpotifyPlus custom component integration for Home Assistant frequently asked questions (FAQ) wiki.

Use the following index to quickly find what you are looking for.
* [How do I find the device_id value required by various service calls?](#how-do-i-find-the-device_id-value-required-by-various-service-calls)
* [How do I find the Spotify "Daily Mix n" playlist id?](#how-do-i-find-the-spotify-daily-mix-n-playlist-id)


## How do I find the `device_id` value required by various service calls?
Most of the integration custom services require a `device_id` argument in order to process a command.  The `device_id` argument is usually passed to the corresponding Spotify Web API endpoint for the specified service.  The `device_id` is also referred to as the Spotify Connect device id, and in some instances the Spotify Connect device name.  Most services will allow you to specify either the name (e.g. `Office Speaker`) or the id (e.g. `f87342b3ad455375317d5af8aabde64a28bd49d0`).

The Spotify Connect device name can be found in the Spotify Mobile / Desktop App “Connect to a device” menu:  
<img src="images/FAQ/spotify_player_connect_to_device.png?v01_20240731">   

You can also find the device name and device id via the [Get Spotify Connect Devices](./Services-Provided#get-spotify-connect-devices) service output. Use the HA Developer Tools \ Services to call the service and display the results.   

_Example: Get Spotify Connect Devices_
```
service: spotifyplus.get_spotify_connect_devices
data:
  entity_id: media_player.spotifyplus_todd_l
```
_Sample Output_  
The result `id` value is the device id, the result `name` is the device name.
```
user_profile:
  display_name: Todd L
  ...
result:
  - id: 30fbc80e35598f3c242f2120413c943dfd9715fe
    is_active: false
    is_private_session: false
    is_restricted: false
    name: Bose-ST10-1
    supports_volume: false
    type: SPEAKER
    volume_percent: 0
  - id: 3756903295ba7b47f8c36fc9a4ff7d833431a667
    is_active: false
    is_private_session: false
    is_restricted: false
    name: Bose-ST300
    supports_volume: false
    type: SPEAKER
    volume_percent: 0
  - id: 10e64fcf9695bd2796ce62b84d688558e39cd311
    is_active: false
    is_private_session: false
    is_restricted: false
    name: HAVM-SpotifyConnect
    supports_volume: false
    type: Speaker
    volume_percent: 0
  - id: f87342b3ad455375317d5af8aabde64a28bd49d0
    is_active: false
    is_private_session: false
    is_restricted: false
    name: Office
    supports_volume: false
    type: SPEAKER
    volume_percent: 0
```


## How do I find the Spotify "Daily Mix n" playlist id?
The Spotify generated `Daily Mix n` entries are just playlists, with an assigned playlist id.  I believe the playlist id's remain the same, even though the content automatically changes (not sure of change frequency).  

To find out the playlist id (and it's uri value), do the following:
1) open [Spotify Web Site](https://open.spotify.com) in a new desktop browser window.
2) click on the desired "Daily Mix ?" entry to display it's details; this will display the playlist id in the url (playlist id is circled in red in the following example):
<img src="images/FAQ/spotify_playlist_id_details.png?v01_20241129">   

3) formulate the Spotify uri value for the playlist; in the example above, the uri would be `spotify:playlist:37i9dQZF1E39DIjrju3A9t`.

Use the Spotify playlist uri value in the call to SpotifyPlus `player_media_play_context` service:
```
service: spotifyplus.player_media_play_context
data:
  entity_id: media_player.spotifyplus_john_s
  context_uri: spotify:playlist:37i9dQZF1E39DIjrju3A9t
```
