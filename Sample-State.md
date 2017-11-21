```{
  entities: {

    bands: {
      1: {
        id: 1,
        username: "omarnyte"
        email: "omarnyte@gmail.com"
        band_name: "Perl Jam"
        location: "Seattle, Washington"
        description: "Classic grunge band from the northwest."
      }
      2: {
        id: 2,
        name: "Lana Dell Rey"
        location: "New York, New York"
        description: "Sublime vocals."
      }
      3: {
        id: 3,
        name: "Death Cab for Queuetie"
        location: "Bellingham, Washington"
        description: "And indie rock band with all of the feels."
      }
    }
    albums: {
      1: {
        id: 1,
        band_id: 1,
        name: "Xtend",
        tracklist: [3]
        description: "Lorem impsum.",
        tags: [3, 5],
      }
      2: {
        id: 2, 
        band_id: 5, 
        name: "In the Aeroplane Over the C", 
        tracklist: [7, 8, 9, 10]
        description: "Lorem ipsum.",
        tags: [3]
      }
      3: {
        id: 3, 
        band_id: 3, 
        name: "Nodes and Keys", 
        tracklist: [], 
        description: "Lorem ipsum.",
        tags: [3]
      }
      4: {
        id: 4, 
        band_id: 4, 
        name: "Push and Pop", 
        tracklist: [15, 16, 17, 18]
        description: "Lorem ipsum.",
        tags: [3],
      }
    }
    tags: {
      3: {
        id: 3
        tag_name: "rock"
      }
      5: {
        id: 5
        tag_name: "grunge"
      }
    songs: {
      1: { 
        id: 1,
        album_id: 1, 
        band_id: 1,
        name: "Even Overflow",
        track_number: 2
        duration: "2:23"
      }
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
    email: "omarnyte@gmail.com"
  }
}```