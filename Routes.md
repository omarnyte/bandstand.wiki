# Bandstand Routes 

## Frontend Routes 
* `/login`
* `/signup`
* `/band/:band_id` - band page 
* `/album/:album_id` - album page 
* `/discover`

## API Endpoints 
### `fans` 
* POST `/api/fans - signs up a new user`
* PATCH `/api/fans/:fan_id` - allows a user to change their details 

### `bands` 
* `GET api/bands` - returns the band information for the Search feature 
* `GET api/bands/:band_id` - returns information about a single band

### `albums` 
* GET `api/bands`- returns the album information for the Search feature 
* GET `band/:band_id/albums` - returns all albums for a given band to render on the artist page 

### `songs` 
* GET `api/songs` - returns all songs for a given album to render on the album page
* GET `api/song/:song_id` - returns information about a single song