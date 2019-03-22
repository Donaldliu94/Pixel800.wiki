{
  entities: {
    users: {
      1: {
        id: 1,
        userName: "bossman_mifflin_123",
        email: "MichaelScottish123@gmail.com",
        firstName: "Michael",
        lastName: "Scott",
        followersIds: [2, 3]
      },
      2: {
        id: 2,
        userName: "Dsizzle",
        email: "Schrute_farmer@gmail.com",
        firstName: "Dwight",
        lastName: "Schrute",
        followersIds: [3, 4]
      }
    },
    photos: {
      1: {
        id: 1,
        title: "Dunder Mifflin photo",
        description: "These are the Office people",
        fileName: "company_photo",
        location: "my_company",
        likes: 800
        tagsId: [1,2,3]
      },
      2: {
        id: 2,
        title: "My beets farm",
        description: "my beets beats your beets"
        fileName: "beets_picture",
        location: "my_farm",
        likes: 100
        tagsId: [4,5,6]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect Username/Password combination"],
    photoForm: ["Photo title cannot be blank"]
  },
  session: { currentUserId: 01 }
}