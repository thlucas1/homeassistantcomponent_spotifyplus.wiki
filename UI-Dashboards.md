The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

# Index
* [Mini Media Player](#mini-media-player)
  * [Add Track to Favorites](#add-track-to-favorites)
  * [Add Track to Playlist](#add-track-to-playlist)
* [Standard Media Player](#standard-media-player)


## Mini Media Player
Configuration using the [Mini Media Player](https://github.com/kalkih/mini-media-player) custom card by kalkih.

Check out the [Using the Card page](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#using-the-card) section for details on how to modify the look and feel of the player UI.

### How it Looks
<img src="images/UIDashboards/MiniMediaPlayer.png?v01_20240317">   

### Requirements
The following are required in order to use this dashboard:
- [Mini Media Player Custom Card](https://github.com/kalkih/mini-media-player) is used to display the player UI.  Install it via HACS using the [Install Instructions](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#installation).

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID` to your SpotifyPlus player entity_id (e.g. `media_player.spotifyplus_username`)

```
type: entities
title: Mini Media Player - SpotifyPlus
entities:
  - type: custom:mini-media-player
    entity: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
    artwork: full-cover
    artwork_border: true
    power_color: true
    show_source: true
    group: false
    source: full
    info: long
    hide:
      power: true
      repeat: false
      runtime: false
      shuffle: false
      source: false
      volume: false
```


## Add Track To Favorites
Configuration using the [Mini Media Player](https://github.com/kalkih/mini-media-player) custom card (by kalkih) that defines shortcut buttons to add / remove the currently playing track to your Spotify user favorite tracks list.  

This only works for track and episode items being played.

Note that there is no feedback that the track was added to the favorites; however, a popup message is displayed if an error occurs while calling the underlying service.

Check out the [Using the Card page](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#using-the-card) section for details on how to modify the look and feel of the player UI.

### How it Looks
<img src="images/UIDashboards/MiniMediaPlayer_AddTrackFavorite.png?v01_20240319">   

### Requirements
The following are required in order to use this dashboard:
- [Mini Media Player Custom Card](https://github.com/kalkih/mini-media-player) is used to display the player UI.  Install it via HACS using the [Install Instructions](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#installation).

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID` to your SpotifyPlus player entity_id (e.g. `media_player.spotifyplus_username`)

```
type: entities
title: Mini Media Player - SpotifyPlus
entities:
  - type: custom:mini-media-player
    entity: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
    artwork: full-cover
    artwork_border: true
    power_color: true
    show_source: true
    group: false
    source: full
    info: long
    hide:
      power: true
      repeat: false
      runtime: false
      shuffle: false
      source: false
      volume: false
    shortcuts:
      columns: 2
      buttons:
        - name: Add Favorite
          type: service
          id: spotifyplus.save_track_favorites
          data:
            entity_id: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
        - name: Remove Favorite
          type: service
          id: spotifyplus.remove_track_favorites
          data:
            entity_id: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
```


## Add Track To Playlist
Configuration using the [Mini Media Player](https://github.com/kalkih/mini-media-player) custom card (by kalkih) that defines a shortcut button to add the currently playing track to a specified Spotify playlist.

Note that there is no feedback that the track was added to the playlist; however, a popup message is displayed if an error occurs while calling the underlying service.

Check out the [Using the Card page](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#using-the-card) section for details on how to modify the look and feel of the player UI.

### How it Looks
<img src="images/UIDashboards/MiniMediaPlayer_AddTrackToPlaylist.png?v01_20240317">   

### Requirements
The following are required in order to use this dashboard:
- [Mini Media Player Custom Card](https://github.com/kalkih/mini-media-player) is used to display the player UI.  Install it via HACS using the [Install Instructions](https://github.com/kalkih/mini-media-player?tab=readme-ov-file#installation).

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID` to your SpotifyPlus player entity_id (e.g. `media_player.spotifyplus_username`)
- change `SPOTIFY_PLAYLIST_ID` to your Spotify playlist id.  Note that this is an ID value (e.g. `4yptcTKnXjCu3V92tVVafS`) and not a URI value (e.g. `spotify:playlist:4yptcTKnXjCu3V92tVVafS`).

```
type: entities
title: Mini Media Player - SpotifyPlus
entities:
  - type: custom:mini-media-player
    entity: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
    artwork: full-cover
    artwork_border: true
    power_color: true
    show_source: true
    group: false
    source: full
    info: long
    hide:
      power: true
      repeat: false
      runtime: false
      shuffle: false
      source: false
      volume: false
    shortcuts:
      columns: 1
      buttons:
        - name: Add Playing Track to Playlist
          type: service
          id: spotifyplus.playlist_items_add
          data:
            entity_id: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
            playlist_id: SPOTIFY_PLAYLIST_ID
```


## Standard Media Player
Configuration using the [Standard HA Media Player](https://www.home-assistant.io/integrations/media_player).

Check out the [Configuration Variables](https://www.home-assistant.io/integrations/media_player/#configuration-variables) section for details on how to modify the look and feel of the player UI.

### How it Looks
<img src="images/UIDashboards/StandardMediaPlayer.png?v01_20240317">   

### Requirements
The following are required in order to use this dashboard:
- [Standard HA Media Player](https://www.home-assistant.io/integrations/media_player) is used to display the player UI.  Install is not necessary, as it comes pre-installed with HA.

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID` to your SpotifyPlus player entity_id (e.g. `media_player.spotifyplus_username`)

```
type: media-control
entity: media_player.YOUR_SPOTIFYPLUS_PLAYER_ENTITY_ID
```
