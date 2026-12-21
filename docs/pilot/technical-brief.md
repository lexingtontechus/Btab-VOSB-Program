# Veteran Founder Program: Technical Brief

Source: Business Execution Plan, revision 10, sections 1.2, 1.9, 2 and 4.7. Build owner: Btab engineering. Requirements and acceptance tests: Lexington Tech. Training lead: Lexington Tech. Demo owner: Lexington Tech. Btab review lead: Btab. Metric owner: Lexington Tech. Weeks counted from Week 0 (week beginning Fri Dec 18, 2026).

## 1. Integrations and workflow

| System | Used for | Integration | Status by stage |
| --- | --- | --- | --- |
| Btab ecommerce platform | Registration, store builder, store labels, orders and refunds, the record of every check | Native | Pilot: Week 0 onward. Founders Launch: same |
| ID.me | Military status, subgroup, verified flag, ID.me identifier | OAuth 2.0 sign-in. Request only status, subgroup and identifier. Developer account is self-serve | Integration starts Week 3 in parallel with the tier rules; live by Week 5. Fallback: reviewer video call (D8) |
| SBA Small Business Search | VOSB or SDVOSB check by UEI | Manual lookup by a reviewer. No automation against the unofficial API | Pilot and Founders Launch: manual. Full production: agreed route with SBA |
| SBA Boots to Business | Course completion | Founder uploads the confirmation. Reviewer records course and date, then deletes the file | Manual. Automated completion check only if SBA agrees |
| Seller-basics quiz tool | 20 scenario questions, retried until all correct | Inside the founder account, WCAG 2.2 AA, mobile | Pilot: standalone tool. Founders Launch: linked from account |
| Support inbox and AI support agent | First contact, hand-over to people | Shared inbox; agent hands over to a named person (plan 6.2) | Pilot: people only. Founders Launch: agent live |
| Lexington Tech export | Name, email, tier, segment, with consent | Daily export (Pilot), automatic within the hour (Founders Launch) | Consent-gated |
| Partner registration links | Counts per partner | Each partner gets its own link | Founders Launch. Counts only |

**Workflow, one founder:**

1. Register through the program link. The My Account panel records group, ownership attestation and three consents (ID.me, sharing with Lexington Tech, anonymous reporting).
2. Build the store with the guide and publish. No label is shown.
3. Verify with ID.me (any time, from My Account or the publish screen). Tier 1 switches on and the label is applied to the existing store.
4. Tier 2 checks: (a) SBA certification by UEI, (b) Boots to Business completion, (c) seller-basics quiz. Spouses use a verified-entity check in place of (a).
5. A reviewer decides within 2 business days. Terms and label are applied, and a badge page is issued.
6. Every refusal has a named reviewer and a written reason. Founders who wait on SBA stay at Tier 1 and get a check-in every 30 days.

## 2. Tier design and gating rules

| | Tier 0 Founder store | Tier 1 Verified | Tier 2 SBA-certified |
| --- | --- | --- | --- |
| Gate to open | Registration through program link, attestation of ownership | ID.me confirms military affiliation | Tier 1, plus all three checks pass |
| Decided by | Automatic | Automatic (fallback: reviewer, Pilot only) | Reviewer, always |
| Label | None. No military wording on the store | "Founder is a verified Veteran" (or spouse or service-member variant) | "Veteran-owned small business, SBA-certified". Spouses: "Military spouse-owned business, verified by Btab" |
| Lasts | While the store is open | 12 months, re-check by ID.me | 12 months while refund and complaint thresholds are met; re-check by SBA |

**Gating rules**

1. Tier 2 requires all three checks. Removing any one blocks Tier 2.
2. "Veteran-owned" is never shown on a store without a recorded SBA check. Tier 1 cannot show it.
3. Refusals and exceptions are decided by a person with a written reason; automated checks flag, people decide.
4. One ID.me identity opens one founder account. One account joins once.
5. Tier rules are fixed for the beta. Changing them needs Mr. Lau's written approval.
6. Suspension removes the label, updates the badge and sends the reason and appeal route.

**Pause triggers:** Btab fixes the issue and restarts outreach when any of these occur: refund or complaint rates pass the baseline; a Veteran-owned label without an SBA check; a Tier 1 founder without verified status; a military label on a Tier 0 store; an earnings claim not removed within 7 days; founder data disclosed without consent; review or support queue more than 5 business days behind.

## 3. Program tracker

**Rule:** every number is computed by Btab's platform from its records. Definitions and the seeded test are owned by Lexington Tech, with Btab engineering building the seeded test; they are in force before Phase 1 (Week 5).

| Phase | By | What exists |
| --- | --- | --- |
| 0 | Week 0 | Saved query on the platform database: program registrations by day and channel, sent weekly as a file |
| 1 | Week 5 | Records for stores, ID.me, tiers, review queue; daily export; basic summary and funnel page |
| 2 | Week 8 | Every view, Lexington Tech read-only view (totals only), weekly snapshots, alerts, automatic Thursday snapshot and Friday report |

**Views:** summary (three success KPIs against target), funnel, sign-ups by channel, conversion at 14 days, tier status, verification and review queue, stores, training, support, partners.

**Requirements (all must pass before Founders Launch):**

1. Every figure is computed from platform records. Three figures picked at random are traced to their underlying records.
2. Data at most 24 hours old, with the update time shown.
3. Every figure matches its written definition, checked by the seeded test (20 invented founders).
4. Test and staff accounts are excluded.
5. One founder counts once, whatever the number of registrations or ID.me attempts.
6. Lexington Tech sees totals only: no names, emails, store addresses or account numbers. State cells under 5 are hidden at the threshold set by counsel.
7. Named users only, with two-factor sign-in, matching the access list.
8. Targets are settings, changed by the program lead and logged.
9. Weekly snapshots are kept and do not change afterwards.
10. The weekly report equals the snapshot.
11. Every alert fires once on test data before Week 9.
12. Every registration carries a channel tag, or "Other or unknown". Existing sellers show as "Existing seller".

**Measures:** 17 in total. The platform computes 13. Four are recorded in the Gate 2 scorecard: exit survey, staff minutes per founder, cost per founder, and Btab's written fulfilment confirmation.

## 4. Data and privacy

| Item | Rule |
| --- | --- |
| Held by Btab | Name, email, phone, state, track, unverified self-statement of service, ID.me identifier, military status and subgroup, UEI, business name, store address, date and result of each check |
| Never collected | Social Security numbers, copies of DD-214s or military IDs |
| Seen, not kept | Anything shown on a call; Boots to Business confirmations after review (file deleted) |
| Lexington Tech receives | Name, email, tier and segment, only with consent, under written data terms (D10). Totals only in the tracker |
| Partners receive | Counts only. Never a member list |
| Support agent | Logs topic, tier and outcome. No model training without consent. Never asks for an SSN or military document |
| Builder prompts | Settings Btab keeps, changed by the program lead and logged. The privacy notice states whether Btab trains on them |
| Retention | 12 months for beta records, then deleted unless renewed; counsel confirmed |
| Withdrawal and deletion | Removed within 30 days, with confirmation. Lexington Tech told to do the same |
| Separation | No founder data enters SAVI's systems, the Waypoints database, or this documents folder |
| Access | Named people only, each with own sign-in and two-factor authentication |

**Cross-references:** D8, D10, plan 6.2 and question 7 come from the Business Execution Plan and are not restated here.

**Operating prerequisites:** privacy notice and consent wording approved by counsel (T-11); builder question 7 answered; retention is 12 months for beta records, then deleted unless renewed.
