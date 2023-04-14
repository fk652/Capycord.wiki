# Sample State

```javascript
{
  session: {
    user: {
      id: 1,
      email: "capybara@gmail.com",
      username: "SSJ Capy#6474",
      customStatus: "CAPYBARA OVER 9000 💢",
      onlineStatus: "Idle",
      createdAt: "2023-04-14T01:31:59.177Z",
      profilePictureUrl: "https://cdn.drawception.com/images/panels/2017/5-4/wR4kkj9B1j-2.png"
    }
  },
  },
  errors: {
    status: "",
    messages: []
  },
  ui: {
    addFriendResult: false,
    friendSearch: false,
    homePageLoad: false,
    newChannel: null,
    newServer: null,
    resetMessageBox: true,
    selectedFriendNavTab: "friends-online",
    selectedServer: "home",
    serverFormType: "start",
    serverSlide: "expand",
    setScroll: true,
    showMembers: false,
    showServerModal: false
  },
  servers: {
    1: {
      id: 1,
      name: "capybara party",
      description: "CAPYBARA CAPYBARA CAPYBARA",
      ownerId: 1,
      pictureUrl: "example.com/123.jpg"
    },
    7: {
      id: 7,
      name: "App Academy jan21 cohort",
      description: "hey programmers",
      ownerId: 2,
      pictureUrl: "example.com/123.jpg"
    }
  },
  channels: {
    1: {
      id: 1,
      name: "general",
      channelType: "text",
      description: null,
      first: true
    },
    2: {
      id: 2,
      name: "general",
      channelType: "questions",
      description: "ask questions here",
      first: true
    }
  },
  messages: {
    1: {
      id: 1,
      body: "hello world",
      authorId: 1,
      status: "original",
      createdAt: "03-27-21 00:10:30",
      updatedAt: "03-27-21 00:10:30"
    },
    2: {
      id: 2,
      body: "party time",
      authorId: 2,
      status: "hidden",
      createdAt: "04-27-21 02:10:30",
      updatedAt: "04-27-21 02:10:30"
    }, 
    3: {
      id: 3,
      body: "hey",
      authorId: 2,
      status: "original",
      createdAt: "05-27-21 10:10:30",
      updatedAt: "05-27-21 11:10:30"
    },
    4: {
      id: 4,
      body: "listen",
      authorId: 3,
      status: "edited",
      createdAt: "06-27-21 00:10:30",
      updatedAt: "06-28-21 11:10:30"
    },
    5: {
      id: 5,
      body: "lorem ipsum",
      authorId: 3,
      status: "hidden",
      createdAt: "07-27-21 00:10:30",
      updatedAt: "07-27-21 00:10:30"
    }
  },
  members: {
    1: {
        id: 1,
        username: "SSJ Capy#6474",
        customStatus: "CAPYBARA OVER 9000 💢",
        profilePictureUrl: "https://cdn.drawception.com/images/panels/2017/5-4/wR4kkj9B1j-2.png",
        position: "owner",
        nickname: null,
        onlineStatus: "Idle"
    },
    2: {
        id: 2,
        username: "Capybaby#5767",
        customStatus: "CAPYBARA CAPYBARA CAPYBARA 🦫",
        profilePictureUrl: "https://i.pinimg.com/564x/66/6e/ec/666eecdd082565ca44425c681113ee0f.jpg",
        position: "member",
        nickname: null,
        onlineStatus: "Offline"
    }
  },
  friendRequests: {
      sent: {},
      received: {
          13: {
              requestId: 13,
              userId: 2,
              username: "Capybaby#5767",
              profilePictureUrl: "https://i.pinimg.com/564x/66/6e/ec/666eecdd082565ca44425c681113ee0f.jpg"
          }
      }
  },
  friends: {
      15: {
          friendshipId: 15,
          userId: 17,
          username: "Sean#6406",
          customStatus: "bruh 🦫",
          profilePictureUrl: "https://i.pinimg.com/originals/1b/bc/9c/1bbc9c249cfcf9bf40a49ae1575da3fb.jpg",
          onlineStatus: "Offline"
      }
  }
}
```