# Btab VOSB Program

Documentation for the Btab VOSB Program and the SAVI Veteran Founder Program.

## What the VOSB program is

The Btab VOSB Program is a free, guided path for transitioning Veterans, military spouses and Veteran-owned small businesses to open and run an online store, complete the verification and training steps for VOSB/SBA-supported federal opportunities, and reach a first sale. VOSB means Veteran-Owned Small Business. The program has no fee and no exam.

Btab is not the certifying authority. It helps founders access the certification, SBA and platform processes; the applicable certifying authority makes the certification decision.

The program runs a sequential funnel:

- **Tier 0** — free store at signup; no verification required.
- **Tier 1** — ID.me verification; unlocks verification-backed benefits.
- **Tier 2** — active SBA certification or a verified spouse entity, SBA course completion and a seller basics checkpoint; the margin tier with preferred terms and premium access.
- **Founders Launch** — national launch after Gate 2; national rollout Weeks 17–41; Gate 3 at Week 42.

Who does what:

- **Btab** builds and runs verification, tier badges, support and funding; approves the national launch at Gate 2.
- **Lexington Tech**, a Btab subsidiary, runs day-to-day operations: nonprofit partners, marketing, demos, training and reporting; it delivers Tier 2.
- **SAVI** is a nonprofit 501(c)(3) partner and potential central fund/fiscal sponsor. It shares free SBA/VOSB programs with its members and can participate under the same partner terms.

This repository is the program documentation library. It is not the Btab platform, the certification database, founder data, or a legal opinion.

## Current program status

| Stage | Weeks | What happens |
| --- | --- | --- |
| Pilot | 0–5 | 25 Veterans are guided through fixed milestones to a first sale, with feedback to Btab. |
| Gate 1 | 5 | Pilot review; approve Tier 1/Tier 2 gates; ID.me live; founders program opens to all. |
| Founders program | 5–14 | Open to all; 1,000 Tier 0 by Week 14. Tier 1 target is 60% within 14 days of verification access; Tier 2 target is 15% by Week 14. |
| Gate 2 | 16 | National launch. |
| National rollout | 17–41 | National trial, no founder cap, paced to support capacity. |
| Gate 3 | 42 | Six-month review and full-production decision. |

The Week 12 checkpoint is 750 at Tier 0 and 330 at Tier 1. The pilot and founders program are sequential, not concurrent: pilot participants continue into the founders program as its first members.

## Money at a glance

- Training is $31,671; operations are $23,100; Level 2 sponsorship is $6,000 taken from operations; the program total is $48,771 at the budget rate.
- Level 2 is $1,500 per workshop; 4 workshops (3 Module A + 1 Reboot) total $6,000. If actual cost exceeds $1,500, Lexington covers the deficit; that deficit is not a sponsorship and is not claimed as a tax deduction.
- Level 1 is a fixed donation per partner that funds information-sharing costs. It is external participation funding, not added to the program budget.
- **Stage 1** (pilot and founders program): direct gifts to each partner 501(c)(3); no central fund.
- **Stage 2** (national rollout, after Gate 2): a central 501(c)(3) fund or fiscal sponsor awards fixed partner participation grants or program support.
- Btab is sponsor of record for Level 2 workshop sponsorship and claims any available tax deduction. Level 1 donations are recorded to the partner or to SAVI/central fund, not as Btab sponsorships.
- No per-founder, per-store, per-sale or referral-fee payments.

## Primary reader: Btab

Btab is the primary reader. It owns the platform, verification, tier badges, support, funding and the Gate 2 national-launch decision. The repository is written so Btab can answer its own questions without reading the archive.

| What Btab needs to know | Start here |
| --- | --- |
| What the program is, who runs it, and the tier ladder | `docs/pilot/README.md`; `docs/pilot/btab-one-pager.md` |
| Timeline, gates and success metrics | `btab-one-pager.md` sections 2–4; `lexington-tech-metric-definitions.md` |
| Money, partner levels, sponsorship/donation rules and attribution | `nonprofit-module-scope.md` sections 4.1–4.10; `lexington-one-pager.md` budget and attribution sections |
| Platform, data, privacy and tracker build requirements | `technical-brief.md` |
| Prior versions, business plans and training plans | `docs/archive/` and `docs/research/` |

**Assessment for Btab**

- **Strong:** the current documents give one program design, a sequential pilot-to-founders path, explicit tier gates, Stage 1/Stage 2 funding routes, and Level 1/Level 2 money rules.
- **Strong:** Btab can see its own role, the Week 5, 16 and 42 decision points, and the difference between pilot feedback and national launch.
- **Check before relying on it:** `docs/pilot/` references companion files such as `partner-pipeline.csv`, `partner-acknowledgment-terms.md` and `nonprofit-rules-summary.md` that are not in this repository. Create them before Gate 1.
- **Check before relying on it:** there is no single decision log in this repository. Keep Gate 1, Gate 2 and Gate 3 decisions in one place; `archive/` and `research/` are history, not the decision record.
- **Use the right record:** treat `docs/pilot/` as current, `docs/archive/` as retired, and `docs/research/` as prior versions and plans.

## Why Btab should read this repo

Btab is the primary reader because it owns the platform, verification, tier badges, support, funding and the Gate 2 national-launch decision. For Btab, this is a talent-and-customer pipeline, not a charity target: a recurring supply of pre-founder operators and a large military-spouse population with unmet employment needs. The repository gives Btab the program plan, gates, metrics and money rules in one place.

1. **Btab gets a recurring pre-founder pipeline, not a one-time campaign.** More than 210,000 service members separated in FY2023; Btab can reach trained operators and potential founders as they leave structured service and enter civilian business.
2. **Military spouses are a large, underserved talent and customer pool.** GAO estimates about 540,000 civilian military spouses: 270,000 employed, 196,000 not in the labor force, and 74,000 actively seeking work; spouse unemployment is 20–21%, versus about 3.7% nationally, with 69% of spouses in the labor force in 2024.
3. **Veterans bring proven operator skills and a lower unemployment rate.** There were 17.6 million veterans in 2024, with a 3.0% unemployment rate versus 3.9% for nonveterans; Gulf War-era II veteran men are overrepresented in management, professional and related roles (41.9% versus 39.7% for nonveteran men), and veteran women are at 59.3% versus 49.1%. That is a ready-made pool of operators, sellers and platform users.
4. **The repo removes discovery cost and makes the national test decidable.** It documents the sequential pilot-to-founders flow, the Week 5/16/42 gates, 1,000 Tier 0 by Week 14, 60% Tier 1 conversion within 14 days of verification access, 15% Tier 2 conversion by Week 14, money rules, partner levels and metric definitions.
5. **Btab can fund, measure and decide without reading the archive.** The pilot docs give Btab one current record for the offer, build, partner model and budget; `archive/` and `research/` are clearly separated for history, so Btab's Week 5, 16 and 42 decisions rest on the current plan.

**Sources for the numbers**

- GAO-25-107205: more than 210,000 service members separated in FY2023.
- GAO-24-106263: about 540,000 civilian military spouses; 270,000 employed; 196,000 not in the labor force; 74,000 seeking work.
- BLS, *Employment Situation of Veterans — 2024*: 17.6 million veterans; 3.0% veteran unemployment versus 3.9% for nonveterans; 41.9% and 59.3% management/professional shares.
- 2024 Survey of Active Duty Spouses and the DOL Military Spouses Fact Sheet: 69% in the labor force; 20–21% spouse unemployment; 3.7% national comparison.

## Stakeholders

### Btab

- Owns the platform, verification, tier badges, support, funding and the Gate 2 national-launch decision.
- Needs one source for program design, tier ladder, timeline, gates and success metrics.
- Needs money rules, partner levels, attribution and tax treatment for Level 1 and Level 2.
- Needs pilot feedback, gate evidence and metrics before the Week 5, 16 and 42 decisions.

### Lexington Tech

- Runs day-to-day operations: partners, marketing, demos, training and reporting.
- Delivers Tier 2 training and partner workshops; runs the partner pipeline.
- Owns partner outreach, acknowledgment terms and counts-only reporting.
- Needs Btab approval of terms and budget, plus a clean handoff of feedback to Btab.

### SAVI

- Nonprofit 501(c)(3) partner and potential central fund/fiscal sponsor; board and Executive Director.
- Shares free SBA/VOSB programs with members and participates under Level 1 terms.
- If it serves as central fund, awards fixed partner participation grants with conflict safeguards; SAVI's own participation should be a direct gift.
- Needs clear terms, a conflict-of-interest process and counts-only reporting.

### Nonprofit partners

- Information partners, SBA workshop hosts and Boots to Business hosts.
- Share free programs, host workshops, send one email or post and report aggregate counts.
- Keep member data; no lead lists, commissions, per-founder payments or endorsements.
- Need a partner kit, acknowledgment terms, counsel review and a clear opt-out.

### Veteran founders and military spouses

- Participants moving from Tier 0 to Tier 1 to Tier 2, aiming at a first sale.
- Need a free store, verification, SBA training, seller basics and partner support.
- Need clear tier benefits and no misleading "certified" claims.
- Need privacy, consent and a path to exit or contact support.

### Funders, sponsors and donors

- Level 1 donors and Level 2 workshop sponsors; central fund contributors after Gate 2.
- Give fixed amounts; receive acknowledgment only or sponsorship recognition per agreement.
- Need restricted use, no per-founder or per-sale payments and clear attribution.
- Need tax treatment and budget reconciliation.

### SBA and certification authorities

- Provide or verify certification and run courses; set eligibility and verification rules.
- Need program-neutral content and no Btab endorsement unless agreed.
- Need accurate links, timelines and compliance review.
- Need a clear handoff when a founder completes a course or checkpoint.

## Document map

| Path | What it holds | Use it for |
| --- | --- | --- |
| `README.md` | This overview | Entry point |
| `docs/README.md` | Short index of the documentation tree | Orientation |
| `docs/pilot/` | Current main docs | Current program decisions and delivery |
| `docs/archive/` | Older drafts, the Btab request list, the tracker workbook and the Q1 2027 scratch plan | History, not current decisions |
| `docs/research/v1|v2|v3` | Prior program versions | Version history |
| `docs/research/plans/` | Business and training plans | Forward plans |

## Reading path

- **Btab:** `docs/pilot/README.md` → `btab-one-pager.md` → `nonprofit-module-scope.md` for money → `technical-brief.md` for build → `lexington-tech-metric-definitions.md` for measures.
- **Lexington Tech:** `docs/pilot/README.md` → `lexington-one-pager.md` → `nonprofit-module-scope.md` → `technical-brief.md` → metric definitions.
- **SAVI and nonprofit partners:** `docs/pilot/README.md` → `nonprofit-module-scope.md` sections 4.1–4.10 → `lexington-one-pager.md` sponsorship and attribution → `docs/archive/` for background.
- **Funders, sponsors and donors:** `docs/pilot/README.md` → `nonprofit-module-scope.md` section 4.7 → `lexington-one-pager.md` budget and attribution → metric definitions.
