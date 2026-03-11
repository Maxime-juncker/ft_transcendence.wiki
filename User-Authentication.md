# User Authentication

All requests will be written in JavaScript and assuming the server is running on localhost:8081
### Prerequisites
Before starting ft_transcendence run with a self sign certificate, you will need to add this line (or equivalent) to your js file:
```javascript
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```
***
## Create a new user
```javascript
var response = await fetch("https://localhost:8081/api/user/create", {
	method: "POST",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		username: "<username>",
		passw: "<password>",
		email: "<email>"
	})
})
```
On success the `response.status` will be 200 and the response will contain a cookie jwt_session allowing for authentication on later requests

***
## Login as user
```javascript
var response = await fetch("https://localhost:8081/api/user/login", {
	method: "POST",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		passw: "<password>",
		email: "<email>",
		totp: "<2fa code>"
	})
})
```
On success the `response.status` will be 200 and the response will contain a cookie jwt_session allowing for authentication on later requests, the `totp` is needed only if the user has enabled 2fa authentication.
\
A `404` status code will be returned on authentication failure
***
## Login as Guest
Signing in as a guest is easier, no need to create a user, the server will do so for you
```javascript
var response = await fetch("https://localhost:8081/api/user/create_guest", {
	method: "POST"
})
```
On success the `response.status` will be 200 and the response will contain a cookie jwt_session allowing for authentication on later requests

***
## Log out
```javascript
var response = await fetch("https://localhost:8081/api/user/logout", {
	method: "POST",
	credentials: 'include',
	headers: { 'content-type': 'application/json' },
})
```