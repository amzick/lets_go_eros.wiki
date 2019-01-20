# Sample State
```
{
    entities: {
        users: {
            123: {
                id: 123,
                fname: "Erica",
                birthday: [date],
                location: 10013,
                gender: "F",
                profile_picture: "url",
                imageIds: [45245, 50634...]
                match_percentage: 62
            },
            256: {
                id: 256,
                fname: "Danielle",
                birthday: [date],
                location: 11216,
                gender: F,
                profile_picture: "url",
                imageIds: [302,305...]
                match_percentage: 97.3
            },
            .....will likely be a LOT of users data since each page is littered with user icons
        },
        images: {
            45245: {
                id: 45245,
                url: "url"
            },
            9826: {
                id: 9826,
                url: "url"
            },
            ....
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        user: [],
        img: ["Image cannot be displayed"],
    },
    session: {
        currentUserId: 908
    }
}
```