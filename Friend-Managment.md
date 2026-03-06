### How to manage a user

This page will cover how to add/remove friends
### Prerequisites
- a server running
- most requests will require a token, get one [here](https://github.com/Maxime-juncker/ft_transcendence/wiki/User-Authentication)

***

## Get Friends of a user
```javascript
var response = await fetch(`/api/friends/get?user_id=<id>`);
```
In case of success, the data will be under this format:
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
| pending | is the requests accepted (true or false) |
| sender_id | who sent the request |


***
## Sending a Friend Request
```javascript
var response = await fetch("/api/friends/send_request", {
	method: "POST",
	headers: { 'content-type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		friend_id: friendId
	})
});

```
***
### Accepting a Request
```javascript
response = await fetch("/api/friends/accept", {
	method: "POST",
	headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		friend_id: id
	})
});
```
***
### Removing a Friend
> [!TIP]
> Use this route to delete a friend request accepted or not

```javascript
const response = await fetch('/api/friends/remove', {
	method: "DELETE",
	headers: { 'content-type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		friend_id: user.id
	})
});

```