# Sample State

```javascript
{
    entities: {
        users: {
            10: {
                id: 10,
                firstName: "Mavin",
                lastName: "Loch",
                gender: "male",
                email: "real_email@appacademy.com",
                education: "App Academy",
                location: "San Francisco",
                aboutMe: "coding is cool !!",
                birthday: "August 30, 2019"
            }
        },
        posts: {
            56: {
                id: 56,
                body: "my first post"
                authorId: 2,
                locationId: 2
            }
        }
        comments: {
            1: {
                id: 1,
                body: "first comment!!!"
                authorId: 2,
                postId: 56,
                parentId: null
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 36,
                postId: 337,
                commentId: 3,
                reaction: "Love"
            }
            2: {
                id: 2,
                userId: 72,
                postId: 337,
                commentId: null,
                reaction: "Haha"
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        statusUpdate: ["Body cannot be blank"]
    },
    session: { currentUserId: 1 }
    }
}
```
