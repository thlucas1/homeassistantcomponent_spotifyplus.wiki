This document tries to explain why the SpotifyPlus integration can behave erratically for certain device manufacturers.

The SpotifyPlus integration utilizes the [Spotify Web API](https://developer.spotify.com/documentation/web-api) to control the Spotify Connect Player transport, as well as obtain Player state information.  The Spotify Web API is updated correctly with player status information when the player is controlled from the Spotify Desktop, Mobile, or Web Applications.  

Most manufacturers adhere to this standard, and update the Spotify Web API status accordingly; however, there are some manufacturers that don't!  The SpotifyPlus integration can exhibit problems when a manufacturer does not correctly update the Spotify Web API with current status / transport control information for their device(s).

With that said, let's break things down by manufacturer ...

- [Sonos](#sonos)


# Sonos
It appears that Sonos does not fully implement the Spotify Connect API correctly, in that the Sonos Desktop Application does NOT keep the Spotify Web API informed of status updates or transport status.

The integration utilizes the [Sonos Controller (or SoCo)](https://soco.readthedocs.io/en/latest/) Python package to interface with the Sonos device.  The SoCo package utilizes the Sonos Control API in its code to access the Sonos device.

Note that the SpotifyPlus integration ONLY processes information from the Sonos device when it is playing Spotify Music Service content.  You will need to use the [Sonos Music Player integration](https://www.home-assistant.io/integrations/sonos/) if you want to control / display content from other Sonos music services.

For best results, it is recommended that you use the Spotify Desktop / Mobile / Web applications to control the Sonos device.  Do not use the Sonos Desktop / Mobile applications, as they do not fully communicate status updates to the Spotify Web API.

### Sonos Limitations
The following are known limitations when using the SpotifyPlus integration with Sonos devices:

- Sonos can play most Spotify media content types via the media browser: playlists, tracks, albums, podcasts.  It seems to have trouble playing Spotify artists and audiobook media content types.  The SpotifyPlus integration handles the artists limitations by issuing a call to the Spotify Web API Get Albums For Artist endpoint, and loading the results to a local queue on the Sonos device for play.  Audiobooks cannot currently be played at this time.

### Sonos Observations
The following are a few things I have noticed while testing the integration with a Sonos Symfonisk device using the Spotify Music Service.

- Things start to get weird whenever the Sonos Desktop Application is used to control the Sonos device.  I believe this is due to the fact that the Sonos Desktop Application does NOT keep the Spotify Web API informed of status updates or transport status.  This causes incorrect information to be returned from the Spotify Web API to the SpotifyPlus integration, which in turn causes incorrect status information to be displayed in the Home Assistant UI.   

- The Spotify Web API PlayerState values for `Shuffle` and `Repeat` can be different than what the Sonos Controller API (SoCo) report for the device.  Sonos uses a `PlayMode` value, which is a combination of the Shuffle and Repeat settings.  I would think that the Spotify Web API would report the same values as the Sonos Controller API for these settings, but that is not the case.  I found that using the Spotify Web API values was more accurate than using the Sonos Controller API values.

#### Sonos Observations - Sonos Desktop Application
The following were observed when starting Spotify playback using the Sonos Desktop Application:  

- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- Some Transport controls (pause, resume play, next track, previous track, seek, mute, volume up / down, etc) work correctly.
- Some Transport controls (repeat, shuffle) do not work as expected.  I think this has something to do with the way Sonos queues tracks for play on the device.

#### Sonos Observations - Spotify Desktop / Web / Mobile Application
The following were observed when starting Spotify playback using the Spotify Desktop Application:  

- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- All Transport controls (pause, resume play, next track, previous track, seek, repeat, shuffle, mute, volume up / down, etc) work correctly.

#### Sonos Observations - Home Assistant UI
The following were observed when starting Spotify playback using the Home Assistant media player interface (specifically the Mini-Media Player):  

- The current song status (e.g. artist / album / track title, cover image, duration, progress, etc) is correct.  
- All Transport controls (pause, resume play, next track, previous track, seek, repeat, shuffle, mute, volume up / down, etc) work correctly when player is controlled by HA or any of the Spotify developed applications.

#### Sonos Observations - Resetting Transport Control
If you find yourself in the situation where the Sonos device cannot be controlled via the Home Assistant media player UI, you can do the following to "reset" Spotify on the Sonos device:  

- restart Home Assistant.
- start the Sonos desktop application.
- select a Spotify playlist and click on `Play Now`; this should start play on the Sonos device.
- click the `Clear Queue` button to clear the Sonos queue; this should stop play on the Sonos device and clear the play queue.
- shut down the Sonos desktop application.
- start the Spotify desktop application (mobile application would probably work too).
- select a Spotify playlist and click on `Play`; this should start play on the Sonos device.
- from a desktop browser, browse to the Home Assistant page that is displaying the SpotifyPlus integration UI.
- power on the SpotifyPlus media player.
- verify that the SpotifyPlus media player UI is displaying the correct information for the content that is playing.
- open the [Spotify Developer Get Playback State](https://developer.spotify.com/documentation/web-api/reference/get-information-about-the-users-current-playback) web page in a new browser tab.
- click on the `Try It` button to retrieve current Spotify Connect Player playback state.
- verify that the result is displaying the correct information for the content that is playing.
