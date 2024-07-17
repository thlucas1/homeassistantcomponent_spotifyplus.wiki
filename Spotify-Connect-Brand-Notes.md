This document tries to explain why the SpotifyPlus integration can behave erratically for certain device manufacturers.

The SpotifyPlus integration utilizes the [Spotify Web API](https://developer.spotify.com/documentation/web-api) to control the Spotify Connect Player transport, as well as obtain Player state information.  The Spotify Web API is updated correctly with player status information when the player is controlled from the Spotify Desktop, Mobile, or Web Applications.  

Most manufacturers adhere to this standard, and update the Spotify Web API status accordingly; however, there are some manufacturers that don't!  The SpotifyPlus integration can exhibit problems when a manufacturer does not correctly update the Spotify Web API with current status / transport control information for their device(s).

With that said, let's break things down by manufacturer ...

- [Sonos](#sonos)


# Sonos
Sonos behaves eratically when the Sonos Desktop / Mobile player applications are used to control the Sonos device!  

The Sonos Applications utilize the Spotify Embedded SDK (or ESDK) to control the player transport and display status information.  Unfortunately, the Sonos Application does NOT keep the Spotify Web API informed of status updates or transport status!  This causes the SpotifyPlus integration to display the wrong status information, as well as prohibits the control of the Sonos device.

The integration will function normally when used with the various Spotify Applications (e.g. Desktop, Mobile, and Web).