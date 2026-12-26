# Staying Connected

What happens when you move between towers, lose the signal, or part of the network fails, on 2G to 5G: step by step, side by side, and from the phone's or the operator's point of view.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/staying-connected/

This is the third of three pages on mobile networks. The first, [Mobile Networks](../mobile-networks/), explains what the network is made of. The second, [What Your Phone Does](../phone-activities/), shows how a phone connects, texts, calls and browses.

## How it's organised

Pick an **event**, then a **case**. Every event has six steps.

| Event | Technical name | Cases |
|---|---|---|
| Moving | handover | 2G, 3G soft handover, 4G tower to tower (X2), 4G through the core (S1), 5G |
| Losing signal | reconnection | 2G call, 4G, 5G, Wi-Fi takes over |
| Equipment fails | failover | tower, control, gateway, records |

## Views

Add `#overview`, `#follow`, `#side`, `#sim`, `#brk`, `#real`, `#concepts`, `#compare` or `#deep` to the URL to open a view directly.

- **High level:** each event in plain language, with everyday puzzles ("Full bars, but nothing works").
- **Interview** group:
  - **Step by step:** one case, with a Phone, Both or Operator view. Red marks what is out of reach or out of order.
  - **Side by side:** two to four cases, stacked, with matching roles in the same column.
  - **Simulator:** drive past three towers. Change the margin, the waiting time and the speed, or switch the middle tower off.
  - **What breaks?** Switch boxes off on the 2G, 4G or 5G map and see which services still work.
  - **Real outages:** five large outages between 2018 and 2024, with sources.
  - **Concepts** and **Compare.**
- **Deep internals:** handover, lost links and failover, with the names used in the specifications.

Arrow keys move through the steps, space pauses the animations.

## What's real and what's illustrative

- **Based on the 3GPP specifications:** the order of the messages, who sends them, and the timer ranges. Each step shows only the main messages, and real networks vary.
- **Really calculated:** every handover and lost link in the simulator, and the results in "What breaks?", which follow from a list of the boxes each service needs. Both are simplified models.
- **Made up:** the operator's logs, the road, the signal values, and the limit at which the simulator loses the link.
- **Outage figures** come from regulators and operators, linked on the page. The official Optus reports could be read only in extracts, and sources disagree on how long that outage lasted (12 or 14 hours).
