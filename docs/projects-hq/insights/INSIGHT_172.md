# PROJECTS HQ INSIGHT — # 172

## A Test Harness Is Part of the Experiment

- Edition date: 2026-12-28 (Europe/Prague)
- Project: NEKONEČNÝ MÍR
- Editorial series: Daily AI & Trading Brief — Volume III
- Expected editorial assignment: #172, pending verification
- Status: PREPARED — NOT VERIFIED ON GITHUB

## EXECUTIVE SUMMARY

The reliability of an autonomous research system depends
not only on the capabilities of its agents but also on
the correctness of the mechanisms used to evaluate them.
A defective scorer, incomplete validation contract or
permissive parser can classify incorrect outputs as
successful results. Today's methodological proposal
focuses on validating the evaluation infrastructure
before interpreting candidate performance. The Strategy
Radar examines whether order-book imbalance contains
short-horizon predictive information that survives
realistic execution costs.

## CURRENT CLEAN STATE

Recorded governance baseline:

- DB1: PARKED.
- EF2: PARKED.
- NM-01: CANDIDATE ONLY.
- Measurement Pipeline: UNVALIDATED.
- RC2: NOT RATIFIED.
- Schema v0.3: DRAFT / NOT CANONICAL.
- No new trading authorization.
- David retains final authority.
- Cloud First. MacBook Optional.

DB1 and EF2 remain unavailable for research work.

No lifecycle transition is established by this edition.
Current research governance was not independently
revalidated against the research repository today.

## NEW FINDINGS / EVIDENCE AND LIMITS

### Finding 1 — Editorial continuity

On December 27, David confirmed that HQ #171 had been
published and that the GitHub archive was up to date.

David identified #172 as the next expected edition.

Independent retrieval of the publication commit and
canonical directory was not completed in this run.

Therefore, the editorial number remains NUMBER PENDING.

David's confirmation is recorded as a human report,
not as independent remote verification.

### Finding 2 — Codex holiday capacity

Public secondary sources report another holiday
Codex usage-limit reset around December 28, 2026,
00:00 UTC.

A public statement attributed to OpenAI's Codex lead
at 00:04 UTC is consistent with the announced reset.

However:

- The original statement was not independently retrieved.
- The exact eligible plans remain uncertain.
- David's actual account allowance was not inspected.
- Successful propagation to every account is unverified.

Additional available capacity must not be interpreted
as additional research authorization.

### Finding 3 — Codex release documentation

The retrieved official OpenAI changelog lists
Codex CLI 0.180.0, dated December 23, 2026.

Its documented capabilities include command-line
reasoning-effort controls and improved tracking of
long-running MCP operations.

No newer stable CLI version was established by
today's retrieved changelog.

These capabilities do not independently establish
correctness, reproducibility or research authorization.

### Methodological observation — Evaluator integrity

A candidate may appear successful because its
evaluation infrastructure accepts incorrect outputs.

Potential failure modes include:

- Incorrect reference results.
- Missing negative controls.
- Permissive output parsing.
- Incorrect data-type acceptance.
- Ambiguous failure classifications.
- Environment-dependent validation behavior.
- Accidental exposure to protected evaluation cases.
- Changes to the scorer after candidate evaluation.

Candidate correctness and evaluator correctness
are separate research questions.

This is a methodological observation, not a new
experimental finding about the project's test harness.

## PROPOSED — EVALUATOR INTEGRITY GATE

Before interpreting results from a future authorized
candidate evaluation, consider establishing evidence
for the following independent properties.

### A. Specification integrity

The expected output contract is explicit.

Valid and invalid outputs are distinguishable without
relying on undocumented assumptions.

### B. Reference integrity

Expected results are derived from a trusted reference
and checked against independently reasoned examples.

### C. Negative-control integrity

Deliberately incorrect outputs must be rejected.

Controls should cover semantic errors as well as
structural and data-type violations.

### D. Environment integrity

Relevant software versions, execution conditions
and artifact identifiers are recorded.

Infrastructure failures remain distinguishable from
candidate failures.

### E. Evaluation-set integrity

Protected evaluation cases remain isolated from
candidate development.

Changes to evaluation artifacts are recorded and
must not silently invalidate previous comparisons.

### F. Interpretation integrity

A successful evaluator check does not establish
candidate correctness.

A successful candidate check does not establish
generalization beyond the evaluated conditions.

This framework is PROPOSED.

It does not replace existing experimental protocols,
authorize new tests or establish canonical governance.

## STRATEGY RADAR — PROPOSED

### Research candidate: Order-book imbalance

Status: RESEARCH HYPOTHESIS ONLY.

Mechanism:

The relative quantities of resting buy and sell orders
near the best available prices may reflect temporary
asymmetries in displayed market liquidity.

A simplified imbalance measure is:

I = (Q_bid - Q_ask) / (Q_bid + Q_ask)

Where:

- Q_bid is displayed bid quantity.
- Q_ask is displayed ask quantity.
- Both quantities use a predefined comparable depth.
- Observations with zero total quantity are invalid.

The measure describes displayed liquidity.
It does not establish genuine trading intent.

Required data:

- Timestamped BTC order-book snapshots or updates.
- Best bid and ask prices.
- Consistent order-book depth definitions.
- Trade timestamps and executed quantities.
- Data availability timestamps.
- Exchange fees and execution-cost assumptions.

Possible source of edge — hypothesis:

A predefined order-book imbalance condition may
contain information about subsequent short-horizon
mid-price changes.

Any apparent predictive advantage may disappear
when executable prices and transaction costs are used.

Relevant risks:

- Rapid order cancellation.
- Displayed liquidity that is not available at execution.
- Stale or incomplete order-book snapshots.
- Network and execution latency.
- Bid-ask spread and slippage.
- Adverse selection.
- Exchange-specific market microstructure.
- Threshold optimization and multiple-testing bias.

### Smallest falsifiable test — PROPOSED

1. Select one BTC instrument and one exchange.
2. Establish reliable order-book timestamp semantics.
3. Predefine one depth convention.
4. Predefine one imbalance threshold and direction.
5. Predefine one forward observation horizon.
6. Compare conditional price changes against a suitable
   unconditional baseline.
7. Evaluate executable prices using a conservative
   latency assumption, fees and slippage.
8. Reserve a chronological holdout period.
9. Predefine the minimum economically meaningful effect.
10. Reject the hypothesis for further development if
    the predefined holdout criteria are not satisfied.

No exchange, threshold, depth or observation horizon
has been selected.

No market data has been downloaded.
No backtest has been performed.
No trading action is authorized.

No relationship to DB1 or EF2 is established.

## OPEN QUESTIONS / RISKS

- Can evaluator defects be identified independently
  before candidate performance is interpreted?
- Are negative controls sufficiently comprehensive
  to detect incorrect acceptance behavior?
- Can evaluation infrastructure failures be separated
  reliably from candidate program failures?
- Can future agents preserve protected evaluation sets?
- Can order-book imbalance survive realistic latency
  and execution costs?
- Measurement Pipeline remains UNVALIDATED.
- Final editorial automation configuration verification
  remains outstanding.
- HQ #171 publication requires independent verification
  for today's editorial numbering decision.

## RECOMMENDED NEXT ACTION (PROPOSED)

Consider reviewing evaluator integrity requirements
before interpreting future authorized candidate tests.

A minimal evidence record could include:

- Specification identifier.
- Reference implementation identifier.
- Scorer identifier.
- Evaluation-set identifier.
- Negative-control coverage.
- Execution environment.
- Failure classification rules.
- Independent verification status.

Missing evidence must remain explicitly UNKNOWN.

Preserve existing frozen evaluation artifacts and
approved experimental boundaries.

Do not implement this proposal, execute new tests
or modify existing governance without authorization.

## DECISION AND ACTION REGISTER

Observation:
David reported that HQ #171 was published and identified
#172 as the next expected edition.

Previously approved decision:
Controlled editorial migration into Volume III.

New approved decisions:
NONE.

Performed actions:
- Public search for current OpenAI and Codex developments.
- Review of retrieved official Codex release documentation.
- Review of secondary reports about holiday usage resets.
- Identification of read-only GitHub verification methods.
- Preparation of this methodological research note.

Verified results:
- The retrieved official changelog contains the
  December 23 Codex CLI 0.180.0 release entry.

Not independently verified:
- HQ #171 publication commit.
- Current canonical directory continuity.
- David's actual Codex usage allowance.
- Current research repository governance.
- Evaluator integrity or candidate performance.

Proposals:
- Evaluator integrity gate.
- Minimal evaluator evidence record.
- Order-book imbalance research candidate.

Experimental results: NONE.
Repository modifications: NONE.
Strategy implementation: NONE.
Backtests: NONE.
Trading actions: NONE.
Governance modifications: NONE.
Automation modifications: NONE.

## SOURCES

1. David's editorial publication confirmation,
   December 27, 2026.

2. OpenAI — ChatGPT & Codex changelog.
   Codex CLI 0.180.0, December 23, 2026.
   Retrieved December 28, 2026.
   https://learn.chatgpt.com/docs/changelog?date=2026-09-04&index=1

3. Sysnote — Third holiday Codex usage-limit reset.
   Published December 27, 2026.
   Secondary reporting.
   https://sysnote.net/news/openai-s-tibo-announces-a-third-holiday-codex-usage-limit-reset-by-4pm-pst-on-de

4. Retro AI Tracker — December 2026 AI news.
   December 28 reset entry.
   Secondary reporting.
   https://retroaitracker.com/news/2026-12

The evaluator integrity framework and Strategy Radar
note are original methodological proposals.

No new project-specific experimental evidence
was independently verified.

## PUBLICATION STATUS

HQ #171:
USER-REPORTED PUBLISHED — NOT REVERIFIED IN THIS RUN.

Today's edition:
PREPARED — NOT VERIFIED ON GITHUB.

Editorial assignment:
NUMBER PENDING.

Expected number: #172.
David may confirm the assignment before publication.

Suggested filename after assignment confirmation:
INSIGHT_172.md

Canonical publication directory:
davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights/ on main.

Publication remains David's manual decision and action.

Editorial migration delivery acceptance:
PASSED — 3/3, based on prior human confirmations.

Final automation configuration audit:
PENDING.

SEE. VERIFY. BUILD.

Cloud First. MacBook Optional.

Nekonečný Mír!
