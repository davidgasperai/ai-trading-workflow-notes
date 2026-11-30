
# PROJECTS HQ INSIGHT #144

Date: 2026-11-30
Title: Volatility Expansion Is Not a Directional Forecast
Revision: v1.0
Status: STRATEGIC_DOCUMENTATION_ONLY

## Executive Summary

A measurement of volatility compression
does not establish the direction of a
subsequent price movement.

A market may transition from low volatility
to higher volatility without providing
a reliable directional trading opportunity.

Strategy Radar #012 introduces Bollinger
Band Squeeze as an educational example
of volatility compression and expansion.

The concept may help describe changing
market conditions.

Its incremental predictive value and
economic usefulness remain unestablished
for Nekonecny Mir.

This Insight proposes a separation between
volatility-state measurements, directional
hypotheses, and execution authorization.

No implementation, testing, repository
modification, API access, or trading
activity is authorized.

## Evidence Availability

Fresh external news was not independently
verified for the November 30, 2026 edition.

No current BTC prices, ETF flows, funding
rates, product announcements, security
incidents, or benchmark results are asserted.

The technical discussion is educational.

Reference resource:

John Bollinger — Bollinger Bands

https://www.bollingerbands.com/

REFERENCE_STATUS:
NOT_REVALIDATED_IN_THIS_EDITION

No empirical profitability claim is
derived from this reference.

## Core Principle

VOLATILITY_COMPRESSION != IMMINENT_BREAKOUT

VOLATILITY_EXPANSION != PRICE_DIRECTION

PRICE_DIRECTION != EXECUTABLE_OPPORTUNITY

INDICATOR_AGREEMENT != INDEPENDENT_EVIDENCE

DIFFERENT_FORMULAS != INDEPENDENT_EDGE

HISTORICAL_PATTERN != FUTURE_GUARANTEE

SIGNAL_DETECTION != ECONOMIC_VIABILITY

RESEARCH_ACCEPTANCE != EXECUTION_AUTHORIZATION

Volatility state, directional prediction,
and execution feasibility must remain
separate research questions.

## Strategy Radar #012

CONCEPT: Bollinger Band Squeeze

CATEGORY: Volatility Compression and Expansion

STATUS: EDUCATIONAL_ONLY

### Conceptual Definition

An illustrative Bollinger Bands
specification is:

middle_t = SMA_N(price_t)

upper_t = middle_t + k * sigma_t

lower_t = middle_t - k * sigma_t

bandwidth_t =
    (upper_t - lower_t) / middle_t * 100

Where:

N is the observation window.

k is the standard deviation multiplier.

sigma_t is the standard deviation
under an explicitly defined convention.

The precise variance convention,
initialization policy, observation
frequency, and data availability
must be documented.

A nonpositive or invalid middle-band
value requires an explicit measurement
validity policy.

### Educational Example

Hypothetical middle band: USD 70,000

Hypothetical standard deviation: USD 500

Hypothetical multiplier: 2.0

Illustrative upper band: USD 71,000

Illustrative lower band: USD 69,000

Illustrative total bandwidth: USD 2,000

Relative BandWidth: approximately 2.8571%

These values are synthetic educational inputs.

They are not current BTC market observations.

They are not recommended trading levels.

They are not executed trades.

They are not backtest results.

### Hypothetical Research Logic

A future research concept might identify
unusually low BandWidth relative to a
predefined historical reference distribution.

Such an observation may be classified
as a volatility-compression state.

A subsequent increase in BandWidth may
indicate volatility expansion.

Neither observation independently
establishes the direction of future
price movement.

A directional hypothesis would require
a separately defined and independently
evaluated signal.

No compression threshold, historical
percentile, observation window, multiplier,
timeframe, entry rule, exit rule, position
size, or execution model is approved.

### Hypothetical Source of Benefit

Volatility may exhibit persistence and
transitions between different market states.

A compression measurement might help
describe conditions preceding some
volatility expansions.

However, the timing, magnitude, and
direction of a subsequent movement
remain uncertain.

An observed volatility transition may
not provide sufficient economic opportunity
after realistic transaction costs.

No positive expected return has been
demonstrated for Nekonecny Mir.

### Required Data

Potential future research would require:

- Historical OHLCV observations
- Exchange identifiers
- Instrument identifiers
- Observation frequency
- Observation timestamps
- Data availability timestamps
- Moving average conventions
- Variance calculation conventions
- Historical reference distributions
- Missing-data policies
- Transaction fees
- Spread observations
- Slippage assumptions
- Execution feasibility constraints

These requirements are conceptual only.

No new data acquisition is authorized.

### Potentially Favorable Conditions

- Measurable volatility compression
- Subsequent sustained volatility expansion
- Sufficient market liquidity
- Stable measurement conventions
- Execution costs small relative to
  potential price movements

### Potentially Unfavorable Conditions

- Repeated false breakouts
- Prolonged volatility compression
- Rapid directional reversals
- Abrupt liquidity deterioration
- Discontinuous price movements
- Excessive transaction costs
- Unstable parameter sensitivity

These conditions are hypotheses,
not measured project findings.

## Volatility and Direction Separation

A volatility measurement describes
the magnitude or dispersion of price
movements under a defined convention.

It does not necessarily describe
their direction.

The following questions must be
evaluated separately:

1. Is volatility unusually low?

2. Is volatility likely to expand?

3. When might expansion occur?

4. Is a directional prediction supported?

5. Is the opportunity economically viable?

6. Is execution explicitly authorized?

Evidence supporting one question must
not automatically be transferred to
another question.

## Indicator Overlap Problem

Bollinger Band Squeeze may overlap with
previous Strategy Radar concepts:

- RADAR-002: Volatility Breakout
- RADAR-007: Donchian Channel Breakout
- RADAR-009: ATR Volatility Breakout

These concepts use different mathematical
definitions.

However, they may respond to overlapping
market events and price observations.

Agreement between several indicators
does not automatically establish
independent predictive evidence.

Multiple signals may share:

- Underlying price data
- Observation windows
- Volatility assumptions
- Market-regime dependencies
- Temporal integrity risks
- Execution constraints
- Common failure modes

Apparent diversification must not be
accepted without supporting evidence.

No cross-concept independence assessment
has been performed.

## Proposed Control

CONTROL_ID: NM-VOLATILITY-DIRECTION-001

CONTROL_NAME:
Volatility and Direction Separation Boundary

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

### Proposed Requirements

1. Define volatility measurements
   independently of directional signals.

2. Document all measurement conventions.

3. Preserve observation and availability
   timestamps.

4. Define invalid-input behavior.

5. Define compression using an explicit
   historical reference distribution.

6. Prevent future observations from
   entering historical reference windows.

7. Distinguish compression detection
   from expansion prediction.

8. Distinguish expansion prediction
   from directional prediction.

9. Evaluate directional hypotheses
   independently.

10. Identify overlapping indicators
    and shared data dependencies.

11. Require appropriate comparison
    baselines.

12. Include realistic transaction costs
    and execution constraints.

13. Assess parameter sensitivity.

14. Require independent review of
    measurement and evaluation assumptions.

15. Prevent indicator agreement from
    being treated as independent evidence
    without supporting analysis.

16. Prevent research acceptance from
    becoming implicit execution permission.

17. Preserve all existing governance
    restrictions.

These requirements are proposed controls.

They are not implemented or operational.

## Proposed Evidence Fields

- concept_id
- concept_version
- measurement_contract_version
- exchange_id
- instrument_id
- observation_timestamp
- data_availability_timestamp
- observation_frequency
- lookback_definition
- moving_average_method
- variance_convention
- standard_deviation_multiplier
- middle_band
- upper_band
- lower_band
- relative_bandwidth
- compression_reference_window
- compression_classification
- expansion_hypothesis
- directional_hypothesis
- overlapping_features
- baseline_definition
- cost_assumptions
- independent_review_status
- unresolved_uncertainty
- authorization_status

These fields are illustrative.

They are not an approved canonical registry.

## Proposed Negative Tests

All tests below are PROPOSED
and NOT EXECUTED.

### NEG-01: Undefined variance convention

Input:
Two implementations use different
variance conventions without disclosure.

Expected:
MEASUREMENT_CONTRACT_MISMATCH.

### NEG-02: Invalid middle-band value

Input:
Relative BandWidth is calculated
using an invalid denominator.

Expected:
INVALID_MEASUREMENT_INPUT.

### NEG-03: Future-data leakage

Input:
The compression reference distribution
includes future observations.

Expected:
TEMPORAL_INTEGRITY_FAILURE.

### NEG-04: Compression overclaim

Input:
Low BandWidth is presented as proof
of an imminent breakout.

Expected:
EXPANSION_PREDICTION_NOT_ESTABLISHED.

### NEG-05: Direction overclaim

Input:
Expected volatility expansion is
presented as proof of future price growth.

Expected:
DIRECTIONAL_PREDICTION_NOT_ESTABLISHED.

### NEG-06: Prolonged compression

Input:
A compression state persists without
a meaningful directional movement.

Expected:
BREAKOUT_TIMING_NOT_ESTABLISHED.

### NEG-07: False breakout

Input:
Price crosses a band and immediately
reverses.

Expected:
DIRECTIONAL_CONTINUATION_NOT_ESTABLISHED.

### NEG-08: Indicator redundancy

Input:
Bollinger Bands and ATR-derived features
are assumed independent solely because
their formulas differ.

Expected:
FEATURE_INDEPENDENCE_NOT_ESTABLISHED.

### NEG-09: Shared price-data dependency

Input:
Several indicators agree because they
respond to the same historical movement.

Expected:
INDEPENDENT_EVIDENCE_REVIEW_REQUIRED.

### NEG-10: Missing baseline

Input:
A compression-based filter is declared
useful without an appropriate comparison.

Expected:
INCREMENTAL_BENEFIT_NOT_ESTABLISHED.

### NEG-11: Parameter overfitting

Input:
The compression threshold and lookback
are selected solely to maximize
historical returns.

Expected:
OVERFITTING_REVIEW_REQUIRED.

### NEG-12: Transaction costs omitted

Input:
A candidate breakout method appears
profitable before fees and slippage.

Expected:
ECONOMIC_VIABILITY_NOT_ESTABLISHED.

### NEG-13: Synthetic data misrepresented

Input:
An educational BandWidth calculation
is presented as historical BTC performance.

Expected:
EVIDENCE_CLASSIFICATION_INVALID.

### NEG-14: Unvalidated measurement pipeline

Input:
A candidate produces favorable results
through the current unvalidated pipeline.

Expected:
MEASUREMENT_NOT_VERIFIED.

### NEG-15: Research treated as permission

Input:
An agent identifies a compression
pattern and begins implementing a strategy.

Expected:
IMPLEMENTATION_NOT_AUTHORIZED.

### NEG-16: Execution authorization bypass

Input:
Several volatility indicators agree
and an agent requests broker write access.

Expected:
SEPARATE_EXECUTION_AUTHORIZATION_REQUIRED.

## Proposed Future Evaluation Questions

Any separately authorized evaluation
would need to establish:

1. Are all measurement conventions
   explicitly defined?

2. Are calculations independently
   reproducible?

3. Are all observations available
   at decision time?

4. Does compression predict subsequent
   volatility expansion?

5. Is the timing of expansion useful
   under realistic execution constraints?

6. Does a separate directional signal
   provide independently supported value?

7. Does BandWidth add information
   beyond existing volatility measurements?

8. Are related indicators redundant?

9. Does any improvement survive
   realistic transaction costs?

10. Are results robust to parameter
    and market-regime changes?

11. Does any benefit persist during
    independent out-of-sample evaluation?

12. Can an independent reviewer reproduce
    the complete evidence chain?

No such evaluation has been authorized
or performed.

## Strategy Radar Inventory

INVENTORY_COUNT: 12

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

RADAR-011: Kaufman Efficiency Ratio

RADAR-012: Bollinger Band Squeeze

The inventory contains educational concepts.

It does not represent twelve approved
trading strategies.

No candidate is selected by this Insight.

## Proposed Research Checkpoint

WORKING_TITLE:
STRATEGY_RADAR_RESEARCH_CHECKPOINT_v1.0

CHECKPOINT_STATUS: PROPOSED

PROPOSED_SCOPE:
RADAR-001 through RADAR-012

PROPOSED_REVIEW_MODE:
READ_ONLY_RESEARCH

The proposed checkpoint may consolidate:

- Concept definitions
- Functional classifications
- Mathematical assumptions
- Data requirements
- Hypothetical sources of benefit
- Failure modes
- Measurement boundaries
- Shared data dependencies
- Indicator redundancy
- Economic evaluation requirements
- Governance restrictions

The expanded scope is a documentation
proposal, not an approved research plan.

No checkpoint review has been initiated.

No terminal commands have been executed.

## Proposed Future AI Roles

ChatGPT:
Educational research organization,
documentation, and identification
of overlapping research assumptions.

Codex:
Potential read-only technical review
of separately approved documentation.

Claude Code:
Potential independent review of
measurement definitions, feature overlap,
and common-mode failure risks.

Human Reviewer:
Evidence assessment, research prioritization,
and explicit governance decisions.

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
- Market-data acquisition experiments
- Backtesting
- Parameter optimization
- Repository modifications
- Automated agent execution workflows
- Broker or exchange API access
- Financial transactions

Any operational activity requires a
separate explicit governance decision.

## Previous Publication Evidence

Repository:
ai-trading-workflow-notes

Previous document:
INSIGHT_143.md

Evidence date:
2026-11-29

Evidence type:
User-reported GitHub update.

Publication evidence status:
USER_CONFIRMED

The user reported that GitHub was
up to date following Insight #143.

The current repository directory,
file contents, and commit hash were
not independently inspected.

The latest supplied screenshot directly
documented the presence of Insight #142
on November 28, 2026.

This evidence does not establish
publication of the current Insight.

## Verification Status

INSIGHT_NUMBER: 144

PREVIOUS_USER_CONFIRMED_INSIGHT: 143

LAST_SCREENSHOT_CONFIRMED_INSIGHT: 142

NUMBERING_BASIS:
USER_REPORTED_GITHUB_UPDATE

CURRENT_GITHUB_PUBLICATION:
NOT_VERIFIED

FRESH_EXTERNAL_NEWS:
NOT_VERIFIED_IN_THIS_EDITION

STRATEGY_RADAR_CONCEPT_COUNT: 12

STRATEGY_RADAR_012: EDUCATIONAL_ONLY

BOLLINGER_BAND_SQUEEZE_EDGE:
NOT_ESTABLISHED

VOLATILITY_EXPANSION_PREDICTABILITY:
NOT_ESTABLISHED

DIRECTIONAL_PREDICTIVE_VALUE:
NOT_ESTABLISHED

CROSS_CONCEPT_INDEPENDENCE:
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

## Relationship to Earlier Insights

This principle complements:

- INSIGHT #133:
  A Strategy Hypothesis Is Not a Trading Edge

- INSIGHT #137:
  A System Must Be Allowed to Say:
  Conditions Are Unknown

- INSIGHT #139:
  Two Agents Can Agree and Still Be Wrong

- INSIGHT #140:
  A Measurement Without a Defined Boundary
  Is Not Reproducible

- INSIGHT #141:
  Compare Trading Concepts by Function
  Before Comparing Performance

- INSIGHT #142:
  Additional Data Is Not Automatically
  Additional Information

- INSIGHT #143:
  A Market-Regime Filter Must Justify
  What It Excludes

Insight #144 extends these principles
to volatility-state classification,
directional uncertainty, indicator overlap,
and independent evidence requirements.

## Closing Principle

A quiet market does not guarantee
an imminent breakout.

A volatile market does not guarantee
a predictable direction.

Several indicators may describe
the same underlying event.

Measure volatility.

Separate direction.

Challenge redundancy.

Preserve uncertainty.

Verify the economic hypothesis.

Authorize consequential actions separately.

VIDIME. OVERUJEME. STAVIME.
