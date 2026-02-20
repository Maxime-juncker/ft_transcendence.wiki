This page will cover getting public infos on a user, you will need an id or a username to continue.

***

The public infos of the user will be the following json:
```json
{
    "id":1,
    "name":"bot",
    "avatar":"/public/avatars/default.png",
    "status":0,
    "is_login":0,
    "source":-2,
    "created_at":"2025-12-20 17:50:26",
    "elo":1000,
    "games_played":0,
    "wins":0,
    "rank":1
} 
```
| field | description |
|-------|-------------|
|id     | id of user  |
|name     | name of user  |
|avatar     | path of the profile picture of the user  |
|status     | status of the user (available, busy, in_game, etc...)  |
|is_login     | is the user online  |
|source     | source of the user's creation (guest: -1, internal: 0, 42 api: 1)  |
|created_at| time of the user's creation |
|elo| current elo score of the user |
|wins| number of games won |
|rank| rank of the user (currently has no effect) |

***
### Get info with token
(learn to get a token [here](https://github.com/Maxime-juncker/ft_transcendence/wiki/User-Authentication))
```javascript

const response = await fetch("https://localhost:8081/api/user/get_profile_token", {
    method: "POST",
    headers: {
        'content-type': 'application/json'
    },
    body: JSON.stringify({
        token: data.token
    })
});
```

***
### Get a User by Name
```javascript
const response = await fetch(`/api/user/get_profile_name?profile_name=<username>`);
```

***
### Get a User by Id
```javascript
const response = await fetch(`/api/user/get_profile_id?user_id=<id>`);
```