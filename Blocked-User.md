### How to manage blocked users

This page will cover how to get/add/remove users from your blocked list.
> [!NOTE]
> This section will require:  
> A server running. \
> A token, get one [here](https://github.com/Maxime-juncker/ft_transcendence/wiki/User-Authentication)

***
### Get Blocked Users
```javascript
const response = await fetch('/api/user/blocked_users', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ token: <token> })
});
```

This request will return the following json:
```
[
    { "user2_id": <id> },
]
```

***
### Block a User
You will need the id of the user to block
```javascript
const res = await fetch('/api/user/block', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ 
		token: <token>,
		id: <id>
	})
});
```

***
### Unblock a User
You will need the id of the user to unblock
```javascript
const res = await fetch('/api/user/unblock', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ 
		token: <token>,
		id: <id>
	})
});
```
