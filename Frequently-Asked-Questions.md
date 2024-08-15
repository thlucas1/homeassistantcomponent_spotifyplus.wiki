Welcome to the SpotifyPlus custom component integration for Home Assistant frequently asked questions (FAQ) wiki.

Use the following index to quickly find what you are looking for.
* [Spotify Desktop Client Application access token was not authorized](#spotify-desktop-client-application-access-token-was-not-authorized)
* [How do I find the device_id value required by various service calls?](#how-do-i-find-the-device_id-value-required-by-various-service-calls)


## Spotify Desktop Client Application access token was not authorized
Why do I keep seeing this message when I try to transfer playback to a Sonos device?

Sonos devices utilize the `authorization_code` token type to authenticate to the Spotify Connect Zeroconf API that runs on all Sonos devices that are Spotify Connect enabled.  This token type authentication does not support using the Spotify Username and Password like other token types (e.g. `default`, `accesstoken`, etc).

In order to accomodate this token type, you need to authorize the Spotify Desktop Application for access to your Spotify account via the Spotify Authorization URL.  This will create an OAuth2 authorization access token, which can then be used by SpotifyPlus to authenticate to the device.  I have created a Python Script to do this for you, which also contains further instructions of how to install the token to Home Assistant once it has been authorized.

To be clear, this is an inconvenient work-around for this issue; but after much trial and error, this is the only way that I could find to do this.  I would much prefer to just login to Spotiify using the supplied username and password, but it seems that Spotify is transitioning away from username / password authentication to using OAuth2 authorization for third-party apps.  It is what it is, I'm afraid, and with that said ...

Use the following link to access the Python script:  
[SpotifyPlus OAuth2 Authorization Token Updater for Spotify](https://github.com/thlucas1/SpotifyWebApiPython/blob/master/docs/include/samplecode/ZeroconfConnect/AuthTokenGenerator.py)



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