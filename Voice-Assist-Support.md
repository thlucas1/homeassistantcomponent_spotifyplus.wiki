The following section documents the various components that make up the HA Voice Assist support for this integration.  It is not intended to be a guide for how to configure HA Voice Assist itself.  If you are just getting started with HA voice, have a look at the [Home Assistant Voice documentation](https://www.home-assistant.io/voice_control/) to get started.  

Use the following index to get you where you want to be.

- [Intents Index](#intent-index)
- [Common Intent Responses](#common-intent-responses)
- [Common Intent Slot Lists](#common-intent-slot-lists)
- [Common Intent Expansion Rules](#common-intent-expansion-rules)
- [Installing Sentence Templates](#installing-sentence-templates)
- [Exposing SpotifyPlus Media Player Entities](#exposing-spotifyplus-media-player-entities)


# Intents Index
The following voice assist intents are provided by this integration.

* [SpotifyPlusFavoriteAlbumAdd](#spotifyplusfavoritealbumadd)
* [SpotifyPlusFavoriteAlbumRemove](#spotifyplusfavoritealbumremove)
* [SpotifyPlusFavoriteArtistAdd](#spotifyplusfavoriteartistadd)
* [SpotifyPlusFavoriteArtistRemove](#spotifyplusfavoriteartistremove)
* [SpotifyPlusFavoriteAudiobookAdd](#spotifyplusfavoriteaudiobookadd)
* [SpotifyPlusFavoriteAudiobookRemove](#spotifyplusfavoriteaudiobookremove)
* [SpotifyPlusFavoritePlaylistAdd](#spotifyplusfavoriteplaylistadd)
* [SpotifyPlusFavoritePlaylistRemove](#spotifyplusfavoriteplaylistremove)
* [SpotifyPlusFavoritePodcastAdd](#spotifyplusfavoritepodcastadd)
* [SpotifyPlusFavoritePodcastRemove](#spotifyplusfavoritepodcastremove)
* [SpotifyPlusFavoritePodcastEpisodeAdd](#spotifyplusfavoritepodcastepisodeadd)
* [SpotifyPlusFavoritePodcastEpisodeRemove](#spotifyplusfavoritepodcastepisoderemove)
* [SpotifyPlusFavoriteTrackAdd](#spotifyplusfavoritetrackadd)
* [SpotifyPlusFavoriteTrackRemove](#spotifyplusfavoritetrackremove)
* [SpotifyPlusGetInfoArtistBio](#spotifyplusgetinfoartistbio)
* [SpotifyPlusNowPlayingInfoArtistBio](#spotifyplusnowplayinginfoartistbio)
* [SpotifyPlusNowPlayingInfoAudiobook](#spotifyplusnowplayinginfoaudiobook)
* [SpotifyPlusNowPlayingInfoPodcast](#spotifyplusnowplayinginfopodcast)
* [SpotifyPlusNowPlayingInfoTrack](#spotifyplusnowplayinginfotrack)
* [SpotifyPlusPlayerMediaPause](#spotifyplusplayermediapause)
* [SpotifyPlusPlayerMediaResume](#spotifyplusplayermediaresume)
* [SpotifyPlusPlayerMediaSkipNext](#spotifyplusplayermediaskipnext)
* [SpotifyPlusPlayerMediaSkipPrevious](#spotifyplusplayermediaskipprevious)
* [SpotifyPlusPlayerMediaSkipStart](#spotifyplusplayermediaskipstart)
* [SpotifyPlusPlayerSetRepeatMode](#spotifyplusplayersetrepeatmode)
* [SpotifyPlusPlayerSetShuffleMode](#spotifyplusplayersetshufflemode)
* [SpotifyPlusPlayerSetVolumeLevel](#spotifyplusplayersetvolumelevel)
* [SpotifyPlusPlayerTransferPlayback](#spotifyplusplayertransferplayback)
* [SpotifyPlusSearchPlayArtistAlbum](#spotifyplussearchplayartistalbum)
* [SpotifyPlusSearchPlayPlaylist](#spotifyplussearchplayplaylist)
* [SpotifyPlusVolumeDown](#spotifyplusvolumedown)
* [SpotifyPlusVolumeMuteOff](#spotifyplusvolumemuteoff)
* [SpotifyPlusVolumeMuteOn](#spotifyplusvolumemuteon)
* [SpotifyPlusVolumeSetStep](#spotifyplusvolumesetstep)
* [SpotifyPlusVolumeUp](#spotifyplusvolumeup)

_end of intents index_


## SpotifyPlusFavoriteAlbumAdd
Adds the currently playing track albumSpotify user albumorites.

__How it Works__  
This intent calls the [Save Album Favorites](./Services-Provided#save-album-favorites) service to add the currently playing track album to the users' Spotify album favorites.

__Sentence Definitions__
  - `add spotify album [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify album to favorites"
    - "add spotify album favorite"

  - `add spotify album [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify album favorite on player spotify premium"
    - "add spotify album favorite on spotify premium player"

  - `add spotify album [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify album favorite in the Office area"
    - "add spotify album favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `album_title` - Album name.  
    Example: `{text=Unseen: The Lion And The Lamb (Deluxe Edition), value=""}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_album`](#nowplaying_no_media_album-response) - if media player is not playing media that contains track album information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteAlbumRemove
Removes the currently playing track album from Spotify user album favorites.

__How it Works__  
This intent calls the [Remove Album Favorites](./Services-Provided#remove-album-favorites) service to remove the currently playing track album from the users' Spotify album favorites.

__Sentence Definitions__
  - `remove spotify album [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify album from favorites"
    - "remove spotify album favorite"

  - `remove spotify album [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify album favorite on player spotify premium"
    - "remove spotify album favorite on spotify premium player"

  - `remove spotify album [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify album favorite in the Office area"
    - "remove spotify album favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `album_title` - Album name.  
    Example: `{text=Unseen: The Lion And The Lamb (Deluxe Edition), value=""}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_album`](#nowplaying_no_media_album-response) - if media player is not playing media that contains track album information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteArtistAdd
Adds the currently playing track artist to Spotify user artist favorites.

__How it Works__  
This intent calls the [Follow Artists](./Services-Provided#follow-artists) service to add the currently playing track artist to the users' Spotify artist favorites.

__Sentence Definitions__
  - `add spotify artist [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify artist to favorites"
    - "add spotify artist favorite"

  - `add spotify artist [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify artist favorite on player spotify premium"
    - "add spotify artist favorite on spotify premium player"

  - `add spotify artist [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify artist favorite in the Office area"
    - "add spotify artist favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_artist`](#nowplaying_no_media_artist-response) - if media player is not playing media that contains track artist information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteArtistRemove
Removes the currently playing track artist from Spotify user artist favorites.

__How it Works__  
This intent calls the [Unfollow Artists](./Services-Provided#unfollow-artists) service to remove the currently playing track artist from the users' Spotify artist favorites.

__Sentence Definitions__
  - `remove spotify artist [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify artist from favorites"
    - "remove spotify artist favorite"

  - `remove spotify artist [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify artist favorite on player spotify premium"
    - "remove spotify artist favorite on spotify premium player"

  - `remove spotify artist [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify artist favorite in the Office area"
    - "remove spotify artist favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_artist`](#nowplaying_no_media_artist-response) - if media player is not playing media that contains track artist information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteAudiobookAdd
Adds the currently playing audiobook to Spotify user audiobook favorites.

__How it Works__  
This intent calls the [Save Audiobook Favorites](./Services-Provided#save-audiobook-favorites) service to add the currently playing audiobook to the users' Spotify audiobook favorites.

__Sentence Definitions__
  - `add spotify (audiobook|audio book|book) [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify audiobook to favorites"
    - "add spotify audiobook favorite"

  - `add spotify (audiobook|audio book|book) [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify audiobook favorite on player spotify premium"
    - "add spotify audiobook favorite on spotify premium player"

  - `add spotify (audiobook|audio book|book) [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify audiobook favorite in the Office area"
    - "add spotify audiobook favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `audiobook_title` - Audiobook name and URI value. 
    Example: `{text=The Elfstones of Shannara, value=spotify:show:74aydHJKgYz3AIq3jjBSv1}`

  - `audiobook_url` - External url that contains more information about the specified audiobook.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/74aydHJKgYz3AIq3jjBSv1}`

  - `author_title` - Audiobook author name. 
    Example: `{text=Terry Brooks, value=}`

  - `chapter_title` - Audiobook chapter name and URI value. 
    Example: `{text=Chapter 5, value=spotify:episode:3npL6aA9rshrP85Gl1EK1V}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_audiobook`](#nowplaying_no_media_audiobook-response) - if media player is not playing media that contains audiobook information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteAudiobookRemove
Removes the currently playing audiobook from Spotify user audiobook favorites.

__How it Works__  
This intent calls the [Remove Audiobook Favorites](./Services-Provided#remove-audiobook-favorites) service to remove the currently playing audiobook from the users' Spotify audiobook favorites.

__Sentence Definitions__
  - `remove spotify (audiobook|audio book|book) [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify audiobook from favorites"
    - "remove spotify audiobook favorite"

  - `remove spotify (audiobook|audio book|book) [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify audiobook favorite on player spotify premium"
    - "remove spotify audiobook favorite on spotify premium player"

  - `remove spotify (audiobook|audio book|book) [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify audiobook favorite in the Office area"
    - "remove spotify audiobook favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `audiobook_title` - Audiobook name and URI value. 
    Example: `{text=The Elfstones of Shannara, value=spotify:show:74aydHJKgYz3AIq3jjBSv1}`

  - `audiobook_url` - External url that contains more information about the specified audiobook.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/74aydHJKgYz3AIq3jjBSv1}`

  - `author_title` - Audiobook author name. 
    Example: `{text=Terry Brooks, value=}`

  - `chapter_title` - Audiobook chapter name and URI value. 
    Example: `{text=Chapter 5, value=spotify:episode:3npL6aA9rshrP85Gl1EK1V}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_audiobook`](#nowplaying_no_media_audiobook-response) - if media player is not playing media that contains audiobook information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePlaylistAdd
Adds the currently playing playlist to Spotify user playlist favorites.

__How it Works__  
This intent calls the [Follow Playlist](./Services-Provided#follow-playlist) service to add the currently playing playlist to the users' Spotify playlist favorites.

 If the currently playing playlist contains Spotify generated content (e.g. "Daily Mix 01", artist radio, or other "Made For You" variants), then the playlist name will show as "`Spotify Algorithmic Playlist`".  This is due to the fact that the Spotify Web Services API does not allow the playlist information to be queried.

__Sentence Definitions__
  - `add spotify playlist [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify playlist to favorites"
    - "add spotify playlist favorite"

  - `add spotify playlist [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify playlist favorite on player spotify premium"
    - "add spotify playlist favorite on spotify premium player"

  - `add spotify playlist [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify playlist favorite in the Office area"
    - "add spotify playlist favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `playlist_title` - Playlist name and URI value.  
    Example: `{???}`

  - `playlist_url` - External url that contains more information about the playlist.  
    Example: `{???}`

  - `public` - True if playlist will be included in user's public playlists, false to remain private.  
    Example: `{???}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_playlist`](#nowplaying_no_media_playlist-response) - if media player is not playing media that contains playlist information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePlaylistRemove
Removes the currently playing playlist from Spotify user playlist favorites.

__How it Works__  
This intent calls the [Unfollow Playlist](./Services-Provided#unfollow-playlist) service to remove the currently playing playlist from the users' Spotify playlist favorites.

 If the currently playing playlist contains Spotify generated content (e.g. "Daily Mix 01", artist radio, or other "Made For You" variants), then the playlist name will show as "`Spotify Algorithmic Playlist`".  This is due to the fact that the Spotify Web Services API does not allow the playlist information to be queried.

__Sentence Definitions__
  - `remove spotify playlist [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify playlist from favorites"
    - "remove spotify playlist favorite"

  - `remove spotify playlist [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify playlist favorite on player spotify premium"
    - "remove spotify playlist favorite on spotify premium player"

  - `remove spotify playlist [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify playlist favorite in the Office area"
    - "remove spotify playlist favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `playlist_title` - Playlist name and URI value.  
    Example: `{???}`

  - `playlist_url` - External url that contains more information about the playlist.  
    Example: `{???}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_playlist`](#nowplaying_no_media_playlist-response) - if media player is not playing media that contains playlist information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePodcastAdd
Adds the currently playing podcast show to Spotify user podcast show favorites.

__How it Works__  
This intent calls the [Save Show Favorites](./Services-Provided#save-show-favorites) service to add the currently playing podcast show to the users' Spotify podcast show favorites.

__Sentence Definitions__
  - `add spotify (podcast|pod cast|show) [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify podcast to favorites"
    - "add spotify podcast favorite"

  - `add spotify (podcast|pod cast|show) [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify podcast favorite on player spotify premium"
    - "add spotify podcast favorite on spotify premium player"

  - `add spotify (podcast|pod cast|show) [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify podcast favorite in the Office area"
    - "add spotify podcast favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `podcast_title` - Podcast show name and URI value.  
    Example: `{text=Armchair Expert with Dax Shepard, value=spotify:show:6kAsbP8pxwaU2kPibKTuHE}`

  - `podcast_url` - External url that contains more information about the specified podcast show.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/6kAsbP8pxwaU2kPibKTuHE}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_podcast`](#nowplaying_no_media_podcast-response) - if media player is not playing media that contains podcast information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePodcastRemove
Removes the currently playing podcast show from Spotify user podcast show favorites.

__How it Works__  
This intent calls the [Remove Show Favorites](./Services-Provided#remove-show-favorites) service to remove the currently playing podcast show from the users' Spotify podcast show favorites.

__Sentence Definitions__
  - `remove spotify (podcast|pod cast|show) [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify podcast from favorites"
    - "remove spotify podcast favorite"

  - `remove spotify (podcast|pod cast|show) [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify podcast favorite on player spotify premium"
    - "remove spotify podcast favorite on spotify premium player"

  - `remove spotify (podcast|pod cast|show) [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify podcast favorite in the Office area"
    - "remove spotify podcast favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `podcast_title` - Podcast show name and URI value.  
    Example: `{text=Armchair Expert with Dax Shepard, value=spotify:show:6kAsbP8pxwaU2kPibKTuHE}`

  - `podcast_url` - External url that contains more information about the specified podcast show.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/6kAsbP8pxwaU2kPibKTuHE}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_podcast`](#nowplaying_no_media_podcast-response) - if media player is not playing media that contains podcast information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePodcastEpisodeAdd
Adds the currently playing podcast show episode to Spotify user podcast show episode favorites.

__How it Works__  
This intent calls the [Save Episode Favorites](./Services-Provided#save-episode-favorites) service to add the currently playing podcast show episode to the users' Spotify podcast show episode favorites.

__Sentence Definitions__
  - `add spotify (podcast|pod cast|show) episode [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify podcast episode to favorites"
    - "add spotify podcast episode favorite"

  - `add spotify (podcast|pod cast|show) episode [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify podcast episode favorite on player spotify premium"
    - "add spotify podcast episode favorite on spotify premium player"

  - `add spotify (podcast|pod cast|show) episode [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify podcast episode favorite in the Office area"
    - "add spotify podcast episode favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `podcast_title` - Podcast show name and URI value.  
    Example: `{text=Armchair Expert with Dax Shepard, value=spotify:show:6kAsbP8pxwaU2kPibKTuHE}`

  - `podcast_url` - External url that contains more information about the specified podcast show.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/6kAsbP8pxwaU2kPibKTuHE}`

  - `episode_title` - Podcast episode name and URI value. 
    Example: `{text=Wyatt & Kurt Russell, value=spotify:episode:3F97boSWlXi8OzuhWClZHQ}`

  - `episode_url` - External url that contains more information about the podcast episode.  
    Example: `{text=Spotify, value=https://open.spotify.com/episode/3F97boSWlXi8OzuhWClZHQ}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_podcast`](#nowplaying_no_media_podcast-response) - if media player is not playing media that contains podcast information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoritePodcastEpisodeRemove
Removes the currently playing podcast show episode from Spotify user podcast show episode favorites.

__How it Works__  
This intent calls the [Remove Episode Favorites](./Services-Provided#remove-episoew-favorites) service to remove the currently playing podcast show episode from the users' Spotify podcast show episode favorites.

__Sentence Definitions__
  - `remove spotify (podcast|pod cast|show) episode [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify podcast episode from favorites"
    - "remove spotify podcast episode favorite"

  - `remove spotify (podcast|pod cast|show) episode [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify podcast episode favorite on player spotify premium"
    - "remove spotify podcast episode favorite on spotify premium player"

  - `remove spotify (podcast|pod cast|show) episode [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify podcast episode favorite in the Office area"
    - "remove spotify podcast episode favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `podcast_title` - Podcast show name and URI value.  
    Example: `{text=Armchair Expert with Dax Shepard, value=spotify:show:6kAsbP8pxwaU2kPibKTuHE}`

  - `podcast_url` - External url that contains more information about the specified podcast show.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/6kAsbP8pxwaU2kPibKTuHE}`

  - `episode_title` - Podcast episode name and URI value. 
    Example: `{text=Wyatt & Kurt Russell, value=spotify:episode:3F97boSWlXi8OzuhWClZHQ}`

  - `episode_url` - External url that contains more information about the podcast episode.  
    Example: `{text=Spotify, value=https://open.spotify.com/episode/3F97boSWlXi8OzuhWClZHQ}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_podcast`](#nowplaying_no_media_podcast-response) - if media player is not playing media that contains podcast information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteTrackAdd
Adds the currently playing track to Spotify user track favorites.

__How it Works__  
This intent calls the [Save Track Favorites](./Services-Provided#save-track-favorites) service to add the currently playing track to the users' Spotify track favorites.

__Sentence Definitions__
  - `add spotify (track|song) [to|2] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "add spotify track to favorites"
    - "add spotify track favorite"

  - `add spotify (track|song) [to|2] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "add spotify track favorite on player spotify premium"
    - "add spotify track favorite on spotify premium player"

  - `add spotify (track|song) [to|2] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "add spotify track favorite in the Office area"
    - "add spotify track favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `track_title` - Track name and URI value.  
    Example: `{text=I Need You, value=spotify:track:6zd8T1PBe9JFHmuVnurdRp}`

  - `track_url` - External url that contains more information about the track.  
    Example: `{text=Spotify, value=https://open.spotify.com/track/6zd8T1PBe9JFHmuVnurdRp}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_track`](#nowplaying_no_media_track-response) - if media player is not playing media that contains track information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusFavoriteTrackRemove
Removes the currently playing track from Spotify user track favorites.

__How it Works__  
This intent calls the [Remove Track Favorites](./Services-Provided#remove-track-favorites) service to remove the currently playing track from the users' Spotify track favorites.

__Sentence Definitions__
  - `remove spotify (track|song) [from] (favorite|favorites)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "remove spotify track from favorites"
    - "remove spotify track favorite"

  - `remove spotify (track|song) [from] (favorite|favorites) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "remove spotify track favorite on player spotify premium"
    - "remove spotify track favorite on spotify premium player"

  - `remove spotify (track|song) [from] (favorite|favorites) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "remove spotify track favorite in the Office area"
    - "remove spotify track favorite in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `track_title` - Track name and URI value.  
    Example: `{text=I Need You, value=spotify:track:6zd8T1PBe9JFHmuVnurdRp}`

  - `track_url` - External url that contains more information about the track.  
    Example: `{text=Spotify, value=https://open.spotify.com/track/6zd8T1PBe9JFHmuVnurdRp}`

__Responses__
  - `default` - if operation was successful.  
  Use slot keys to convey more details (see the YAML file for this intent for an example).

  - [`nowplaying_no_media_track`](#nowplaying_no_media_track-response) - if media player is not playing media that contains track information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusGetInfoArtistBio
Get Spotify artist bio information for the specified artist name.  
Up to 400 characters of information are returned (if bio was found).

__How it Works__  
This intent calls the [Search Artists](./Services-Provided#search-artists) service to find a matching artist.  
It then calls the [Get Artist Info](./Services-Provided#get-artist-info) service to retrieve bio information about the artist.

__Sentence Definitions__
  - `[get] spotify artist (info|information|details|bio) [for|4] {artist_name}`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify artist info for Phil Wickham"
    - "get spotify artist info for Phil Wickham"

  - `[get] spotify artist (info|information|details|bio) [for|4] {artist_name} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "get spotify artist info for Phil Wickham on player spotify premium"
    - "get spotify artist info for Phil Wickham on spotify premium player"

  - `[get] spotify artist (info|information|details|bio) [for|4] {artist_name} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "get spotify artist info for Phil Wickham in the Office area"
    - "get spotify artist info for Phil Wickham in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `artist_name` - Artist name search criteria, resolved from the conversation input.  The [`artist_name` slot list](#artist_name-slot-list) contains the allowed phrases (wildcard).  
    Example: `{value=Phil Wickham, text=Phil Wickham}`

  - `artist_bio` - Artist bio information; only returned if artist information contains a bio.  
    Example: `{text=Phil Wickham is a GRAMMY nominated artist ... value=}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Phil Wickham, value=spotify:artist:5d1JhBfyb58upMXCZOdbQu}`

  - `artist_url` - External url that contains more information about the specified artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/5d1JhBfyb58upMXCZOdbQu}`

__Responses__
  - [`get_info_artist_bio`](#get_info_artist_bio-response) - if intent returned the requested information.

  - [`nowplaying_no_media_artist`](#spotify_no_artist_info-response) - if media player is not playing media that contains Artist information.

  - [`spotify_no_artist_info`](#spotify_no_artist_info-response) - if Spotify artist bio information was not found for the artist.

_end of intent topic_


## SpotifyPlusNowPlayingInfoArtistBio
Gets Spotify artist bio information for the currently playing track.  
Up to 400 characters of information are returned (if bio was found).

__How it Works__  
This intent calls the [Get Artist Info](./Services-Provided#get-artist-info) service to retrieve bio information about the currently playing track artist.

__Sentence Definitions__
  - `[get] spotify [nowplaying|now playing] artist (info|information|details|bio)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify nowplaying artist info"
    - "spotify artist info"
    - "get spotify artist info"

  - `[get] spotify [nowplaying|now playing] artist (info|information|details|bio) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "get spotify artist info on player spotify premium"
    - "get spotify artist info on spotify premium player"

  - `[get] spotify [nowplaying|now playing] artist (info|information|details|bio) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "get spotify artist info in the Office area"
    - "get spotify artist info in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `artist_bio` - Artist bio information; only returned if artist information contains a bio.  
    Example: `{text=Phil Wickham is a GRAMMY nominated artist ... value=}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Phil Wickham, value=spotify:artist:5d1JhBfyb58upMXCZOdbQu}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/5d1JhBfyb58upMXCZOdbQu}`

__Responses__
  - [`get_info_artist_bio`](#get_info_artist_bio-response) - if intent returned the requested information.

  - [`nowplaying_no_media_artist`](#spotify_no_artist_info-response) - if media player is not playing media that contains Artist information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

  - [`spotify_no_artist_info`](#spotify_no_artist_info-response) - if Spotify artist bio information was not found for the artist.

_end of intent topic_


## SpotifyPlusNowPlayingInfoAudiobook
Gets Spotify information for the currently playing audiobook chapter.  

__How it Works__  
This intent queries exposed media player attributes that contain information about the currently playing audiobook.

__Sentence Definitions__
  - `[get] spotify [nowplaying|now playing] (audiobook|audio book|book) (info|information|details)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify nowplaying audiobook info"
    - "spotify audiobook info"
    - "get spotify audiobook info"

  - `[get] spotify [nowplaying|now playing] (audiobook|audio book|book) (info|information|details) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "get spotify audiobook info on player spotify premium"
    - "get spotify audiobook info on spotify premium player"

  - `[get] spotify [nowplaying|now playing] (audiobook|audio book|book) (info|information|details) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "get spotify audiobook info in the Office area"
    - "get spotify audiobook info in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `audiobook_title` - Audiobook name and URI value. 
    Example: `{text=The Elfstones of Shannara, value=spotify:show:74aydHJKgYz3AIq3jjBSv1}`

  - `audiobook_url` - External url that contains more information about the specified audiobook.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/74aydHJKgYz3AIq3jjBSv1}`

  - `author_title` - Audiobook author name. 
    Example: `{text=Terry Brooks, value=}`

  - `chapter_title` - Audiobook chapter name and URI value. 
    Example: `{text=Chapter 5, value=spotify:episode:3npL6aA9rshrP85Gl1EK1V}`

__Responses__
  - [`nowplaying_info_audiobook`](#nowplaying_info_audiobook-response) - if media player is playing media that contains Audiobook information.

  - [`nowplaying_no_media_audiobook`](#nowplaying_no_media_audiobook-response) - if media player is not playing media that contains Audiobook information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusNowPlayingInfoPodcast
Gets Spotify information for the currently playing podcast episode.  

__How it Works__  
This intent queries exposed media player attributes that contain information about the currently playing podcast episode.

__Sentence Definitions__
  - `[get] spotify [nowplaying|now playing] (podcast|pod cast|show) (info|information|details)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify nowplaying podcast info"
    - "spotify podcast info"
    - "get spotify podcast info"

  - `[get] spotify [nowplaying|now playing] (podcast|pod cast|show) (info|information|details) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "get spotify podcast info on player spotify premium"
    - "get spotify podcast info on spotify premium player"

  - `[get] spotify [nowplaying|now playing] (podcast|pod cast|show) (info|information|details) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "get spotify podcast info in the Office area"
    - "get spotify podcast info in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `podcast_title` - Podcast show name and URI value.  
    Example: `{text=Armchair Expert with Dax Shepard, value=spotify:show:6kAsbP8pxwaU2kPibKTuHE}`

  - `podcast_url` - External url that contains more information about the specified podcast show.  
    Example: `{text=Spotify, value=https://open.spotify.com/show/6kAsbP8pxwaU2kPibKTuHE}`

  - `episode_title` - Podcast episode name and URI value. 
    Example: `{text=Wyatt & Kurt Russell, value=spotify:episode:3F97boSWlXi8OzuhWClZHQ}`

  - `episode_url` - External url that contains more information about the podcast episode.  
    Example: `{text=Spotify, value=https://open.spotify.com/episode/3F97boSWlXi8OzuhWClZHQ}`

__Responses__
  - [`nowplaying_info_podcast`](#nowplaying_info_podcast-response) - if media player is playing media that contains podcast information.

  - [`nowplaying_no_media_podcast`](#nowplaying_no_media_podcast-response) - if media player is not playing media that contains podcast information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusNowPlayingInfoTrack
Gets Spotify information for the currently playing track.  

__How it Works__  
This intent calls the [Get Track](./Services-Provided#get-track) service to retrieve information about the currently playing track.

__Sentence Definitions__
  - `[get] spotify [nowplaying|now playing] (track|song|music) (info|information|details)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify nowplaying track info"
    - "spotify track info"
    - "get spotify track info"

  - `[get] spotify [nowplaying|now playing] (track|song|music) (info|information|details) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "get spotify track info on player spotify premium"
    - "get spotify track info on spotify premium player"

  - `[get] spotify [nowplaying|now playing] (track|song|music) (info|information|details) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "get spotify track info in the Office area"
    - "get spotify track info in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `album_title` - Album name and URI value.  
    Example: `{text=Unseen: The Lion And The Lamb (Deluxe Edition), value=spotify:album:0LhYYU14RU6IPQ9vVMu3Yk}`

  - `album_url` - External url that contains more information about the album.  
    Example: `{text=Spotify, value=https://open.spotify.com/album/0LhYYU14RU6IPQ9vVMu3Yk}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `track_title` - Track name and URI value.  
    Example: `{text=I Need You, value=spotify:track:6zd8T1PBe9JFHmuVnurdRp}`

  - `track_url` - External url that contains more information about the track.  
    Example: `{text=Spotify, value=https://open.spotify.com/track/6zd8T1PBe9JFHmuVnurdRp}`

__Responses__
  - [`nowplaying_info_track`](#nowplaying_info_track-response) - if media player is playing media that contains track information.

  - [`nowplaying_no_media_track`](#nowplaying_no_media_track-response) - if media player is not playing media that contains track information.

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerMediaPause
Pause media play for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Media Pause](./Services-Provided#player-media-pause) service.

__Sentence Definitions__
  - `spotify (pause|stop) [[<the>] (track|song)]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify pause"
    - "spotify pause track"
    - "spotify pause the track"
    - "spotify pause song"
    - "spotify pause the song"
    - "spotify stop"
    - "spotify stop track"
    - "spotify stop the track"
    - "spotify stop song"
    - "spotify stop the song"

  - `spotify (pause|stop) [<the>] (track|song) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify pause track on player spotify premium"
    - "spotify pause track on spotify premium player"

  - `spotify (pause|stop) [<the>] (track|song) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify pause track in the Office area"
    - "spotify pause track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

__Responses__
  - `default_no_player` "Okay, Spotify paused the track on default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify paused the track on named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify paused the track in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`.

_end of intent topic_


## SpotifyPlusPlayerMediaResume
Resume media play for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Media Resume](./Services-Provided#player-media-resume) service.

__Sentence Definitions__
  - `spotify (resume|start) [[<the>] (play[er]|track|song)]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify resume"
    - "spotify resume play"
    - "spotify resume player"
    - "spotify resume track"
    - "spotify resume song"
    - "spotify start"
    - "spotify start track"
    - "spotify start song"
    - "spotify start player"
    - "spotify start play"

  - `spotify (resume|start) [<the>] (play[er]|track|song) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify resume song on player spotify premium"
    - "spotify resume play on spotify premium player"

  - `spotify (resume|start) [<the>] (play[er]|track|song) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify resume track in the Office area"
    - "spotify resume track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

__Responses__
  - `default_no_player` "Okay, Spotify resumed play on default player \"{{ slots.target_player.text }}\"."

  - `default_by_name` "Okay, Spotify resumed play on named player \"{{ slots.target_player.text }}\"."

  - `default_by_area` "Okay, Spotify resumed play in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `paused`, `off`, `on`, `idle`, `unknown`.

_end of intent topic_


## SpotifyPlusPlayerMediaSkipNext
Skips to next track in the user's queue for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Media Skip Next](./Services-Provided#player-media-skip-next) service.

__Sentence Definitions__
  - `spotify ([play] [<the>] next|skip|skip (to|2) [<the>] next) (track|song)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify next track"
    - "spotify next song"
    - "spotify play next track"
    - "spotify play next song"
    - "spotify play the next track"
    - "spotify play the next song"
    - "spotify skip to next track"
    - "spotify skip to next song"
    - "spotify skip to the next song"
    - "spotify skip track"
    - "spotify skip song"

  - `spotify [play] [<the>] (next|skip|skip (to|2) [<the>] next) (track|song) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify next track on player spotify premium"
    - "spotify next track on spotify premium player"

  - `spotify [play] [<the>] (next|skip|skip (to|2) [<the>] next) (track|song) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify next track in the Office area"
    - "spotify next track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

__Responses__
  - `default_no_player` "Okay, Spotify skipped to next track on default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify skipped to next track on named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify skipped to next track in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerMediaSkipPrevious
Skips to previous track in the user's queue for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Media Skip Previous](./Services-Provided#player-media-skip-previous) service.

__Sentence Definitions__
  - `spotify ([play] [<the>] previous|skip|skip (to|2) [<the>] previous) (track|song)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify previous track"
    - "spotify previous song"
    - "spotify play previous track"
    - "spotify play previous song"
    - "spotify play the previous track"
    - "spotify play the previous song"
    - "spotify skip to previous track"
    - "spotify skip to previous song"
    - "spotify skip to the previous song"

  - `spotify [play] [<the>] (previous|skip|skip (to|2) [<the>] previous) (track|song) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify previous track on player spotify premium"
    - "spotify previous track on spotify premium player"

  - `spotify [play] [<the>] (previous|skip|skip (to|2) [<the>] previous) (track|song) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify previous track in the Office area"
    - "spotify previous track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

__Responses__
  - `default_no_player` "Okay, Spotify skipped to previous track on default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify skipped to previous track on named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify skipped to previous track in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerMediaSkipStart
Restarts the currently playing track for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Media Seek](./Services-Provided#player-media-seek) service with a position value of zero to restart the track.

__Sentence Definitions__
  - `spotify (restart|skip (to|2) [<the>] start of [<the>]) (track|song)`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify restart track"
    - "spotify restart song"
    - "spotify skip to start of track"
    - "spotify skip to the start of the song"

  - `spotify (restart|skip (to|2) [<the>] start of [<the>]) (track|song) <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify restart track on player spotify premium"
    - "spotify restart track on spotify premium player"

  - `spotify (restart|skip (to|2) [<the>] start of [<the>]) (track|song) <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify restart track in the Office area"
    - "spotify restart track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

__Responses__
  - `default_no_player` "Okay, Spotify restarted the track on default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify restarted the track on named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify restarted the track in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerSetRepeatMode
Set repeat mode for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Set Repeat Mode](./Services-Provided#player-set-repeat-mode) service.

__Sentence Definitions__
  - `spotify repeat [mode] {player_repeat_mode}`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify repeat on"
    - "spotify repeat track"
    - "spotify repeat 1 track"
    - "spotify repeat single track"
    - "spotify repeat context"
    - "spotify repeat all"
    - "spotify repeat all tracks"
    - "spotify repeat list"
    - "spotify repeat off"
    - "spotify repeat disabled"

  - `spotify repeat [mode] {player_repeat_mode} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify repeat track for player spotify premium"
    - "spotify repeat track for spotify premium player"

  - `spotify repeat [mode] {player_repeat_mode} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify repeat track in the Office area"
    - "spotify repeat track in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `player_repeat_mode` - The repeat mode to set.  The [`player_repeat_mode` slot list](#player_repeat_mode-slot-list) contains the allowed phrases.  
    Example: `{value=off, text=disabled}`

__Responses__
  - `default_by_name` "Okay, Spotify repeat mode is \"{{ slots.player_repeat_mode.text }}\" for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify repeat mode is \"{{ slots.player_repeat_mode.text }}\" in the \"{{ slots.target_player.text }}\" area."
  
  - `default_no_player` "Okay, Spotify repeat mode is \"{{ slots.player_repeat_mode.text }}\" for default player \"{{ slots.target_player.text }}\"."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerSetShuffleMode
Set shuffle mode for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Set Shuffle Mode](./Services-Provided#player-set-shuffle-mode) service.

__Sentence Definitions__
  - `spotify shuffle [mode] {player_shuffle_mode}`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify shuffle mode on"
    - "spotify shuffle mode off"
    - "spotify shuffle on"
    - "spotify shuffle off"
    - "spotify shuffle enabled"
    - "spotify shuffle disabled"

  - `spotify shuffle [mode] {player_shuffle_mode} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify shuffle mode on for player spotify premium"
    - "spotify shuffle mode on for spotify premium player"

  - `spotify shuffle [mode] {player_shuffle_mode} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify shuffle mode on in the Office area"
    - "spotify shuffle mode on in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `player_shuffle_mode` - The shuffle mode to set.  The [`player_shuffle_mode` slot list](#player_shuffle_mode-slot-list) contains the allowed phrases.  
    Example: `{value=off, text=disabled}`

__Responses__
  - `default_no_player` "Okay, Spotify shuffle mode is \"{{ slots.player_shuffle_mode.text }}\" for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify shuffle mode is \"{{ slots.player_shuffle_mode.text }}\" for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify shuffle mode is \"{{ slots.player_shuffle_mode.text }}\" in the \"{{ slots.target_player.text }}\" area."

  - [`player_not_playing_media`](#player_not_playing_media-response) - if media player state is not one of the following: `playing`, `paused`.

_end of intent topic_


## SpotifyPlusPlayerSetVolumeLevel
Set volume level for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Player Set Volume Level](./Services-Provided#player-set-volume-level) service.

__Sentence Definitions__
  - `[set] spotify volume [level] [to|2] {player_volume_level_pct} [percent|%]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify volume level to 10 percent"
    - "spotify volume level to 10 %"
    - "spotify volume level 10 percent"
    - "spotify volume 10 percent"
    - "set spotify volume 10"

  - `[set] spotify volume [level] [to|2] {player_volume_level_pct} [percent|%] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "set spotify volume 10 percent for player spotify premium"
    - "set spotify volume 10 percent for spotify premium player"

  - `[set] spotify volume [level] [to|2] {player_volume_level_pct} [percent|%] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "set spotify volume 10 percent in the Office area"
    - "set spotify volume 10 percent in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `player_volume_level_pct` - The volume level percentage to set.  The [`player_volume_level_pct` slot list](#player_volume_level_pct-slot-list) contains the allowed range.  
    Example: `{value=6, text=6}`

__Responses__
  - `default_no_player` "Okay, Spotify volume level set to \"{{ slots.player_volume_level_pct.text }}\" for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume level set to \"{{ slots.player_volume_level_pct.text }}\" for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume level set to \"{{ slots.player_volume_level_pct.text }}\" in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusPlayerTransferPlayback
Transfer playback to another Spotify Connect device name.

__How it Works__  
This intent calls the [Player Transfer Playback](./Services-Provided#player-transfer-playback) service to transfer playback to the specified device name.

__Sentence Definitions__
  - `spotify transfer playback [to] [device] {spotifyplus_device_names:device_name}`
  - `spotify transfer playback [to] [device] {device_name}`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify transfer playback to device Bose-ST10-1"
    - "spotify transfer playback to Bose-ST10-1"
    - "spotify transfer playback Bose-ST10-1"

  - `spotify transfer playback [to] [device] {spotifyplus_device_names:device_name} <on_spotifyplus_player_name>`
  - `spotify transfer playback [to] [device] {device_name} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify transfer playback to Bose-ST10-1 for player spotify premium"

  - `spotify transfer playback [to] [device] {spotifyplus_device_names:device_name} <in_spotifyplus_player_area>`
  - `spotify transfer playback [to] [device] {device_name} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify transfer playback to Bose-ST10-1 in the Office area"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `device_name` - The name of the Spotify Connect Player device this command is targeting.    The [`device_name` slot list](#device_name-slot-list) contains the allowed phrases (wildcard). The [`spotifyplus_device_names` slot list](#spotifyplus_device_names-slot-list) is also used for a pre-defined list of source device names and their aliases.  
    Example: `{value=Bose-ST10-1, text=Bose-ST10-1}`  (freeform)  
    Example: `{value=Bose-ST10-1, text=bose 1}`  (slot list)  

__Responses__
  - `default_no_player` "Okay, playback transferred to device \"{{ slots.device_name.text }}\", for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, playback transferred to device \"{{ slots.device_name.text }}\", for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, playback transferred to device \"{{ slots.device_name.text }}\", in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusSearchPlayArtistAlbum
Searches the Spotify catalog for an album name by a specific artist, and starts playing it if found.

__How it Works__  
This intent calls the [Search Albums](./Services-Provided#search-albums) service to search for the specified album name.  If found, it then calls the [Player Media Play Context](./Services-Provided#player-media-play-context) service to play the first match returned.

__Sentence Definitions__
  - `spotify play artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name}`
  - `play spotify artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name}`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify play artist album Take Everything by artist Seventh Day Slumber"
    - "play spotify artist album Take Everything by artist Seventh Day Slumber"

  - `spotify play artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name} <on_spotifyplus_player_name>`
  - `play spotify artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify play artist album Take Everything by artist Seventh Day Slumber on player spotify premium"
    - "play spotify artist album Take Everything by artist Seventh Day Slumber on player spotify premium"

  - `spotify play artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name} <in_spotifyplus_player_area>`
  - `play spotify artist (album|LP) {freeform:album_name} (by|for) artist {freeform:artist_name} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify play artist album Take Everything by artist Seventh Day Slumber in the Office"
    - "play spotify artist album Take Everything by artist Seventh Day Slumber in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `device_name` - The name (or id) of the Spotify Connect Player device this command is targeting.  If an empty string is supplied, the user's currently active device is the target.  If no device is active (or an '*' is specified), then the SpotifyPlus default device is activated.  
    Example: `{value=Bose-ST10-1, text=Bose-ST10-1}`
    Example: `{value=*, text=*}`

  - `album_name` - Album name search criteria, resolved from the conversation input.  The [`album_name` slot list](#album_name-slot-list) contains the allowed phrases (wildcard).  
    Example: `{value=Lion and the Lamb Deluxe Edition, text=Lion and the Lamb Deluxe Edition}`

  - `album_title` - Album name and URI value.  
    Example: `{text=I Need You, value=spotify:track:6zd8T1PBe9JFHmuVnurdRp}`

  - `album_url` - External url that contains more information about the album.  
    Example: `{text=Spotify, value=https://open.spotify.com/track/6zd8T1PBe9JFHmuVnurdRp}`

  - `artist_name` - Artist name search criteria, resolved from the conversation input.  The [`artist_name` slot list](#artist_name-slot-list) contains the allowed phrases (wildcard).  
    Example: `{value=Seventh Day Slumber, text=Seventh Day Slumber}`

  - `artist_title` - Artist name and URI value.  
    Example: `{text=Seventh Day Slumber, value=spotify:artist:6kFLnclYFc3gzpNt13wim5}`

  - `artist_url` - External url that contains more information about the artist.  
    Example: `{text=Spotify, value=https://open.spotify.com/artist/6kFLnclYFc3gzpNt13wim5}`

  - `player_shuffle_mode` - The player shuffle mode to set.  The [`player_shuffle_mode` slot list](#player_shuffle_mode-slot-list) contains the allowed values.  
    Example: `{value=off, text=off}`

__Responses__
  - `play_album_with_artist` "Playing Spotify album \"{{ slots.album_title.text }}\", by artist \"{{ slots.artist_title.text }}\"."

_end of intent topic_


## SpotifyPlusSearchPlayPlaylist
Searches the Spotify catalog for a playlist name, and starts playing it if found.

__How it Works__  
This intent calls the [Search Playlists](./Services-Provided#search-playlists) service to search for the specified playlist name.  If found, it then calls the [Player Media Play Context](./Services-Provided#player-media-play-context) service to play the first match returned.

__Sentence Definitions__
  - `spotify play (playlist|play list) {spotifyplus_playlist_names:playlist_name}`  
  - `spotify play (playlist|play list) {freeform:playlist_name}`  
  - `play spotify (playlist|play list) {spotifyplus_playlist_names:playlist_name}`  
  - `play spotify (playlist|play list) {freeform:playlist_name}`  

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify play playlist Daily Mix 1"
    - "spotify play playlist Seventh Day Slumber"
    - "play spotify playlist Daily Mix 1"
    - "play spotify playlist Seventh Day Slumber"

    - `spotify play (playlist|play list) {spotifyplus_playlist_names:playlist_name} <on_spotifyplus_player_name>`
    - `spotify play (playlist|play list) {freeform:playlist_name} <on_spotifyplus_player_name>`
    - `play spotify (playlist|play list) {spotifyplus_playlist_names:playlist_name} <on_spotifyplus_player_name>`
    - `play spotify (playlist|play list) {freeform:playlist_name} <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify play playlist Daily Mix 1 on player spotify premium"
    - "play spotify playlist Daily Mix 1 on player spotify premium"

    - `spotify play (playlist|play list) {spotifyplus_playlist_names:playlist_name} <in_spotifyplus_player_area>`
    - `spotify play (playlist|play list) {freeform:playlist_name} <in_spotifyplus_player_area>`
    - `play spotify (playlist|play list) {spotifyplus_playlist_names:playlist_name} <in_spotifyplus_player_area>`
    - `play spotify (playlist|play list) {freeform:playlist_name} <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify play playlist Daily Mix 1 in the Office"
    - "play spotify playlist Daily Mix 1 in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `delay` - Time delay (in seconds) to wait AFTER issuing a service call to a SpotifyPlus media player service. This delay will give the spotify web api time to process the change before another service command is issued.  Default is 0.50; value range is 0 - 10.  
    Example: `{value=0.5, text=0.5}`

  - `device_name` - The name (or id) of the Spotify Connect Player device this command is targeting.  If an empty string is supplied, the user's currently active device is the target.  If no device is active (or an '*' is specified), then the SpotifyPlus default device is activated.
    Example: `{value=Bose-ST10-1, text=Bose-ST10-1}`
    Example: `{value=*, text=*}`

  - `playlist_name` - Playlist name search criteria, resolved from the conversation input.  The [`playlist_name` slot list](#playlist_name-slot-list) contains the allowed phrases (wildcard). The [`spotifyplus_playlist_names` slot list](#spotifyplus_playlist_names-slot-list) is also used for a pre-defined list of commonly used playlist name and URI values.  
    Example: `{value=Seventh Day Slumber, text=Seventh Day Slumber}` (freeform)  
    Example: `{value=spotify:playlist:37i9dQZF1E39vTG3GurFPW, text=Daily Mix 1}` (slot list)  

  - `playlist_title` - Playlist name and URI value.  
    Example: `{value=spotify:playlist:657CDwrAnuLtPMMbergytH, text=Seventh Day Slumber: Essentials}`

  - `playlist_url` - External url that contains more information about the specified playlist.  
    Example: `{value=https://open.spotify.com/playlist/657CDwrAnuLtPMMbergytH, text=Spotify}`

  - `player_shuffle_mode` - The player shuffle mode to set.  The [`player_shuffle_mode` slot list](#player_shuffle_mode-slot-list) contains the allowed values.  
    Example: `{value=off, text=off}`

__Responses__
  - `play_playlist` "Playing Spotify playlist \"{{ slots.playlist_title.text }}\"."  

_end of intent topic_


## SpotifyPlusVolumeDown
Decrease volume by the specified volume step level amount for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the HA media_player [Volume Down](https://www.home-assistant.io/integrations/media_player/#media-control-actions) service.

__Sentence Definitions__
  - `spotify [player] volume [level] (decrease[d]|down|lower)`
  - `(decrease[d]|lower) spotify [player] volume [level]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify player volume level down"
    - "spotify player volume level decrease"
    - "spotify volume level decrease"
    - "spotify volume decrease"
    - "spotify volume down"
    - "decrease spotify player volume level"
    - "decrease spotify player volume"
    - "decrease spotify volume"
    - "lower spotify volume"

  - `spotify [player] volume [level] (decrease[d]|down|lower) <on_spotifyplus_player_name>`
  - `(decrease[d]|lower) spotify [player] volume [level] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify volume decrease for player spotify premium"
    - "spotify volume decrease for spotify premium player"

  - `spotify [player] volume [level] (decrease[d]|down|lower) <in_spotifyplus_player_area>`
  - `(decrease[d]|lower) spotify [player] volume [level] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify volume decrease in the Office area"
    - "spotify volume decrease in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

__Responses__
  - `default_no_player` "Okay, Spotify volume level was decreased for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume level was decreased for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume level was decreased in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusVolumeMuteOff
Unmute (restore) volume for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the HA media_player [Volume Mute](https://www.home-assistant.io/integrations/media_player/#action-media_playervolume_mute) service with `is_volume_muted` set to False.

__Sentence Definitions__
  - `(unmute|restore) spotify [player] [volume] [level]`
  - `spotify (unmute|restore) [player] [volume] [level]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify unmute player volume level"
    - "spotify unmute player volume"
    - "spotify unmute player"
    - "spotify unmute"
    - "unmute spotify player volume level"
    - "unmute spotify player volume"
    - "unmute spotify player"
    - "unmute spotify"

  - `(unmute|restore) spotify [player] [volume] [level] <on_spotifyplus_player_name>`
  - `spotify (unmute|restore) [player] [volume] [level] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify unmute for player spotify premium"
    - "spotify unmute for spotify premium player"

  - `(unmute|restore) spotify [player] [volume] [level] <in_spotifyplus_player_area>`
  - `spotify (unmute|restore) [player] [volume] [level] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify unmute in the Office area"
    - "spotify unmute in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

__Responses__
  - `default_no_player` "Okay, Spotify volume was restored for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume was restored for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume was restored in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusVolumeMuteOn
Mute volume for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the HA media_player [Volume Mute](https://www.home-assistant.io/integrations/media_player/#action-media_playervolume_mute) service with `is_volume_muted` set to True.

__Sentence Definitions__
  - `mute spotify [player] [volume] [level]`
  - `spotify mute [player] [volume] [level]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify mute player volume level"
    - "spotify mute player volume"
    - "spotify mute player"
    - "spotify mute"
    - "mute spotify player volume level"
    - "mute spotify player volume"
    - "mute spotify player"
    - "mute spotify"

  - `mute spotify [player] [volume] [level] <on_spotifyplus_player_name>`
  - `spotify mute [player] [volume] [level] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify mute volume for player spotify premium"
    - "spotify mute volume for spotify premium player"

  - `mute spotify [player] [volume] [level] <in_spotifyplus_player_area>`
  - `spotify mute [player] [volume] [level] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify mute volume in the Office area"
    - "spotify mute volume in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

__Responses__
  - `default_no_player` "Okay, Spotify volume was muted for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume was muted for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume was muted in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusVolumeSetStep
Set level used for volume step services for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the [Volume Set Step Level](./Media-Player-Service-Enhancements#volume-set-step-level) service.

__Sentence Definitions__
  - `spotify volume step [level] [to|2] {player_volume_step_pct} [percent|%]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify volume step level to 10 percent"
    - "spotify volume step level to 10 %"
    - "spotify volume step level 10 percent"
    - "spotify volume step 10 percent"

  - `spotify volume step [level] [to|2] {player_volume_step_pct} [percent|%] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify volume step level to 10 percent for player spotify premium"
    - "spotify volume step level to 10 percent for spotify premium player"

  - `spotify volume step [level] [to|2] {player_volume_step_pct} [percent|%] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify volume step level to 10 percent in the Office area"
    - "spotify volume step level to 10 percent in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

  - `player_volume_step_pct` - The allowed percentage range of the volume step value (1-100).  The [`player_volume_step_pct` slot list](#player_volume_step_pct-slot-list) contains the allowed ranges.  
    Example: `{value=5, text=5}`

__Responses__
  - `default_no_player` "Okay, Spotify volume step level is \"{{ slots.player_volume_step_pct.text }}%\" for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume step level is \"{{ slots.player_volume_step_pct.text }}%\" for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume step level is \"{{ slots.player_volume_step_pct.text }}%\" in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


## SpotifyPlusVolumeUp
Increase volume by the specified volume step level amount for the specified SpotifyPlus media player.

__How it Works__  
This intent calls the HA media_player [Volume Up](https://www.home-assistant.io/integrations/media_player/#media-control-actions) service.

__Sentence Definitions__
  - `spotify [player] volume [level] (increase[d]|up|higher|raise)`
  - `(increase[d]|raise) spotify [player] volume [level]`

    Base sentence phrases for this intent.  
    This sentence is recognized when a name / area is NOT provided in the spoken command.  
    In this case, the default SpotifyPlus media player is used.  

    __Example Phrases - Default Player__  
    - "spotify player volume level up"
    - "spotify player volume level increase"
    - "spotify volume level increase"
    - "spotify volume increase"
    - "spotify volume up"
    - "increase spotify player volume level"
    - "increase spotify player volume"
    - "increase spotify volume"
    - "raise spotify volume"

  - `spotify [player] volume [level] (increase[d]|up|higher|raise) <on_spotifyplus_player_name>`
  - `(increase[d]|raise) spotify [player] volume [level] <on_spotifyplus_player_name>`

    This sentence is recognized when a player name is provided in the spoken command (e.g. "on player Spotify Premium", "on Todds player", etc).  
    Supports the same base sentence phrases for this intent.  

    __Example Phrases - By Player Name__  
    - "spotify volume down for player spotify premium"
    - "spotify volume down for spotify premium player"

  - `spotify [player] volume [level] (increase[d]|up|higher|raise) <in_spotifyplus_player_area>`
  - `(increase[d]|raise) spotify [player] volume [level] <in_spotifyplus_player_area>`

    This sentence is recognized when a player area is provided in the spoken command (e.g. "in the Living Room area", "in the Living Room", etc).  
    Supports the same base sentence phrases for this intent.

    __Example Phrases - By Player Area__  
    - "spotify volume down in the Office area"
    - "spotify volume down in the Office"

__Slot Parameters__  
  - `name` - Media player name (or alias) of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_name`](#on_spotifyplus_player_name-expansion-rule) expansion rule was inferred, or if a default player name was implied.  
    Example: `{value=Spotify Premium, text=Spotify Premium}`

  - `area` - Area name of the SpotifyPlus media player entity that will process the request.  This slot is optional, and is only used if the [`on_spotifyplus_player_area`](#in_spotifyplus_player_area-expansion-rule) expansion rule was inferred.  
    Example: `{value=Living Room, text=Living Room}`

  - `target_player` - The media player that was resolved from the specified name / area / default player value.  
    Example: `{text=Spotify Premium, value=media_player.spotifyplus_todd_l}`

__Responses__
  - `default_no_player` "Okay, Spotify volume level was increased for default player \"{{ slots.target_player.text }}\"."
  
  - `default_by_name` "Okay, Spotify volume level was increased for named player \"{{ slots.target_player.text }}\"."
  
  - `default_by_area` "Okay, Spotify volume level was increased in the \"{{ slots.target_player.text }}\" area."

_end of intent topic_


# Common Intent Responses
The following responses are shared among all intent definitions.  

These definitions can be found in the `spotifyplus_common_<lang>.yaml` file, where `<lang>` is the language code (e.g. `en` for English, etc).

### Get Information Request Related Messages
Messages that relate to media player information queries.  
Use slot keys of the calling intent to convey details in the response (see the common YAML file for an example).

- ### `get_info_artist_bio` Response
  Returned when artist bio information was retrieved successfully.  

### Media Player Related Messages
Messages that relate to media player selection.  
Use slot keys of the calling intent to convey details in the response (see the common YAML file for an example).

- ### `player_features_not_supported` Response
  Returned when the resolved media player does not support the feature the intent is requesting.  
  For example, Spotify Free account is not allowed to request player transport functions; this message will be returned in that case, since the Free account cannot control the player.

- ### `player_not_exposed_to_voice` Response
  Returned when the resolved media player has not been exposed to Voice Assistant.  
  Check out the [Exposing Media Player Entities](#exposing-spotifyplus-media-player-entities) section for how to correct this.

- ### `player_not_matched` Response
  Returned when the intent could not resolve a SpotifyPlus media player by the specified player name, alias(es), or it's specific entity_id value (e.g. "Spotify Premium", "Todds Player", etc).

- ### `player_not_matched_area` Response
  Returned when the intent could not resolve a SpotifyPlus media player by the specified area name (e.g. "Living Room", "Kitchen", etc).

- ### `player_not_playing_media` Response
  Returned when the intent requires that media be playing, but the specified (or default) player is currently not playing anything.  The current state of the player must be `playing` or `idle`.  
  Use the `Developer Tools \ States` to check the current state of the specified player.

- ### `player_not_spotifyplus` Response
  Returned when the resolved media player is not a SpotifyPlus media player.  A SpotifyPlus media player instance is required in order to call the underlying service that processes the intended function.

### Now Playing Information Related Messages
Messages that relate to media player now-playing information.  
Use slot keys of the calling intent to convey details in the response (see the common YAML file for an example).

- ### `play_playlist` Response
  Returned when a playlist name was resolved and started playing on a specified device name.

- ### `nowplaying_info_audiobook` Response
  Returned when now-playing audiobook information was retrieved successfully.  

- ### `nowplaying_info_podcast` Response
  Returned when now-playing podcast information was retrieved successfully.  

- ### `nowplaying_info_track` Response
  Returned when now-playing track information was retrieved successfully.  

- ### `nowplaying_no_media_album` Response
  Returned when the resolved media player is currently not playing media that contains Track Album information.

- ### `nowplaying_no_media_artist` Response
  Returned when the resolved media player is currently not playing media that contains Track Artist information.

- ### `nowplaying_no_media_audiobook` Response
  Returned when the resolved media player is currently not playing media that contains Audiobook information.

- ### `nowplaying_no_media_episode` Response
  Returned when the resolved media player is currently not playing media that contains Episode information.

- ### `nowplaying_no_media_playlist` Response
  Returned when the resolved media player is currently not playing media that contains Playlist information.

- ### `nowplaying_no_media_podcast` Response
  Returned when the resolved media player is currently not playing media that contains Podcast information.

- ### `nowplaying_no_media_track` Response
  Returned when the resolved media player is currently not playing media that contains Track information.

### General Spotify Information Related Messages
Messages that relate to processing Spotify requests.  
Use slot keys of the calling intent to convey details in the response (see the common YAML file for an example).

- ### `spotify_no_artist_info` Response
  Returned when Artist information could not be found for the specified criteria.  

- ### `spotify_search_no_items_playlist` Response
  Returned when no matches were returned after searching the Spotify catalog for the specified playlist name.


# Common Intent Slot Lists
The following slot lists are shared among all intent definitions.

- ### `artist_name` Slot List
  Contains the allowed artist name values.  
  This value is a wildcard, and can match on anything.
  ```
  artist_name:
    wildcard: true  # Wildcard lists can match any text.
  ```

- ### `device_name` Slot List
  Contains the allowed Spotify Connect device (i.e. remote) name values.  
  This value is a wildcard, and can match on anything.
  ```
  device_name:
    wildcard: true  # Wildcard lists can match any text.
  ```

- ### `player_repeat_mode` Slot List
  Contains the allowed media player repeat modes.  
  Out value must be one of the following: `track`, `context`, `off`.
  ```
  player_repeat_mode:
    values:
      - in: "(on|[single|1|one] track|)"
        out: "track"
      - in: "(context|all|all tracks|list)"
        out: "context"
      - in: "(off|disable[d])"
        out: "off"
  ```

- ### `player_shuffle_mode` Slot List
  Contains the allowed media player shuffle modes.  
  Out value must be one of the following: `on`, `off`.
  ```
  player_shuffle_mode:
    values:
      - in: "(on|true|enable[d])"
        out: "on"
      - in: "(off|false|disable[d])"
        out: "off"
  ```

- ### `player_volume_level` Slot List
  Contains the allowed media player volume levels.  
  Out value must be a number in the range of 0 to 100.  
  ```
  player_volume_level:
    values:
      - in: (max|maximum|highest)
        out: 100
      - in: (min|minimum|lowest)
        out: 1
  ```

- ### `player_volume_level_pct` Slot List
  Contains the allowed media player volume level percentage range.  
  ```
  player_volume_level_pct:
    range:
      type: "percentage"
      from: 1
      to: 100
  ```

- ### `player_volume_step_pct` Slot List
  Contains the allowed media player volume step level percentage range.  
  ```
  player_volume_step_pct:
    range:
      type: "percentage"
      from: 1
      to: 100
  ```

- ### `playlist_name` Slot List
  Contains the allowed playlist name values.  
  This value is a wildcard, and can match on anything.
  ```
  playlist_name:
    wildcard: true  # Wildcard lists can match any text.
  ```

- ### `spotifyplus_album_names` Slot List
  This list is used primarily to identify Spotify Albums that either get misinterpreted when a spoken phrase is used, or if you want a specific album of multiple album renditions.  For example, do you want Journey's original 1981 version of the "Escape" album tour, or the 2022 remastered version?
  ```
  # --------------------------------------------------------------------------------------
  # SpotifyPlus voice-friendly album identifiers.
  #
  # This list is used primarily to identify Spotify Albums that either get misinterpreted
  # when a spoken phrase is used, or if you want a specific album of multiple album
  # renditions.  For example, do you want Journey's original 1981 version of the 
  # "Escape" album tour, or the 2022 remastered version?
  #
  #  in: Voice friendly identifier.
  # out: Spotify album uri value.
  # --------------------------------------------------------------------------------------
  spotifyplus_album_names:
    values:
      - in: "Escape"
        out: "spotify:album:4guAwaniEAEQSW0NCpo4gm" # Journey, 2022 Remaster
      - in: "Escape 1981"
        out: "spotify:album:0gHmMKZ9s3ztqeMfAzwxRL" # Journey, 1981 Live, Escape Tour
  ```

- ### `spotifyplus_device_names` Slot List
  This list is used to identify Spotify Connect device names.  
  These should align with what's in the `source_list` attribute of the media player.
  ```
  # --------------------------------------------------------------------------------------
  # SpotifyPlus voice-friendly device name identifiers.
  #
  # This list is used to identify Spotify Connect device names.
  # These should align with what's in the `source_list` attribute of the media player.
  #
  #  in: Voice friendly identifier.
  # out: SpotifyPlus media_player source_list entry.
  # --------------------------------------------------------------------------------------
  spotifyplus_device_names:
    values:
      - in: "Office"
        out: "Office Speaker"

  ```

- ### `spotifyplus_playlist_names` Slot List
  This list is used primarily to identify Spotify Algorithmic Playlists, which cannot be returned by the Spotify Web API due to the [2024/11/27 Deprecation Event](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api).
  ```
  # --------------------------------------------------------------------------------------
  # SpotifyPlus voice-friendly playlist identifiers.
  #
  # This list is used primarily to identify Spotify Algorithmic Playlists, which
  # cannot be returned by the Spotify Web API as of 2024/11/27.
  # More info: https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api
  #
  #  in: Voice friendly identifier.
  # out: Spotify playlist uri value.
  # --------------------------------------------------------------------------------------
  spotifyplus_playlist_names:
    values:
      - in: "Daily Mix (1|One)"
        out: "spotify:playlist:37i9dQZF1E39vTG3GurFPW"
      - in: "Daily Mix (2|Two)"
        out: "spotify:playlist:37i9dQZF1E39DIjrju3A9t"
      - in: "Daily Mix (3|Three)"
        out: "spotify:playlist:37i9dQZF1E36yv9pXdC1Mb"
      - in: "Daily Mix (4|Four)"
        out: "spotify:playlist:37i9dQZF1E35Ejqg6yJW0p"
      - in: "Daily Mix (5|Five)"
        out: "spotify:playlist:37i9dQZF1E35nVVgp8iMex"
      - in: "Discover Weekly"
        out: "spotify:playlist:37i9dQZEVXcTh0pBxo9pZe"
      - in: "(DJ|deejay|dee jay)"
        out: "spotify:playlist:37i9dQZF1EYkqdzj48dyYq"
  ```
  
- ### `spotifyplus_track_names` Slot List
  This list is used primarily to identify Spotify Tracks that either get misinterpreted when a spoken phrase is used, or if you want a specific track of multiple track renditions.  For example, do you want Journey's original 1981 version of the "Don't Stop Believin" track, or the 2022 remastered version?
  ```
  # --------------------------------------------------------------------------------------
  # SpotifyPlus voice-friendly track identifiers.
  #
  # This list is used primarily to identify Spotify Tracks that either get misinterpreted
  # when a spoken phrase is used, or if you want a specific track of multiple track
  # renditions.  For example, do you want Journey's original 1981 version of the 
  # "Don't Stop Believin" track, or the 2022 remastered version?
  #
  #  in: Voice friendly identifier.
  # out: Spotify track uri value.
  # --------------------------------------------------------------------------------------
  spotifyplus_track_names:
    values:
      - in: "Don't Stop Believing"
        out: "spotify:track:5ehcf6UL1TkwozB386cRAp" # Journey, 2024 Remaster
      - in: "Don't Stop Believing 1981"
        out: "spotify:track:3Ab9C0oz70wDyigunvnG5N" # Journey, 1981 Live, Escape Tour
  ```

# Common Intent Expansion Rules
The following sentence expansion rules are shared among all intent definitions.

- ### `in_spotifyplus_player_area` Expansion Rule
  `(in|inn) [<the>] ({area}|{area} area|area {area})`  
  Refers to a specific media player assigned to an area name  (e.g. "in the Office", "in the Office area", "in area Office", etc).  

- ### `on_spotifyplus_player_name` Expansion Rule
  `(on|for) [<the>] ({name} player|player {name})`  
  Refers to a specific media player by its friendly name or alias value (e.g. "on the Spotify Premium player", "on player Spotify Premium", etc).  

- ### `on_spotifyplus_device_name` Expansion Rule
  `(on|for) [<the>] ({device_name} device|device {device_name})`  
  Refers to a specific Spotify Connect device by its assigned remote name (e.g.   
   e.g. "on the Office device", "on device Home Receiver", etc).


# Installing Sentence Templates

The SpotifyPlus sentence template files can be accessed via the web on the [SpotifyPlus GitHub project](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/tree/master/custom_components/spotifyplus/sentences/en/).   
The templates are also stored in the local copy of the repository downloaded by HACS:
```
<config>/custom_components/spotifyplus/sentences/<lang>
```

As of this writing, custom sentence templates for the integration only exist for the English (en) language.  I expect that to change in the future though, and would love some help with language translations if you're willing.

> [!NOTE]
> SpotifyPlus sentence template files are not installed to the HA custom sentences location by default.  This is because any changes you made to the sentence syntax would be lost in an upgrade or re-install of the integration.  The custom sentence templates must be installed manually.

### How to Install Sentence Templates

To install the SpotifyPlus custom sentence templates, simply copy the files from the `<config>/custom_components/spotifyplus/sentencess/<lang>` location to the HA configuration directory `<config>/custom_sentences/<lang>` location, where `<lang>` is the 2 character language code of your choice (or `en` if your language code does not exist).  You may need to create the `custom_sentences` directory, followed by the `en` (or your language code) sub-directory if they do not exist.

You can use the `Developer Tools \ YAML configuration reloading \ Conversation` button to reload the custom sentence templates (or just restart HA) if you decide to make changes to the sentence templates while testing.  This causes your template changes to be picked up immediately.

__More Information__
- [HA Sentence Template Syntax](https://developers.home-assistant.io/docs/voice/intent-recognition/template-sentence-syntax)


# Exposing SpotifyPlus Media Player Entities
Entities must first be exposed in order to control them with Home Assistant Voice Assist.  

To do that, go to your HA `Settings \ Voice Assistants \ Expose` panel (see Figure 1).  This panel allows you to add / remove what entities are exposed, and define aliases, assign areas, etc.

_Figure 1 - Home Assistant Voice Expose Settings_  

<img src="images/DeviceConfig/intents_voice_assist_exposure.png?v01_20251007">  

If you are just getting started with HA voice, have a look at the [HA Exposing Entities to Assist documentation](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) to get started.
