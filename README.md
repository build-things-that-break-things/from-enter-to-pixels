# Tech zoom visualisations

A collection of interactive, zoomable explainers. Each one takes a classic "what actually happens when…" question and shows it at increasing depth.

Each topic lives in its own subfolder, with a single-file `index.html` you can open directly in a browser.

**View them live:** https://build-things-that-break-things.github.io/from-enter-to-pixels/

| Topic | Folder | Live | Question | Status |
|---|---|---|---|---|
| Web page load | [`web-page-load/`](web-page-load/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/web-page-load/) | What happens when you type google.com and press Enter? | High level, Interview and Machine internals depths |
| Secure channels | [`secure-channels/`](secure-channels/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/secure-channels/) | How do HTTPS, SFTP, SSH tunnels, VPNs and Tailscale work, and which should I use? | High level, Interview and Deep internals depths |
| Boot sequence | [`boot-sequence/`](boot-sequence/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/boot-sequence/) | What happens between the power button and the login screen, on PCs, servers and VMs, including network boot? | High level, Interview and Deep internals depths |
| Web attacks | [`web-attacks/`](web-attacks/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/web-attacks/) | How do SQL injection, XSS, SSRF and other web attacks differ, and how do you stop them? (OWASP Top 10:2025) | High level, Interview and Deep internals depths |
| How LLMs work | [`how-llms-work/`](how-llms-work/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/how-llms-work/) | How are large language models made and trained, and what is different when you use one? | High level, Interview and Deep internals depths |
| Mobile networks | [`mobile-networks/`](mobile-networks/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/mobile-networks/) | What sits between your phone and the rest of the world, and what changed from 2G to 5G? | High level, Interview and Deep internals depths. Part 1 of 3 |
| What your phone does | [`phone-activities/`](phone-activities/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/phone-activities/) | What happens when your phone signs in, sends a text, makes a call or loads a page, on 2G to 5G? | High level, Interview and Deep internals depths. Phone or operator point of view. Part 2 of 3 |
| Staying connected | [`staying-connected/`](staying-connected/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/staying-connected/) | What happens to your call when you move, lose the signal, or part of the network fails? | High level, Interview and Deep internals depths. Drive simulator and fault map. Part 3 of 3 |
| Proving it's you | [`proving-its-you/`](proving-its-you/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/proving-its-you/) | What happens when you log in, and how does a site know that it's really you? | High level, Interview and Deep internals depths. Login builder, attacks and live calculators. Part 1 of 2 |
| Sign in with… | [`sign-in-with/`](sign-in-with/) | [open](https://build-things-that-break-things.github.io/from-enter-to-pixels/sign-in-with/) | What happens when one site vouches for you to another? | High level, Interview and Deep internals depths. Redirect map, attacks and live checks. Part 2 of 2 |

## Shared conventions

- **One data model, many views.** Each page keeps its content in one list of stages and steps. Every view (map, layer stack, sequence, cheat sheet…) renders from that list, so switching views keeps your place.
- **Depth levels.** Each topic has a plain-language "High level" overview for anyone, an "Interview" depth, and deeper levels (OS, drivers, firmware, hardware). The deeper levels are added as extra fields on the same steps, not as separate pages.
- **Grouped tabs.** The views run left to right from simple to detailed: High level, then an outlined Interview group, then the deeper level.
- **Same controls everywhere.** Arrow keys, Pause animation (space bar) and a looping Auto-advance.
- **Self-contained.** Shared code such as the packet-animation engine is copied into each page rather than linked. No build step. Fonts come from Google Fonts. Everything else is inline.
- **Works anywhere.** Each page is a complete HTML document (doctype, charset, viewport). It runs from GitHub Pages, from a local copy, or as a single published page. The "← All topics" link only appears on GitHub Pages or a local copy.

## Publishing (GitHub Pages)

The root `index.html` is the landing page that links the topics. `.nojekyll` tells GitHub Pages to serve the files as they are, without running Jekyll.

To turn it on: in the repository, open **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose **`main`** and **`/ (root)`**, then **Save**. The site appears at the URL above within a minute or two, and updates on every push to `main`. On a free account, Pages requires the repository to be public.

To add a topic: create a new folder with its own `index.html` and `README.md`, add a card to the root `index.html`, and add a row to the table above. Copy the three icon `<link>` lines from an existing topic page; they point to `../favicon.svg`.

The site icon is `favicon.svg`, a pixel-art Enter key, with `favicon-32.png` and `apple-touch-icon.png` (180×180) as fallbacks for browsers and home screens that don't use SVG. To change it, edit the SVG and re-export the PNGs, for example on macOS: `qlmanage -t -s 512 -o /tmp favicon.svg`, then `sips -z 32 32` and `sips -z 180 180` on the result.
