**SSO Gateway**
**The SSO Gateway is responsible for:**

> Validating user credentials.
> Managing user identity.
> Retrieving the user's groups and access levels.
> Creating the JWT.
> Redirecting the authenticated user back to the requesting client application.

**Client Application**
**The client application is responsible for:**

> Redirecting unauthenticated users to the SSO Gateway.
> Receiving the JWT after successful authentication.
> Validating the received JWT.
> Reading the claims contained within the token.
> Creating an authenticated session for the user.

