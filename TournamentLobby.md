# Tournament Lobby

All request will be written in javascript and assuming the server is running on localhost:8081
### Prerequisites
Before starting ft_transcendence run with a self sign certificate, you will need to add this line (or equivalent) to you js file:
```javascript
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```
***
## Start a tournament
```javascript
const res = await fetch('/api/start-tournament',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ tournamentId: this.tournamentId, token: MainUser.Instance?.token })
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
await fetch('/api/leave-tournament',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify
	({
		tournamentId: this.tournamentId,
		token: MainUser.Instance?.token
	})
});
```
On success the `response.status` will be 200  
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the tournament id is invalid  
A `500` status code will be returned if any other error occurred