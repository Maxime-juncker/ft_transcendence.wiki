# Tournament Lobby

## Start a tournament
```javascript
const res = await fetch('/api/tournament/start',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({ lobbyId: <id> })
});

```
On success the `response.status` will be 200  
\
A `400` status code will be returned if the token is invalid  
A `403` status code will be returned if you're not the owner of the tournament  
A `404` status code will be returned if the tournament id is invalid  
A `409` status code will be returned if the tournament has already started  
A `500` status code will be returned if any other error occurred  
***
## Leave a tournament
```javascript
const res = await fetch('/api/tournament/leave',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify ({ lobbyId: <id> })
});

```
On success the `response.status` will be 200  
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the tournament id is invalid  
A `500` status code will be returned if any other error occurred