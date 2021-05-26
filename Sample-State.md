```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "LeBranthony",
                lastName: "JaDavis",
                username: "lebranthonyJD23",
                profileImage: "https://scontent-lax3-2.xx.fbcdn.net/v/t1.6435-9/73713671_1448249988658525_2916042967305158656_n.jpg?_nc_cat=101&ccb=1-3&_nc_sid=730e14&_nc_ohc=ME5-ND-fL08AX81O1qj&_nc_ht=scontent-lax3-2.xx&oh=904f1802d6bd7b256bb7ab03b58b91a7&oe=60D22B36"
            },
        },
        videos: {
            1: {
                id: 1,
                title: "Lebron Dunk",
                description: "Lebron with the poster!",
                uploaderId: 1,
                thumbnail: "https://www.si.com/.image/t_share/MTcwMzExMzEwNTc0MTAxODM5/lebron-dunk.jpg",
                videoURL: "https://youtu.be/HZPoyC31S-I",
                published: "1 day ago",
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
        loading: true/false,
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