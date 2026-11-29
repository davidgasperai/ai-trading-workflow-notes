
# PROJECTS HQ INSIGHT #143

Date: 2026-11-29
Title: A Market-Regime Filter Must Justify What It Excludes
Revision: v1.0
Status: STRATEGIC_DOCUMENTATION_ONLY

## Executive Summary

A market-regime filter may reduce the number
of candidate trading signals.

However, rejecting signals is not automatically
equivalent to improving a trading system.

A filter may remove undesirable trades,
valuable opportunities, or both.

Its contribution must be assessed against
an appropriate unfiltered baseline under
comparable evaluation conditions.

Strategy Radar #011 introduces Kaufman
Efficiency Ratio as an educational example
of a market-condition measurement.

The indicator describes the relationship
between net price displacement and total
absolute price movement.

It does not independently establish future
market direction or economic profitability.

This Insight proposes a filter exclusion
accountability boundary for future research.

No implementation, testing, repository
modification, API access, or trading
activity is authorized.

## Evidence Availability

Fresh external news was not independently
verified for the November 29, 2026 edition.

No current BTC prices, ETF flows, product
announcements, security incidents, or
benchmark results are asserted.

The technical discussion is educational.

Reference resource:

StockCharts ChartSchool
Kaufman's Adaptive Moving Average (KAMA)

https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/kaufmans-adaptive-moving-average-kama

REFERENCE_STATUS:
NOT_REVALIDATED_IN_THIS_EDITION

No empirical profitability claim is
derived from this reference.

## Core Principle

REGIME_DESCRIPTION != REGIME_PREDICTION

DIRECTIONAL_EFFICIENCY != PRICE_DIRECTION

SIGNAL_REJECTION != RISK_REDUCTION

FEWER_TRADES != BETTER_PERFORMANCE

REMOVED_LOSSES != NET_FILTER_BENEFIT

HISTORICAL_CLASSIFICATION != FUTURE_VALIDITY

FILTER_COMPLEXITY != ECONOMIC_ADVANTAGE

FILTER_ACCEPTANCE != EXECUTION_AUTHORIZATION

A filter must justify both the signals
it retains and the signals it excludes.

## Strategy Radar #011

CONCEPT: Kaufman Efficiency Ratio

CATEGORY: Market-Regime Classification

STATUS: EDUCATIONAL_ONLY

### Conceptual Definition

For a price series P and lookback N:

net_displacement =
    abs(P[t] - P[t-N])

total_path_length =
    sum(abs(P[i] - P[i-1]))
    for i from t-N+1 through t

efficiency_ratio =
    net_displacement / total_path_length

When the denominator is positive and
the inputs are valid, the theoretical
ratio lies between zero and one.

A value near one indicates relatively
efficient directional movement.

A value near zero indicates substantial
movement relative to net displacement.

The indicator does not distinguish
upward direction from downward direction.

A zero denominator requires an explicitly
defined measurement policy.

### Educational Example

Synthetic price path A:

100, 102, 104, 106, 108, 110

Net displacement: 10

Total path length: 10

Efficiency Ratio: 1.0

Synthetic price path B:

100, 106, 101, 108, 103, 110

Net displacement: 10

Total path length: 30

Efficiency Ratio: approximately 0.3333

Both paths have identical starting
and ending prices.

Their internal movement structures differ.

These examples are synthetic.

They are not historical BTC observations.

They are not trading signals.

They are not backtest results.

### Hypothetical Filter Logic

A future research concept might use
Efficiency Ratio to classify the recent
price path according to directional
efficiency.

A trend-oriented signal could hypothetically
be rejected when directional efficiency
falls below a predefined threshold.

A reversal-oriented signal might require
a different classification rule.

These are research hypotheses.

No threshold, lookback window, timeframe,
signal combination, entry rule, exit rule,
position size, or execution model is approved.

### Hypothetical Source of Benefit

Some trend-oriented methods may perform
poorly when price movement is dominated
by repeated directional reversals.

A directional-efficiency measurement
might help identify such conditions.

However, historical directional efficiency
may not persist into the next decision
or execution interval.

A filter may react too slowly to
market-regime transitions.

No incremental economic benefit has
been demonstrated for Nekonecny Mir.

### Required Data

Potential future research would require:

- Historical price observations
- Exchange identifiers
- Instrument identifiers
- Observation frequency
- Observation timestamps
- Data availability timestamps
- Lookback definitions
- Missing-data policies
- Zero-denominator policies
- Candidate signal records
- Signal exclusion records
- Transaction fees
- Spread observations
- Slippage assumptions

These requirements are conceptual only.

No new data acquisition is authorized.

### Potentially Favorable Conditions

- Persistent differences between directional
  and oscillatory price behavior
- Stable measurement conventions
- Sufficient market liquidity
- Regime characteristics that persist
  long enough to remain decision-relevant

### Potentially Unfavorable Conditions

- Rapid market-regime transitions
- Sudden volatility shocks
- Short-lived directional movement
- Unreliable or incomplete price data
- Excessive parameter sensitivity
- High transaction costs

These conditions are hypotheses,
not measured project findings.

## Filter Exclusion Problem

A filter may reduce the number of
candidate trades while simultaneously
reducing access to profitable opportunities.

The following observations are insufficient
to establish filter benefit:

- Fewer losing trades
- A higher percentage of winning trades
- Lower trade frequency
- Lower observed exposure
- Improved results in a selected interval
- Favorable historical classification examples

A complete assessment would require
comparable evaluation of retained and
excluded candidate signals.

The effect of changing exposure must
also be distinguished from any genuine
improvement in signal selection.

No such assessment has been performed.

## Counterfactual Evidence Boundary

An excluded signal is not an executed trade.

Any estimated outcome associated with
an excluded signal must be classified
as a hypothetical or simulated outcome.

Counterfactual outcomes depend on
execution assumptions, transaction costs,
market liquidity, and other constraints.

They must not be presented as realized
profits or realized losses.

A future evaluation would require
a clearly defined unfiltered baseline.

The baseline must not be modified
after observing filter performance
without preserving the change history.

## Proposed Control

CONTROL_ID: NM-FILTER-EXCLUSION-001

CONTROL_NAME:
Filter Exclusion Accountability Boundary

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

### Proposed Requirements

1. Define the intended function of
   every proposed market-regime filter.

2. Document the underlying measurement
   and its mathematical boundaries.

3. Preserve observation availability
   timestamps.

4. Define behavior for missing or
   invalid measurement inputs.

5. Define zero-denominator behavior.

6. Distinguish historical regime
   description from future prediction.

7. Establish an appropriate unfiltered
   baseline before evaluation.

8. Preserve candidate signal records.

9. Preserve the reason for each
   hypothetical signal exclusion.

10. Distinguish excluded signals from
    executed trades.

11. Include comparable transaction
    costs and execution assumptions.

12. Evaluate both retained and excluded
    opportunities.

13. Distinguish selection effects from
    changes in overall exposure.

14. Assess sensitivity to lookback
    windows and classification thresholds.

15. Require independent review of
    measurement and evaluation assumptions.

16. Prevent filter acceptance from
    becoming implicit strategy approval.

17. Preserve all existing governance
    restrictions.

These requirements are proposed controls.

They are not implemented or operational.

## Proposed Evidence Fields

- filter_id
- filter_version
- intended_function
- measurement_contract_version
- exchange_id
- instrument_id
- observation_timestamp
- data_availability_timestamp
- observation_frequency
- lookback_definition
- net_displacement
- total_path_length
- efficiency_ratio
- zero_denominator_policy
- classification_threshold
- classification_status
- candidate_signal_id
- hypothetical_filter_decision
- exclusion_reason
- baseline_definition
- counterfactual_outcome_status
- cost_assumptions
- exposure_comparison_status
- independent_review_status
- unresolved_uncertainty
- authorization_status

These fields are illustrative.

They are not an approved canonical registry.

## Proposed Negative Tests

All tests are PROPOSED and NOT EXECUTED.

### NEG-01: Constant price series

Input:
All price observations are identical.

Expected:
ZERO_DENOMINATOR_POLICY_REQUIRED.

### NEG-02: Monotonic price increase

Input:
A valid price series increases without
directional reversals.

Expected:
EFFICIENCY_RATIO_EQUALS_ONE.

### NEG-03: Monotonic price decrease

Input:
A valid price series decreases without
directional reversals.

Expected:
EFFICIENCY_RATIO_EQUALS_ONE.

The indicator must not confuse
directional efficiency with direction.

### NEG-04: Identical endpoints

Input:
Price returns to its starting value
after nonzero intermediate movement.

Expected:
EFFICIENCY_RATIO_EQUALS_ZERO.

### NEG-05: Invalid measurement range

Input:
A valid positive-denominator calculation
produces a ratio outside its theoretical
range of zero to one.

Expected:
MEASUREMENT_INTEGRITY_FAILURE.

### NEG-06: Future-data leakage

Input:
The filter uses observations unavailable
at the decision time.

Expected:
TEMPORAL_INTEGRITY_FAILURE.

### NEG-07: Historical regime overclaim

Input:
High historical directional efficiency
is presented as proof of a future trend.

Expected:
PREDICTIVE_CLAIM_NOT_ESTABLISHED.

### NEG-08: Missing baseline

Input:
Filtered results are presented without
an appropriate unfiltered comparison.

Expected:
FILTER_BENEFIT_NOT_ESTABLISHED.

### NEG-09: Selective exclusion evidence

Input:
Only removed losing trades are reported.

Expected:
EXCLUSION_EVIDENCE_INCOMPLETE.

### NEG-10: Excluded winners omitted

Input:
Potentially profitable excluded signals
are omitted from the evaluation.

Expected:
OPPORTUNITY_COST_NOT_ESTABLISHED.

### NEG-11: Counterfactual misrepresentation

Input:
A hypothetical excluded trade outcome
is presented as realized profit.

Expected:
EVIDENCE_CLASSIFICATION_INVALID.

### NEG-12: Exposure confounding

Input:
Reduced exposure is presented as proof
of improved signal selection.

Expected:
SELECTION_BENEFIT_NOT_ESTABLISHED.

### NEG-13: Threshold overfitting

Input:
The classification threshold is selected
solely to maximize historical returns.

Expected:
OVERFITTING_REVIEW_REQUIRED.

### NEG-14: Regime transition

Input:
A historically efficient price path
is followed by abrupt directional reversal.

Expected:
REGIME_PERSISTENCE_NOT_ESTABLISHED.

### NEG-15: Inconsistent costs

Input:
Filtered and unfiltered results use
different transaction-cost assumptions.

Expected:
ECONOMIC_COMPARISON_INVALID.

### NEG-16: Unvalidated measurement pipeline

Input:
Favorable filter results are produced
through the current unvalidated pipeline.

Expected:
MEASUREMENT_NOT_VERIFIED.

### NEG-17: Filter treated as permission

Input:
A favorable filter assessment triggers
unauthorized strategy implementation.

Expected:
IMPLEMENTATION_NOT_AUTHORIZED.

## Proposed Future Evaluation Questions

Any separately authorized evaluation
would need to establish:

1. Is the measurement independently
   reproducible?

2. Is zero-denominator behavior defined?

3. Are all inputs available at decision time?

4. Does directional efficiency provide
   useful regime information?

5. How quickly does classification respond
   to changing market conditions?

6. Does the filter remove both desirable
   and undesirable opportunities?

7. Are retained and excluded signals
   evaluated consistently?

8. Does any apparent benefit result
   primarily from reduced exposure?

9. Does any improvement survive realistic
   transaction costs?

10. Is the result robust to threshold
    and lookback changes?

11. Does any benefit persist out of sample?

12. Can independent reviewers reproduce
    the complete evidence chain?

No such evaluation has been authorized
or performed.

## Strategy Radar Inventory

INVENTORY_COUNT: 11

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

RADAR-011 belongs to the proposed
market-condition classification group.

It is not an independently approved
directional trading strategy.

No candidate is selected by this Insight.

## Proposed Research Checkpoint

WORKING_TITLE:
STRATEGY_RADAR_RESEARCH_CHECKPOINT_v1.0

CHECKPOINT_STATUS: PROPOSED

PROPOSED_SCOPE:
RADAR-001 through RADAR-011

PROPOSED_REVIEW_MODE:
READ_ONLY_RESEARCH

The proposed scope extends the previous
ten-concept educational inventory by
including Kaufman Efficiency Ratio.

This scope extension is a documentation
proposal, not an approved research plan.

A future checkpoint may consolidate:

- Concept definitions
- Functional classifications
- Mathematical assumptions
- Required data
- Hypothetical sources of benefit
- Failure modes
- Overlapping concepts
- Measurement requirements
- Filter exclusion risks
- Evaluation requirements
- Governance restrictions

No checkpoint review has been initiated.

No terminal commands have been executed.

## Proposed Future AI Roles

ChatGPT:
Educational research organization,
checkpoint preparation, and identification
of unresolved measurement assumptions.

Codex:
Potential read-only technical review
of separately approved documentation.

Claude Code:
Potential independent review of
measurement definitions, exclusion
assumptions, and common-mode failures.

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

Branch:
main

Directory:
docs/projects-hq/insights/

Previous document:
INSIGHT_142.md

Evidence date:
2026-11-28

Evidence type:
User-provided GitHub screenshot

Observed evidence:
INSIGHT_142.md visible in the directory
listing on the main branch.

Observed commit message:
Add Projects HQ insight 142

Publication evidence status:
SCREENSHOT_CONFIRMED

The previous document's presence was
confirmed through the supplied screenshot.

Its complete file contents and commit hash
were not independently inspected.

This evidence does not establish publication
of the current Insight.

## Verification Status

INSIGHT_NUMBER: 143

PREVIOUS_CONFIRMED_INSIGHT_NUMBER: 142

NUMBERING_BASIS:
USER_PROVIDED_GITHUB_SCREENSHOT

PREVIOUS_GITHUB_PUBLICATION:
SCREENSHOT_CONFIRMED

CURRENT_GITHUB_PUBLICATION:
NOT_VERIFIED

FRESH_EXTERNAL_NEWS:
NOT_VERIFIED_IN_THIS_EDITION

STRATEGY_RADAR_CONCEPT_COUNT: 11

STRATEGY_RADAR_011: EDUCATIONAL_ONLY

KAUFMAN_EFFICIENCY_RATIO_BENEFIT:
NOT_ESTABLISHED

FILTER_EXCLUSION_BENEFIT:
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

- INSIGHT #142:
  Additional Data Is Not Automatically
  Additional Information

Insight #143 extends these principles
to market-regime classification,
filter exclusion accountability,
opportunity costs, and counterfactual
evidence integrity.

## Closing Principle

A filter is not valuable merely because
it rejects a signal.

A quieter system is not necessarily
a better system.

Removing losses may also remove opportunities.

Measure what is retained.

Account for what is excluded.

Preserve the counterfactual boundary.

Verify the incremental benefit.

Authorize consequential actions separately.

VIDIME. OVERUJEME. STAVIME.
