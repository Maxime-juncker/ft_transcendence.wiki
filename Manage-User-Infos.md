# How to manage a user

This page will cover how to change password, name, email, avatar, status, delete user, reset user

> [!IMPORTANT]
> You will need a user token for all following requests

## Update User Password
```typescript
const res = await fetch("/api/user/update/passw", {
	method: "POST",
	headers: {
		'content-type': 'application/json',
		'Authorization': `Bearer <token>`
	},
	body: JSON.stringify({
		oldPass: <oldPass>,
		newPass: <newPassw>
	})
});

```
***

## Update Name
```typescript
const res = await fetch("/api/user/update/name", {
	method: "POST",
	headers: { 'content-type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({ name: <name> })
});

```

***

## Update Email
```typescript
const res = await fetch("/api/user/update/email", {
	method: "POST",
	headers: { 'content-type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({ email: <email> })
});
```

***

## Update Status

When updating the status, use one of these codes, anything else will default to unknown status
|status id| description |
|--------|----------|
|-2|UNKNOWN|
|-1|UNAVAILABLE|
|0|AVAILABLE (default)|
|1|BUSY|
|2|IN GAME|

```typescript
var response = await fetch("/api/user/set_status", {
	method: "POST",
	headers: { 'content-type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		new_status: <status>
	})
});

```

***

## Upload New Avatar
> [!TIP]
> In JS/TS the file is expected to be a `FormData` type

```typescript
var response = await fetch("/api/user/upload/avatar", {
	method: "POST",
	headers: { 'Authorization': `Bearer <token>` },
	body: file
});

```
On success the json data will be:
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

## Resetting a user
> [!WARNING]
> After the request is made, the data will be lost, no going back!
```typescript
const res = await fetch ('api/user/reset', {
	method: "DELETE",
	headers: { 'Authorization': `Bearer <token>` },
});

```
***

## Deleting a user
> [!WARNING]
> After the request is made, ALL data will be lost, logging back into the account will be impossible
```typescript
const res = await fetch ('api/user/delete', {
	method: "DELETE",
	headers: { 'Authorization': `Bearer <token>` },
});

```

