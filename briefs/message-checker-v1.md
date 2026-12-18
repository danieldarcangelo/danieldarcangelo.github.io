# Brief: ISO 20022 message checker, version 1

## Goal
Help someone whose cross-border payment was rejected or delayed find the data quality problem in the message, in plain English, and know how to fix it.

## User
An operations, support or payments person who can see the XML message but is not an ISO 20022 specialist.

## What it does
A new page on my site, `message-checker.html`, linked from the home page. It has one text box.

- If the user pastes a full XML message, the page checks it against the rules below and lists every problem found. For each problem it shows the tag, where it is in the message (for example Creditor, Postal Address), what is wrong and how to fix it. If nothing is found, it says so, and reminds the user that the page only checks these rules.
- If the user types a single tag (for example `PstlAdr`, `<TwnNm>` or `Ctry`), the page explains it: full name, what it should contain, and common mistakes.
- If the user types anything else (for example an error description), the page says this is coming in version 2.

All checking happens in the user's browser. Nothing is sent or stored anywhere.

## Rules for version 1
1. Empty tag, for example `<Nm></Nm>` or `<Nm/>`.
2. Structured or hybrid postal address (it has at least one structured tag, such as `StrtNm`, `PstCd`, `TwnNm` or `Ctry`) with no Town Name (`TwnNm`) or no Country (`Ctry`). A fully unstructured address (address lines only) is not a problem yet: it is still accepted, but CBPR+ is removing it, so the page shows it as a notice, not a problem.
3. Hybrid address with more than 2 address lines, or an address line longer than 70 characters.
4. Country that is not a 2 letter code in capitals.

## Out of scope for version 1
AI, free text error descriptions, reason code lookup, FPS, BACS and SEPA formats, full schema validation, storing anything.

## Acceptance criteria
1. Given I paste a correct message, when I press Check, then I see "No problems found against these rules" and a note on what was checked.
2. Given I paste a message with an empty tag, then the page names the tag and its parent (for example "Creditor > Name is empty").
3. Given a party's postal address is structured or hybrid but has no Town Name or no Country, then the page flags it and says which is missing. Given a postal address has address lines only, then the page shows a notice (not a problem) that it is fully unstructured, still accepted for now but being removed, and explains the hybrid format.
4. Given a hybrid address has 3 address lines, or a line over 70 characters, then the page flags it and says which line.
5. Given a Country value that is not 2 capital letters, then the page flags it.
6. Given I paste a message with several problems, then all of them are listed, not just the first.
7. Given I paste text that is not valid XML, then the page says so politely and does not crash.
8. Given I type a single tag, with or without angle brackets, then I see its explanation, or "not covered yet" if it is not on my list.
9. The page says that nothing is sent or stored, and asks users to remove client details anyway. It links to SWIFT's page on the removal of unstructured addresses and says to check the current timeline.
10. The page matches the style of the rest of my site and works on a phone.

## Rules for Claude Code
Plain HTML, CSS and JavaScript in one page, as with the MTD checker. JavaScript is allowed for this page. No external libraries, no tracking, no network calls. British English. Explain your plan and wait for my approval before changing files. Do not run git.

## Test messages
Six sample messages, all made up, are in the `test-messages` folder. Each file says what the page should report.
