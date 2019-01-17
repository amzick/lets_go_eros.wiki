# Sample State
```json
{
    entities: {
        users: {
            123: {
                id: 123,
                fname: "Erica",
                birthday: 07 / 14 / 84,
                location: 10013,
                gender: F,
                profile_picture: "url",
                match_percentage: 62 %
            },
            256: {
                id: 256,
                fname: "Danielle",
                birthday: 09 / 12 / 89,
                location: 11216,
                gender: F,
                profile_picture: "url",
                match_percentage: "97.3%"
            },
            .....will likely be a LOT of users data since each page is littered with user icons
        },
        images: {
            id: 45245: {
                id: 45245,
                url: "url"
            },
            id: 9826: {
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