# AI chat export — CIN Checker project

Project: CIN Checker for the FileSure AI Builder internship take-home.
Builder: Prateek Karn, working with Muse (Meta AI personal agent), 28 December 2026.

## Summary of the conversation

- Prateek cleared FileSure's ten-questions stage and received the take-home project:
  build one web page where a user pastes a 21-character CIN, the page says whether
  it is valid, explains each part, and for an invalid CIN explains in plain English
  what is wrong and how to fix it. AI tools explicitly allowed. Deadline
  31 December 2026, 11:59 pm IST.
- Muse first made a small starter version that validated the basic format
  (L/U + 5-digit industry + 2-letter state + 4-digit year + 3-letter type +
  6-digit registration number) and decoded the parts, tested against FileSure's
  own CIN U62013MH2023PTC411571.
- Prateek said his exams were over and asked to start immediately.
- Muse opened the exact project spec on Prateek's application page (with his
  permission) and reported the four deliverables: live page link, public GitHub
  repo, AI chat share links plus .md exports in an ai-chats folder, and a
  ~5 minute video showing screen, face and voice without reading a script.
- Prateek approved the page ("Hnn sahi hai" — yes, it's right) and asked Muse to
  ready everything, offering permission wherever needed.
- Muse then built the final single-file page (index.html): full state-code and
  company-type tables, NIC industry division names, per-part validation with
  plain-English problems and fixes, handling of spaces/lowercase, sensible-year
  checks, a listed-vs-private consistency check, example buttons using
  FileSure's own valid/invalid examples, and a responsive design.
- The validation logic was tested in Node against 11 cases: FileSure's CIN, all
  three valid examples from the spec, all three invalid examples (bad first
  letter, unknown state code XX, year 1820), messy input with spaces/lowercase,
  a 20-character CIN, listed+private mismatch, and a future year. All behaved
  as expected.
- Prateek signed in to GitHub (Google sign-in with device approval on his
  phone). Muse created the public repository prateekkarn/cin-checker, uploaded
  index.html, enabled GitHub Pages, and verified the live page at
  https://prateekkarn.github.io/cin-checker/

## Decisions made together

- Single HTML file, no framework, no API key, runs fully in the browser —
  simplest to deploy and nothing can break server-side.
- GitHub Pages for hosting so the live link and the code live in one place.
- Explain-and-fix instead of just valid/invalid, because the spec judges
  clarity of explanations and edge cases.
- A clear note that format-valid does not prove the company exists.

## What the AI got wrong / had to fix

- The first starter only checked the overall pattern and the year. It accepted
  unknown state codes and unknown company types, gave one generic error, and
  did not handle the listed/private mismatch. The final version validates each
  part separately and explains every problem with a fix.
- The starter's company-type table used ULL/ULT for unlimited companies while
  the spec lists ULC; the final table includes all of them.
