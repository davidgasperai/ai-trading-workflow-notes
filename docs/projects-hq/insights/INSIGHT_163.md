# PROJECTS HQ INSIGHT # 163

## Market Data Integrity: The Foundation of Autonomous Research

**Edition date:** 2026-12-19 (Europe/Prague)
**Project:** Nekonecny Mir / David Bot
**Volume:** III
**Expected editorial number:** 163, pending verification
**Status:** PREPARED — NOT VERIFIED ON GITHUB

## EXECUTIVE SUMMARY

Reliable autonomous trading research requires more than
access to market data. Agents must establish that their
observations represent the correct instrument, timeframe,
venue and information availability at the time of each
research decision. Missing candles, incomplete intervals
and inconsistent data sources can produce misleading
experimental results even when strategy logic is correct.
Today's Insight proposes a minimal market-data integrity
check and a falsifiable research hypothesis concerning
volatility compression and subsequent expansion.
The priority remains evidence quality rather than
premature strategy activation or capital deployment.

## 1. CURRENT CLEAN STATE

Recorded governance baseline:

- DB1: PARKED
- EF2: PARKED
- NM-01: CANDIDATE ONLY
- Measurement Pipeline: UNVALIDATED
- RC2: NOT RATIFIED
- Schema v0.3: NOT CANONICAL
- Legacy results: NOT FRESH EVIDENCE
- Live P&L: NOT STRATEGY EVIDENCE
- Live trading: NOT AUTHORIZED

David retains final human authority.

Preferred operational model:

CLOUD FIRST — MACBOOK OPTIONAL

The governance baseline is carried forward from the
supplied instructions, not a new repository audit.

No lifecycle transition has been established.

## 2. NEW FINDINGS / EVIDENCE AND LIMITS

### Finding A: Market-data availability is a research dependency

An autonomous research agent must distinguish between:

- Data requested.
- Data successfully retrieved.
- Data structurally inspected.
- Data independently verified.
- Data authorized for research use.

Successful retrieval alone does not establish
research suitability.

A network-access failure must not be interpreted
as evidence that a market, instrument or trading
opportunity does not exist.

Similarly, access to public market data does not
establish permission or eligibility to trade.

These are methodological distinctions, not newly
verified exchange-specific capabilities.

### Finding B: Candle completeness and temporal integrity

A market-data series can appear structurally valid
while containing incomplete or duplicated intervals.

For a proposed four-hour UTC-aligned dataset,
expected opening times would be:

00:00, 04:00, 08:00, 12:00, 16:00 and 20:00 UTC.

This is an illustrative alignment convention.

The actual convention must be verified against
the selected instrument and data provider.

A complete four-hour interval is not necessarily
available to an agent immediately at its closing time.

Publication latency, exchange interruptions and
data-provider processing may affect availability.

A currently forming candle must not be treated
as a finalized historical observation.

### Finding C: Cross-source equivalence is not automatic

Two providers displaying BTCUSDT may represent
different underlying instruments or market conditions.

Potential differences include:

- Spot versus perpetual futures.
- Last-traded versus mark price.
- Exchange-specific liquidity.
- Candle construction methodology.
- Timestamp conventions.
- Missing observations.
- Historical data corrections.

Matching symbol names do not establish equivalent
research inputs.

Any source substitution should be documented and
evaluated before results are compared.

### Finding D: Editorial continuity

David supplied a screenshot dated December 18, 2026,
showing INSIGHT_162.md in the canonical publication
directory on branch main.

This provides user-supplied evidence supporting
editorial continuity through issue 162.

Five consecutive editions, 158 through 162,
have been acknowledged in the conversation.

This is encouraging operational evidence, but
does not establish long-term delivery reliability.

No fresh independent GitHub verification or
publication commit permalink was obtained.

### Evidence limitation

No new external market-data experiment, exchange
connectivity test, cryptographic result or trading
performance result was independently verified.

This edition is a standalone research-methodology
and operational-integrity note.

## 3. STRATEGY RADAR

### Concept: Volatility Compression and Expansion

**Classification:** Research hypothesis.
**Status:** PROPOSED — NOT IMPLEMENTED.

### Mechanism

Financial markets can alternate between periods
of relatively narrow and relatively wide price ranges.

A future authorized research framework could examine
whether unusually compressed historical volatility
contains information about subsequent volatility
expansion.

This is not necessarily a directional hypothesis.

Predicting the magnitude of future price movement
is different from predicting its direction.

### Required data

- Authorized historical BTC market observations.
- Exact exchange and instrument identifiers.
- Consistent timeframe and timestamp convention.
- Finalized OHLC observations.
- Explicit missing-data records.
- Predefined trailing volatility measurement.
- Predefined forward evaluation horizon.
- Transaction-cost and slippage assumptions.
- Separate development and evaluation samples.

Volume or liquidity observations may provide
additional context if independently attributable.

### Possible source of edge — HYPOTHESIS

Periods of unusually low trailing volatility may
sometimes precede above-baseline future volatility.

If reproducible, this relationship could provide
information relevant to future risk management,
execution planning or opportunity selection.

It does not establish directional predictability,
positive expected returns or a profitable strategy.

The hypothesis remains untested.

### Costs and failure modes

- False breakouts.
- Spread widening during volatility expansion.
- Adverse selection.
- Slippage during rapid price changes.
- Excessive turnover.
- Funding costs for perpetual instruments.
- Threshold optimization.
- Selection bias.
- Overlapping evaluation windows.
- Missing or incomplete candles.
- Overfitting to exceptional market episodes.

A correct volatility forecast may still be
economically unusable after execution costs.

### Smallest falsifiable test — PROPOSED

Subject to separate authorization:

Select one existing authorized historical dataset.

Before inspecting forward outcomes, define:

1. One fixed trailing volatility window.
2. One fixed compression threshold.
3. One fixed forward evaluation horizon.
4. One comparison baseline.
5. One primary evaluation metric.

Compare subsequent realized volatility following
compression observations with the predefined
comparison baseline.

Falsification condition:

If the compression observations do not exhibit
the predefined improvement over the baseline,
reject the hypothesis for that dataset and
specified configuration.

If the data is incomplete or the evaluation
sample is insufficient, classify the result as
INSUFFICIENT EVIDENCE.

Do not modify thresholds after observing results
and then report the modified configuration as
an independent confirmation.

A positive result would justify further research
only. It would not establish trading profitability
or validate the Measurement Pipeline.

No experiment, simulation or backtest was performed.

## 4. OPEN QUESTIONS / RISKS

- Can authorized market data be obtained reliably
  within the intended autonomous research environment?
- Can venue and instrument identity be established
  without relying solely on display symbols?
- Can incomplete candles be distinguished from
  finalized historical observations?
- Can missing intervals and duplicate records
  be detected consistently?
- Can data-source substitutions be evaluated
  without contaminating historical comparisons?
- Can research agents distinguish volatility
  predictability from directional predictability?
- Can autonomous research proceed without
  bypassing governance prerequisites?
- Is editorial assignment 163 still unassigned?

## 5. RECOMMENDED NEXT ACTION (PROPOSED)

Prioritize a minimal data-integrity specification
during the next separately authorized technical review.

Consider documenting:

- Data provider.
- Exchange and instrument.
- Timeframe.
- Timestamp convention.
- Requested observation range.
- Actual observation range.
- Finalized versus incomplete observations.
- Missing and duplicate interval counts.
- Retrieval and verification status.
- Remaining uncertainty.

These are proposed documentation concepts.

They are not approved schema fields or instructions
to modify the existing Measurement Pipeline.

Preserve the recorded lifecycle states of DB1,
EF2 and NM-01.

Do not treat improved data availability as
authorization to activate a strategy.

## 6. DECISION AND ACTION REGISTER

OBSERVATION:

David supplied screenshot evidence supporting
editorial continuity through issue 162.

Market-data integrity remains a necessary
prerequisite for reproducible trading research.

PROPOSAL:

Consider a minimal data-integrity specification
and a separately authorized volatility-compression
research test.

APPROVED DECISION:

No new governance decision recorded.

PERFORMED ACTION:

Reviewed the supplied governance instructions,
editorial context and research-methodology
requirements.

Prepared this standalone Insight.

VERIFIED RESULT:

The supplied screenshot visibly contains
INSIGHT_162.md on branch main.

No independent remote repository verification,
market-data experiment or strategy result
was obtained.

## 7. SOURCES AND PROVENANCE

Internal sources:

- Supplied Daily Brief governance instructions.
- David's December 18 GitHub screenshot.
- Previous Daily Brief editions and acknowledgments.

Research-methodology content consists of
conceptual analysis and explicitly marked proposals.

No new external evidence was verified.

No current market price, exchange availability,
software release or security incident is asserted.

## 8. PUBLICATION STATUS

PREPARED — NOT VERIFIED ON GITHUB

Edition date: 2026-12-19
Editorial number: NUMBER PENDING
Expected next number: 163

Canonical publication directory:

davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights
branch: main

David may assign number 163 after confirming
editorial continuity.

No publication commit permalink was obtained.

No repository changes, strategy implementation,
backtests, trades, wallet access, API-key access
or governance changes were performed.

CLOUD FIRST.
SECURITY FIRST.
EVIDENCE BEFORE EXECUTION.
SEE. VERIFY. BUILD.

Nekonecny Mir
