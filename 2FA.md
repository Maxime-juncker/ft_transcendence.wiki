## This section will cover how to manage the 2FA of a user

> [!IMPORTANT]
> You will need a user token to continue

> [!WARNING]
> 2FA is only available on internal profile (user created as a guest or via oauth2 will be rejected)

To use 2FA a validator app will be required (e.g: Google Authenticator) \
Scan the QR code to get the 2FA code.

***
## Get new 2FA code
```typescript
var response = await fetch("/api/totp/reset", {
	method: 'POST',
	headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		email: <email>,
    })
});

```
***
## Validate 2FA code
```typescript
var response = await fetch("/api/totp/validate", {
	method: 'POST',
	headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer <token>` },
	body: JSON.stringify({
		totp: totp,
	})
});

```
Once a 2FA code has been validated, the user must provide the 2FA code at each login
***
## Delete 2FA code
```typescript
var response = await fetch("/api/totp/remove", {
	method: 'POST',
	headers: { 'Authorization': `Bearer <token>` },
});

```