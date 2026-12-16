# ScrubsHub

**Data cleaning for small businesses.** Your messy customer list, clean and organized.

Duplicates, mixed-up phone formats, missing fields, dates in six styles. I fix the spreadsheet you've been putting off.

## Before and after
Sample data only, no real customers.

**Before:** 5 rows. Same customer twice, three phone styles, four date styles, amounts stored as text.

| Name | Phone | Last visit | Amount |
|---|---|---|---|
| maria  gonzalez | (619) 555-0142 | 3/4/2026 | $180 |
| GONZALEZ, MARIA | 619.555.0142 | March 4 2026 | 180.00 |
| James O'Neil | 6195550178 | 2026-02-11 | $95 |
| Priya Patel | 858-555-0133 | 1/22/26 | $1,250 |
| Tom Becker | 555-0199 | 12/30/2025 | n/a |

**After:** 4 records. One duplicate merged, every format consistent. Doubtful fields are flagged, never guessed.

| Name | Phone | Last visit | Amount |
|---|---|---|---|
| Maria Gonzalez | (619) 555-0142 | 2026-03-04 | $180.00 |
| James O'Neil | (619) 555-0178 | 2026-02-11 | $95.00 |
| Priya Patel | (858) 555-0133 | 2026-01-22 | $1,250.00 |
| Tom Becker | 555-0199 (flagged) | 2025-12-30 | blank (flagged) |

See the code that produces this: [customer-list-cleaner](https://github.com/scrubshub/customer-list-cleaner).

Real-data example: [San Antonio 311 cleaning](https://github.com/scrubshub/sa311-property-maintenance-cleaning). 151,151 public city service records cleaned, no rows dropped.

## How it works
1. **Send your file** through a private, secure link.
2. **I clean and check it.** Duplicates merged, formats standardized, errors fixed.
3. **You get it back** with a short report of what changed and a list of records to confirm. Your original file is never touched.

## Pricing
- **Basic Cleaning:** starting at $85
- **Standard + Dashboard:** starting at $250
- **Premium + Pipeline:** custom quote
- Custom or larger jobs: $35 to $50 per hour

**Free pilot:** one customer list, up to 500 records, no charge.

## Your data stays protected
Files are handled through a private link, shared with no one, and deleted when the job is done. Repos here use public or synthetic data only.

[scrubshub.net](https://scrubshub.net) · christian.c@scrubshub.net
