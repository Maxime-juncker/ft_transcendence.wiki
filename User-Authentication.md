# User Authentication

all request will be written in javascript and assuming the server is running on locahost:8081
### prerequisites
before starting ft_transcendence run with a self sign certificate, you will need to add this line (or equivalent) to you js file:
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
on success the `response.status` will be 200 and the `json` will contain a token allowing for authentication on later request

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
on success the `response.status` will be 200 and the `json` will contain a token allowing for authentication on later request, the `totp` is needed only if the user has enable 2fa authentication.
\
a `404` status code will be return on authentication failure
***
## Login as Guest
signing as a guest is easier no need to create a user the server will do so for you
```javascript
var response = await fetch("https://localhost:8081/api/user/create_guest", {
	method: "POST"
})
```
on success the `response.status` will be 200 and the `json` will contain a token allowing for authentication on later request

***
## Login out
```javascript
var response = await fetch("https://localhost:8081/api/user/logout", {
	method: "POST",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>
	})
})
```