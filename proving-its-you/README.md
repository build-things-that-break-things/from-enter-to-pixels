# Proving It's You

What happens when you log in, and how does a site know that it's really you? Starts with the three kinds of proof and goes from there to passwords, codes, push messages, passkeys and sessions.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/proving-its-you/

This is the first of two pages on authentication. The second, [Sign In With…](../sign-in-with/), shows what happens when one site vouches for you to another (OAuth, OpenID Connect, SAML).

## How it's organised

Everything builds on three kinds of proof. Each keeps its colour on the whole page.

| Proof | Examples |
|---|---|
| **Who you are** | fingerprint, face |
| **What you know** | password, PIN |
| **What you have** | phone, authenticator app, security key, passkey |

Two parts use them:

| Part | Ways | Steps |
|---|---|---|
| Log in | password, + text code, + app code, + push, passkey | set up, claim, first proof, second proof, let in, locked out |
| Stay logged in | server session, signed token (JWT), device-bound session (DBSC) | start, use, check, renew, log out |

## Views

Add `#overview`, `#build`, `#follow`, `#side`, `#whatif`, `#try`, `#concepts`, `#compare` or `#deep` to the URL to open a view directly.

- **High level:** the three kinds of proof, what belongs to each, and what really reaches the site.
- **Interview** group:
  - **Build a login:** pick pieces and see which kinds of proof they fill, and what the result holds against.
  - **Step by step:** one way, with a You, Both or The site view. The site's view shows what it never gets to see.
  - **Side by side:** two to four ways, stacked, with matching roles in the same column.
  - **What if…?** Six attacks and one accident, for every login or session.
  - **Try it:** an app code calculator, a passkey signature, a token to tamper with, and stored passwords.
  - **Concepts** and **Compare.**
- **Deep internals:** passwords and codes, passkeys, and sessions, with the names used in the specifications.

Arrow keys move through the steps, space pauses the animations.

## What's real and what's illustrative

- **Checked in December 2026** against NIST SP 800-63B-4, WebAuthn Level 3, RFC 4226, 6238, 7519, 8725, 9106 and 9700, the RFC 6265bis and DBSC drafts, and the OWASP cheat sheets on password storage and session management.
- **Really calculated:** everything under "Try it", with the browser's Web Crypto. Keys and secrets are made up on the spot and forgotten when you leave. Nothing is sent anywhere. The passkey is a model: none is stored on your device.
- **Simplified:** each step shows only the main messages, and real products differ. The results in "Build a login" assume that an attacker has to get past every piece.
- **Made up:** all names, numbers, addresses and log lines.

## Structure of `index.html`

- `KIND`, `PROOFS`, `WAYS`, `TWOS`: the three kinds of proof and the high level view.
- `PIECES`, `BUILDS`, `CHECKS`: the login builder. Its results must match the cells of `ATT`.
- `ACTS`, `ROUTES`, `CELLS`: the two parts, their ways, and the messages of every step. The fourth value of a message is the proof it carries.
- `ATT`: the attacks. `CONCEPTS`: the terms. `DEEPT`: the deep topics. `TRY`: the calculators.
- The animation engine is copied from the other pages.
