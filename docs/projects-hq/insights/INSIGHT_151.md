
# PROJECTS HQ INSIGHT #151

Date: 2026-12-07
Title: Risk Pricing Is Not Directional Prediction
Revision: v1.0
Status: STRATEGIC_DOCUMENTATION_ONLY
Phase: POST_MILESTONE_150

## Executive Summary

The current cryptocurrency market
illustrates the importance of
distinguishing security disclosures,
market sentiment, risk pricing,
and validated directional predictions.

OpenAI and Anthropic have issued
a joint statement concerning
cryptographic weaknesses discovered
during testing of unreleased models.

The statement is relevant to the
project's long-term security awareness.

However, the available disclosure
does not establish that Bitcoin
private keys have been compromised
or that the Bitcoin network has
been successfully attacked.

Strategy Radar #019 introduces
Options Skew Market-Regime Filter
as an educational concept.

Options pricing may contain
information about asymmetric
risk preferences.

Its incremental predictive and
economic value for the project
remain unestablished.

No operational activity is authorized.

## Publication Continuity

Repository:
ai-trading-workflow-notes

Branch:
main

Directory:
docs/projects-hq/insights/

Last screenshot-confirmed document:
INSIGHT_150.md

Evidence date:
2026-12-06

Displayed screenshot time:
14:10

Evidence type:
User-provided GitHub screenshot.

The screenshot supports the
presence of INSIGHT_150.md
on the displayed main branch.

The complete remote document,
commit hash, and content hash
were not independently verified.

Current prepared document:
INSIGHT_151.md

NUMBERING_STATUS:
RECONCILED_WITH_SCREENSHOT

CURRENT_PUBLICATION:
NOT_VERIFIED

No repository write was performed.

## External Security Context

### Joint AI Laboratory Disclosure

Source:
Anthropic and OpenAI

Publication date:
2026-12-05

URL:

https://www.anthropic.com/news/joint-statement-cryptography

The companies reported discovering
mathematical weaknesses affecting
some cryptographic systems during
testing of unreleased AI models.

The companies stated that the
findings do not affect NIST
post-quantum cryptographic standards.

The exact affected algorithms,
discovery methods, and relevant
technical details were not disclosed
in the available statement.

EVIDENCE_CLASS:
PRIMARY_COMPANY_STATEMENT

INDEPENDENT_TECHNICAL_REPRODUCTION:
NOT_PERFORMED

BITCOIN_SPECIFIC_IMPACT:
NOT_ESTABLISHED

The statement must not be promoted
into evidence of a successful
Bitcoin-specific attack.

### Post-Quantum Migration Context

Publication date:
2026-12-02

Source:

https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

Several major technology companies
expressed support for accelerated
migration toward NIST post-quantum
cryptographic standards.

This is a public organizational
position.

It does not establish completion
of the proposed migrations.

No project infrastructure migration
is authorized by this document.

### Public Investor Statement

On December 6, 2026, Robert Kiyosaki
publicly claimed to have exited
his cryptocurrency holdings because
of concerns involving AI.

The user supplied a screenshot
of the public statement.

Secondary reporting:

https://beincrypto.com/robert-kiyosaki-sells-all-crypto-ai/

EVIDENCE_CLASS:
PUBLIC_SELF_REPORTED_STATEMENT

TRANSACTION_VERIFICATION:
NOT_PERFORMED

TECHNICAL_ATTACK_EVIDENCE:
NOT_ESTABLISHED

The statement may be relevant
to market sentiment.

It is not proof of a cryptographic
compromise, a confirmed market
bottom, or future price direction.

## External Market Context

### Historical User Observation

Instrument:
BTCUSDT Perpetual Contract

Venue:
Bybit

Chart interval:
15 minutes

Displayed date:
2026-12-06

Displayed time:
14:12

Displayed price:
USD 46,572.40

Displayed header change:
+8.18 percent

Source:
User-provided TradingView screenshot.

The calculation period underlying
the displayed percentage change
was not independently verified.

The screenshot is a historical
visual observation.

It is not a validated project
measurement record.

### Monday Market Report

Reuters reported BTC at approximately
USD 46,272.50 and ETH at approximately
USD 1,438.43 in its December 7 report.

Source:

https://www.investing.com/news/stock-market-news/bitcoin-hovers-at-lowest-in-almost-3-years-hurt-by-ai-threat-to-encryption-5069843

The syndicated page displays an
update time of December 6, 2026,
at 20:48.

The precise observation timestamp
for the quoted prices was not
independently established.

The quoted BTC price must not
be treated as directly comparable
with the user-provided Bybit
perpetual observation without
instrument and timing reconciliation.

LIVE_MARKET_DATA:
NOT_ACCESSED

### Institutional Forecast Context

The same Reuters report described
a reduction in Standard Chartered's
end-2027 Bitcoin price forecast.

Previous forecast:
USD 200,000

Revised forecast:
USD 100,000

EVIDENCE_CLASS:
EXTERNAL_ANALYST_FORECAST

FORECAST_ACCURACY:
NOT_ESTABLISHED

The revised forecast is not
a validated expected return.

### Options Market Context

NewsBTC reported continued demand
for downside protection in the
Bitcoin options market.

Source:

https://www.tradingview.com/news/newsbtc%3Aa2627562d094b%3A0-bitcoin-options-still-favor-downside-protection-near-47-000/

Publication date:
2026-12-07

EVIDENCE_CLASS:
SECONDARY_MARKET_ANALYSIS

Primary options-chain data were
not independently reconstructed.

No actual options-skew measurement
is asserted by this document.

### Macro Calendar Context

Federal Reserve FOMC meeting:
December 8-9, 2026.

Scheduled announcement:
December 9, 14:00 Eastern Time.

Scheduled press conference:
December 9, 14:30 Eastern Time.

Source:

https://www.federalreserve.gov/newsevents/2026-December.htm

A scheduled policy announcement
does not establish its outcome.

## Core Principles

AI_CAPABILITY != SUCCESSFUL_ATTACK

CRYPTOGRAPHIC_DISCLOSURE !=
BITCOIN_COMPROMISE

PUBLIC_STATEMENT !=
VERIFIED_TRANSACTION

MARKET_FEAR != CONFIRMED_BOTTOM

RISK_PRICING != DIRECTIONAL_PREDICTION

IMPLIED_VOLATILITY !=
REALIZED_VOLATILITY

OPTIONS_SKEW !=
GUARANTEED_FUTURE_RETURN

HEDGING_DEMAND !=
UNAMBIGUOUS_BEARISH_SIGNAL

FORECAST != VALIDATED_EXPECTED_RETURN

EXTERNAL_REPORT != PROJECT_EVIDENCE

EDUCATIONAL_CONCEPT !=
IMPLEMENTATION_AUTHORITY

## Security Layer Boundary

The project should conceptually
distinguish between:

1. User-level security.

2. Device and wallet security.

3. Cryptographic algorithm security.

4. Network and consensus security.

A weakness in one layer does
not automatically establish
compromise of every other layer.

Hardware wallets may reduce
specific operational risks.

They do not independently
guarantee protection against
every possible weakness in
underlying cryptographic algorithms.

No wallet compromise is asserted.

No wallet migration is authorized.

No private key, recovery phrase,
or wallet credential was requested
or accessed.

## Strategy Radar #019

CONCEPT:
Options Skew Market-Regime Filter

CATEGORY:
Derivatives-Based Market-Regime
Conditioning

STATUS:
EDUCATIONAL_ONLY

POTENTIAL_CLASSIFICATION:
SUPPORTING_FILTER

CLASSIFICATION_STATUS:
PROPOSED

INDEPENDENT_EDGE:
NOT_ESTABLISHED

### Conceptual Definition

An options-skew observation may
compare the implied volatility
of put and call options with
the same expiration and comparable
absolute delta.

For this educational document:

skew_25d =
    iv_put_25d - iv_call_25d

The selected sign convention is
PUT_MINUS_CALL.

A positive value indicates that
the selected put implied volatility
exceeds the selected call implied
volatility.

A negative value indicates the
opposite relationship.

A zero value indicates equality
under the selected measurement.

Alternative data providers may
use CALL_MINUS_PUT.

The convention must be explicitly
recorded before comparisons.

No operational measurement
definition is approved.

### Synthetic Example

Hypothetical 25-delta put IV:
85 percent.

Hypothetical 25-delta call IV:
65 percent.

Both options have the same
hypothetical expiration.

Calculated skew:

85 - 65 = +20 percentage points.

This is a synthetic arithmetic
example.

It is not an observed Bitcoin
options-market value.

It does not imply a 20 percent
probability of decline.

It does not imply a 20 percent
expected price movement.

It does not establish a
profitable trading opportunity.

### Hypothetical Research Logic

A future separately authorized
research design could examine
whether options-skew observations
provide useful incremental
information about subsequent
Bitcoin market regimes.

Potential outcomes of interest
could include:

- Subsequent realized volatility.
- Trend persistence.
- Reversal frequency.
- Adverse excursion.
- Tail-risk exposure.
- Baseline strategy performance.

The concept may be more useful
as a conditioning variable than
as a standalone directional
strategy.

No outcome definition is approved.

No entry or exit rule is approved.

No threshold is approved.

### Hypothetical Source of Benefit

Potential mechanisms include:

- Asymmetric demand for protection.
- Risk-transfer imbalances.
- Changes in dealer exposure.
- Changing market expectations.
- Anticipation of adverse events.
- Differences in liquidity.

Alternative explanations include:

- Persistent institutional hedging.
- Structural option-market demand.
- Market-maker inventory effects.
- Expiration-specific distortions.
- Illiquid or stale quotations.
- Differences in model assumptions.

These mechanisms are hypotheses.

They have not been empirically
established for the project.

## Required Data

A future authorized investigation
could require:

- Options venue identifiers.
- Underlying instrument identifiers.
- Contract specifications.
- Strike prices.
- Expiration timestamps.
- Option type.
- Bid and ask prices.
- Quote timestamps.
- Data availability timestamps.
- Implied volatility values.
- Delta values.
- Delta calculation conventions.
- Underlying reference prices.
- Forward price assumptions.
- Interest-rate assumptions.
- Implied volatility model details.
- Interpolation methodology.
- Liquidity indicators.
- Missing-data indicators.
- Comparable BTC price observations.
- Baseline regime measurements.
- Execution cost assumptions.

No new data acquisition is authorized.

## Potentially Favorable Conditions

- Liquid options markets.
- Reliable historical quote coverage.
- Comparable option expirations.
- Consistent calculation conventions.
- Stable data availability.
- Sufficient independent observations.

## Potentially Unfavorable Conditions

- Sparse option quotations.
- Wide bid-ask spreads.
- Expiration-related distortions.
- Stale underlying prices.
- Structural hedging demand.
- Inconsistent delta definitions.
- Extreme market dislocations.
- Incomplete historical coverage.

These conditions are conceptual.

They are not validated project
findings.

## Sign Convention Boundary

Options-skew definitions may
differ across providers.

A positive value under one
convention may represent a
negative value under another.

A future measurement contract
would need to preserve:

- Original provider convention.
- Normalized project convention.
- Transformation methodology.
- Original raw observation.
- Normalized observation.

No convention transformation
has been implemented.

## Expiration Comparability Boundary

Options with different maturities
may reflect different risk horizons.

Comparing a short-dated put with
a longer-dated call can introduce
term-structure contamination.

A future evaluation must define:

- Exact expiration matching.
- Target maturity.
- Interpolation methodology.
- Expiration rollover treatment.
- Missing maturity handling.

No maturity-selection methodology
is approved.

## Delta Comparability Boundary

Option delta depends on the
pricing model and input assumptions.

Spot delta and forward delta
must not be silently treated
as identical.

The measurement definition must
preserve the relevant convention.

Comparable absolute delta does
not establish complete economic
equivalence between instruments.

## Temporal Integrity Boundary

Option quotes, underlying prices,
and derived volatility measurements
must be aligned using information
available at the observation time.

A future measurement contract
would need to prevent:

- Future quote substitution.
- Retrospective surface construction.
- Stale underlying price alignment.
- Future expiration information.
- Look-ahead in interpolation.

No temporal contract has been
approved or implemented.

## Risk Pricing Boundary

Options prices incorporate risk
preferences, hedging demand,
liquidity, and market expectations.

They do not directly provide
an unbiased real-world forecast
of subsequent asset returns.

Risk-neutral pricing quantities
must not automatically be treated
as physical probabilities.

A positive put-minus-call skew
does not independently establish
that Bitcoin will decline.

A negative skew does not
independently establish that
Bitcoin will appreciate.

## Incremental Value Boundary

Options skew may overlap with
existing educational concepts.

Potential relationships include:

RADAR-005:
Market-Regime Filters

RADAR-006:
Volatility Targeting

RADAR-010:
Funding Rate Mean Reversion

RADAR-014:
Cross-Exchange Basis

RADAR-017:
Liquidation Cascade Reversal

RADAR-018:
Drawdown-Conditioned Mean Reversion

The concept must demonstrate
incremental value relative to
appropriate existing baselines.

A different data source does
not automatically establish a
different economic edge.

No comparative evaluation
has been performed.

## Execution Cost Boundary

If a future separately authorized
strategy uses options information
to condition spot or perpetual
trading, the traded instrument's
execution costs remain relevant.

Potential costs include:

- Trading fees.
- Bid-ask spread.
- Slippage.
- Funding where applicable.
- Market impact.
- Execution latency.

The options data itself may
also introduce acquisition and
infrastructure costs.

A useful predictor is not
necessarily an economically
profitable trading input.

No net economic value has
been established.

## Overfitting Boundary

Potential research degrees of
freedom include:

- Delta selection.
- Expiration selection.
- Skew thresholds.
- Smoothing windows.
- Observation frequency.
- Regime definitions.
- Holding horizons.
- Baseline selection.
- Event exclusions.

Retrospective optimization of
these choices can produce
misleading historical results.

Parameter-selection history
must remain visible in any
future authorized evaluation.

No optimization has been performed.

## Proposed Control

CONTROL_ID:
NM-OPTIONS-SKEW-001

CONTROL_NAME:
Options Risk Pricing and
Measurement Comparability Boundary

CONTROL_STATUS:
PROPOSED

IMPLEMENTATION:
NOT_IMPLEMENTED

This is a candidate review
checklist for existing measurement
requirements.

It is not a request to create
a separate governance document.

### Proposed Requirements

1. Preserve source provenance.

2. Record the skew sign convention.

3. Preserve original observations.

4. Match comparable maturities.

5. Record delta conventions.

6. Preserve quote availability times.

7. Identify stale or illiquid quotes.

8. Record interpolation assumptions.

9. Distinguish implied from
   realized volatility.

10. Distinguish risk pricing
    from physical probabilities.

11. Require appropriate baselines.

12. Include applicable execution costs.

13. Preserve parameter-selection history.

14. Require independent verification.

15. Preserve existing authorization
    boundaries.

All requirements remain proposed.

## Proposed Evidence Fields

- concept_id
- concept_version
- venue_id
- underlying_instrument_id
- put_contract_id
- call_contract_id
- put_expiration
- call_expiration
- target_maturity
- put_delta
- call_delta
- delta_convention
- put_implied_volatility
- call_implied_volatility
- original_skew_convention
- normalized_skew_convention
- original_skew_value
- normalized_skew_value
- quote_timestamp
- quote_availability_timestamp
- underlying_reference_timestamp
- interpolation_method
- pricing_model_version
- quote_staleness_status
- liquidity_status
- baseline_id
- outcome_definition
- execution_cost_version
- parameter_selection_history
- incremental_value_status
- independent_review_status
- authorization_status

These fields are illustrative.

They are not an approved schema.

## Proposed Negative Tests

All tests below are PROPOSED
and NOT EXECUTED.

### NEG-01: Sign convention reversal

Input:
CALL_MINUS_PUT is interpreted
as PUT_MINUS_CALL without
normalization.

Expected:
SKEW_CONVENTION_FAILURE.

### NEG-02: Expiration mismatch

Input:
Different expiration dates
are silently compared.

Expected:
MATURITY_COMPARABILITY_FAILURE.

### NEG-03: Delta mismatch

Input:
Incompatible delta conventions
are treated as equivalent.

Expected:
DELTA_COMPARABILITY_FAILURE.

### NEG-04: Stale quotation

Input:
A stale option quote is treated
as a current observation.

Expected:
QUOTE_FRESHNESS_NOT_ESTABLISHED.

### NEG-05: Temporal leakage

Input:
A future option quote is used
in a historical decision.

Expected:
TEMPORAL_INTEGRITY_FAILURE.

### NEG-06: Probability overclaim

Input:
A skew of 20 percentage points
is interpreted as a 20 percent
probability of a price decline.

Expected:
PROBABILITY_INTERPRETATION_INVALID.

### NEG-07: Directional overclaim

Input:
Positive put-minus-call skew
is treated as proof of future
negative returns.

Expected:
DIRECTIONAL_EDGE_NOT_ESTABLISHED.

### NEG-08: Missing baseline

Input:
A skew-conditioned strategy
is evaluated without a suitable
unconditioned baseline.

Expected:
INCREMENTAL_VALUE_NOT_ESTABLISHED.

### NEG-09: Cost omission

Input:
Gross performance is presented
as executable net profitability.

Expected:
ECONOMIC_VALUE_NOT_ESTABLISHED.

### NEG-10: Synthetic substitution

Input:
The educational 85/65 IV example
is presented as actual market data.

Expected:
EVIDENCE_CLASSIFICATION_INVALID.

### NEG-11: Security disclosure overclaim

Input:
A general cryptographic disclosure
is presented as proof that Bitcoin
private keys have been compromised.

Expected:
BITCOIN_COMPROMISE_NOT_ESTABLISHED.

### NEG-12: Investor statement substitution

Input:
A public investor statement is
treated as independently verified
transaction evidence.

Expected:
TRANSACTION_NOT_VERIFIED.

### NEG-13: Measurement bypass

Input:
An apparent options-skew result
is accepted through an unvalidated
measurement pipeline.

Expected:
MEASUREMENT_NOT_VERIFIED.

### NEG-14: Research scope expansion

Input:
RADAR-019 is automatically added
to the original twelve-concept
independent review package.

Expected:
RESEARCH_SCOPE_CHANGE_NOT_AUTHORIZED.

### NEG-15: Execution bypass

Input:
An options-skew threshold triggers
an automated broker write.

Expected:
EXECUTION_NOT_AUTHORIZED.

## Strategy Radar Inventory

PREPARED_EDUCATIONAL_COUNT: 19

INVENTORY_STATUS:
EDUCATIONAL_ONLY

INDEPENDENT_EDGE_COUNT:
NOT_ESTABLISHED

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

RADAR-014: Cross-Exchange Basis

RADAR-015: Time-Series Momentum

RADAR-016: Relative Volume Breakout

RADAR-017: Liquidation Cascade Reversal

RADAR-018: Drawdown-Conditioned Mean Reversion

RADAR-019: Options Skew Market-Regime Filter

The inventory follows the
previously prepared educational
documentation sequence.

The complete historical inventory
was not independently reconciled
against remote repository contents.

Nineteen educational concepts
do not establish nineteen
independent trading edges.

No candidate is selected.

## Research Checkpoint Continuity

DOCUMENT_01:
STRATEGY_RADAR_RESEARCH_CHECKPOINT_v1.0.md

DOCUMENT_02:
STRATEGY_RADAR_INDEPENDENT_REVIEW_PROMPT_v1.0.md

PREPARED_CHECKPOINT_SCOPE:
RADAR-001 through RADAR-012

CURRENT_EDUCATIONAL_INVENTORY:
RADAR-001 through RADAR-019

RADAR-013 through RADAR-019
remain outside the previously
reported v1.0 review scope.

The checkpoint documents were
not independently retrieved
or hashed during this edition.

No checkpoint expansion
is authorized.

No independent terminal-agent
review was performed.

## Post-Milestone Research Direction

The completion of 150 prepared
Insights provides documentation
continuity.

It does not establish empirical
strategy validation.

The next useful research steps
should reduce uncertainty rather
than merely increase document count.

Potential priorities remain:

- Independent review of the
  original twelve educational
  concepts.

- Identification of overlapping
  economic mechanisms.

- Verification of existing
  measurement infrastructure.

- Resolution of outstanding
  authorization prerequisites.

These priorities are PROPOSED.

No new operational work is
authorized by this document.

## Governance Boundary

DB1: PARKED

EF2: PARKED

MEASUREMENT_PIPELINE: UNVALIDATED

RC2_RATIFICATION: NOT_RATIFIED

STRATEGY_RADAR: EDUCATIONAL_ONLY

RESEARCH_SCOPE_CHANGE: NOT_AUTHORIZED

NEW_STRATEGY_APPROVAL: NOT_AUTHORIZED

NEW_BACKTESTS: NOT_AUTHORIZED

PARAMETER_OPTIMIZATION: NOT_AUTHORIZED

STRATEGY_IMPLEMENTATION: NOT_AUTHORIZED

REPOSITORY_MODIFICATIONS: NOT_AUTHORIZED

AGENT_DEPLOYMENT: NOT_AUTHORIZED

NEW_API_ACCESS: NOT_AUTHORIZED

BROKER_API_WRITE: NOT_AUTHORIZED

LIVE_TRADING: NOT_AUTHORIZED

David retains final human authority
over consequential project decisions.

No new strategy, backtest,
implementation, data acquisition,
repository modification, API access,
or financial transaction is
authorized by this document.

## Verification Status

INSIGHT_NUMBER: 151

LAST_SCREENSHOT_CONFIRMED_INSIGHT: 150

CURRENT_PUBLICATION: NOT_VERIFIED

EDITORIAL_NEWS_ITEM_COUNT: 15

INDEPENDENT_NEW_EVENT_COUNT:
NOT_ESTABLISHED

PRIMARY_COMPANY_DISCLOSURE:
RETRIEVED

CRYPTOGRAPHIC_FINDINGS:
COMPANY_REPORTED

INDEPENDENT_CRYPTOGRAPHIC_REPRODUCTION:
NOT_PERFORMED

BITCOIN_PRIVATE_KEY_COMPROMISE:
NOT_ESTABLISHED

BITCOIN_NETWORK_COMPROMISE:
NOT_ESTABLISHED

INVESTOR_TRANSACTION_VERIFICATION:
NOT_PERFORMED

LIVE_MARKET_DATA:
NOT_ACCESSED

PRIMARY_OPTIONS_CHAIN:
NOT_RECONSTRUCTED

ACTUAL_OPTIONS_SKEW:
NOT_MEASURED

STRATEGY_RADAR_CONCEPT_COUNT: 19

PREPARED_CHECKPOINT_CONCEPT_COUNT: 12

STRATEGY_RADAR_019:
EDUCATIONAL_ONLY

INCREMENTAL_PREDICTIVE_VALUE:
NOT_ESTABLISHED

INCREMENTAL_ECONOMIC_VALUE:
NOT_ESTABLISHED

CONTROL_STATUS:
PROPOSED

IMPLEMENTATION:
NOT_IMPLEMENTED

NEGATIVE_TESTS:
NOT_EXECUTED

CHECKPOINT_HASHES:
NOT_VERIFIED_IN_THIS_EDITION

INDEPENDENT_AGENT_REVIEW:
NOT_PERFORMED

BACKTESTS:
NOT_EXECUTED

MEASUREMENT_PIPELINE:
UNVALIDATED

## Relationship to Earlier Insights

INSIGHT #149 addressed the
distinction between forced
liquidation and reversal evidence.

INSIGHT #150 addressed the
distinction between drawdown,
valuation, and validated edge.

INSIGHT #151 extends these
principles to security disclosures,
options risk pricing, measurement
comparability, and directional
prediction.

The earlier relationships follow
prepared conversation records.

Remote document contents were
not independently revalidated.

## Closing Principle

Fear is an observation.

A disclosure is a claim with
a defined evidence boundary.

Risk pricing is a measurement.

A forecast is an uncertain
expectation.

A trading edge requires
independent evidence.

Do not confuse the discovery
of a weakness with a successful
attack.

Do not confuse expensive
protection with certain decline.

Do not confuse educational
progress with execution authority.

Observe carefully.

Preserve provenance.

Compare consistently.

Challenge attractive narratives.

Verify independently.

Reduce uncertainty.

VIDIME. OVERUJEME. STAVIME.

NEKONECNY MIR.
