```{
  entities: {
    fans: {
      1: {
        id: 1,
        username: "omarnyte"
        album_collection: [1],
        followed_bands: [1]
      }
    }
    bands: {
      1: {
        id: 1,
        name: "Rue Bee"
        location: "San Francisco, CA"
        description: "Ruevulutionarily hip."
        followers: 3427
      }
    }
    albums: {
      1: {
        id: 1,
        band: 1,
        name: "Open See",
        tracklist: [1, 2, 3]
        description: "Rue Bee's debut album",
        price: "$10"
        supporters: [1]
        likes: 723
      }
    }
  }
  1: { 
    id: 1,
    album_id: 1, 
    band_id: 1,
    name: "Song One",
    length: "2:23"
    }

  ui: {
    loading: true/false
  }

  errors: {
    login: ["Incorrect username and/or password"],
  }

  session: {
    id: 1337
    username: "omarnyte"
  }
}```
