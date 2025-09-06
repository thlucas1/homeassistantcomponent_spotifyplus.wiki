Welcome to the SpotifyPlus custom component integration for Home Assistant frequently asked questions (FAQ) wiki.

Use the following index to quickly find what you are looking for.
* [How do I access dictionary items from a Service Response?](#how-do-i-access-dictionary-items-from-a-service-response)
* [How can I play music on my Chromecast Devices?](#how-can-i-play-music-on-my-chromecast-devices)
* [Why does the media player support turn_on / turn_off?](#why-does-the-media-player-support-turn_on--turn_off)
* [SAM1010E Deprecated Error Message](#sam1010e-deprecated-error-messages)
* [How do I find the device_id value required by various service calls?](#how-do-i-find-the-device_id-value-required-by-various-service-calls)
* [How do I find the Spotify "Daily Mix n" playlist id?](#how-do-i-find-the-spotify-daily-mix-n-playlist-id)
* [OAuth Redirect Errors - INVALID_CLIENT: Invalid client](#oauth-redirect-errors---invalid_client-invalid-client)
* [No application_credentials platform for spotifyplus](#no-application_credentials-platform-for-spotifyplus)
* [How do I display special characters in Spotify Connect Device Names?](#how-do-i-display-special-characters-in-spotify-connect-device-names)


## How do I access dictionary items from a Service Response
All of the SpotifyPlus services that retrieve data from the Spotify Web API will return the data in a dictionary format in the service response.  The data can then be processed in a template and used however you wish.

For example, consider the following service call to retrieve all albums for an artist:
```
action: spotifyplus.get_artist_albums
data:
  entity_id: media_player.spotifyplus_todd_l
  artist_id: 6APm8EjxOHSYM5B4i3vT3q
  include_groups: album
  limit_total: 10
  sort_result: true
```
The results would look like this (shortened for brevity, actual result will contain MUCH more data):
```
result:
  date_last_refreshed: 1739564010.147239
  items:
    - album_type: album
      artists:
        - id: 6APm8EjxOHSYM5B4i3vT3q
          name: MercyMe
          uri: spotify:artist:6APm8EjxOHSYM5B4i3vT3q
      id: 2ezUrMWSvn9nYsI6DvdCgW
      image_url: https://i.scdn.co/image/ab67616d0000b2732e7368a96604933f6a87b97a
      name: "10"
      total_tracks: 25
      uri: spotify:album:2ezUrMWSvn9nYsI6DvdCgW
    - album_type: album
      artists:
        - id: 6APm8EjxOHSYM5B4i3vT3q
          name: MercyMe
          uri: spotify:artist:6APm8EjxOHSYM5B4i3vT3q      
      id: 4nZS59zzTABfnSPq7a9iP1
      image_url: https://i.scdn.co/image/ab67616d0000b2733e8dc4e2eb7551afa8db3339
      name: All That Is Within Me
      total_tracks: 10
      uri: spotify:album:4nZS59zzTABfnSPq7a9iP1          
```

__The Problem__  
When you go to process the data in your template processing, your first thought is to access the repeating `items` collection data using something like this:
```
artist_name: "{{serviceResponse.result.items[0].name}}"
```
which will result in an error that looks like this:
```
Error rendering data template: UndefinedError: builtin_function_or_method object has no element 0.
```

Keep in mind that you are processing data that is returned in a dictionary using Python; the Python dictionary class has a METHOD named `items`, which is not to be confused with the `items` KEY that is returned in the dictionary.  The `result.items[0].name` statement is trying to call the Python `items` METHOD, which results in the `builtin_function_or_method object has no element 0` error.

__The Solution__  
You have to reference `items` as a dictionary KEY so that it's not inferred as a METHOD, like so:
```
artist_name: "{{serviceResponse.result['items'][0].name}}"
```

Here's a simple example I tested in the HA `Developer Tools \ Templates` editor:
```
{%-
set serviceResponse = {
  "result": {
    "items": [
      {
        "artists": [
          {
            "name": "MercyMe",
            "uri": "spotify:artist:6APm8EjxOHSYM5B4i3vT3q"
          }
        ],
        "image_url": "https://i.scdn.co/image/ab67616d0000b2732e7368a96604933f6a87b97a",
        "name": "10",
        "uri": "spotify:album:2ezUrMWSvn9nYsI6DvdCgW"
      },
      {
        "artists": [
          {
            "name": "MercyMe",
            "uri": "spotify:artist:6APm8EjxOHSYM5B4i3vT3q"
          }
        ],
        "image_url": "https://i.scdn.co/image/ab67616d0000b2733e8dc4e2eb7551afa8db3339",
        "name": "All That Is Within Me",
        "uri": "spotify:album:4nZS59zzTABfnSPq7a9iP1"
      }
    ]
  }
}
-%}

Artist Albums: {{"\n"}}
{%- for item in serviceResponse['result']['items'] -%}
  {%- set trackName = item['name'] | default('') -%}
  {%- set trackImageUrl = item['image_url'] | default('') -%}
  {%- set trackUri = item['uri'] | default('') -%}
  {%- set trackArtist = item['artists'][0]['name'] | default('') -%}
  - {{ trackName }} ({{trackUri}}) - {{ trackArtist }} {{"\n"}}
{%- endfor -%}

{{"\n"}}
1st item result A = {{ serviceResponse['result']['items'][0]['uri'] }}
1st item result B = {{ serviceResponse.result['items'][0].uri }}
1st item result C = {{ serviceResponse.result.items[0].uri }}    <- this fails
```


## OAuth Redirect Errors - INVALID_CLIENT: Invalid client
This error can occur sometimes when initially installing (or reinstalling) the [SpotifyPlus Integration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) (it can also occur for the HA Spotify Integration).  I believe it's either due to a malformed Redirect URI value in the Spotify Developer Application details, or when something doesn't get cleaned up correctly during the integration uninstall process.

To fix this, you need to do ALL of the following:
1) verify that the `https://my.home-assistant.io/redirect/oauth` uri is listed in the [Spotify Developer Application](https://developer.spotify.com/dashboard) settings "Redirect URIs" list.  This is an internal url that Home Assistant uses to intercept the OAuth2 request redirect result.  The entry must be listed exactly as it is spelled (case-sensitive), and without the ending slash.  

2) Go to the Home Assistant Application Credentials settings (under Settings \ Devices, click on 3 vertical dots menu in upper right and select Application Credentials) and see if it created any OAuth application credentials related to SpotifyPlus (or Spotify if you're installing HA Spotify).  If so, delete them.

3) Open the [Spotify Web Player](https://open.spotify.com) in a new browser window and logout of Spotify.  This will force you into a logon screen the next time you try to authorize the OAuth request.

4) Restart Home Assistant.  After HA is restarted, force a browser refresh to clear any system cache entries.  You might also clear the browser cache as well, to be on the safe side.  HA does some weird things with cache, and it's better to ensure that the cache is fully cleared before trying to reauthenticate the OAuth Application Credentials.


## How can I play music on my Chromecast Devices?
Follow the [SpotifyPlus Device Configuration - Google Chromecast Device Support](Device-Configuration-Options#google-chromecast-device-support) instructions to setup your Spotify Web Player Authentication Credentials token.

Then just select the Chromecast device as your source in your favorite media player and it should play.


## Why does the media player support turn_on / turn_off?
There are a few reasons why the integration supports the `turn_on` / `turn_off` features by default.  

- The Spotify Web API will not be queried when the media player is turned off - this is by design. It reduces traffic on your local network, as well as the extra load placed on [Spotify Web API](https://developer.spotify.com/documentation/web-api) servers (and your Home Assistant instance) that service the request.

- Executes the [Turn On Script](Device-Configuration-Options#turn-on-script) option (if specified) when the player is turned on.  This option allows you to specify a script that will be executed when a `turn_on` service request is made to power on the integration.  The script can be used to prepare the audio output device(s) (e.g. speaker, AV receiver, etc) for playing Spotify Connect Player content.

- Executes the [Turn Off Script](Device-Configuration-Options#turn-off-script) option (if specified) when the player is turned off.  This option allows you to specify a script that will be executed when a `turn_off` service request is made to power off the integration.  The script can be used to shut down the audio output device(s) (e.g. speaker, AV receiver, etc) after playing Spotify Connect Player content. 

If you prefer "always on" functionality, you can disable the turn on / off features using the [Always On](./Device-Configuration-Options/#always-on) configuration option.


## SAM1010E Deprecated Error Messages
The following error message is displayed when trying to retrieve information from various [Spotify Web API](https://developer.spotify.com/documentation/web-api) endpoints:

`SAM1010E - The "x" endpoint has been deprecated by Spotify without prior notice as of November 27th 2024, and the supporting functionality is no longer available.`

### Why is it like this?
The Spotify Developer Team deprecated (aka removed) the following functionality without any sort of warning or grace period.  This was [announced on the Spotify Developer Forum Blog](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) on Thursday November 27th 2024 (US Thanksgiving holiday - definitely not worth giving thanks for IMHO!) AFTER the changes were already implemented.  The Spotify Web API will no longer be able to access or use the following endpoints and functionality in third-party applications (SpotifyPlus being one of them):

1. [Related Artists](https://developer.spotify.com/documentation/web-api/reference/get-an-artists-related-artists)
2. [Recommendations](https://developer.spotify.com/documentation/web-api/reference/get-recommendations)
3. [Audio Features](https://developer.spotify.com/documentation/web-api/reference/get-audio-features)
4. [Audio Analysis](https://developer.spotify.com/documentation/web-api/reference/get-audio-analysis)
5. [Get Featured Playlists](https://developer.spotify.com/documentation/web-api/reference/get-featured-playlists)
6. [Get Category's Playlists](https://developer.spotify.com/documentation/web-api/reference/get-a-categories-playlists)
7. [30-second preview URLs](https://developer.spotify.com/documentation/web-api/reference/get-track), in multi-get responses (`SimpleTrack` object)
8. Algorithmic and Spotify-owned editorial playlists (e.g. “Daily Mix 1”, “Discover Weekly”, and other “Made For You” content); 

What these changes mean for [SpotifyPlus Integration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) and [SpotifyPlus Card Dashboard](https://github.com/thlucas1/spotifyplus_card/wiki) users is that the corresponding functions that access the above features will no longer work, and in most case will return the `SAM1010E` error message.

Unfortunately, this is out of my control as the Spotify developers just decided to make the change to their API without prior notice, and my (and many other) complaints fall on deaf ears.  Let's just say I lost a LOT of respect for the Spotify platform after realizing what they did and their lack of communication!

### How do I fix it?
You can't, BUT ...

You can make your voice and opinion heard by posting a reply on the [Spotify Community Forum](https://community.spotify.com/t5/Spotify-for-Developers/Changes-to-Web-API/td-p/6540414).  Let them know that this change is not acceptable and how disappointed you are.  Please be respectful in the process; scream and shout with your internal voice if you have to (like I did).  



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
<img src="images/FAQ/spotify_playlist_id_details.png?v01_20241210">   

3) formulate the Spotify uri value for the playlist; in the example above, the uri would be `spotify:playlist:37i9dQZF1E39DIjrju3A9t`.

Use the Spotify playlist uri value in the call to SpotifyPlus `player_media_play_context` service:
```
service: spotifyplus.player_media_play_context
data:
  entity_id: media_player.spotifyplus_john_s
  context_uri: spotify:playlist:37i9dQZF1E39DIjrju3A9t
```


## How do I display special characters in Spotify Connect Device Names?
I ran across an issue today that a user was having trying to hide a Spotify Connect device name in the source list.  They specified the VISIBLE portion of the device name in the [Hide Source List Devices](Device-Configuration-Options#hide-source-list-devices) integration configuration option.  The device was not being hidden though, as it contained a linefeed character (e.g. `0x0A`) at the end of the device name.  

I have never seen a manufacturer use an unprintable character in the device name before.  This led to the question of how do I even display what character it IS using in the name that cannot be displayed.

The solution was to use a JINJA2 template to display each device name, along with its hex representation.  The following code can be ran from the HA `Developer Tools \ Template` template editor; just change the `spotifyplus_username` to your SpotifyPlus entity_id.
```
{% set source_list = state_attr('media_player.spotifyplus_username','source_list') %}

{% for source in source_list %}
source = {{ source  }}
   hex =  
  {{- "" -}}
  {%- for c in source -%}
      {{ " " + "%02x" % c|ord }}
  {%- endfor -%}
{% endfor %}
```

This results in a template editor output of the following:
```
source = Bose-ST10-1
   hex = 42 6f 73 65 2d 53 54 31 30 2d 31
source = Bose-ST10-2
   hex = 42 6f 73 65 2d 53 54 31 30 2d 32
source = Echo Dot 01
   hex = 45 63 68 6f 20 44 6f 74 20 30 31
source = HAVM-SpotifyConnect
   hex = 48 41 56 4d 2d 53 70 6f 74 69 66 79 43 6f 6e 6e 65 63 74
source = Nest Audio 01
   hex = 4e 65 73 74 20 41 75 64 69 6f 20 30 31
source = Sonos 01
   hex = 53 6f 6e 6f 73 20 30 31
source = E-RSA-AES256-GCM-SHA384
   hex = 45 2d 52 53 41 2d 41 45 53 32 35 36 2d 47 43 4d 2d 53 48 41 33 38 34 0a
```


## No application_credentials platform for spotifyplus
This error seems to occur during initial integration configuration, at the step where you add your Spotify Developer App Client ID and Secret to HA application credentials.  

I believe it's either due to a malformed Redirect URI value in the Spotify Developer Application details, or when HACS cannot access a required resource as part of the install / uninstall process and something doesn't get cleaned up correctly.  There could be quite a few other reasons as well, as it's a "generic" type of error in installation process.  

HA System Log entries are required in order to diagnose this type of issue.

You may see a dialog that looks like this:  

<img src="images/FAQ/error_no_application_credentials_platform_for_spotifyplus.png?v01_20250726">   

At this point I would suggest the following (basically uninstall / reinstall SpotifyPlus integration):

1) Verify that the `https://my.home-assistant.io/redirect/oauth` uri is listed in the [Spotify Developer Application](https://developer.spotify.com/dashboard) settings "Redirect URIs" list.  This is an internal url that Home Assistant uses to intercept the OAuth2 request redirect result.  The entry must be listed exactly as it is spelled (case-sensitive), and without the ending slash.  

2) Open the [Spotify Web Player](https://open.spotify.com) in a new browser window and logout of Spotify.  This will force you into a logon screen the next time you try to authorize the OAuth request.

3) Delete SpotifyPlus integration configuration.

4) Remove SpotifyPlus integration from HACS.

5) Remove OAuth Application Credentials for SpotifyPlus.  Go to the Home Assistant Application Credentials settings (under Settings \ Devices, click on 3 vertical dots menu in upper right and select Application Credentials) and see if it created any OAuth application credentials related to SpotifyPlus (or Spotify if you're installing HA Spotify).  If so, delete them.

6) Restart Home Assistant.  After HA is restarted, force a browser refresh to clear any system cache entries.  You might also clear the browser cache as well, to be on the safe side.  HA does some weird things with cache, and it's better to ensure that the cache is fully cleared before trying to reauthenticate the OAuth Application Credentials.

7) Ensure HACS repository information for SpotifyPlus is up-to-date.  HACS is used to update the SpotifyPlus integration. I have observed in the past that some users do not get HACS updates in a timely manner (not sure why that is), so you may need to use the Update information approach to manually force the update detection. In HACS, search for SpotifyPlus and then use the 3 vertical dots menu (to the right of the integration name) and select Update information. It should then appear in your HA Settings \ updates menu.

8) Re-install SpotifyPlus via HACS using [SpotifyPlus Installation Instructions](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Installation-Instructions) wiki document.

9) Re-add / configure SpotifyPlus integration using [Home Assistant Application Credentials - Step 3](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#step-3---home-assistant-application-credentials) in the [Device Configuration Options](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options) wiki document.

If all else fails ...

90) Restore your HA system from a recent backup.  This is the most effective, as the problem is usually caused by a corrupted HACS repository due to a faulty install / uninstall.

99) Finally, a "_I've tried everything and still can't get it to work ..._"

    You may need to manually edit HA configuration files to remove relevant entities related to SpotifyPlus.  

    __THIS SHOULD ONLY BE PERFORMED BY EXPERIENCED USERS WHO ARE COMFORTABLE WITH PROGRAMMING / EDITING CODE AND CONFIGURATION FILES!!!__  

    __TAKE A COMPLETE SYSTEM BACKUP BEFORE ATTEMPTING TO MANUALLY REMOVE ANYTHING FROM THESE FILES!__

    - Repeat steps 1 thru 6 above to remove the integration and its Application Credentials.
    - Use a file search utility (e.g. grep, etc) to search all text-based files (DO NOT modify binary files!) in the Home Assistant `<config>/.storage` location for strings that contain the string `spotifyplus`.
    - Remove the related entries, ensuring that you maintain correct syntax of the file, especially for JSON formatted files; one wrong comma out of place renders your HA system unbootable!
    - Restart Home Assistant.  After HA is restarted, force a browser refresh to clear any system cache entries.  You might also clear the browser cache as well, to be on the safe side.
    - Re-install SpotifyPlus via HACS using [SpotifyPlus Installation Instructions](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Installation-Instructions) wiki document. 
    - Re-add / configure SpotifyPlus integration using [Home Assistant Application Credentials - Step 3](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#step-3---home-assistant-application-credentials) in the [Device Configuration Options](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options) wiki document.
