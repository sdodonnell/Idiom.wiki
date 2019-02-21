# Sample State

```javascript
{
    entities: {
      users: {
          4: {
            id: 4,
            name: "Michel de Montaigne",
          },
          20: {
            id: 20,
            name: "Mark Twain",
          },
          35: {
            id: 35,
            name: "Virginia Woolf"
          }
      },
      stories: {
          1: {
            id: 1,
            title: "On Cannibals",
            authorId: 4,
            likerIds: [20]
          }
      },
      bookmarks: {?},
      likes: {?},
      comments: {?},
      userFollows: {
          1: {
            id: 1,
            followerId: 20,
            followedId: 4
      }
    },
    ui: {
        loading: true/false
    },
    errors: {
        userErrors: [],
        storyErrors: [],
    },
    session: {
        currentUserId: 4
    }
}
```