# Tournament Menu

All request will be written in javascript and assuming the server is running on localhost:8081
### Prerequisites
Before starting ft_transcendence run with a self sign certificate, you will need to add this line (or equivalent) to you js file:
```javascript
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```
***
## Create a tournament
```javascript
const res = await fetch('/api/create-tournament',
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json', },
	body: JSON.stringify({ token: MainUser.Instance?.token, type: 'public' }),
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
	body: JSON.stringify({ tournamentId: id, token: MainUser.Instance?.token })
});
```
On success the `response.status` will be 200  
The `json` will contain the tournament id
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the tournament id is invalid or the user is not found  
A `500` status code will be returned if any other error occurred