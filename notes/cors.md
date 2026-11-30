# CORS lab

I ran two local origins: an API on one port and a page that acted as the attacker on another port. Same host, different ports, so the browser treats them as different origins.

On the weak API, after login, a session cookie was set. A request to the profile endpoint then returned a lab user and an admin role. The server copied the Origin header it received into Access-Control-Allow-Origin and also sent Access-Control-Allow-Credentials: true. Because of that, the attacker page could call the profile endpoint with credentials included and actually read the response.

A star in Access-Control-Allow-Origin is not the same bug in this case. Browsers refuse to combine a star with credentials. The dangerous pattern is a precise origin that is just an echo of whatever the caller sent.

I also checked preflight. An OPTIONS request came back with a wide list of methods and headers. That is more than the app needed.

## The fix I put in place

I replaced the echo with a strict allowlist and I compare the full origin, not a suffix of the hostname. A suffix check can be fooled by a name that only ends the same way. I reduced the allowed methods and headers, I tightened the session cookie, and the profile route checks the session for real.

After the change, a trusted origin still worked and the local attacker origin was blocked.

## Things I want to remember

An origin is the scheme, the host and the port. HttpOnly, SameSite and Secure on the cookie each cover a different angle: no access from JavaScript, fewer cross-site sends, and HTTPS only.
