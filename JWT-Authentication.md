Pivot utilizes a split-token design that allows secure authentication. Below is how we went about it and how authentication works. 

### Login 

Login uses the route `/api/auth/login` to verify an email and password against the user table, which uses bcrypt to securely store user passwords.  

### JWT Tokens
The backend will create the two JWT tokens needed in the access token and the refresh token. These tokens are signed using the `RS256` algorithm. So Pivot holds a private key that is used to sign all JWT tokens, while a public key will verify them. 

The refresh token is set as an httpOnly cookie, scoped to the routes in `/api/auth`. This refresh token carries a unique jti (JWT ID) that allows for invalidating active sessions before natural token expiration. This jti is stored in Redis in order to enable this process on logout, refresh, and any other process that may close or reload the application. Furthermore, the access token is returned to the frontend and saved in the clients memory, rather than cookies or local storage. The access token is set to invalidate every 15 minutes, and the refresh token every 30 days.  

### Refresh Cycle
The token refresh cycle uses a background timer that activates 60 seconds before access token expiration. When activated the browser will send the refresh cookie to `/api/auth/refresh` where the backend will refresh the JWT against the saved allowlist inside of Redis. Once the user is confirmed, a new access token is issued and the old jti in Redis is revoked and a new one is stored. The main reason for this is to prevent stolen tokens being validated so a stolen token is invalidated as soon as a user refreshes.  

These tokens are used to also authenticate each API request, (Authorization: Bearer <access_token>), to verify a token's signature and authorize the request

### Logout
Once a user logs out, the route `/api/auth/logout` will extract the jti from the refresh cookie and revoke it from redis. The httpOnly cookie is cleared and the frontend clears the in-memory access token. While this access token is still valid until its 15 minute timer is up, once expired it will not automatically renew.