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
        name: "Perl Jam"
        location: "San Francisco, CA"
        description: "Grunge."
        followers: 3427
      }
    }
    albums: {
      1: {
        id: 1,
        band: 1,
        name: "Xtend",
        tracklist: [1, 2, 3]
        description: "",
        price: "$10"
        supporters: [1]
        likes: 723
      }
      2: {
        id: 2, 
        band: 2, 
        name: "In the Aeroplane Over the C", 
                tracklist: [1, 2, 3]
                description: "",
                price: "$15"
                supporters: [1]
                likes: 324
      }
    }
  }
  songs: {
    1: { 
      id: 1,
      album_id: 1, 
      band_id: 1,
      name: "Even Overflow",
      length: "2:23"
    }
  }

  ui: {
    loading: true/false
  }

  errors: {
    login: ["Incorrect username and/or password"]
  }

  session: {
    id: 1337
    username: "omarnyte"
  }
}```
