# Planning

Ideas, priorities and open items for the collection. This file is public along with the rest of the repository.

_Last updated: December 2026._

## Current topics

| Topic | Depths | Notes |
|---|---|---|
| [Web page load](web-page-load/) | High level · Interview · Machine internals | |
| [Secure channels](secure-channels/) | High level · Interview · Deep internals | |
| [Boot sequence](boot-sequence/) | High level · Interview · Deep internals | |
| [Web attacks](web-attacks/) | High level · Interview · Deep internals | Based on OWASP Top 10:2025 |
| [How LLMs work](how-llms-work/) | High level · Interview · Deep internals | Quotes Llama 3 / 3.1 figures, checked December 2026 |
| [Mobile networks](mobile-networks/) | High level · Interview · Deep internals | Page 1 of 3. Based on 3GPP specifications, checked December 2026. 6G dates are targets |
| [What your phone does](phone-activities/) | High level · Interview · Deep internals | Page 2 of 3. Message flows checked against 3GPP specifications, December 2026 |
| [Staying connected](staying-connected/) | High level · Interview · Deep internals | Page 3 of 3. Checked against 3GPP specifications, December 2026. Outage figures from regulators and operators; only the Optus figures could not be read in an official original |

## Next up

### 1. Mobile networks (built, three linked pages)

How mobile networks are built, what a phone does on them, and what happens when it moves or something breaks. Split by question, not by generation, so generations can always be compared side by side.

| Page | Question | Contents | Status |
|---|---|---|---|
| 1. Mobile networks | What is it made of? | Zoomable map per generation, identities (IMSI, IMEI…), radio | Built |
| 2. What your phone does | How does it connect and communicate? | Connect · SMS · call · web page | Built |
| 3. Staying connected | What happens when you move or something breaks? | Handover · lost signal · equipment failure | Built |

**Coverage:** GSM/GPRS, UMTS, LTE and standalone 5G. 6G is a "what's next" panel until it has specifications. 1G and the US CDMA family get a short mention. Every flow is checked against 3GPP specs while building, and each page carries a check date.

**Page 1: Mobile networks**
- **Six parts, the same in every generation:** phone and SIM · radio link · cell towers · subscriber records · control and mobility · gateways.
- **Zoomable map** (the "real zoom" idea below): the whole network with all named equipment, then the inside of one box. Breadcrumb back out. Switching generation keeps the open box. The steps are four routes (sign in, call, text, web page). A separate zoom level per zone was tried and dropped: the whole map already shows it.
- **Identities:** IMEI, IMSI, MSISDN, ICCID, Ki, TMSI/GUTI, with "what changes if…" buttons (move the SIM, switch operator, stolen phone). Example numbers are made up.
- **Views:** High level · Network map, Identities, Radio, Side by side, Concepts, Compare · Deep internals.

**Page 2: What your phone does**
- Pick an activity, then 2–4 **routes** (LTE has two ways to carry an SMS, and so does 5G). Six phases per activity.
- Networks are **stacked, not in columns,** with matching roles lined up, because the SMS paths have too many boxes to sit side by side.
- SMS phases: get a channel · prove identity · hand over the message · find the recipient · deliver · confirm.
- Connect phases: find a cell · choose a network · ask for a channel · prove identity · turn on encryption · register.
- Each message shows which identifier it carries and whether it is readable over the air.
- **Views:** High level · Step by step (Phone · Both · Operator), Side by side, On the air, Text calculator, Concepts, Compare · Deep internals.

**Page 3: Staying connected**
- Three separate events: **handover** (link still works), **reconnection** (link lost), **failover** (equipment fails).
- Handover phases: measure · report · decide · prepare the new cell · switch · clean up.
- **Drive simulator:** drive past three towers, change the margin, waiting time and speed, switch the middle tower off. Signal values are made up, and the page says so.
- **What breaks?** Switch boxes off on the 2G, 4G or 5G map. The result is worked out from the boxes each service needs.
- **Real outages:** O2 2018, KDDI 2022, Rogers 2022, Optus 2023, AT&T 2024, with sources.
- **Views:** High level · Step by step, Side by side, Simulator, What breaks?, Real outages, Concepts, Compare · Deep internals.

**Pages 2 and 3 share** a Phone · Both · Operator switch that keeps its setting between steps, and a small version of the page 1 map that lights up the equipment in use.

### 2. Authentication flows compared

How a site knows who you are, and how each method can fail. It reuses the **attack picker** from Web attacks, so visitors choose 2–4 flows and compare them side by side.

- **Flows:** passwords + server sessions · JWT bearer tokens · OAuth 2.0 (authorisation code + PKCE) · OpenID Connect · SAML · passkeys / WebAuthn · MFA (TOTP, push, SMS) · API keys
- **Shared phases** (a draft, like the six phases in Secure channels):
  1. Enrol
  2. Prove who you are
  3. Get a credential (cookie, token, assertion)
  4. Use it on each request
  5. Refresh and expire
  6. Log out or revoke
  7. Where it breaks
- **Interview views:** side by side · token/cookie anatomy (byte layout of a JWT, a session cookie, a SAML assertion) · redirect map (who sends the browser where: app ↔ identity provider ↔ API) · compare table
- **High level:** keys, wristbands and ID cards as everyday comparisons; a "which one should I use?" chooser
- **Deep internals ideas:** WebAuthn challenge signing, JWT signature checks (and the `alg: none` / key-confusion classics), PKCE, refresh-token rotation, SAML XML signatures, session fixation, token storage in the browser
- **Links to existing pages:** credential stuffing, CSRF and XSS in Web attacks; trust models in Secure channels
- **Date stamp:** name the standards and versions referenced (OAuth 2.0 / 2.1 draft status, WebAuthn Level, NIST SP 800-63 revision) and when they were checked, the same way Web attacks dates its OWASP edition

## Topic backlog

Roughly in order of interest. Same formula each time: one "what actually happens when…" question, a plain-language overview, an interview-level comparison, then the internals.

| Topic | Question | Notes |
|---|---|---|
| `git push` to CI | What happens between `git push` and a green build? | Objects, packfiles, refs, SSH/HTTPS transfer, hooks, webhooks, CI runners |
| Containers | What does `docker run` actually do? | Image layers, overlayfs, namespaces, cgroups, runc. Compare VMs and microVMs (links to Boot sequence) |
| Email | How does an email get from "Send" to the inbox? | SMTP, MX, SPF/DKIM/DMARC, spam scoring, phishing |
| Database query | How does a database run a query? | Parser, planner, B-tree indexes, buffer pool, WAL, MVCC, replication |
| Kubernetes | From `kubectl apply` to a running pod | API server, etcd, scheduler, kubelet, CNI, services |
| Card payment | From tap to approval | Terminal, acquirer, card network, issuer, EMV cryptograms, 3-D Secure, fraud scoring |
| Video call | How does a video call find its way? | STUN/TURN/ICE, SFUs, codecs, jitter buffers (reuses NAT traversal from Secure channels) |
| ATT&CK explorer | How do real intrusions unfold? | The full MITRE ATT&CK matrix, with real incidents replayed across it |

## Visualisation upgrades

### Within the single-file format
- **Real zoom.** Click a box ("Web app", "Kernel") and the view zooms *into* it to reveal the diagram inside, with a breadcrumb back out. It makes the collection's "zoom" idea literal. First version: the Network map in Mobile networks.
- **Guided story mode.** A step- or scroll-driven tour that moves the camera, highlights and explains; a gentler entry point than the tabs.
- **More hands-on sandboxes,** like the boot order simulator: build a TLS handshake, tokenise your own injection attempt, configure a firewall rule and see what passes.
- **Interview practice mode.** Questions per stage with hints, plus the "say it in the interview" answer to compare against.
- **Live data where safe.** For example a real DNS lookup through a public DNS-over-HTTPS service. If added, say on the page which provider receives the lookups.

### Bigger changes (would give up the single-file format)
- **Shared engine folder.** `shared/engine.js` and `shared/style.css` (the `Flow` animation engine, `seqDiagram`, `drawGraph`, the rail and controls) instead of a copy in every page. Still static files with no build step. Best done once there are five or more topics, and before adding real zoom or story mode everywhere.
- **Real Linux boot in the browser** (v86, an x86 emulator in WebAssembly) for Boot sequence: genuine kernel and systemd messages synced to the diagram. Downloads several MB.
- **3D, sparingly,** for physical things only (a motherboard for power-on, a data centre). Labels are harder to read in 3D, so not for protocol diagrams.

### Deferred: SQL injection playground
A real database in the browser (sql.js) behind a deliberately vulnerable login form. **On hold.** Good free hands-on labs already exist, so for now Web attacks should link to them rather than rebuild one. If the links prove not to be enough, revisit this.

Candidate links for a "Practise safely" section in Web attacks:
- PortSwigger Web Security Academy: free, browser-based labs for every attack covered
- OWASP Juice Shop: a deliberately insecure shop app to run locally
- OWASP WebGoat: guided lessons with a vulnerable app
- DVWA (Damn Vulnerable Web Application): classic local practice target

Each link should be checked before adding, and the page should keep its note about only testing systems you own or are authorised to test.

## Housekeeping

- **Phone layout:** not yet checked properly on any page. The diagrams scroll sideways on narrow screens; the rail and notes should be reviewed at about 400 px wide.
- **Visit counting:** not set up. If wanted, GoatCounter (free, no cookies) is the preferred option. Create the account with the project identity, then add one script line per page and change the landing-page footer text that currently says "no tracking".
- **Edition dates:** Web attacks names OWASP Top 10:2025 and its check date. Revisit when OWASP publishes a new edition, and apply the same habit to any topic that depends on a versioned standard.

## Checklist for a new topic

1. A new folder with `index.html` (complete document head, favicon links pointing to `../`, the "← All topics" back link) and a `README.md`.
2. The same layout and controls: High level · outlined Interview group · deeper level; arrow keys, Pause animation, looping Auto-advance.
3. A card on the root `index.html` and a row in the root `README.md` table.
4. Any `</script>` inside the page's script written as `<\/script>`.
5. A versioned standard (OWASP, ATT&CK, an RFC revision) named with its edition and check date on the page.
6. Before committing: search for personal or work-account details (names, emails, local paths, private links), and check that the commit author is the project's noreply identity.
