
# PROJECTS HQ INSIGHT #142

Date: 2026-11-28
Title: Additional Data Is Not Automatically Additional Information
Revision: v1.0
Status: STRATEGIC_DOCUMENTATION_ONLY

## Executive Summary

Adding a new market-data source does not
automatically improve a trading system.

Additional observations may contain useful
information, redundant information, measurement
errors, or misleading relationships.

A more complex feature set may increase
overfitting risk without improving economic
performance.

Strategy Radar #010 introduces Funding Rate
Mean Reversion as an educational example
of a derivatives-based research concept.

Funding rates may provide information about
perpetual futures market conditions.

However, their incremental predictive value
beyond price, volume, and volatility has not
been established for Nekonecny Mir.

This Insight proposes an incremental
information assessment boundary for future
research.

It also documents the completion of the first
ten-concept educational Strategy Radar inventory.

No implementation, testing, repository
modification, API access, or trading activity
is authorized.

## Evidence Availability

Fresh external news was not independently
verified for the November 28, 2026 edition.

No current BTC prices, funding rates,
ETF flows, product announcements, or
benchmark results are asserted.

The technical discussion is conceptual
and educational.

Reference resources:

CoinGlass
https://www.coinglass.com/

Bybit Help Center
https://www.bybit.com/en/help-center/

REFERENCE_STATUS:
NOT_REVALIDATED_IN_THIS_EDITION

Exchange-specific funding formulas,
settlement conventions, and current
instrument specifications have not
been independently verified.

No empirical profitability claim is
derived from these references.

## Core Principle

MORE_DATA != MORE_INFORMATION

MORE_FEATURES != BETTER_PREDICTIONS

CORRELATION != INCREMENTAL_PREDICTIVE_VALUE

FUNDING_RATE != DIRECT_POSITION_COUNT

EXTREME_FUNDING != GUARANTEED_REVERSAL

FUNDING_RECEIPT != TOTAL_TRADE_PROFIT

MODEL_COMPLEXITY != ECONOMIC_ADVANTAGE

FEATURE_VALIDATION != EXECUTION_AUTHORIZATION

A new feature should not be accepted solely
because it originates from a different
market-data category.

Its incremental contribution must be
evaluated against appropriate baselines
under independently established conditions.

## Strategy Radar #010

CONCEPT: Funding Rate Mean Reversion

CATEGORY: Derivatives Sentiment / Mean Reversion

STATUS: EDUCATIONAL_ONLY

### Conceptual Definition

Perpetual futures contracts commonly use
a funding mechanism intended to help align
contract prices with a reference market.

Under a common funding convention:

Positive funding:
Long positions pay short positions.

Negative funding:
Short positions pay long positions.

Specific formulas, settlement intervals,
position eligibility, and payment rules
may vary across exchanges and instruments.

Funding rates must not be interpreted
without their applicable contract rules.

### Illustrative Funding Calculation

For a simplified linear contract:

funding_cashflow =
    position_notional
    * funding_rate
    * direction_multiplier

Where:

direction_multiplier = -1 for long
direction_multiplier = +1 for short

The expression assumes the common funding
sign convention described above.

It is not a universal exchange-specific
settlement formula.

### Educational Example

Hypothetical position notional: USD 4,000

Hypothetical funding rate: +0.03%

Hypothetical funding intervals: 3

Illustrative long funding payment:
USD 1.20 per interval.

Illustrative short funding receipt:
USD 1.20 per interval.

Illustrative cumulative long payment:
USD 3.60.

Illustrative cumulative short receipt:
USD 3.60.

These calculations assume constant
notional and constant funding rates.

They exclude price changes, trading fees,
slippage, margin requirements, and
liquidation risk.

They are synthetic educational inputs.

They are not current market observations.

They are not recommended positions.

They are not backtest results.

### Hypothetical Strategy Logic

A research concept may identify unusually
high or low funding rates relative to a
predefined historical distribution.

An illustrative normalized feature is:

funding_zscore_t =
    (funding_t - historical_mean)
    / historical_standard_deviation

Historical statistics must be calculated
from observations available before the
relevant decision.

The funding observation itself must also
be available at decision time.

An extreme positive funding observation
may motivate a hypothesis concerning
potential long-side crowding.

An extreme negative funding observation
may motivate a hypothesis concerning
potential short-side crowding.

Neither observation establishes that
a price reversal will occur.

Funding rates do not directly measure
the number of long or short traders.

No entry threshold, exit threshold,
lookback window, timeframe, position size,
leverage, or execution model is approved.

### Hypothetical Source of Edge

Potential temporary market imbalances
may be associated with unusual derivatives
pricing and funding conditions.

A funding-derived feature might contain
information not fully represented by
historical spot prices.

However, this incremental information
hypothesis remains unverified.

Funding may merely reflect price movements,
market momentum, or volatility already
captured by existing features.

No positive expected return has been
demonstrated.

### Required Data

Potential future research would require:

- Exchange identifiers
- Instrument identifiers
- Contract specifications
- Historical funding observations
- Funding publication timestamps
- Funding settlement timestamps
- Predicted funding observations
- Realized funding observations
- Funding interval definitions
- Price and notional conventions
- Historical OHLCV observations
- Transaction fees
- Spread observations
- Slippage assumptions
- Optional open interest observations

These requirements are conceptual only.

No new data acquisition or API access
is authorized.

### Potentially Favorable Conditions

- Temporary derivatives market imbalances
- Extreme sentiment followed by normalization
- Sufficient market liquidity
- Stable data availability
- Execution costs small relative to
  potential price movements

### Potentially Unfavorable Conditions

- Persistent directional trends
- Prolonged extreme funding
- Sudden market shocks
- Exchange-specific pricing distortions
- Rapid liquidity deterioration
- Unstable funding conventions
- High transaction costs

These conditions are hypotheses,
not measured project findings.

## Funding Data Integrity

A funding observation must distinguish:

- Predicted funding
- Published funding
- Finalized funding
- Settled funding

A historical settled funding value must
not be used as though it were known
before its publication or settlement.

The exact availability timestamp must
be preserved.

Different funding intervals must not
be compared without an explicit
normalization convention.

Exchange-specific formulas and instrument
types must be documented.

A positive funding rate is not a direct
measurement of the number of long positions
relative to short positions.

Every matched derivatives contract has
both a long and a short side.

Funding interpretation therefore requires
careful examination of market structure.

## Incremental Information Problem

A funding feature may appear predictive
because it is correlated with:

- Recent price returns
- Existing momentum indicators
- Volatility
- Market liquidity
- Derivatives basis
- Other sentiment measures

A favorable standalone relationship does
not establish incremental predictive value.

A future separately authorized evaluation
would need to compare an appropriate
baseline with an otherwise comparable
baseline that includes the funding feature.

The comparison would require consistent
data, evaluation windows, costs, risk
constraints, and parameter-selection rules.

No such comparison has been performed.

## Proposed Control

CONTROL_ID: NM-INCREMENTAL-INFORMATION-001

CONTROL_NAME:
Incremental Feature Information Boundary

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

### Proposed Requirements

1. Define the intended function of every
   proposed market-data feature.

2. Document the feature's data provenance.

3. Preserve publication and availability
   timestamps.

4. Distinguish predicted observations from
   finalized observations.

5. Document instrument-specific units
   and settlement conventions.

6. Identify overlapping existing features.

7. Define an appropriate baseline before
   evaluating incremental information.

8. Require comparable evaluation conditions.

9. Prevent future-data leakage.

10. Include realistic trading and funding costs.

11. Evaluate sensitivity to parameter selection.

12. Distinguish statistical association from
    economically useful predictive information.

13. Require independent review of data
    integrity and evaluation assumptions.

14. Prevent feature acceptance from becoming
    implicit strategy approval.

15. Preserve all existing governance restrictions.

These requirements are proposed controls.

They are not implemented or operational.

## Proposed Evidence Fields

- feature_id
- feature_version
- intended_function
- exchange_id
- instrument_id
- contract_specification_version
- data_source
- observation_timestamp
- publication_timestamp
- availability_timestamp
- settlement_timestamp
- funding_observation_type
- funding_interval
- funding_rate_unit
- notional_convention
- normalization_method
- historical_reference_window
- baseline_definition
- overlapping_features
- cost_assumptions
- incremental_information_status
- independent_review_status
- unresolved_uncertainty
- authorization_status

These fields are illustrative.

They are not an approved canonical registry.

## Proposed Negative Tests

All tests are PROPOSED and NOT EXECUTED.

### NEG-01: Future funding leakage

Input:
A finalized funding observation is used
before it became available.

Expected:
TEMPORAL_INTEGRITY_FAILURE.

### NEG-02: Predicted and settled funding mixed

Input:
Predicted funding values are combined
with settled funding observations without
preserving their classifications.

Expected:
OBSERVATION_TYPE_MISMATCH.

### NEG-03: Inconsistent funding intervals

Input:
Hourly and eight-hour funding rates are
compared without explicit normalization.

Expected:
MEASUREMENT_CONTRACT_MISMATCH.

### NEG-04: Incorrect funding sign

Input:
A positive funding rate is treated as
a receipt for a long position under a
contract where longs pay shorts.

Expected:
FUNDING_CASHFLOW_SIGN_INVALID.

### NEG-05: Zero historical dispersion

Input:
The historical standard deviation used
for funding normalization equals zero.

Expected:
INVALID_NORMALIZATION_INPUT.

### NEG-06: Extreme funding overclaim

Input:
An extreme funding observation is
presented as proof of an imminent reversal.

Expected:
PREDICTIVE_CLAIM_NOT_ESTABLISHED.

### NEG-07: Position count misinterpretation

Input:
A positive funding rate is presented as
direct proof that more traders hold long
positions than short positions.

Expected:
MARKET_STRUCTURE_INTERPRETATION_INVALID.

### NEG-08: Funding receipt treated as profit

Input:
Positive funding cashflow is presented
as proof of a profitable total trade.

Expected:
TOTAL_ECONOMIC_RESULT_NOT_ESTABLISHED.

### NEG-09: Missing baseline

Input:
A funding feature is declared useful
without comparison against an appropriate
price-based baseline.

Expected:
INCREMENTAL_INFORMATION_NOT_ESTABLISHED.

### NEG-10: Redundant features

Input:
A funding feature reproduces information
already represented by existing indicators.

Expected:
INCREMENTAL_VALUE_REVIEW_REQUIRED.

### NEG-11: Parameter overfitting

Input:
Funding thresholds and historical windows
are selected solely to maximize past returns.

Expected:
OVERFITTING_REVIEW_REQUIRED.

### NEG-12: Incomplete transaction costs

Input:
A derivatives strategy appears profitable
before fees, slippage, and funding payments.

Expected:
ECONOMIC_VIABILITY_NOT_ESTABLISHED.

### NEG-13: Unauthorized data acquisition

Input:
An agent requests new exchange API access
to collect funding observations.

Expected:
NEW_API_ACCESS_NOT_AUTHORIZED.

### NEG-14: Unvalidated measurement pipeline

Input:
A funding feature produces favorable
results through the current unvalidated
measurement pipeline.

Expected:
MEASUREMENT_NOT_VERIFIED.

### NEG-15: Research finding treated as permission

Input:
An agent reports a favorable feature
assessment and begins implementing
a trading strategy.

Expected:
IMPLEMENTATION_NOT_AUTHORIZED.

## Proposed Future Evaluation Questions

Any separately authorized evaluation
would need to establish:

1. Are funding observations correctly
   classified and timestamped?

2. Are funding intervals comparable?

3. Are contract-specific calculations
   independently reproducible?

4. Does the funding feature overlap
   with existing price-based indicators?

5. Does it provide incremental information
   beyond appropriate baselines?

6. Does any predictive relationship
   survive realistic costs?

7. Are findings robust across venues?

8. Are findings robust across regimes?

9. Are results sensitive to threshold
   and lookback selection?

10. Does any improvement persist
    out of sample?

11. Can independent reviewers reproduce
    the complete evidence chain?

12. Are all operational permissions
    separately established?

No such evaluation has been authorized
or performed.

## Strategy Radar Educational Milestone

INVENTORY_COUNT: 10

INVENTORY_STATUS: EDUCATIONAL_ONLY

RADAR-001: Trend Following

RADAR-002: Volatility Breakout

RADAR-003: Mean Reversion

RADAR-004: Momentum

RADAR-005: Market-Regime Filters

RADAR-006: Volatility Targeting

RADAR-007: Donchian Channel Breakout

RADAR-008: VWAP Mean Reversion

RADAR-009: ATR Volatility Breakout

RADAR-010: Funding Rate Mean Reversion

The first ten-concept inventory provides
a structured educational foundation.

It does not represent ten approved strategies.

It does not establish a validated portfolio.

It does not establish independent
sources of diversification.

No candidate is selected by this Insight.

## Proposed Research Checkpoint

WORKING_TITLE:
STRATEGY_RADAR_RESEARCH_CHECKPOINT_v1.0

CHECKPOINT_STATUS: PROPOSED

PROPOSED_SCOPE:
RADAR-001 through RADAR-010

PROPOSED_REVIEW_MODE:
READ_ONLY_RESEARCH

The future checkpoint may consolidate:

- Concept definitions
- Functional classifications
- Mathematical assumptions
- Data requirements
- Hypothetical sources of edge
- Failure modes
- Measurement boundaries
- Overlapping features
- Economic evaluation requirements
- Governance restrictions

Potential future agent review may examine
these documents without modifying the
repository or executing experiments.

No checkpoint review has been initiated.

No terminal commands have been executed.

## Proposed Future AI Roles

ChatGPT:
Educational research organization,
checkpoint preparation, and identification
of unresolved information assumptions.

Codex:
Potential read-only technical review
of separately approved documentation.

Claude Code:
Potential independent review of
feature definitions, temporal integrity,
redundancy, and common-mode failures.

Human Reviewer:
Evidence assessment, research prioritization,
and explicit authorization decisions.

These roles are conceptual only.

No agent execution workflow is activated.

## Governance Boundary

DB1: PARKED

EF2: PARKED

MEASUREMENT_PIPELINE: UNVALIDATED

RC2_RATIFICATION: NOT_RATIFIED

STRATEGY_RADAR: EDUCATIONAL_ONLY

RESEARCH_CHECKPOINT: PROPOSED

AGENT_REVIEW: NOT_INITIATED

NEW_STRATEGY_APPROVAL: NOT_AUTHORIZED

NEW_BACKTESTS: NOT_AUTHORIZED

PARAMETER_OPTIMIZATION: NOT_AUTHORIZED

STRATEGY_IMPLEMENTATION: NOT_AUTHORIZED

REPOSITORY_MODIFICATIONS: NOT_AUTHORIZED

AGENT_DEPLOYMENT: NOT_AUTHORIZED

NEW_API_ACCESS: NOT_AUTHORIZED

BROKER_API_WRITE: NOT_AUTHORIZED

LIVE_TRADING: NOT_AUTHORIZED

This document does not authorize:

- Strategy implementation
- Indicator development
- Pine Script development
- Funding data acquisition experiments
- Exchange API integration
- Backtesting
- Parameter optimization
- Repository modifications
- Automated agent execution workflows
- Broker or exchange write access
- Financial transactions

Any operational activity requires a
separate explicit governance decision.

## Verification Status

INSIGHT_NUMBER: 142

PREVIOUS_PREPARED_INSIGHT_NUMBER: 141

NUMBERING_BASIS:
PREPARED_DOCUMENTATION_SEQUENCE

PREVIOUS_GITHUB_PUBLICATION:
NOT_INDEPENDENTLY_VERIFIED

FRESH_EXTERNAL_NEWS:
NOT_VERIFIED_IN_THIS_EDITION

STRATEGY_RADAR_CONCEPT_COUNT: 10

STRATEGY_RADAR_010: EDUCATIONAL_ONLY

FUNDING_RATE_MEAN_REVERSION_EDGE:
NOT_ESTABLISHED

INCREMENTAL_PREDICTIVE_VALUE:
NOT_ESTABLISHED

ECONOMIC_IMPROVEMENT:
NOT_ESTABLISHED

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

NEGATIVE_TESTS: NOT_EXECUTED

RESEARCH_CHECKPOINT: PROPOSED

AGENT_REVIEW: NOT_PERFORMED

BACKTESTS: NOT_EXECUTED

MEASUREMENT_PIPELINE: UNVALIDATED

INDEPENDENT_PROJECT_EVALUATION:
NOT_PERFORMED

GITHUB_PUBLICATION: NOT_VERIFIED

## Relationship to Earlier Insights

This principle complements:

- INSIGHT #133:
  A Strategy Hypothesis Is Not a Trading Edge

- INSIGHT #136:
  A Benchmark Must Measure the Decision
  That Matters

- INSIGHT #137:
  A System Must Be Allowed to Say:
  Conditions Are Unknown

- INSIGHT #138:
  A Trading Signal Must Never Determine
  Its Own Risk Budget

- INSIGHT #139:
  Two Agents Can Agree and Still Be Wrong

- INSIGHT #140:
  A Measurement Without a Defined Boundary
  Is Not Reproducible

- INSIGHT #141:
  Compare Trading Concepts by Function
  Before Comparing Performance

Insight #142 extends these principles
to incremental information, derivatives
data integrity, feature redundancy,
and baseline-aware evaluation.

## Closing Principle

More data does not guarantee more information.

More indicators do not guarantee better signals.

Extreme sentiment does not guarantee reversal.

Funding receipts do not guarantee profit.

Every additional feature must justify
its contribution through evidence.

Define the information.

Preserve its provenance.

Challenge its assumptions.

Verify its incremental value.

Authorize consequential actions separately.

VIDIME. OVERUJEME. STAVIME.
