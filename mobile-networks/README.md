# Mobile Networks

What sits between your phone and the rest of the world, and what changed from 2G to 5G: a zoomable map of each generation, what IMSI, IMEI and the other identifiers mean, and how phones share the air.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/mobile-networks/

This is the first of three pages on mobile networks. The second is [What Your Phone Does](../phone-activities/). The third, on staying connected, is still planned: see [PLANNING.md](../PLANNING.md).

## How it's organised

Every network has the same **six parts**, whatever the generation:

1. Phone and SIM
2. Radio link
3. Cell towers
4. Subscriber records
5. Control and mobility
6. Gateways

Covered: **2G** (GSM/GPRS), **3G** (UMTS), **4G** (LTE) and **5G** (standalone). 1G and 6G appear on the high level view, and 6G in the compare table as far as it is known.

## Views

Add `#overview`, `#map`, `#ids`, `#radio`, `#side`, `#concepts`, `#compare` or `#deep` to the URL to open a view directly.

- **High level:** the six parts in plain language, and what each generation from 1G to 6G added.
- **Interview** group:
  - **Network map:** the whole network on one map. The steps are four routes to follow: signing in, a phone call, a text message and a web page. Click a box to zoom into it. Switching generation keeps the route, or the open box: it jumps to the closest box and says where a job moved. Esc zooms out.
  - **Identities:** IMEI, IMSI, MSISDN, ICCID, Ki and TMSI/GUTI: where each lives, what its digits mean, and "What changes if…" (new phone, new operator, stolen phone…).
  - **Radio:** time slots, codes, tiles and beams, then cells, bands and signal strength.
  - **Side by side:** one part at a time for 2 to 4 generations.
  - **Concepts:** terms in plain sentences.
  - **Compare:** all generations in one table.
- **Deep internals:** 13 topics.
  - *Radio network:* the radio in numbers · 5G on a 4G core (NSA) · RU, DU and CU.
  - *Core network:* tunnels · protocols · the 5G core as web services · slices.
  - *Identity and security:* 2G and 4G logins · hidden identity in 5G · fake base stations · where encryption ends · eSIM download.

## What is real and what is illustrative

- The 3G code example in **Radio** is really calculated: four signals are added up and decoded again with their codes (4 steps long; real codes have 4 to 512).
- The other radio pictures are simplified and not to scale, and the limits on the signal slider are rules of thumb.
- The maps show the main boxes only. All example numbers are made up: the IMSI uses the test network 001/01, and the phone number comes from a UK range reserved for fiction.
- Facts were checked in **December 2026**, mostly against 3GPP specifications. 6G dates are targets. Update the footer, `ERAS` and `CMP` when they move.

## Structure of `index.html`

- `PARTS`, `GENS`, `ERAS`: the six parts (with their text per generation in `ph`), the four generations, and 1G to 6G for the high level view.
- `NODES`: every box on the map: job, text, `inside` (four blocks) and `stores` (what it remembers).
- `MAPS`: per generation, which boxes exist, their position and role, the links (`[from, to, interface, what for]`) and the routes in `paths`. Boxes with the same `role` count as the same job across generations; `FALLBACK` says where a job went in a generation without a matching box, and why.
- `IDS`, `WHATIF`: identifiers and the "What changes if…" cases.
- `RADIO`, `CONCEPTS`, `COMPARE`/`CMP`, `DEEPT`/`DGRAPH`: the content of the other views.

To add a box: add it to `NODES`, place it in `MAPS[…].nodes` with a role, and link it. Its inside view and neighbours follow from that.
