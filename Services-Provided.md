The following custom services are provided by this integration:

# Get Album
Get Spotify catalog information for a single album.

This service will return service response data.

#### Parameters
All parameters are required unless otherwise noted.
- entity_id - Entity ID of the SpotifyPlus service that will make the request to the Spotify Web API.
- album_id - The Spotify ID of the album. example: `6vc9OTcyd3hyzabCmsdnwE`
- market - An ISO 3166-1 alpha-2 country code. If a country code is specified, only content that is available in that market will be returned.  The country associated with the user account will take priority over this parameter.  example: `US`

#### Example YAML
```
service: spotifyplus.get_album
data:
  entity_id: media_player.spotifyplus_todd_l
  album_id: 6vc9OTcyd3hyzabCmsdnwE
```

#### Example Response
A dictionary that contains the following keys:
- user_profile: A (partial) user profile that retrieved the result.
- result: An `Album` object that contains the album details.


```
user_profile:
  country: US
  display_name: John Smith
  email: jsmith@maildomain.com
  id: 3758dfdsfjk435hjk6k79lm0n3c4
  product: premium
  type: user
  uri: spotify:user:3758dfdsfjk435hjk6k79lm0n3c4
result:
  album_type: album
  artists:
    - external_urls:
        spotify: https://open.spotify.com/artist/6APm8EjxOHSYM5B4i3vT3q
      href: https://api.spotify.com/v1/artists/6APm8EjxOHSYM5B4i3vT3q
      id: 6APm8EjxOHSYM5B4i3vT3q
      name: MercyMe
      type: artist
      uri: spotify:artist:6APm8EjxOHSYM5B4i3vT3q
  available_markets:
  ... <data truncated for brevity - same results as Spotify Web API returns>
```
