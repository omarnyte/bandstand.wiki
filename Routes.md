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

### `search`
* GET `api/search` - returns albums, bands, and songs based on user input 

### `bands` 
* `GET api/bands/:band_id` - returns information (including albums) about a single band

### `albums` 
* GET `api/albums` - returns all albums for a given band to render on the artist page 
* POST `api/album` - uploads a new album 
* PATCH `api/album` - updates an existing album 

### `songs` 
* POST `api/songs` - uploads a new song

### SearchController