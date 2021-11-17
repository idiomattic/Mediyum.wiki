### Sample State
```javascript
{
  entities: {
    users: {
      7: {
        id: 7,
        name: "Keith Shasta",
        email: "kshasta@example.com 
      },
      41: {
        id: 41,
        name: "Geoff Reed",
        email: "geoff.ree_d123@email.com"
      }
    },
    stories: {
      1: {
        id: 1,
        title: "3 Books to Bolster Your Coffee Table",
        authorId: 7,
      },
      2: {
        id: 2,
        body: "11 Habits of Bird Watchers",
        authorId: 41,
      }
    },
    comments: {
        141: {
           id: 141,
           body: 'The second book makes me look very smart.  Thanks!',
           commenterId: 41,
           storyId: 1
        }
    },
    follows: {
        1: {
           id: 1, 
           followerId: 41,
           followeeId: 7
        }
    },
    claps: {
        1: {
           id: 1, 
           clapperId: 7,
           storyId: 1,
           commentId: 141
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
  },
  session: { currentUserId: 41 }
}
```

`claps` and `follows` are joins tables