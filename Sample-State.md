# Sample State

```
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "These images really helped show the process!",
        userId: 2,
        projectId: 4
      }
    },
    users: {
      1: {
        id: 1,
        username: "octopusma"
      }
    }
  },
    projects: {
      1: {
        id: 1,
        title: "Retro Cocktail Cabinet"
        description: "A table-style, sit-down, version of an arcade cabinet"
      }
    }
  },
    steps: {
      99: {
        id: 99,
        projectId: 137,
        body: "You can build your own controls by ordering the individual buttons, trackball, spinner, wires, and what’s called an I-PAC controller and plug it into your PC or you can order pre-built controls that fit cleanly into the cabinet and easily connect to your PC."
      }
    }
  },
    tags: {
      7: {
        id: 7,
        name: console
      }
    }
  },
    projectTags: {
      42: {
        id: 42,
        projectId: 4,
        tagId: 7
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    newProject: ["Project title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```