# PROJECTS HQ INSIGHT — #158

## A Signal Is Not a Fill

**Project:** Nekonecny Mir / David Bot
**Edition date:** 2026-12-14 (Europe/Prague)
**Status:** PREPARED — NOT VERIFIED ON GITHUB
**Scope:** Research methodology and measurement integrity

## EXECUTIVE SUMMARY

A systematic trading strategy must distinguish between
a signal, an eligible order, a simulated execution,
and an actual fill. Treating these events as equivalent
can introduce unrealistic performance assumptions and
conceal execution-related weaknesses. Today's research
note examines execution eligibility as a measurement
safeguard, without authorizing strategy development,
implementation, backtesting, or live trading.

## 1. CURRENT CLEAN STATE

Recorded governance baseline:

- DB1: PARKED
- EF2: PARKED
- Measurement Pipeline: UNVALIDATED
- RC2: NOT RATIFIED
- Schema v0.3: DRAFT / NOT CANONICAL
- NM-01: CANDIDATE ONLY
- Broker write access: NOT AUTHORIZED
- Live trading: NOT AUTHORIZED
- Legacy results: NOT FRESH EVIDENCE

David retains final decision-making authority.

These states are carried forward from the supplied
governance baseline, not independently re-audited today.

## 2. NEW FINDINGS / EVIDENCE AND LIMITS

### Observation

A signal calculated at candle close does not establish
that an order could have been executed at that price.

Signal generation, order eligibility, order submission
and execution represent distinct events.

A measurement framework should preserve these
distinctions before interpreting strategy performance.

### Operational context

The December 13 mission audit reported publication
continuity from Insight #001 through #156.

Insight #157 was assigned and privately delivered
for December 13.

Its publication status and subsequent assignments
have not been independently verified in this edition.

The revised Daily Brief prioritizes delivery of a
complete HQ Insight over optional news research.

Successful delivery must be evaluated through visible,
complete outputs rather than task completion labels.

### Evidence limits

No new external evidence was verified for this edition.

No market data, repository contents, experimental
results or execution records were independently checked.

The methodological observations below are not evidence
of profitable trading performance.

## 3. STRATEGY RADAR

### Concept: Execution Eligibility Filter

**Classification:** Research methodology only.

### Mechanism

Distinguish four conceptual event categories:

1. Signal observed.
2. Order eligible under predefined assumptions.
3. Order submitted or simulated.
4. Execution recorded.

A signal must not automatically become a fill.

Missing execution information must remain unknown
rather than being silently converted into a successful
trade or a zero-cost transaction.

These categories are conceptual and do not constitute
an approved modification to the measurement schema.

### Required data

- Instrument and venue identifiers.
- UTC signal timestamps.
- Confirmed candle closing timestamps.
- Order type and execution assumptions.
- Available bid/ask or suitable execution reference.
- Recorded or simulated fill timestamps and prices.
- Applicable fees and slippage assumptions.

### Possible source of edge — HYPOTHESIS

An execution eligibility filter may reduce the
overestimation of strategy performance caused by
unrealistic fill assumptions.

This is primarily a measurement-quality safeguard,
not an independent source of market alpha.

No improvement in profitability has been demonstrated.

### Market regimes

Execution assumptions may become particularly important
during volatile markets, rapid breakouts, thin liquidity,
and periods of widening bid/ask spreads.

Relatively quiet markets do not eliminate execution risk.

### Costs and failure modes

- Trading fees.
- Bid/ask spread.
- Slippage.
- Partial fills.
- Delayed execution.
- Unfilled limit orders.
- Unrealistic intrabar assumptions.
- Selection bias from excluding difficult executions.
- Overfitting execution filters to historical outcomes.

### Smallest falsifiable test — PROPOSED

Subject to separate authorization:

Select one future authorized measurement artifact
containing a signal and its associated execution record.

Check whether the signal timestamp, execution timestamp,
execution price and cost assumptions are distinguishable
and internally consistent.

Falsification condition:

If a recorded execution cannot be distinguished from
the originating signal, or depends on information
unavailable at the assumed execution time, the artifact
fails this proposed measurement-integrity check.

A passing result would establish only that the selected
artifact satisfies this limited check.

It would not validate the Measurement Pipeline,
demonstrate market edge, or authorize live trading.

No test has been performed.

## 4. OPEN QUESTIONS / RISKS

- Are signal and execution events distinguishable in
  the currently authorized measurement artifacts?
- Are execution assumptions explicitly documented?
- Can missing observations be distinguished from
  unfilled orders?
- Are chart exports and execution records attributable
  to the same measurement run?
- Has the revised Daily Brief delivered a complete
  visible output?
- What is the latest verified editorial assignment
  and canonical publication number?

## 5. RECOMMENDED NEXT ACTION (PROPOSED)

Operational priority:

Confirm that this complete Insight is visible in the
Daily Brief conversation.

Before assigning a publication number, reconcile the
editorial assignment trail with the canonical directory:

davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights
branch: main

Research priority:

Consider the proposed execution-integrity check during
a separately authorized Measurement Pipeline review.

Do not implement a new filter or modify existing
strategies, schemas or repositories.

## 6. DECISION AND ACTION REGISTER

OBSERVATION:
Signals and fills require distinct measurement semantics.

PROPOSAL:
Consider a minimal execution-integrity check.

APPROVED DECISION:
No new governance decision recorded in this edition.

PERFORMED ACTION:
Prepared this standalone methodological research note.

VERIFIED RESULT:
No empirical result or external publication verified.

## 7. SOURCES AND PROVENANCE

- Supplied Daily Brief governance instructions.
- December 13 mission audit summary supplied in context.
- Prior assigned Insight #157, supplied in context.

No new external evidence was verified.

## 8. PUBLICATION STATUS

PREPARED — NOT VERIFIED ON GITHUB

Edition number: NUMBER PENDING

Insight #157 remains reserved for its original topic.

No subsequent number has been assigned because current
publication continuity and editorial assignments have
not been independently reconciled.

No repository changes, strategy implementation,
backtests, trades, wallet access, API-key access,
or governance changes were performed.

SEE. VERIFY. BUILD.

Nekonecny Mir
