# How to manage blocked users

this page will cover how change password, name, email, avatar, status, delete user, reset user

> [!IMPORTANT]
> you will need a user token for all following request

## Update User Password
```typescript
const response = await fetch("/api/user/update/passw", {
	method: "POST",
	headers: {
		'content-type': 'application/json'
	},
	body: JSON.stringify({
		token: <token>,
		oldPass: <old_password>,
		newPass: <new_password>
	})
});
```
***

## Update Name
```typescript
const response = await fetch("/api/user/update/name", {
	method: "POST",
	headers: {
		'content-type': 'application/json'
	},
	body: JSON.stringify({
		token: <token>,
		name: <name>
	})
});
```

***

## Update Email
```typescript
const response = await fetch("/api/user/update/email", {
	method: "POST",
	headers: {
		'content-type': 'application/json'
	},
	body: JSON.stringify({
		token: <token>,
		email: <email>
	})
});
```

***

## Update Status

when updating the status, use one of these codes, anything else will default to unknow status
|status id| description |
|--------|----------|
|-2|UNKNOW|
|-1|UNAVAILABLE|
|0|AVAILABLE (default)|
|1|BUSY|
|2|IN GAME|

```typescript
const response = await fetch("/api/user/set_status", {
	method: "POST",
	headers: {
		'content-type': 'application/json'
	},
	body: JSON.stringify({
		token: <token>,
		new_status: <status>
	})
});
```

***

## Upload New Avatar
> [!TIP]
> in js/ts the file is expected to be a `FormData` type

```typescript
var response = await fetch("/api/user/upload/avatar", {
	method: "POST",
	headers: { 'token': this.m_token },
	body: file
});
```
on success the json data will be:
```
{
	Success:	...,
	filename:	...,
	mimetype:	...,
	encoding:	...,
	path:		...
}
```

***

## Reseting a user
> [!WARNING]
> after the request is made, the data will be lost, no going back!
```typescript
const response = await fetch ('api/user/reset', {
	method: "DELETE",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>
	})
});
```
***

## Deleting a user
> [!WARNING]
> after the request is made, ALL data will be lost, login back to account will be impossible
```typescript
const response = await fetch ('api/user/delete', {
	method: "DELETE",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>
	})
});
```

