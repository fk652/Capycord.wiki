# Sample State

```javascript
{
  session: {
    currentUserId: 1
  },
  errors: {
    status: "",
    messages: []
  },
  ui: {
    classType: ""
  },
  entities: {
    servers: {
      1: {
        id: 1,
        name: "capybara party",
        description: "CAPYBARA CAPYBARA CAPYBARA",
        channelIds: [1, 3],
        memberIds: [1, 2]
      },
      7: {
        id: 7,
        name: "App Academy jan21 cohort",
        description: "hey programmers",
        channelIds: [2, 4],
        memberIds: [1, 3]
      }
    },
    channels: {
      1: {
        id: 1,
        name: 'general',
        description: 'talk about anything',
        socketId: 1,
        messageIds: [5]
      },
      2: {
        id: 2,
        name: 'questions',
        description: 'ask questions here',
        socketId: 3,
        messageIds: [1]
      }, 
      3: {
        id: 3,
        name: 'memes',
        description: 'post memes here',
        socketId: 2,
        messageIds: [3]
      },
      4: {
        id: 4,
        name: 'announcements',
        description: 'important announcements here',
        socketId: 5,
        messageIds: [2]
      }
    },
    chats: {
      3: {
        id: 3,
        socketId: 4,
        memberIds: [1, 2],
        messageIds: [4]
      }
    },
    messages: {
      1: {
        id: 1,
        message: "hello world",
        authorId: 1,
        createdAt: "03-27-21 00:10:30",
        updatedAt: "03-27-21 00:10:30"
      },
      2: {
        id: 2,
        message: "party time",
        authorId: 2,
        createdAt: "04-27-21 02:10:30",
        updatedAt: "04-27-21 02:10:30"
      }, 
      3: {
        id: 3,
        message: "hey",
        authorId: 2,
        createdAt: "05-27-21 10:10:30",
        updatedAt: "05-27-21 11:10:30"
      },
      4: {
        id: 4,
        message: "listen",
        authorId: 3,
        createdAt: "06-27-21 00:10:30",
        updatedAt: "06-28-21 11:10:30"
      },
      5: {
        id: 5,
        message: "lorem ipsum",
        authorId: 3,
        createdAt: "07-27-21 00:10:30",
        updatedAt: "07-27-21 00:10:30"
      }
    },
    sockets: {
      1: {
        id: 1,
        socketUrl: "xyz:3001"
      },
      2: {
        id: 2,
        socketUrl: "xyz:3002"
      }, 
      3: {
        id: 3,
        socketUrl: "xyz:3003"
      },
      4: {
        id: 4,
        socketUrl: "xyz:3004"
      },
      5: {
        id: 5,
        socketUrl: "xyz:3005"
      }
    },
    friendIds: [2],
    users: {
      1: {
        id: 1,
        username: "capybara khan",
        profilePictureUrl: "https://www.rainforest-alliance.org/wp-content/uploads/2021/06/capybara-square-1.jpg.optimal.jpg"
      },
      2: {
        id: 2,
        username: "capybaby",
        profilePictureUrl: "https://images.fineartamerica.com/images-medium-large-5/baby-capybara-m-watson.jpg"
      },
      3: {
        id: 3,
        username: "SSJ Capy",
        profilePictureUrl: "https://i.ytimg.com/vi/aqsmwbs9Auc/hqdefault.jpg"
      }
    },
    invites: {
      12: {
        fromUserId: 3,
        serverId: 2
      }
    }
  }
}
```