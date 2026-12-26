# Sign In With…

What happens when one site vouches for you to another? OAuth 2.0 with PKCE, OpenID Connect, SAML, device login, API keys and machine logins, from the everyday idea to the single lines in a token.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/sign-in-with/

This is the second of two pages on authentication. The first, [Proving It's You](../proving-its-you/), shows how a site checks you itself: passwords, codes, passkeys and sessions.

## How it's organised

Everything builds on three kinds of note. Each keeps its colour on the whole page. A one-time code, which is only swapped for a note, is a dashed line.

| Note | Examples |
|---|---|
| **Who you are** | ID token (OpenID Connect), assertion (SAML) |
| **What's allowed** | access token, refresh token (OAuth) |
| **Which program it is** | API key, client secret, signed statement |

Two parts use them:

| Part | Ways | Steps |
|---|---|---|
| With a person | OpenID Connect, OAuth 2.0, SAML 2.0, device login | agree, send off, prove, come back, check, use, end |
| Without a person | API key, client credentials, signed statement | set up, get a token, use, check, replace |

## Views

Add `#overview`, `#fits`, `#map`, `#follow`, `#side`, `#whatif`, `#try`, `#concepts`, `#compare` or `#deep` to the URL to open a view directly.

- **High level:** the three kinds of note, where you meet them, and what goes wrong when they're mixed up.
- **Interview** group:
  - **Which fits?** Up to three questions lead to a method.
  - **Redirect map:** the real requests, with every parameter explained. Dashed lines pass through your browser, solid lines don't.
  - **Step by step:** one way, seen by you, the app, the login service or all. Lists what each side knows so far, and what it never gets.
  - **Side by side:** two to four ways, stacked, with matching roles in the same column.
  - **What if…?** Eight attacks, each against a careless and a careful app.
  - **Try it:** PKCE, checking an ID token, comparing return addresses, and a SAML-like document with two notes.
  - **Concepts** and **Compare.**
- **Deep internals:** OAuth, OpenID and SAML, tokens and keys, with the names used in the specifications.

Arrow keys move through the steps, space pauses the animations.

## What's real and what's illustrative

- **Checked in December 2026** against RFC 6749, 6750, 7009, 7523, 7636, 7662, 8414, 8628, 8693, 8705, 9068, 9207, 9449, 9700, 9728 and 10017, the OAuth 2.1 draft (version 18), OpenID Connect Core and Back-Channel Logout, the SAML 2.0 profiles, NIST SP 800-63C-4 and the OWASP cheat sheet on SAML.
- **Really calculated:** everything under "Try it", with the browser's Web Crypto. Nothing is sent anywhere. The SAML experiment is a model: real SAML has namespaces and its own way of signing.
- **Simplified:** each step shows only the main messages, and real products differ.
- **Made up:** all names, addresses and log lines. Some codes and tokens are the examples from the standards.

## Structure of `index.html`

- `KIND`, `NOTES`, `WAYS`, `MIXES`: the kinds of note and the high level view.
- `ASK`, `FITS`, `PRESETS`: the questions and their answers.
- `ACTS`, `ROUTES`, `CELLS`, `KNOW`: the two parts, their ways, the messages of every step, and who learns what. The fourth value of a message is what it carries.
- `HOPS`: the requests of the redirect map.
- `ATT`: the attacks. `CONCEPTS`: the terms. `DEEPT`: the deep topics. `TRY`: the experiments.
- The animation engine is copied from the other pages.
