# CSRF, XSS and CSP

All of this ran on small apps I started locally.

## CSRF

I used a tiny bank page with a session cookie and two local test users. One user starts with a balance of 500. The attacker page is just a form that posts a transfer to the bank and submits itself.

If the user is already logged in, the browser attaches the session cookie. The transfer went through and the balance moved from 500 to 400, without the user touching the real bank form.

SameSite on the cookie already blocked this basic case. I still added a CSRF token, because SameSite is not the whole story on every browser and every cross-site use. After the token check, the automatic form was rejected.

## XSS

I built a small comment app with Express and EJS. I first got a reflected XSS, then a stored one. The fix that actually held was escaping in the template. After that I added a Content Security Policy with Helmet.

I tried inline scripts, nonces and hashes, and I also tried a few bad CSP values on purpose to see what the browser still accepted. CSP helped, but I would not rely on it alone if the page still writes raw user input.

The lab stays on my machine. The goal was to see the bugs clearly enough to fix them.
