# CIN Checker

A single web page that checks an Indian Corporate Identification Number (CIN):
paste a 21-character CIN and it tells you whether it is valid, explains what
each part means, and for an invalid CIN explains in plain English what is
wrong and how to fix it.

**Live page:** https://prateekkarn.github.io/cin-checker/

## What it checks

- Exact length (21 characters), ignoring spaces and lowercase input
- Listing status (L = listed, U = unlisted)
- 5-digit industry code, with the NIC division name
- 2-letter state code against the full list of Indian state codes
- 4-digit incorporation year (not impossibly old, not in the future)
- 3-letter company type (PTC, PLC, OPC, NPL, FTC, ULC, and more)
- 6-digit registration number
- Consistency, e.g. a listed (L) company cannot be Private Limited (PTC)

Every problem is explained with a suggested fix, and the six parts are shown
as labelled segments with the wrong parts highlighted.

## Tech

One self-contained `index.html` — plain HTML, CSS and JavaScript. No
framework, no build step, no API key, no sign-up. Everything runs in the
browser; nothing is sent anywhere. Hosted on GitHub Pages.

Note: a format-valid CIN does not prove the company exists — that needs the
official MCA records.

## AI collaboration

Built by Prateek Karn with AI assistance, as the FileSure AI Builder
internship project encourages. Chat exports are in the `ai-chats` folder.
