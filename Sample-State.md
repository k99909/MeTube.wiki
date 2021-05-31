```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "LeBranthony",
                lastName: "JaDavis",
                username: "lebranthonyJD23"
        },
        videos: {
            1: {
                id: 1,
                title: "Lebron Dunk",
                description: "Lebron with the poster!",
                uploaderId: 1,
                thumbnail: "https://www.si.com/.image/t_share/MTcwMzExMzEwNTc0MTAxODM5/lebron-dunk.jpg",
                videoURL: "https://youtu.be/HZPoyC31S-I",
                uploaded: "1 day ago",
                likesCount: 23,
                commentIds: [1, 2, 3]
            },
        },
        comments: {
            1: {
                id: 1,
                body: "that was a crazy dunk!",
                commenterId: 1,
                videoId: 1
            }
        }
    }
    ui: {
        loading: true/false
    },
    errors: {
        session: ["Password is too short"],
        comment: ["Cannot be blank"]
    },
    session: {
        currentUserId: 1
    }
}
```