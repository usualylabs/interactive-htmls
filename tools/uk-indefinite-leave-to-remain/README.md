# ILR Eligibility Calculator

A free, single-file tool that works out **when you can apply for UK indefinite leave to remain (ILR)** from your visa history and trips abroad. Built from GOV.UK guidance and tested against a past Skilled Worker ILR application.

The documents and letters are in the companion tool [ILR Documents and Letters](../uk-ilr-documents/). Save your answers here and load them there.

**Open it:** `index.html`. The first step has three worked examples with invented details: came on a Skilled Worker visa, switched from Student in the UK, and 10 years on mixed visas.

## What it does
| Step | Purpose |
|---|---|
| 1 Start | Disclaimer, the earned settlement change notice, and which route applies. |
| 2 Your visas | Every visa held, with grant date, where granted, arrival date, expiry and application date. |
| 3 Trips abroad | Each trip, with whole days abroad shown as you type, exceptional reasons and airside transits. |
| 4 Your ILR date | Qualifying start, qualifying date, earliest application date, most days abroad in any 12 months, timeline, warnings, comparison with 10-year long residence, and an indicative earned settlement date. |
| 5 Other requirements | Life in the UK Test, English, Skilled Worker salary threshold, public funds, convictions. |
| 6 Apply and eVisa | GOV.UK steps, fees, decision times, travel warning, eVisa and citizenship next steps. |
| 7 About & sources | How the calculator works, credits, privacy and disclaimer. |

## How the date is worked out
- Finds the unbroken run of visas, ending with the current one, that count for the route. A gap of more than 14 days between expiry and the next application breaks it.
- Starts on the grant (valid from) date of the first visa in the run. For a visa granted outside the UK, days before arrival count as absence. If there are more than 180 such days, the start is the arrival date instead.
- Counts whole days abroad (not travel days) and checks every rolling 12-month window against 180 days. If a window goes over, the count restarts from the return date of that trip.
- Qualifying date = start + 5, 3 or 10 years. Earliest application = 28 days before.

## Data sources
- GOV.UK: Indefinite leave to remain (Skilled Worker overview, time in the UK, salary requirements, apply), long residence, partner and family pages; Immigration Rules Appendix Continuous Residence (updated 10 December 2026); "Indefinite leave to remain: calculating continuous period in UK" guidance; Home Office fees (8 October 2026); earned settlement consultation, government response and Home Secretary's statement (November 2026). Checked December 2026. Contains public sector information licensed under the Open Government Licence v3.0.
- No real applicant's details are included; the examples use invented names and dates.

## Privacy
No cookies; the only network request is one anonymous visit count (Cloudflare Web Analytics). Answers stay in the browser tab and are lost when it closes, unless you save them to a file on your own device. Only the theme choice is remembered.

## Limits
- Simplifies the rules. It can't judge exceptional absences, whether a gap can be disregarded, pre-2018 transitional absence rules, or routes it doesn't list (for example UK Ancestry, BN(O) or private life).
- The earned settlement date is indicative only: the rules have no start date yet and may change.

## Disclaimer
Not legal or immigration advice. Usualy Labs are not immigration advisers. For reference only. Settlement rules are changing; always check https://www.gov.uk/indefinite-leave-to-remain for the latest position. Provided as is, with no liability accepted.

## Version history
See [CHANGELOG.md](CHANGELOG.md).
