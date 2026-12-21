# Lexington Tech: Metric Definitions

Source: Business Execution Plan, revision 10 (Dec 15, 2026); Btab request list; Nonprofit Partner Module Scope; Lexington Tech one-pager. Lexington Tech is a Btab subsidiary. Week 0 begins Fri Dec 18, 2026. Every date is a week number. This document defines Lexington Tech's measures. It does not redefine Btab's 17-measure platform specification.

## 1. Purpose and scope

- Define what Lexington counts, how, where the data comes from, what is excluded, who owns it, and how it is validated.
- In scope: partner pipeline and engagement; workshops; partner signups; partner-referred Tier 1 and Tier 2; program readouts Lexington consumes.
- Out of scope: Btab platform measures, ID.me verification logic, SBA certification checks, and financial reconciliation.
- Relationship to the 17 measures: Btab's platform computes 13 of 17; four are recorded by hand in the Gate 2 scorecard. Lexington's measures are an overlay. Where a measure depends on platform data, Btab computes it and Lexington receives the count. This document defines the Lexington-side calculation and reporting, not a replacement for the platform definition.

## 2. Global counting rules

1. **Unit.** Each measure states whether the unit is a unique person, a unique organization, or a unique session. Never mix units in one total.
2. **Founder identity.** The Btab account ID is canonical. Email is the fallback for merging duplicates. The same account or email is the same founder.
3. **One founder counts once per measure period.** A registration, re-registration, or tier change updates status; it does not add a new founder.
4. **Partner attribution.** Each partner has its own registration link. A founder is counted to the partner whose link was used at registration. If a founder uses more than one link, the first valid link counts. A link is valid if the partner has an active acknowledgment and a working link at the time of registration. If the first link is invalid, the next valid link counts. If none is valid, the founder is unattributed and reported separately.
5. **Duplicates.** Merge accounts by canonical ID and count the founder once, at the first valid link.
6. **Exclusions.** Staff, test, demo and training accounts; founders who register outside the program link; records without consent for Lexington's use (excluded from Lexington measures, while Btab platform totals may still include them); duplicate accounts after merge.
7. **Time windows.** Registration date is the event date. "Within 14 days" means registration date through day 14 inclusive. "By Week 14" means status at the end of Week 14.
8. **Point-in-time versus cumulative.** State which. Active-status counts are point-in-time. Signups and participants are cumulative within the stated period.
9. **Rounding.** No rounding for counts. Rates are reported to one decimal place.
10. **Data handling.** Counts only to partners. No names, emails, or account IDs in partner reports. Individual-level use is consent-gated.

## 3. Partner pipeline and engagement

| ID | Measure | Definition / formula | Data source | Exclusions | Target / by | Owner | Cadence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PA-1 | Pipeline organizations with a named contact | Count of distinct organizations with at least one named contact recorded in the partner pipeline | Lexington pipeline or CRM | Unnamed organizations, duplicate organizations, staff | 30 by Week 0 | Partner lead (to name, AL-01) | Weekly |
| PA-2 | Organizations contacted | Count of distinct organizations with at least one outreach email sent | Outreach log | Bounces reported separately; staff; duplicate organizations | 25 by Week 3 | Partner lead | Weekly |
| PA-3 | Briefings held | Count of completed 20-minute briefings with a named partner contact | Briefing log | No-shows, cancellations, staff | 12 by Week 5 | Partner lead | Weekly |
| PA-4 | Acknowledgments signed | Count of partners with signed acknowledgment terms | Signed documents and CRM | Drafts, expired terms | 2 by Week 6, one a Boots to Business host | Partner lead | Weekly |
| PA-5 | Active acknowledgments with working links | Count of partners that are signed, active, and have a registration link that resolves | CRM plus weekly link check | Expired terms, broken links, inactive partners | 12 by Week 9 | Partner lead, Lexington Tech | Weekly |
| PA-6 | Partner counts reports sent | First report to every active partner at Week 12, then each quarterly report due | Reporting log | Internal drafts | 100% of active partners at Week 12, then every due report | Lexington Tech | Weekly check, quarterly send |

## 4. Workshops

| ID | Measure | Definition / formula | Data source | Exclusions | Target / by | Owner | Cadence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WS-1 | SBA workshop hosts active | Partners with an active acknowledgment that host a 60-minute Module A workshop as their own education | CRM and workshop schedule | Information-only partners, Boots to Business hosts, inactive partners | 3 by Week 12 | Partner lead, Lexington Tech | Weekly |
| WS-2 | Boots to Business hosts scheduled | Partners that host or point to a Reboot session with a date | CRM and session schedule | Information-only partners, unscheduled hosts | 1, dated Weeks 9 to 12 | Partner lead | Weekly |
| WS-3 | Workshop sessions delivered | Completed 60-minute Module A workshops hosted by partners | Partner attendance report plus Lexington confirmation | Cancelled sessions, no-shows | One per active host; no separate target | Lexington Tech | Per session |
| WS-4 | Workshop participants, unique per session | Distinct people attending one session | Partner sign-in sheet or platform registration, counts only | Staff, test accounts, duplicates within the session | Per session; cumulative at Week 14 | Partner lead reports, Lexington Tech consolidates | Per session |
| WS-5 | Workshop participants, cumulative unique | Distinct people attending at least one session | Union of session lists by canonical identity | Staff, test accounts, duplicates across sessions; a person attending three sessions counts once | Per session; cumulative at Week 14 | Lexington Tech | Monthly and Week 12 |
| WS-6 | SBA completions reported by partners | Completions of Boots to Business, Reboot, or the Military Spouse Pathway reported by a partner for its attendees | Partner report, counts only | Unverified claims; a founder's uploaded SBA confirmation is a separate Tier 2 evidence item | Counts only, no target | Partner lead reports, Lexington Tech consolidates | Weekly, compiled at Week 14 |

WS-4, WS-5 and WS-6 are approved metrics.

## 5. Partner signups and tier achievement

| ID | Measure | Definition / formula | Data source | Exclusions | Target / by | Owner | Cadence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PS-1 | Partner signups | Unique founders whose first valid registration link was a partner link, registered by the end of Week 14 | Btab platform link tag and account ID | Unattributed founders, staff/test accounts, records without consent | 400 by Week 14 | Btab platform counts, Lexington Tech attributes | Weekly |
| PS-2 | Partners sending at least one founder | Distinct partners with at least one PS-1 founder in the period | Platform and attribution | Partners with zero founders | 10 by Week 14 | Lexington Tech | Weekly |
| PS-3 | Partner-referred founders reaching Tier 1 within 14 days | Among the PS-1 cohort registered by the end of Week 12, count those with active Tier 1 on or before day 14. Rate is numerator divided by cohort size | Btab platform | Duplicates, staff/test accounts, records without consent | Compare with the 60% within-14-days target. Approved | Lexington Tech calculates, Btab platform provides data | Week 14 |
| PS-4 | Partner-referred founders reaching Tier 2 by Week 14 | Among partner-referred founders who reached Tier 1 by Week 14, count those with active Tier 2 at the end of Week 14. Rate is numerator divided by partner-referred Tier 1 founders | Btab platform | Duplicates, staff/test accounts, records without consent | Compare with the 15% by Week 14 target. Approved | Lexington Tech calculates, Btab platform provides data | Week 14 |

PS-3 and PS-4 use the partner-referred cohort registered by the end of Week 12, so the 14-day and Week 14 windows are observable. Founders registering after Week 12 are reported separately and are not in the cohort.

## 6. Program readouts Lexington consumes

| ID | Measure | Definition / formula | Data source | Exclusions | Target / by | Owner | Cadence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PL-1 | Tier 0 registered founders | Unique program registrations through the program link, counted once. The floor is reported as 1,000 registered founders, not verified founders | Btab platform | Staff/test accounts, duplicates | 1,000 by Week 14 | Btab platform computes, Lexington reads | Weekly snapshot |
| PL-2 | Tier 1 active founders | Unique founders with ID.me verification and active Tier 1 at the measurement date. Point-in-time | Btab platform | Staff/test accounts, duplicates, revoked verification | 330 at Week 12 | Btab platform computes, Lexington reads | Weekly snapshot |
| PL-3 | Tier 2 active founders | Unique founders with active Tier 2 at the measurement date: active certification or verified entity, course confirmation, checkpoint pass, and Btab approval. Point-in-time | Btab platform | Staff/test accounts, duplicates, lapsed certification | Feeds the 15% rate; no standalone count target | Btab platform computes, Lexington reads | Weekly snapshot |
| PL-4 | Tier 2 rate | Active Tier 2 at the measurement date divided by active Tier 1 at the same date | Btab platform | Same as PL-2 and PL-3 | 15% by Week 14 | Lexington Tech calculates, Btab platform provides data | Week 14 |

PL-1 to PL-4 are platform-computed. Lexington does not re-key them.

## 7. Validation: seeded test

- **Purpose:** prove counting and attribution before the first partner report at Week 12, and after any tracking change.
- **Design:** 20 synthetic partner-link journeys, not real founders, covering: clean single-link signups (1 to 5); duplicate re-registration through the same link (6 to 8), counted once; multi-partner first valid link (9 to 11); lapsed or inactive partner link (12 to 13), unattributed or next valid link; staff or test account (14), excluded; duplicate account merge (15), counted once; consent withheld (16), excluded from Lexington measures but retained in the Btab total if the platform counts it; Tier 1 day-14 boundary (17 to 18); Tier 2 active at the end of Week 14 boundary (19 to 20).
- **Expected values** are documented before the run. A mismatch is a defect, not a data correction.
- **Owner:** Lexington Tech for the test and expected values; Btab engineering for platform data and execution. Due Week 0, and before the first partner report.
- The seeded test runs before the first partner report.

## 8. Reporting and data handling

- Weekly internal snapshot; first partner counts report at Week 12; quarterly thereafter; Week 14 measurement.
- Partners receive counts only, never names, emails, or account IDs.
- Reconcile platform totals to Lexington counts. Report the unattributed share, duplicate rate, missing-link rate, and consent exclusions.
- Retention follows the plan. No founder data goes to partners.

## 9. Operating decisions

- Workshop participants are counted per session and cumulatively at Week 14.
- PS-3 and PS-4 are approved metrics.
- Attribution rules are as defined in section 2.
- Owners: partner lead (Lexington Tech partner lead, AL-01), training lead (Lexington Tech), demo owner (Lexington Tech), Btab review lead (Btab), metric owner (Lexington Tech).
- The seeded test runs before the first partner report.