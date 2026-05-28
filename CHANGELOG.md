# CHANGELOG

All notable changes to SpectrumBond will be noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-05-09

- Hotfix for the EEO public file upload validator that was rejecting forms with certain county names containing apostrophes (O'Brien County, I'm looking at you). Reported in #1421, sorry it took two weeks.
- Fixed a race condition in the lease expiration notification queue that occasionally sent duplicate renewal warning emails. Users with multiple LPTV licenses were getting hit the hardest.
- Minor fixes.

---

## [2.4.0] - 2026-04-14

- Added support for tracking LPTV displacement proceedings alongside primary license renewals — you can now see displacement status, the associated full-power station's callsign, and any pending STA filings in one view. This was #1337 and honestly long overdue.
- Reworked the political file compliance window calculator to account for the expanded 45-day pre-primary window that caught a few users off guard last cycle. The old logic was technically correct but made assumptions about runoff elections that I'm not proud of.
- Spectrum lease co-termination warnings now surface on the dashboard instead of being buried in the notification log. If your lease expires within 90 days of your license renewal you'll see a yellow banner — not a red one, I didn't want to cause panic.
- Performance improvements.

---

## [2.3.2] - 2026-01-30

- Patched the tower-sharing agreement parser to stop choking on PDF files exported from certain versions of DocuSign. The underlying issue was character encoding in the metadata, took way too long to track down. Fixes #1298 and probably also #1301 which I think was the same thing.
- FCC CDBS callsign lookups now retry with exponential backoff instead of just failing silently. This should help during the windows when CDBS is being CDBS.

---

## [2.3.0] - 2025-09-03

- Major overhaul of the license expiration timeline view. Date ranges now render correctly when you have licenses spanning multiple renewal cycles, and AM/FM/TV license classes are color-coded instead of all showing up as the same gray bar. Closes #892.
- Introduced a basic public inspection file checklist module — it won't replace your actual compliance workflow but it tracks which quarterly issues/programs lists you've uploaded and flags anything that looks like it's been skipped. Still a bit rough around the edges, will iterate.
- Added CSV export for spectrum lease summaries. Nothing fancy, just what people kept asking for. Closes #441.
- Dropped support for IE11. Should have done this a long time ago.