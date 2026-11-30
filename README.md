# Web security labs

School labs on web application security, written from work I did locally with Node.js and Express at ENSIBS. I first broke a few small apps on purpose, then I added the usual protections and checked that the attacks no longer worked.

I am not publishing the vulnerable servers or a ready-made attacker page. The notes describe what I tested and what I changed.

## Notes

- `notes/cors.md` : a bad CORS setup that reflects any Origin, then a strict allowlist
- `notes/csrf-xss-csp.md` : CSRF on a tiny bank app, reflected and stored XSS, then CSP with Helmet
- `notes/jwt-keycloak.md` : a JWT middleware I wrote, cookies and CSRF, then a Keycloak lab with Postman

## What I learned

CORS is easy to get wrong. Reflecting the Origin header while also allowing credentials is enough for another site to read a private API with the user's cookies.

SameSite on cookies stops a lot of basic CSRF, but a CSRF token is still the more complete fix. For XSS, escaping the output mattered more than anything I tried first, and CSP is a useful extra net, not a replacement.

For JWT I ended up preferring an HttpOnly cookie, plus a CSRF token, instead of putting the access token in JavaScript. Keycloak then showed me the same idea with signed tokens, short lifetimes and a refresh token.
