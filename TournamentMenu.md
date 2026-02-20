# Tournament Menu

## Create a tournament
```javascript
const res = await fetch('/api/create-tournament',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json', },
	body: JSON.stringify({ token: <token>, type: <type> }),
});
```
On success the `response.status` will be 201  
The `json` will contain the tournamentId
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the user is not found  
A `422` status code will be returned if the tournament type is invalid  
A `500` status code will be returned if any other error occurred  
***
## Join a tournament
```javascript
const res = await fetch('/api/join-tournament',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ tournamentId: <id>, token: <token> })
});
```
On success the `response.status` will be 200  
The `json` will contain the tournament id
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the tournament id is invalid or the user is not found  
A `500` status code will be returned if any other error occurred