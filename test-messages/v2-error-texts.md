# Version 2 test inputs (DRAFT)

Made-up error texts. Type each input into the checker and press Check. Add your real error texts at the bottom, with the result you expect.

| # | Input | Expected result |
|---|---|---|
| 1 | `RR03` | Likely cause: RR03 Missing creditor name or address |
| 2 | `rr03` | Likely cause: RR03 Missing creditor name or address |
| 3 | `AC01` | Likely cause: AC01 Incorrect account number |
| 4 | `Rejected: RR03 missing creditor address` | RR03 first, then BE04 |
| 5 | `missing creditor address` | BE04 and RR03 |
| 6 | `Account closed` | AC04 Closed account number |
| 7 | `insufficient funds on account` | AM04 Insufficient funds |
| 8 | `duplicate` | AM05 and DUPL |
| 9 | `Invalid BIC` | RC01 Bank identifier incorrect |
| 10 | `BIC` | RC01 Bank identifier incorrect |
| 11 | `sanctions screening hit` | RR04 Regulatory reason |
| 12 | `XY99` | The reason code XY99 is not covered yet |
| 13 | `Payment held for review` | This error is not recognised yet |
| 14 | `Invalid <Ctry> value` | Not "invalid XML". Not recognised yet |
| 15 | `IBAN` | The IBAN tag explanation (a tag on the version 1 list) |

## Real error texts

| # | Input | Expected result |
|---|---|---|
| | | |
