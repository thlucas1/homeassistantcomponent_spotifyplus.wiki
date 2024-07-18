This document tries to explain why the SpotifyPlus integration can behave erratically for certain device manufacturers.

The SpotifyPlus integration utilizes the [Spotify Web API](https://developer.spotify.com/documentation/web-api) to control the Spotify Connect Player transport, as well as obtain Player state information.  The Spotify Web API is updated correctly with player status information when the player is controlled from the Spotify Desktop, Mobile, or Web Applications.  

Most manufacturers adhere to this standard, and update the Spotify Web API status accordingly; however, there are some manufacturers that don't!  The SpotifyPlus integration can exhibit problems when a manufacturer does not correctly update the Spotify Web API with current status / transport control information for their device(s).

With that said, let's break things down by manufacturer ...

- [Sonos](#sonos)


# Sonos
It appears that Sonos does not fully implement the Spotify Connect API correctly, in that the Sonos Desktop Application does NOT keep the Spotify Web API informed of status updates or transport status.

The integration utilizes the [Sonos Controller (or SoCo)](https://soco.readthedocs.io/en/latest/) Python package to interface with the Sonos device.  The SoCo package utilizes the Sonos Control API in its code to access the Sonos device.

Note that the SpotifyPlus integration ONLY processes information from the Sonos device when it is playing Spotify Music Service content.  You will need to use the [Sonos Music Player integration](https://www.home-assistant.io/integrations/sonos/) if you want to control / display content from other Sonos music services.

### Sonos Observations
The following are a few things I have noticed while testing the integration with a Sonos Symfonisk device using the Spotify Music Service.

Things start to get weird whenever the Sonos Application is used to control the Sonos device.  I believe this is due to the fact that the Sonos Desktop Application does NOT keep the Spotify Web API informed of status updates or transport status.  Since the SpotifyPlus integration relies on the Spotify Web API to control the device, it returns incomplete (or even incorrect) information to the Home Assistant UI for display.  
 
#### Sonos Observations - Sonos Desktop Application
The following were observed when starting Spotify playback using the Sonos Desktop Application:  
- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- Transport controls (pause, resume play, next track, previous track, seek, repeat, shuffle, mute, volume up / down, etc) work correctly.
- Cannot transfer playback to the device (yet).  I am still working on a way to do this.

#### Sonos Observations - Spotify Desktop / Web / Mobile Application
The following were observed when starting Spotify playback using the Spotify Desktop Application:  
- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- Most Transport controls (pause, resume play, next track, previous track, seek, repeat, shuffle, mute, volume up / down, etc) work correctly.
- Some Transport controls (repeat, shuffle) do not work correctly; it's almost like they are using the last state from the Sonos Application settings.

#### Sonos Observations - Home Assistant UI
The following were observed when starting Spotify playback using the Home Assistant media player interface (specifically the Mini-Media Player):  
- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- Most Transport controls (pause, resume play, next track, previous track, seek, repeat, shuffle, mute, volume up / down, etc) work correctly.
- Some Transport controls (repeat, shuffle) do not work correctly; it's almost like they are using the last state from the Sonos Application settings.
