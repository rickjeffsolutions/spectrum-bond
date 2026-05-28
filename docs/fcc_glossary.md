# FCC Glossary — SpectrumBond Internal Docs

> last updated: 2025-11-03 (nadia pls check the LPTV displacement section i'm not confident about the 30-day thing)

---

## Why this exists

nobody on the sales team knows what a "displacement application" is and i'm tired of explaining it at 11pm. this doc is for onboarding new account managers and engineers who need to talk to station owners without embarrassing us.

---

## Core License Terms

**License Expiration Date**
The date your FCC broadcast license officially expires. You *cannot* broadcast legally after this date without a renewal grant or a timely filed application protecting you under Section 73.3539. SpectrumBond pulls this from the CDBS/LMS APIs and surfaces it in the dashboard. the 47-day warning threshold was Mateo's idea and honestly it's the right call.

**Renewal Window**
The period during which a licensee may file for renewal. For commercial and noncommercial FM/AM stations: **4 months before** expiration. File early. The FCC is not forgiving about this. We had a customer (can't name them, see ticket #CR-2291) who filed 3 months out thinking that was fine — it was not fine.

**Timely Filed Application**
If you file your renewal *before* the license expiration date, your license is considered "continuing" under the FCC's rules even if they haven't processed it yet. this is huge. this is basically the whole product. if you miss this window, you're dark.

**Callsign**
The unique alphanumeric identifier assigned to a broadcast station. US stations east of the Mississippi generally start with W, west with K. there are exceptions that will confuse you, don't ask me, ask the FCC.

**Facility ID (Facility Index)**
Internal FCC numeric identifier for each station facility. Different from callsign. Stays with the facility even if callsign changes. We use this as our primary key — do NOT use callsign as a key, stations change callsigns, Dmitri learned this the hard way in March.

**Service Contour**
The geographic area within which a station is licensed to provide service. Defined in dBu values. Relevant for interference analysis and displacement procedures. we render this on the map layer using the 60 dBu contour for FM by default.

---

## License Classes (FM)

| Class | Max ERP | Notes |
|-------|---------|-------|
| A | 6 kW | Small community stations |
| B1 | 25 kW | |
| B | 50 kW | Most commercial FM |
| C3 | 25 kW | |
| C2 | 50 kW | |
| C1 | 100 kW | |
| C | 100 kW | Full Class C, 600m HAAT |
| LP100 | 100 W | LPFM — see below |
| LP10 | 10 W | LPFM |

> NOTE: HAAT = Height Above Average Terrain. different from tower height. trips people up constantly. calculé sur une grille de points autour du site, pas juste la hauteur physique de l'antenne.

---

## LPTV / LP50 / Class A TV

**LPTV (Low Power Television)**
Secondary service stations that operate on a non-interference basis to full-power TV and Class A TV. They can be displaced. This is a big deal.

**Class A Television**
Protected status granted to qualifying LPTV stations under the Community Broadcasters Protection Act of 1999. Cannot be displaced by full-power stations. Have some primary-ish protections. The distinction matters A LOT for displacement alerts — don't lump Class A in with regular LPTV.

**Displacement**
When a full-power station's operations or a new allotment makes an LPTV or translator's channel technically unworkable. The secondary station must either modify to a new channel or go dark. We track displacement applications filed against our customers. see also: JIRA-8827 (the "shadow displacement" edge case we still haven't solved)

**Displacement Application**
The filing an LPTV/translator makes to move to a new channel when displaced. Subject to a specific filing window. I need to double-check whether it's 30 or 45 days after the triggering event — TODO: verify with the FCC regs before we put this in any customer-facing UI. 47 CFR §74.1235 ish?

**Translator**
A station that rebroadcasts the signal of another station on a different frequency. FM translators are huge — there are tens of thousands of them. They have their own license terms and renewal cycles. SpectrumBond tracks them separately from the parent station.

**Booster**
Rebroadcasts the primary station's signal on the *same* frequency within the station's coverage area. Not a separate license in most cases. FCC treats these differently from translators. honestly the booster stuff in our DB is a mess right now — ask me offline

---

## Filing & Procedural Terms

**LMS (Licensing and Management System)**
The FCC's current system for most media bureau filings. Replaced CDBS for TV/radio starting ~2019. We pull renewal data from LMS. The API is... fine. it's fine.

**CDBS (Consolidated Database System)**
Legacy FCC system. Still has historical data we need. Both systems matter. fun times. 不要问我为什么两套系统同时跑，反正就是这样.

**Section 309(k)**
Governs renewal of broadcast licenses. If the station has served the public interest and had no serious violations, renewal is basically pro forma. Flag anything that's not a 309(k) straightforward case — those need legal review.

**Petition to Deny**
A formal objection filed by a third party against a renewal application. Rare but serious. SpectrumBond flags these when they appear in the LMS docket for a customer's facility.

**Silent STA (Special Temporary Authority)**
Authorization to go dark temporarily. Stations sometimes have a silent STA while they're dealing with tower issues etc. A station with a silent STA and an approaching license expiration is a red-alert combo — we handle this in `alerting/priority.go` line 203 or somewhere around there.

**MO&O (Memorandum Opinion and Order)**
FCC decision document. Customers sometimes ask "what's an MO&O" when they see it in their docket feed. it's just how the FCC formats certain rulings.

**NPRM (Notice of Proposed Rulemaking)**
How the FCC signals it's considering rule changes. We should eventually add NPRM tracking for rules that affect our customers' license conditions. not in scope for v1. blocked since March 14 per roadmap discussion.

---

## SpectrumBond-Specific Terms

**Alert Horizon**
The configurable window (default: 47 days) before a license event when SpectrumBond starts surfacing warnings. 47 was calibrated based on average FCC processing times and customer feedback — it's not random. Mateo wrote it up in the product brief.

**Ghost License**
Our internal term for a license record in LMS that shows as active but has an anomalous last-modified date indicating possible data sync lag. We flag these and do a secondary verification pull. coined by Fatima during the Q2 data audit.

**Shadow Displacement**
An LPTV displacement situation where the triggering full-power application has been filed but not yet granted — meaning the LPTV *could* be displaced but the clock technically hasn't started. we argue internally about whether to alert on this. see JIRA-8827.

**Renewal Risk Score**
A 0–100 internal score we compute based on: days until expiration, whether renewal is already filed, open petitions, silent STA status, and a few other signals. the model is in `scoring/renewal_risk.py`. it's not ML, it's just weighted rules, don't let anyone call it ML.

---

## Useful FCC Links

- LMS Search: https://enterpriseefiling.fcc.gov/dataentry/public/tv/publicFacilityDetails.html
- CDBS Public Access: https://transition.fcc.gov/fcc-bin/browse.pl
- 47 CFR Part 73 (AM/FM rules): https://www.ecfr.gov/current/title-47/chapter-I/subchapter-C/part-73
- 47 CFR Part 74 (LPTV/translator/booster rules): https://www.ecfr.gov/current/title-47/chapter-I/subchapter-C/part-74
- FCC Media Bureau: https://www.fcc.gov/media

---

*questions → slack #spectrum-ops or ping me directly. — r*