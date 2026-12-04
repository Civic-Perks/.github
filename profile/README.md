# Civic Perks

**Make every walk count.** A free civic map game that turns an ordinary neighbourhood walk into a
verified, shared record of what needs fixing, what already helps, and what is worth keeping.

[**civic-perks.org**](https://civic-perks.org) · [About the project](https://civic-perks.org/about) ·
[How it works](https://civic-perks.org/documentation)

---

## The problem

Most people notice the same things on the same streets every day: the broken light, the blocked
drain, the bench that vanished, the shortcut that floods. That knowledge almost never leaves the
person who has it. Formal reporting is slow, one-directional and mostly invisible, so the same
observations are made again and again, by people who never learn whether anything happened.

Civic Perks is an attempt at the missing feedback loop.

## What you can do with it

- **Walk, spot, report.** Drop a pin on the map where something is wrong, or where something good
  already exists. Every category runs from hazard to resource to the things worth protecting.
- **Confirm what other people found.** A report becomes trustworthy when neighbours agree with it,
  not when one person says so. Confidence, status and history are visible on the map.
- **Read a street as a whole.** Hexagonal zones collect the votes around them, so a block reads as
  safe or difficult rather than as a scatter of unrelated dots.
- **Earn for the walk.** Progress is fixed and predictable — no loot boxes, no randomised XP. Walking,
  reporting and confirming earn credits.
- **Spend them nearby.** Credits leave the game only as a voucher at a local partner, who honours it
  and is settled for it. They cannot be bought from us, transferred between accounts, or cashed out.
- **Get something that outlasts the app.** A weekly report can be issued as a verifiable record with
  its own public page and QR code, so a walk can be shown to a council, a school or an employer
  without asking anyone to trust a screenshot.
- **Give a council the same map.** A participating council sees the hazard reports in its own area,
  and can mark what it has scheduled or fixed — closing the loop the walk started.

## Why it is built the way it is

**Reporting is not paywalled.** The map, adding pins, confirming them and the shared record are free.
A paid tier changes how far the map reaches and how a report can be exported; it never decides who
gets to report.

**Credits are a closed loop.** No cash-out, no credit trading, no sale of credits by Civic Perks. A
partner funds the voucher it honours, so the reward is backed by a real local business rather than by
a promise.

**The record is checkable by anyone.** The credit ledger has a public audit page that shows amounts,
times and hashes — no account ids, no coordinates, no balance per person. A verification page answers
for a single report without revealing who wrote it.

**Privacy is a design constraint, not a settings screen.** No card data ever reaches the app. No
location history is stored. Document openings are counted by day, page and device class, never by
address. There are no advertising trackers, and personal data is not a product.

**It runs in a browser, not an app store.** Civic Perks is a phone-first web app: it opens from a link
and can be added to a home screen. There is no install barrier, no store review between a fix and its
users, and no second codebase to keep honest.

## Under the hood

- **Client:** a phone-framed single-page app, dark by default, no framework, served as static files.
- **Map:** OpenStreetMap raster tiles drawn with a locally vendored Leaflet. No map API key, and the
  attribution stays on screen.
- **Identity:** Google Sign-In. The server verifies the token and takes the account from it; it never
  trusts a name sent in a request body.
- **Server:** a Cloudflare Worker with static assets, one small API, and the stored state a shared map
  needs.
- **Languages:** the interface and the public pages are translated, with right-to-left layouts where
  the language needs one.
- **Source:** MIT-licensed.

## Where it stands

A running prototype, not a finished product. The walk, the report, the confirmation, the credit loop,
the partner voucher and the verifiable report all work today; the council side is a pilot surface, and
the city coverage starts where the first walks did. The honest status is on the
[about page](https://civic-perks.org/about).

Civic Perks is an independent, for-profit civic technology project based in Porto, Portugal. It is
free to play and funded by local partners and paid tools — not by selling rank, XP or personal data.

## Get in touch

- General, media and community: **social @ civic-perks.org**
- Business and partnerships: **business @ civic-perks.org**
- Privacy and data requests: **privacy @ civic-perks.org**
- Security reports: see [security.txt](https://civic-perks.org/.well-known/security.txt)
