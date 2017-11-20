# Bandstand Routes 

## Frontend Routes 
* `/login`
* `/signup`
* `/band/:band_id` - band page 
* `/album/:album_id` - album page 
* `/discover`

## API Endpoints 

### `session`
* POST `api/session` - log in 
* DELETE `api/session` - log out 

### `fans` 
* POST `/api/fans - signs up a new user`
* PATCH `/api/fans/:fan_id` - allows a user to change their profile details 

### `bands` 
* `GET api/bands` - returns the band information for the Search feature 
* `GET api/bands/:band_id` - returns information (including albums) about a single band

### `albums` 
* GET `api/bands`- returns the album information for the Search feature 
* GET `band/:band_id/albums` - returns all albums for a given band to render on the artist page 
* POST `api/bands` - uploads a new album 

### `songs` 
* GET `api/songs` - returns all songs for a given album to render on the album page
* GET `api/song/:song_id` - returns information about a single song
* POST `api/songs` - uploads a new song