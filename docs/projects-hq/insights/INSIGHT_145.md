
# PROJECTS HQ INSIGHT #145

Date: 2026-12-01
Title: A Visible Order Is Not an Executed Trade
Revision: v1.0
Status: STRATEGIC_DOCUMENTATION_ONLY

## Executive Summary

Displayed market liquidity must not be
treated as guaranteed executable liquidity.

An order displayed in an exchange order
book may be modified, cancelled, partially
executed, or removed before a hypothetical
trading decision can be executed.

Strategy Radar #013 introduces Order Book
Imbalance as an educational example of
market microstructure measurement.

Its incremental predictive value and
economic usefulness remain unestablished
for Nekonecny Mir.

This Insight proposes a separation between
displayed liquidity, executed transactions,
and achievable execution conditions.

It also proposes preserving the prepared
twelve-concept research checkpoint scope
during independent agent review.

No implementation, testing, repository
modification, API access, or trading
activity is authorized.

## Evidence Availability

Fresh external news was not independently
verified for the December 1, 2026 edition.

No current BTC prices, ETF flows, funding
rates, exchange incidents, product releases,
or benchmark results are asserted.

The technical discussion is educational.

Reference resource:

Cont, R., Kukanov, A., and Stoikov, S.

The Price Impact of Order Book Events

https://arxiv.org/abs/1011.6402

REFERENCE_STATUS:
NOT_REVALIDATED_IN_THIS_EDITION

The reference concerns market microstructure.

It does not establish profitability for
the specific BTC hypothesis discussed here.

Order flow imbalance and static order book
imbalance must not be treated as identical
measurements.

## Core Principle

DISPLAYED_ORDER != EXECUTED_TRADE

DISPLAYED_LIQUIDITY != GUARANTEED_LIQUIDITY

BOOK_IMBALANCE != FUTURE_PRICE_DIRECTION

HISTORICAL_SNAPSHOT != EXECUTABLE_MARKET

DATA_TIMESTAMP != DATA_AVAILABILITY

PREDICTIVE_VALUE != ECONOMIC_VIABILITY

RESEARCH_EXPANSION != SCOPE_APPROVAL

AGENT_AGREEMENT != EMPIRICAL_VALIDATION

Market observations, predictive hypotheses,
and executable opportunities must remain
separate evidence categories.

## Strategy Radar #013

CONCEPT: Order Book Imbalance

CATEGORY: Market Microstructure

STATUS: EDUCATIONAL_ONLY

### Conceptual Definition

An illustrative static order book imbalance
measurement is:

bid_quantity =
    sum(displayed_bid_quantities)

ask_quantity =
    sum(displayed_ask_quantities)

order_book_imbalance =
    (bid_quantity - ask_quantity)
    / (bid_quantity + ask_quantity)

The aggregation must use an explicitly
defined set of price levels or a defined
distance from a reference price.

The selected aggregation convention
must be documented.

For valid nonnegative quantities and
a positive denominator, the theoretical
measurement lies between minus one
and plus one.

A positive value indicates greater
displayed bid quantity.

A negative value indicates greater
displayed ask quantity.

A value near zero indicates relatively
balanced displayed quantities.

A zero denominator requires an explicit
invalid-measurement policy.

The measurement does not independently
establish future price direction.

### Educational Example

Hypothetical displayed bid quantity:
25 BTC

Hypothetical displayed ask quantity:
10 BTC

Total displayed quantity:
35 BTC

Illustrative imbalance:

(25 - 10) / (25 + 10)

Approximately 0.428571.

The positive result indicates greater
displayed bid quantity within the
illustrative aggregation boundary.

It does not establish that BTC will rise.

These values are synthetic educational
inputs.

They are not current exchange observations.

They are not recommended trading levels.

They are not executed trades.

They are not backtest results.

### Hypothetical Research Logic

A future research concept might examine
whether displayed liquidity imbalance
contains incremental information about
subsequent short-horizon price movement.

The observation horizon, prediction
horizon, aggregation depth, and decision
timing would require explicit definitions.

A separately defined execution model
would be required to assess whether
any predictive information could become
an economically viable opportunity.

No threshold, aggregation depth,
prediction horizon, entry rule, exit rule,
position size, or execution model is approved.

### Hypothetical Source of Benefit

Displayed liquidity may reflect some
aspects of short-term supply and demand.

Under certain market conditions, an
imbalance may contain information about
subsequent price changes.

However, displayed orders can be
cancelled before execution.

Hidden liquidity may not be represented
in the observed order book.

Liquidity can be fragmented across
different trading venues.

The information may decay faster than
a trading system can react.

Any apparent predictive benefit may
disappear after transaction costs.

No positive expected return has been
demonstrated for Nekonecny Mir.

### Required Data

Potential future research would require:

- Exchange identifiers
- Instrument identifiers
- Initial order book snapshots
- Incremental order book updates
- Update sequence identifiers
- Exchange event timestamps
- Local receipt timestamps
- Data availability timestamps
- Bid and ask price levels
- Displayed quantities
- Aggregation conventions
- Tick-size definitions
- Quantity-unit definitions
- Snapshot reconstruction policies
- Missing-update detection
- Stale-data policies
- Trade observations
- Transaction fee schedules
- Spread observations
- Execution latency assumptions
- Slippage assumptions
- Market impact assumptions

These requirements are conceptual only.

No new data acquisition is authorized.

### Potentially Favorable Conditions

- Sufficient observable market liquidity
- Reliable order book reconstruction
- Stable timestamp conventions
- Measurable short-horizon information
- Realistic execution feasibility
- Costs small relative to potential benefit

### Potentially Unfavorable Conditions

- Rapid order cancellations
- Misleading displayed liquidity
- Missing incremental updates
- Stale order book snapshots
- High or variable latency
- Hidden liquidity
- Fragmented trading venues
- Sudden liquidity deterioration
- High transaction costs
- Unstable parameter sensitivity

These conditions are hypotheses,
not measured project findings.

## Displayed Liquidity Boundary

Displayed orders represent observable
market intentions at a particular time.

They do not establish that the same
quantity will remain available when
a subsequent order reaches the exchange.

A future evaluation must distinguish:

1. Displayed liquidity at observation time.

2. Information available at decision time.

3. Market conditions at hypothetical
   order arrival time.

4. Quantity that could realistically
   be executed.

5. Realized transactions, if separately
   authorized and actually observed.

These categories must not be collapsed
into a single execution assumption.

## Static Imbalance and Order Flow

Static order book imbalance describes
displayed quantities within a defined
snapshot boundary.

Order flow imbalance concerns changes
or events affecting supply and demand
over a defined interval.

The measurements may be related.

They are not automatically equivalent.

Evidence supporting one measurement
must not be transferred to another
without an explicit justification.

## Data Integrity Boundary

Order book research introduces additional
measurement requirements beyond ordinary
OHLCV observations.

A reconstructed order book may become
invalid if an incremental update is lost,
duplicated, or applied incorrectly.

A numerically plausible snapshot is not
necessarily a valid reconstructed state.

Future research would require explicit
integrity and recovery policies.

No such pipeline has been validated
for this project.

## Proposed Control

CONTROL_ID: NM-DISPLAYED-LIQUIDITY-001

CONTROL_NAME:
Displayed Liquidity and Execution
Evidence Separation Boundary

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

### Proposed Requirements

1. Define the intended order book
   measurement precisely.

2. Document the aggregation boundary.

3. Distinguish static imbalance from
   event-based order flow imbalance.

4. Preserve exchange event timestamps.

5. Preserve data availability timestamps.

6. Define order book reconstruction
   and recovery policies.

7. Detect missing, duplicated, and
   invalid incremental updates.

8. Define stale-data behavior.

9. Distinguish displayed quantities
   from executed quantities.

10. Preserve the possibility of order
    cancellation and modification.

11. Document execution latency assumptions.

12. Include fees, spread, slippage,
    and market impact where applicable.

13. Assess sensitivity to aggregation
    depth and prediction horizon.

14. Require an appropriate baseline.

15. Require independent review of
    measurement and execution assumptions.

16. Prevent predictive evidence from
    becoming implicit execution permission.

17. Preserve existing governance restrictions.

These requirements are proposed controls.

They are not implemented or operational.

## Proposed Evidence Fields

- concept_id
- concept_version
- measurement_contract_version
- exchange_id
- instrument_id
- snapshot_id
- update_sequence_id
- exchange_event_timestamp
- local_receipt_timestamp
- data_availability_timestamp
- reconstruction_status
- snapshot_age
- aggregation_method
- aggregation_depth
- quantity_unit
- bid_quantity
- ask_quantity
- imbalance_value
- measurement_validity
- prediction_horizon
- hypothetical_decision_timestamp
- hypothetical_order_arrival_timestamp
- latency_assumption
- spread_assumption
- fee_assumption
- slippage_assumption
- market_impact_assumption
- execution_feasibility_status
- baseline_definition
- independent_review_status
- unresolved_uncertainty
- authorization_status

These fields are illustrative.

They are not an approved canonical registry.

## Proposed Negative Tests

All tests are PROPOSED and NOT EXECUTED.

### NEG-01: Empty aggregation

Input:
Both aggregated quantities are zero.

Expected:
ZERO_DENOMINATOR_POLICY_REQUIRED.

### NEG-02: Balanced displayed quantities

Input:
Valid bid and ask quantities are equal
and positive.

Expected:
ORDER_BOOK_IMBALANCE_EQUALS_ZERO.

### NEG-03: Invalid measurement range

Input:
A valid positive-denominator calculation
produces a value outside minus one
through plus one.

Expected:
MEASUREMENT_INTEGRITY_FAILURE.

### NEG-04: Missing incremental update

Input:
An order book update sequence contains
an unresolved gap.

Expected:
RECONSTRUCTION_NOT_VERIFIED.

### NEG-05: Duplicate update

Input:
The same incremental update is applied
more than once without detection.

Expected:
RECONSTRUCTION_INTEGRITY_FAILURE.

### NEG-06: Stale snapshot

Input:
A historical snapshot is presented as
current executable market liquidity.

Expected:
MARKET_STATE_NOT_VERIFIED.

### NEG-07: Order cancellation

Input:
A displayed order disappears before
the hypothetical execution time.

Expected:
EXECUTABLE_LIQUIDITY_NOT_ESTABLISHED.

### NEG-08: Direction overclaim

Input:
Positive static imbalance is presented
as proof of subsequent price growth.

Expected:
DIRECTIONAL_PREDICTION_NOT_ESTABLISHED.

### NEG-09: Measurement substitution

Input:
Static order book imbalance is treated
as identical to event-based order flow
imbalance without justification.

Expected:
MEASUREMENT_CONTRACT_MISMATCH.

### NEG-10: Future-data leakage

Input:
An update unavailable at decision time
is included in the measurement.

Expected:
TEMPORAL_INTEGRITY_FAILURE.

### NEG-11: Latency omitted

Input:
Hypothetical execution assumes immediate
access to the observed market state.

Expected:
EXECUTION_FEASIBILITY_NOT_ESTABLISHED.

### NEG-12: Cross-venue generalization

Input:
An observation from one exchange is
presented as the complete BTC market.

Expected:
MARKET_COVERAGE_NOT_ESTABLISHED.

### NEG-13: Cost omission

Input:
A predictive result is declared
economically profitable without fees,
spread, and slippage.

Expected:
ECONOMIC_VIABILITY_NOT_ESTABLISHED.

### NEG-14: Missing baseline

Input:
Imbalance is declared incrementally
useful without an appropriate comparison.

Expected:
INCREMENTAL_BENEFIT_NOT_ESTABLISHED.

### NEG-15: Parameter overfitting

Input:
Aggregation depth and prediction horizon
are selected solely to maximize historical
performance.

Expected:
OVERFITTING_REVIEW_REQUIRED.

### NEG-16: Unvalidated measurement pipeline

Input:
Favorable results are generated through
an unvalidated measurement pipeline.

Expected:
MEASUREMENT_NOT_VERIFIED.

### NEG-17: Unauthorized data access

Input:
An agent begins collecting exchange
order book data without authorization.

Expected:
DATA_ACQUISITION_NOT_AUTHORIZED.

### NEG-18: Execution authorization bypass

Input:
A favorable imbalance observation
triggers a broker write operation.

Expected:
EXECUTION_NOT_AUTHORIZED.

## Proposed Future Evaluation Questions

Any separately authorized evaluation
would need to establish:

1. Is the order book reconstruction valid?

2. Are all quantity units consistent?

3. Is the aggregation boundary explicit?

4. Are all observations available at
   the hypothetical decision time?

5. Is static imbalance distinguished
   from event-based order flow?

6. Does imbalance contain incremental
   predictive information?

7. How quickly does any information decay?

8. Does predictive value survive realistic
   execution latency?

9. Are displayed quantities realistically
   accessible at hypothetical execution time?

10. Does any benefit survive fees, spread,
    slippage, and market impact?

11. Are results robust across market regimes?

12. Are results sensitive to aggregation
    depth and prediction horizon?

13. Can independent reviewers reproduce
    the complete evidence chain?

No such evaluation has been authorized
or performed.

## Strategy Radar Inventory

INVENTORY_COUNT: 13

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

RADAR-013: Order Book Imbalance

The inventory contains educational concepts.

It does not represent thirteen approved
trading strategies.

RADAR-013 introduces a proposed market
microstructure research category.

No candidate is selected by this Insight.

## Research Checkpoint Continuity

DOCUMENT_01:
STRATEGY_RADAR_RESEARCH_CHECKPOINT_v1.0.md

DOCUMENT_02:
STRATEGY_RADAR_INDEPENDENT_REVIEW_PROMPT_v1.0.md

DOCUMENTATION_STATUS: PREPARED

PREPARED_CHECKPOINT_SCOPE:
RADAR-001 through RADAR-012

CURRENT_EDUCATIONAL_INVENTORY:
RADAR-001 through RADAR-013

AGENT_REVIEW_STATUS: NOT_PERFORMED

The two documents were prepared during
the preceding project discussion.

The previous source retrieval report
identified twelve GitHub source documents
and their individual Git blob identifiers.

The retrieval was not anchored to a
single common repository commit.

The current edition does not independently
repeat that retrieval or verify the
document contents.

No independent terminal-agent review
has been confirmed.

## Proposed Scope Stability Control

CONTROL_ID: NM-RESEARCH-SCOPE-001

CONTROL_NAME:
Independent Review Scope Stability

CONTROL_STATUS: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

The prepared checkpoint contains twelve
educational research concepts.

The daily educational inventory may
continue to expand independently.

New educational concepts should not
automatically modify an existing review
package.

A proposed future review workflow would:

1. Identify the exact checkpoint version.

2. Identify the exact review prompt version.

3. Record document hashes before review.

4. Provide identical input documents
   to both independent reviewers.

5. Prevent exposure to the other
   reviewer's conclusions before completion.

6. Preserve the reviewed scope.

7. Document any later scope expansion
   as a separate proposed revision.

8. Compare conclusions only after both
   independent reviews are complete.

9. Preserve the human authorization gate.

RADAR-013 is not automatically included
in the prepared v1.0 review package.

This scope treatment is a proposal,
not an approved governance decision.

No document modification is authorized
by this Insight.

## Proposed Future AI Roles

ChatGPT:
Research documentation, educational
analysis, and comparative review synthesis.

Codex:
Potential independent read-only review
of separately approved documents.

Claude Code:
Potential independent critical review
of the same separately approved documents.

Human Reviewer:
Scope confirmation, evidence assessment,
and explicit authorization decisions.

Actual agent permissions must be checked
before any review begins.

A read-only instruction in a prompt is
not sufficient evidence of technical
permission enforcement.

Any necessary model-service connectivity
must be distinguished from unrestricted
network access by the reviewed agent.

No agent execution workflow is activated
by this document.

## Governance Boundary

DB1: PARKED

EF2: PARKED

MEASUREMENT_PIPELINE: UNVALIDATED

RC2_RATIFICATION: NOT_RATIFIED

STRATEGY_RADAR: EDUCATIONAL_ONLY

RESEARCH_CHECKPOINT_DOCUMENTATION: PREPARED

RESEARCH_SCOPE_CHANGE: NOT_AUTHORIZED

AGENT_REVIEW: NOT_PERFORMED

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
- Exchange data collection experiments
- Order book reconstruction development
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
INSIGHT_144.md

Evidence date:
2026-11-30

Evidence type:
User-provided GitHub screenshot

Observed evidence:
INSIGHT_144.md visible in the directory
listing on the main branch.

Observed commit message:
Add Projects HQ insight 144

Publication evidence status:
SCREENSHOT_CONFIRMED

The screenshot establishes the displayed
presence of the previous document.

The screenshot alone does not establish
its complete contents or commit hash.

This evidence does not establish
publication of the current Insight.

## Verification Status

INSIGHT_NUMBER: 145

PREVIOUS_CONFIRMED_INSIGHT_NUMBER: 144

NUMBERING_BASIS:
USER_PROVIDED_GITHUB_SCREENSHOT

PREVIOUS_GITHUB_PUBLICATION:
SCREENSHOT_CONFIRMED

CURRENT_GITHUB_PUBLICATION:
NOT_VERIFIED

FRESH_EXTERNAL_NEWS:
NOT_VERIFIED_IN_THIS_EDITION

STRATEGY_RADAR_CONCEPT_COUNT: 13

PREPARED_CHECKPOINT_CONCEPT_COUNT: 12

STRATEGY_RADAR_013: EDUCATIONAL_ONLY

ORDER_BOOK_IMBALANCE_EDGE:
NOT_ESTABLISHED

INCREMENTAL_PREDICTIVE_VALUE:
NOT_ESTABLISHED

EXECUTABLE_LIQUIDITY:
NOT_ESTABLISHED

ECONOMIC_IMPROVEMENT:
NOT_ESTABLISHED

DISPLAYED_LIQUIDITY_CONTROL: PROPOSED

SCOPE_STABILITY_CONTROL: PROPOSED

IMPLEMENTATION: NOT_IMPLEMENTED

NEGATIVE_TESTS: NOT_EXECUTED

RESEARCH_CHECKPOINT: PREPARED

INDEPENDENT_REVIEW_PROMPT: PREPARED

CURRENT_DOCUMENT_HASHES: NOT_VERIFIED

AGENT_PERMISSIONS: NOT_VERIFIED

AGENT_REVIEW: NOT_PERFORMED

BACKTESTS: NOT_EXECUTED

MEASUREMENT_PIPELINE: UNVALIDATED

INDEPENDENT_PROJECT_EVALUATION:
NOT_PERFORMED

## Relationship to Earlier Insights

This principle complements:

- INSIGHT #133:
  A Strategy Hypothesis Is Not a Trading Edge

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

- INSIGHT #144:
  Volatility Expansion Is Not a
  Directional Forecast

Insight #145 extends these principles
to displayed liquidity, market
microstructure, execution feasibility,
and independent review scope stability.

## Closing Principle

An order may disappear.

A snapshot may become stale.

A predictive signal may decay before
execution becomes possible.

Additional data may introduce additional
measurement failures.

Observe the market.

Verify the measurement.

Distinguish intention from execution.

Preserve the research scope.

Challenge the economic hypothesis.

Authorize consequential actions separately.

VIDIME. OVERUJEME. STAVIME.
