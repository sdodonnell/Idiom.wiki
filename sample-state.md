# Sample State

```javascript
{
    entities: {
      users: {
          11: {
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
            title: "On Cannibals"
          }
      },
      bookmarks: {},
      likes: {},
      comments: {},
      userFollows: {}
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