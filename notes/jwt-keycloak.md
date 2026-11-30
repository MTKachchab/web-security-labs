# JWT and Keycloak

## A small JWT API

I started a Node.js project and used Express, jsonwebtoken, moment and cookie-parser.

I first played with middlewares: logging in the route, logging in a middleware that calls next, and a middleware that answers directly and never reaches the route. That last case is the one I reused for authentication. If the token is missing or bad, the middleware answers 401 and stops.

The sign-in route checks two local test accounts and, if they match, signs a JWT for one hour. A later middleware reads the Authorization header, verifies the signature and the expiry, then either calls next or answers 401. With a valid token I could list users. Without a token, or with a bad one, I got 401.

I also added a verify route and a logout route that clears the cookie.

On the storage question, I chose an HttpOnly cookie so that JavaScript cannot steal the token, and I added a CSRF token for the other side of that choice. Access with the cookie but without the CSRF header was rejected.

## Keycloak

I ran Keycloak in Docker, in development mode, on a local port. In the admin console I created a realm, a confidential client and a test user. I am not writing the lab passwords here.

With Postman I requested tokens using the password grant. I received an access token, a refresh token and an id token. The access token lasted five minutes. A GET on the userinfo endpoint worked with the access token in the Authorization header, and it failed with 401 when the token had expired. The refresh token is what you use to get a new access token without asking the user to log in again.

I decoded the access token to check the usual fields: RS256, the issuer, the subject, the expiry, the client and the username. The signature could be checked with Keycloak's public key, which is the point of using a real authorization server instead of only a static secret in my app.
