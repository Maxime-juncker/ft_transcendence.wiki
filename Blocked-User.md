### How to manage blocked users

this page will cover how to get / add / remove user from your blocked list.
> [!NOTE]
> this section will require:  
> a server running. \
> a token, get one [here](https://github.com/Maxime-juncker/ft_transcendence/wiki/User-Authentication)

***
### Get Block Users
```javascript
const response = await fetch('/api/user/blocked_users', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ token: <token> })
});
```

this request will return the following json:
```
[
    { "user2_id": <id> },
]
```

***
### Block a User
you will need the id of the user to block
```javascript
const res = await fetch('/api/user/block', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ 
		token: <token>
		id: <id>
	})
});
```

***
### Unblock a User
you will need the id of the user to unblock
```javascript
const res = await fetch('/api/user/unblock', {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ 
		token: <token>
		id: <id>
	})
});
```
