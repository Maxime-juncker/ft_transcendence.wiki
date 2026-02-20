# Game

All request will be written in javascript and assuming the server is running on localhost:8081
### Prerequisites
Before starting ft_transcendence run with a self sign certificate, you will need to add this line (or equivalent) to you js file:
```javascript
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```
***
## Create a game
```javascript
const response = await fetch(`https://${window.location.host}/api/create-game`,
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ mode: this.mode, token: MainUser.Instance?.token }),
});
```
On success the `response.status` will be 201 for local and bot, 202 for an online and duel game, then 201 when an opponent is found  
The `json` will contain the game parameters such as gameId, playerSide, paddleHeight, paddleWidth, paddlePadding and ballSize.
\
A `400` status code will be returned if the token is invalid  
A `422` status code will be returned if the game mode is invalid  
A `500` status code will be returned if any other error occurred  
***
## Starting a game
```javascript
const response = await fetch(`https://${window.location.host}/api/start-game/${this.gameId}`,
{
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ token: MainUser.Instance?.token })
});
```
On success the `response.status` will be 200  
The `json` will contain the game state.
\
A `400` status code will be returned if the token is invalid  
A `404` status code will be returned if the gameId is invalid  
A `500` status code will be returned if any other error occurred  
***
## Removing from a queue (online or duel)
```javascript
await fetch("/api/chat/removeQueue",
{
	method: "DELETE",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({ token: this.m_user.token })
});
```
On success the `response.status` will be 200
\
A `400` status code will be returned if the token is invalid