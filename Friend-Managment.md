### How to manage a user

this page will cover how to add / remove friends, block / unblock users, and how to change user infos
prerequisites
- a server running
- most request will require a token, get one [here](https://github.com/Maxime-juncker/ft_transcendence/wiki/User-Authentication)

***

## Get Friends of user
```javascript
var response = await fetch(`/api/friends/get?user_id=<id>`);
```
in case of success, the data will be under this format:
```
[
    {"user1_id":<id1>,"user2_id":<id2>,"pending":<0/1>,"sender_id":<id1 / id2>},
    ...
    ...
]
```
| field | description |
|------|-------------|
| user1_id | id of user1 |
| user2_id | id of user2 |
| pending | is the request accepted (true or false) |
| sender_id | who send the request |


***
## Sending a Friend Request
```javascript
var response = await fetch("/api/friends/send_request", {
	method: "POST",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>,
		friend_id: <friend_id>
	})
});
```
***
### Accepting a Request
```javascript
const response = await fetch("/api/friends/accept", {
	method: "POST",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>,
		friend_id: <friend_id>
	})
});
```
***
### Removing a Friend
> [!TIP]
> use this route to delete a friend request accepted or not

```javascript
const response = await fetch('/api/friends/remove', {
	method: "DELETE",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>,
		friend_id: <friend_id>
	})
});
```