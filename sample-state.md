```{
  entities: {
    videos: {
      9: {
        id: 9,
        title: "Click Bait",
        description: "YOU THOUGHT YOU KNEW {insert topic}? THEN THIS WILL SHOCK YOU!",
        views: 1,234,592
        createAt: "2019-3-15"
        uploaderId: [1]
        commentIds: [4, 14]
        likes: 14903
        dislikes: 452
        url: "https://sampleurl/2348209"
      },
      28: {
        id: 28,
        title: "Some Random Video",
        description: "This is just some random video by some random uploader at some random place"
        views: 326
        createAt: "2019-3-19"
        uploaderId: [2]
        likes: 2
        dislikes: 3
        url: "https://sampleurl/9287"
      }
    users: {
      1: {
        id: 1,
        username: "Bob Smith",
        uploadedVideoIds: [1, 3],
        likedVideoIds: [4],
        subscribedChannelIds: [2,5,7]
        profileImgUrl: "https://www.imagesite.com/image.png"
      },
      2: {
        id: 2,
        username: "John Doe",
        likedVideoIds: [1,3],
        authoredCommentIds: [4]
      },
    },
    comments: {
      4: {
        id: 11,
        body: "This is a totally reasonable comment on the internet"
        createdAt: "2019-03-21"
        authorId: 2
        videoId: 1
        
      },
      14: {
        id: 11,
        body: "This comment is also completely non-toxic. This is such a common theme of the internet comments section!"
        createdAt: "2019-03-22"
        authorId: 1
        videoId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    videoUploadForm: ["Title and/or description cannot be blank"]
  },
  session: { currentUserId: 2 }
}```