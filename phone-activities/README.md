# What Your Phone Does

What happens when your phone signs in, sends a text, makes a call or loads a web page, on 2G, 3G, 4G and 5G: step by step, side by side, and from the phone's or the operator's point of view.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/phone-activities/

This is the second of three pages on mobile networks. The first, [Mobile Networks](../mobile-networks/), explains what the network is made of. The third, [Staying Connected](../staying-connected/), is about moving, losing the signal and faults in the network.

## How it's organised

Pick an **activity**, then a **way through the network**. Every activity has six steps.

| Activity | Ways | Steps |
|---|---|---|
| Connect | 2G, 3G, 4G, 5G | find a cell, choose a network, ask for a channel, prove identity, turn on encryption, register |
| Send a text | 2G, 4G via MSC (SGs), 4G via IMS, 5G signalling | get a channel, prove identity, hand over the message, find the recipient, deliver, confirm |
| Make a call | 2G, 4G fallback (CS fallback), VoLTE, VoNR | get a channel, prove identity, hand over the number, find the other phone, ring and answer, talk and hang up |
| Load a web page | 2G, 3G, 4G, 5G | wake up the radio, get recognised, get an address, send the request, receive the page, go back to sleep |

3G isn't listed for texts and calls, because it does them almost exactly like 2G.

## Views

Add `#overview`, `#follow`, `#side`, `#air`, `#text`, `#concepts`, `#compare` or `#deep` to the URL to open a view directly.

- **High level:** each activity in plain language, with everyday puzzles ("It says sent, but nothing arrived") and the step where they happen.
- **Interview** group:
  - **Step by step:** one way through the network. Switch between Phone, Both and Operator: the phone's screen on one side, the operator's log on the other. A small map shows which equipment is in use.
  - **Side by side:** two to four ways, stacked, with matching roles in the same column.
  - **On the air:** every radio message, and what someone with a receiver nearby could read.
  - **Text calculator:** type a message and see how many texts it needs, and why.
  - **Concepts** and **Compare.**
- **Deep internals:** getting access, texts and calls, data and sleep, with the names used in the specifications.

Arrow keys move through the steps, space pauses the animations.

## What's real and what's illustrative

- **Based on the 3GPP specifications:** the order of the messages, who sends them, and which identifier they carry. Each step shows only the main messages, and real networks vary.
- **Really calculated:** the text calculator (GSM 7-bit alphabet, Unicode, 160/153 and 70/67 characters). It leaves out the special language tables.
- **Made up:** the operator's logs, all numbers and names, and what the scrambled text on the air looks like.
- "Encrypted" refers to the radio link, and only if the network has switched encryption on.
