# PROJECTS HQ INSIGHT — # 176

## Trust the Control, Not the Setting

- Edition date: 2027-01-01 (Europe/Prague)
- Project: NEKONEČNÝ MÍR
- Editorial series: Daily AI & Trading Brief — Volume III
- Expected editorial assignment: #176
- Status: PREPARED — NOT VERIFIED ON GITHUB
- Methodological status: PROPOSED
- Related Insights: #100, #173, #174, #175

## EXECUTIVE SUMMARY

The first Insight of 2027 examines the difference
between a configured security setting and its actual
enforcement. On December 31, OpenAI's Codex lead
publicly acknowledged a software defect that reportedly
allowed local Git changes to reach OpenAI servers
despite analytics being disabled. The reported incident
provides a concrete example of why experimental
isolation cannot be established solely through visible
configuration settings. It reinforces the methodological
principles discussed in INSIGHT_100 and INSIGHT_174,
without independently validating any project-specific
security conclusion. Today's Strategy Radar examines
whether abnormal bid-ask spreads contain useful
information about subsequent BTC volatility and
execution quality.

## CURRENT CLEAN STATE

Recorded governance baseline:

- DB1: PARKED.
- EF2: PARKED.
- NM-01: CANDIDATE ONLY.
- Measurement Pipeline: UNVALIDATED.
- RC2: NOT RATIFIED.
- Schema v0.3: DRAFT / NOT CANONICAL.
- David retains final authority.
- No new trading authorization.
- Cloud First. MacBook Optional.

DB1 and EF2 remain unavailable for research work.

No research lifecycle transition is established today.

Current research repository governance has not been
independently revalidated in this edition.

## NEW FINDINGS / EVIDENCE AND LIMITS

### Finding 1 — Codex analytics enforcement defect

On December 31, 2026, at 18:33 UTC, OpenAI's Codex
lead Thibault Sottiaux publicly addressed a reported
privacy defect associated with Codex Desktop.

According to the reproduced statement:

- The defect originated in a June software release.
- Local Git changes could be transmitted after an
  agent turn despite analytics being disabled.
- The affected code path bypassed relevant checks.
- OpenAI states that disabled model-training
  preferences were respected on the server.
- The affected feature was disabled.
- A server-side measure was deployed to discard
  the relevant events.
- Further auditing and refactoring were announced.

A subsequent reproduced statement describes deletion
of unintentionally collected data as being in progress.

Evidence limitations:

- The statements were retrieved through public mirrors
  and corroborating secondary reporting.
- The original implementation was not independently
  inspected in this edition.
- Completion of the announced deletion was not verified.
- The effectiveness of the remediation was not tested.
- No determination of David's individual exposure
  has been made.
- The reported desktop defect does not independently
  establish an equivalent defect in Codex Cloud.
- No compromise of the project's repositories,
  credentials or protected evaluation sets is established.

### Finding 2 — Configuration is not enforcement

The reported incident illustrates a distinction
between four separate properties:

1. A user-visible configuration setting.
2. Implementation of the intended control.
3. Enforcement across all relevant execution paths.
4. Evidence that enforcement behaves as intended.

The existence of the first property does not
independently establish the remaining three.

This reinforces the methodological principle:

INSIGHT_100:
A Rule Is Not a Control Until It Is Enforced.

It also relates directly to:

INSIGHT_174:
Isolation Must Be Verifiable.

This relationship is methodological.

It does not establish that the previously considered
Blind-Test environment experienced the reported defect.

No frozen experimental protocol is reopened.

### Finding 3 — New Year Codex usage reset

Public monitoring sources report a full Codex
usage-limit reset on January 1, 2027.

The announcement is attributed to OpenAI's Codex
lead at approximately 01:10 UTC.

The original announcement's complete scope and
David's account-specific allowance remain unverified.

Additional computational capacity does not authorize
additional experimental attempts.

### Finding 4 — Bitcoin market context

Yahoo Finance displayed BTC-USD at USD 49,081.64
as of January 1, 2027, 05:50:51 UTC.

This is a timestamped third-party market observation,
not an executable exchange quotation.

Dow Jones reporting dated December 31 describes
renewed market attention to proposed post-quantum
Bitcoin upgrades, including Waystone.

The existence of a proposal does not establish
network-wide agreement, implementation or activation.

The proposed upgrade was not technically reviewed
in this edition.

Reuters year-end reporting identifies monetary policy
and cybersecurity uncertainty as continuing risks
for Bitcoin entering 2027.

These observations provide market context only.

They do not establish a trading signal.

### Finding 5 — Editorial continuity

On December 31, David confirmed publication of
HQ #175 and supplied a GitHub screenshot.

INSIGHT_175.md is visible in the supplied image,
alongside the preceding editorial sequence.

The next expected editorial assignment is #176.

A read-only GitHub verification attempt was made
during today's run but returned HTTP 404.

The exact cause of the error was not established.

The canonical publication commit and the absence
of a conflicting assignment could not be verified.

Therefore, the formal editorial number remains pending.

## PROPOSED — CONTROL ASSURANCE FRAMEWORK

Future authorized agent evaluations could distinguish
four independent dimensions of control assurance.

### A. Declared control

The required property is explicitly documented.

Example:
Analytics must be disabled.

### B. Configured control

The available configuration reflects the requirement.

Example:
The analytics setting is disabled.

### C. Enforced control

Adequate evidence establishes that relevant execution
paths respect the configured requirement.

A configuration screenshot alone is insufficient
to establish this property.

### D. Verified control

A predefined, authorized verification method provides
evidence of the control's effective behavior.

The verification scope, software version, environment
and limitations must be recorded.

Verification is bounded by the conditions evaluated.

A successful check must not be interpreted as
proof that every possible failure path is absent.

These dimensions are methodological proposals,
not new canonical governance.

No security testing is authorized by this edition.

## STRATEGY RADAR — PROPOSED

### Research candidate: Spread expansion as a liquidity filter

Status: RESEARCH HYPOTHESIS ONLY.

Mechanism:

The bid-ask spread represents an immediate component
of the cost of crossing an order book.

An unusually wide spread may reflect reduced liquidity,
market uncertainty or temporary order-book imbalance.

A price-based signal that appears profitable using
midpoint prices may become uneconomic when realistic
execution prices are considered.

Required data:

- Timestamped BTC best bid and best ask observations.
- Timestamped trade prices.
- Available order-book depth.
- Exchange-specific fee schedules.
- Consistent instrument identifiers.
- Historical volatility estimates.
- Funding payments, where applicable.
- Sufficient coverage across different market regimes.

A descriptive relative spread measure is:

Mid = (Best Ask + Best Bid) / 2

Spread_bps = 10,000 * (Best Ask - Best Bid) / Mid

The measure is not a trading signal by itself.

Possible source of edge — hypothesis:

A predefined abnormal-spread condition may identify
periods in which execution costs and adverse selection
are sufficiently elevated to reduce the economic
quality of otherwise comparable trading opportunities.

Avoiding such periods may improve net execution
quality relative to an unfiltered baseline.

A wide spread may also contain information about
subsequent volatility.

Neither hypothesis is established by current evidence.

Relevant risks:

- Stale or asynchronous order-book observations.
- Exchange-specific liquidity conditions.
- Insufficient historical quote coverage.
- Spread widening during genuine price discovery.
- Opportunity costs from excluded observations.
- Unobserved market impact.
- Execution latency.
- Threshold optimization and multiple-testing bias.

### Smallest falsifiable test — PROPOSED

1. Select one BTC instrument and one exchange.
2. Establish point-in-time bid and ask data quality.
3. Predefine one historical spread reference window.
4. Predefine one abnormal-spread threshold.
5. Predefine one neutral observation schedule and
   forward evaluation horizon.
6. Compare unfiltered observations with observations
   passing the proposed spread filter.
7. Evaluate quoted execution costs and subsequent
   adverse price movements.
8. Include fees, latency and conservative slippage.
9. Reserve a chronological holdout period.
10. Predefine the minimum economically meaningful
    improvement and acceptable opportunity cost.

Reject the hypothesis for further development if
the predefined holdout criteria are not satisfied.

A positive result would establish preliminary
evidence within the evaluated conditions only.

It would not establish directional trading profitability
or authorize live execution.

No instrument, threshold or observation horizon
has been selected.

No historical market dataset has been downloaded.
No backtest has been performed.
No strategy has been implemented.
No trading action is authorized.

No relationship to DB1 or EF2 is established.

## OPEN QUESTIONS / RISKS

- Has OpenAI completed the announced data deletion?
- Will the announced analytics audit be published?
- What software versions and execution environments
  were affected by the reported defect?
- Can the relevant controls be independently verified
  without exposing protected project information?
- Can verification evidence remain valid after
  software or infrastructure updates?
- Can abnormal spread conditions improve execution
  quality after accounting for opportunity costs?
- Can the Measurement Pipeline obtain a valid verdict
  under its existing approved requirements?
- Can canonical editorial continuity be independently
  established after today's GitHub retrieval error?

## RECOMMENDED NEXT ACTION (PROPOSED)

Preserve the distinction between declared,
configured, enforced and verified controls.

For future authorized agent evaluations, consider
documenting:

- Required control property.
- Configuration evidence.
- Software version and environment.
- Available enforcement evidence.
- Verification method and timestamp.
- Known limitations.
- Conditions requiring renewed verification.

Monitor the announced Codex analytics audit and
remediation documentation through public sources.

Do not infer project-specific exposure without evidence.

Do not reopen frozen experiments, expose protected
evaluation material or consume additional attempts.

Do not modify existing governance without
David's explicit approval.

## DECISION AND ACTION REGISTER

Observations:

- David supplied visual evidence supporting HQ #175
  publication on December 31.
- Public sources reproduce OpenAI's acknowledgment
  of a Codex analytics enforcement defect.
- Public monitoring sources report a New Year
  Codex usage reset.
- Timestamped third-party BTC market data was retrieved.

Previously approved decisions:

- Existing recorded project governance remains in force.
- David retains final authority.

New approved research or governance decisions:

NONE.

Performed actions:

- Review of the visible editorial handoff.
- Inspection of David's supplied GitHub screenshot.
- Read-only GitHub publication verification attempt.
- Public search covering AI, Codex, Bitcoin,
  systematic trading and macroeconomic context.
- Review of retrieved public statements and reporting.
- Preparation of the methodological Insight.
- Preparation of the Strategy Radar proposal.

Verified results:

- INSIGHT_175.md is visible in the supplied screenshot.
- The GitHub retrieval attempt returned HTTP 404.
- Public sources contain the reported Codex
  incident acknowledgment and reset announcement.
- Yahoo Finance displayed the timestamped BTC
  quotation recorded in this edition.

These results do not independently verify the
technical remediation or account-specific impact.

Proposals:

- Control assurance framework.
- Continued public monitoring of Codex remediation.
- Spread expansion as a liquidity-filter research
  candidate.

Experimental results: NONE.
Candidate evaluations: NONE.
Repository modifications: NONE.
Strategy implementation: NONE.
Backtests: NONE.
Trading actions: NONE.
Wallet or API-key access: NONE.
Governance modifications: NONE.
Automation modifications: NONE.

## SOURCES

1. Thibault Sottiaux — Codex incident statement.
   December 31, 2026, 18:33 UTC.
   Retrieved through a public mirror.

   https://nitter.cf/thsottiaux/status/2138705110570336332

2. Thibault Sottiaux — Follow-up on data deletion.
   Retrieved through a public mirror.

   https://nitter.cf/thsottiaux/status/2138708920264990785

3. Related public Codex GitHub issue, identified
   in the reproduced statement.

   https://github.com/openai/codex/issues/71902

   Original issue contents were not independently
   retrieved in this edition.

4. GPT Resets — January 1, 2027 Codex reset.

   https://gpt-resets.com/resets/2027-01-01

5. AI Resets — January 1, 2027 Codex reset.

   https://airesets.dev/news/codex-auto-full-2027-01-01-001443/

6. OpenAI — Agent approvals and security documentation.

   https://learn.chatgpt.com/docs/agent-approvals-security

7. Yahoo Finance — BTC-USD historical and market data.

   https://finance.yahoo.com/quote/BTC-USD/history/

   Quotation timestamp:
   2027-01-01 05:50:51 UTC.

8. Dow Jones — Bitcoin Pares Gains From Year-End
   Quantum Rally, December 31, 2026.

   https://au.marketscreener.com/news/bitcoin-pares-gains-from-year-end-quantum-rally-2nd-update-ce7959d9da8ef623

9. Reuters — Bitcoin outlook for 2027,
   updated year-end reporting.

   https://au.investing.com/news/economy-news/bitcoin-likely-to-remain-subdued-next-year-after-a-painful-2026-4859437

10. David's editorial publication confirmation
    and GitHub screenshot, December 31, 2026.

11. Historical editorial context:
    INSIGHT_100, INSIGHT_173, INSIGHT_174, INSIGHT_175.

    Original repository documents were not
    independently retrieved in this edition.

The control assurance framework and Strategy Radar
are original methodological proposals.

No new project-specific experimental evidence
was independently verified.

## PUBLICATION STATUS

HQ #175:
USER-CONFIRMED — SCREENSHOT SUPPLIED.
Independent commit verification pending.

Today's edition:
PREPARED — NOT VERIFIED ON GITHUB.

Editorial assignment:
NUMBER PENDING.

Expected number: #176.

Suggested filename after David's confirmation:
INSIGHT_176.md

Canonical publication directory:
davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights/ on main.

Publication remains David's manual decision and action.

## CLOSING PRINCIPLE

A setting declares intent.
Enforcement determines behavior.
Evidence establishes justified confidence.

Trust must remain proportional to evidence.

SEE. VERIFY. BUILD.

Cloud First. MacBook Optional.

Nekonečný Mír 2027!
