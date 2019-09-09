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
                email: "real_email@appacademy.com",la
                profilePhoto: "",
                coverPhoto: "",
                education: "App Academy",
                location: "San Francisco",
                aboutMe: "coding is cool !!",
                birthday: "August 30, 2019"
                friendIds: [2, 45, 65, 78],
                postIds: [77, 12],
                commentIds: [41, 27],
                likeIds: [344, 91, 48]
            }
        },
        posts: {
            56: {
                id: 56,
                body: "my first post"
                authorId: 2,
                locationId: 2,
                commentIds: [3, 7],
                likeIds: [22, 56, 37]
            }
        }
        comments: {
            1: {
                id: 1,
                body: "first comment!!!"
                authorId: 2,
                postId: 56,
                parentId: null,
                childIds: [13, 19],
                likeIds: [44, 16, 7]
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 36,
                postId: null,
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
