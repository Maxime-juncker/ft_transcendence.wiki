## This section will cover how to manage the 2fa of a user

> [!IMPORTANT]
> You will need a user token to continue

> [!WARNING]
> 2fa is only available on internal profile (user created as guest or via oauth2 will be rejected)

to use 2fa a validator app will be required (e.g: google validator) \
scan the qrcode to get the 2fa code.

***
## Get new 2fa code
```typescript
const response = await fetch("/api/totp/reset", {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>,
		email: <email>,
	})
});
```
***
## Validate 2fa code
```typescript
const response = await fetch("/api/totp/validate", {
	method: 'POST',
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: <token>,
		totp: <2fa_code>,
	})	
});
```
once a 2fa code has been validated, the user must provide the 2fa code at each login
***
## Delete 2fa code
```typescript
const res = await fetch ('api/user/delete', {
	method: "DELETE",
	headers: { 'content-type': 'application/json' },
	body: JSON.stringify({
		token: this.m_token
	})
});
```