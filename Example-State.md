```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "alex",
        email: "alex@example.com"
      }
    },
    notebooks: {
      1: {
        id: 1,
        title: "notebook1",
        user_id: 1
      },
      2: {
        id: 2,
        title: "notebook2",
        user_id: 1
      }
    },
    notes: {
      1: {
        id: 1,
        title: "note1",
        body: "this is note 1",
        user_id: 1,
        notebook_id: 1
      },
      2: {
        id: 2,
        title: "note2",
        body: "this is note 2",
        user_id: 1,
        notebook_id: 1
      },
      3: {
        id: 3,
        title: "note3",
        body: "this is note 3",
        user_id: 1,
        notebook_id: 2
      },
      4: {
        id: 4,
        title: "note4",
        body: "this is note 4",
        user_id: 1,
        notebook_id: 2
      },
    },
    tags: {
      1: {
        id: 1,
        title: "cows",
        user_id: 1
      },
      2: {
        id: 2,
        title: "frogs",
        user_id: 1
      }
    },
    trash_notes: {
      1: {
        id: 1,
        title: "note5",
        body: "this is note 5",
        user_id: 1
      }
    }
  },
  ui: {
    loading: true/false,
    currentNotebook: 1,
    currentNote: {...note}
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```