# Brief: ISO 20022 message checker, version 2 (DRAFT)

Draft written by Claude Code from version 1. Daniel to correct with real data.

## Goal
Help someone whose cross-border payment was rejected find the likely cause from the error they received, in plain English, and know where to look in the message and how to fix it.

## User
The same as version 1: an operations, support or payments person who has the rejection details but is not an ISO 20022 specialist.

## What it does
The same page, `message-checker.html`, and the same text box. Version 1 behaviour stays as it is. In addition:

- If the user types or pastes an error (a reason code such as `RR03`, or text such as "Rejected: missing creditor address"), the page shows the likely cause: the code and its name, what it usually means, where to look in the message, and how to fix it.
- A reason code in the text is the strongest match. Otherwise the page matches key words. If several codes match, it shows up to 3, best match first.
- If nothing matches, the page says the error is not recognised yet and suggests what to try.
- A 4 character code that is not on the list (for example `XY99`) gets "not covered yet".
- Any text that does not start with `<` is treated as an error description, not as XML.

All matching happens in the user's browser against a list in the page. Nothing is sent or stored anywhere. No AI.

## The error list
One list, `ERRORS`, at the top of the script in `message-checker.html`. Each entry has a code, a name, key words, what it usually means, where to look and how to fix it. The first version has 15 draft entries: AC01, AC04, AC06, AG01, AM04, AM05, BE04, DUPL, FF01, MS03, RC01, RR01, RR02, RR03 and RR04. Daniel to check every entry and add real cases.

## Out of scope for version 2
AI, sending anything anywhere, bank specific codes, reading pacs.002 or camt.029 status messages, full schema validation, storing anything.

## Acceptance criteria
1. Given I type a reason code on the list, in capitals or not, then I see its name, meaning, where to look and how to fix it.
2. Given I paste error text that contains a reason code, then that code is shown first.
3. Given I paste error text without a code, then the matching codes are shown, best match first, up to 3.
4. Given the error is about a name or address, then the fix tells me to paste the full message to check it.
5. Given I type a 4 character code that is not on the list, then I see "not covered yet" and the codes that are covered.
6. Given the text matches nothing, then I see "not recognised yet" with examples of what to try.
7. Given error text contains `<`, for example "Invalid <Ctry> value", then the page does not call it invalid XML.
8. Every version 1 acceptance criterion still passes.
9. The page says the explanations are a guide and the meaning can vary by bank and scheme.
10. The page matches the style of the rest of my site and works on a phone.

## Rules for Claude Code
The same as version 1. Plain HTML, CSS and JavaScript in one page. No external libraries, no tracking, no network calls. British English. Explain your plan and wait for my approval before changing files. Do not run git.

## Test inputs
Sample error texts and expected results are in `test-messages/v2-error-texts.md`.
