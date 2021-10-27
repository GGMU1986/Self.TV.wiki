```
{
 entities: {
 videos: {
  1: {
    id: 1,
    title: "Funny cat",
    duration: 2:52,
    description: "Sennacy acting like a fool again!",
    uploader_id: 7,
    channel_id: 2
    commentIds: [1, 2, 3]
  },
  2: {
    id: 2,
    title: "Epic Fail",
    duration: 1:20,
    description: "Guy tries to jump over 5 chairs",
    uploader_id: 2,
    channel_id: 7,
    commentIds: [1, 2, 3]
  },
  3: {
    id: 3,
    title: "Stunning goal",
    duration: 3:15,
    description: "Soccer goal from 25 yards out!",
    uploader_id: 5,
    channel_id: 3,
    commentIds: [1, 2, 3]
  }
 },
 users: {
   22: {
     id: 22,
     username: "Single_source_of_Truth"
     channelIds: [1, 2]
   },
   3: {
     id: 3,
     username: "Old_hand"
   }
 },
 channels: {
     1: {
        id: 1,
        name: "GeorgeTV",
        about: "Follow my journey through 3.5 months of Coding Bootcamp life. No Stack to Full Stack!"
        creator_id: 1
        uploadedVideos: [1, 2, 3]
     }
  }
 },
 errors: {
     login: ["Incorrect username/password combination"],
     uploadForm: ["Video title cannot be blank"]
 },
 session: { currentUserId: 3 }
}
```