
# PROJECTS HQ INSIGHT #155

## A Signal Is Not an Executable Opportunity

**Project:** Nekonecny Mir / David Bot
**Date:** 2026-12-11
**Edition:** Replacement Daily Brief
**Category:** Research Integrity / Execution Feasibility
**Status:** RESEARCH INSIGHT
**Authority:** David Gasper
**Implementation Status:** NOT AUTHORIZED
**Publication Status:** PREPARED — NOT VERIFIED ON GITHUB

---

## 1. Executive Summary

A trading signal and an executable trading opportunity
are not equivalent.

A signal may identify a statistically interesting
market condition while remaining economically
untradeable after realistic execution costs.

The distinction becomes particularly important during
periods of elevated volatility, deteriorating liquidity,
macroeconomic uncertainty, and security-related fear.

Recent developments in AI coding tools also reinforce
the need to distinguish technical capability from
authorized and independently verified execution.

An agent that can execute an operation is not
necessarily authorized to execute it.

A strategy that produces a signal is not necessarily
capable of producing a positive net return.

Neither capability nor apparent profitability
constitutes sufficient evidence for deployment.

---

## 2. External Evidence and Context

### E1 — Federal Reserve Monetary Policy

Source:
https://www.federalreserve.gov/monetarypolicy/files/monetary20261209a1.pdf

Publication date: 2026-12-09
Effective date: 2026-12-10

The Federal Reserve established a federal funds
target range of 4.00% to 4.25%.

Evidence classification:
PRIMARY SOURCE — OFFICIAL POLICY DOCUMENT

Project relevance:
Macroeconomic conditions can influence the cost
of capital, liquidity, volatility, and risk appetite.

Limitation:
The policy decision does not establish a deterministic
relationship with future Bitcoin returns.

### E2 — United States Consumer Price Index

Source:
https://www.bls.gov/news.release/archives/cpi_12102026.htm

Publication date: 2026-12-10

November CPI declined 0.1% month over month,
while annual inflation stood at 3.7%.

Evidence classification:
PRIMARY SOURCE — OFFICIAL ECONOMIC STATISTICS

Project relevance:
Market-regime research should distinguish observed
economic data from market expectations and subsequent
price reactions.

Limitation:
A single macroeconomic release does not establish
a persistent trading edge.

### E3 — OpenAI Codex Release Notes

Source:
https://github.com/openai/codex/releases

Relevant stable release:
0.175.0 — 2026-12-09

The release introduces additional scripted cloud
execution capabilities, structured output, and
improved worktree diff visibility.

Evidence classification:
PRIMARY SOURCE — VENDOR RELEASE NOTES

Project relevance:
These capabilities may support future reproducible
agent workflows and evidence collection.

Limitation:
Vendor documentation is not independent validation
of reliability in the Nekonecny Mir environment.

No local installation or execution was performed
for this Insight.

### E4 — Claude Code Release Notes

Source:
https://github.com/anthropics/claude-code/releases

Relevant releases:
2.1.340 — 2026-12-08
2.1.341 — 2026-12-09

The release notes describe managed configuration
improvements and a correction involving unintended
automatic permission-mode selection.

Evidence classification:
PRIMARY SOURCE — VENDOR RELEASE NOTES

Project relevance:
Permission behavior must be treated as an explicit
verification target rather than an assumption.

Limitation:
No project-specific reproduction was performed.

### E5 — AI and Cryptographic Research

Source:
https://openai.com/index/joint-statement-recent-advances-cryptography/

Publication date: 2026-12-05

OpenAI and Anthropic reported discoveries involving
mathematical weaknesses in some existing
cryptographic systems.

Evidence classification:
PRIMARY SOURCE — COMPANY DISCLOSURE

The underlying technical methods were not publicly
disclosed in the cited statement.

Project relevance:
Cryptographic security monitoring remains important
for long-term digital asset custody.

Limitation:
The disclosure does not establish a publicly
reproduced practical compromise of Bitcoin's
signature algorithms or the project's wallet.

---

## 3. Core Principle

A candidate trading opportunity must be evaluated
across distinct layers:

1. Signal validity
2. Evidence quality
3. Execution feasibility
4. Transaction costs
5. Risk exposure
6. Human authorization

Passing one layer does not imply passing another.

In particular:

SIGNAL != EDGE

GROSS EDGE != NET EDGE

NET EDGE != DEPLOYMENT AUTHORIZATION

AGENT CAPABILITY != AGENT PERMISSION

---

## 4. Strategy Radar

### Liquidity-Aware Momentum

Classification:
EDUCATIONAL RESEARCH CONCEPT

Hypothesis:

Directional price persistence may be more economically
accessible when sufficient liquidity is available
and execution costs remain within predefined limits.

Conceptual inputs:

- Historical OHLCV
- Bid and ask prices
- Market depth
- Trade activity
- Funding rates
- Timestamped execution information

Potential favorable conditions:

- Persistent directional movement
- Sufficient executable liquidity
- Relatively stable transaction costs

Potential unfavorable conditions:

- Thin order books
- Liquidation cascades
- Abrupt spread expansion
- Unstable market regimes
- False momentum signals

Potential source of edge:

Persistent supply-demand imbalance combined with
the exclusion of economically inaccessible signals.

This is a hypothesis, not an established result.

No strategy specification has been approved.
No backtest has been performed.
No implementation has been authorized.

The concept is not assigned a canonical Strategy
Radar sequence number in this document because
the complete historical concept registry has not
been independently reconciled for this edition.

---

## 5. Execution Cost Illustration

The following example is synthetic and educational.

Assume:

- Hypothetical gross return: 0.350%
- Entry fee: 0.055%
- Exit fee: 0.055%
- Entry slippage: 0.080%
- Exit slippage: 0.080%
- Funding cost: 0.010%

Approximate total cost:

0.055 + 0.055 + 0.080 + 0.080 + 0.010
= 0.280%

Approximate net return:

0.350 - 0.280 = 0.070%

This simplified additive illustration excludes
compounding and other possible execution costs.

Slippage is assumed to include the relevant
spread impact in this example.

These numbers are not exchange quotes, historical
observations, or validated strategy results.

The illustration demonstrates how execution
frictions can materially reduce a theoretical edge.

---

## 6. Proposed Research Control

Control ID:
NM-EXECUTION-FEASIBILITY-001

Status:
PROPOSED — NOT APPROVED — NOT IMPLEMENTED

Purpose:

Prevent theoretical or gross strategy performance
from being interpreted as executable net performance
without sufficient supporting evidence.

Proposed requirements:

- Explicitly distinguish gross and net results.
- Record the assumed execution model.
- Record fee and funding assumptions.
- Include realistic slippage assumptions.
- Avoid double-counting spread and slippage.
- Identify missing liquidity information.
- Preserve data and configuration provenance.
- Distinguish observed values from assumptions.
- Reject unsupported claims of executable edge.
- Preserve the human authorization boundary.

The proposed control must not supersede existing
research governance or canonical project decisions.

---

## 7. Proposed Independent Verification

All checks below are PROPOSED.

No tests have been executed.

### V1 — Cost Sensitivity

Determine whether a hypothetical edge survives
reasonable variation in execution costs.

### V2 — Liquidity Availability

Determine whether assumed order sizes could have
been executed against available historical liquidity.

### V3 — Temporal Integrity

Verify that all required information was available
at the original decision timestamp.

### V4 — Baseline Comparison

Compare the incremental contribution of liquidity
filtering against a simpler momentum baseline.

### V5 — Out-of-Sample Integrity

Assess robustness using appropriately isolated data,
subject to existing research governance and exposure
restrictions.

### V6 — Missing Data Behavior

Verify that unavailable or unreliable liquidity
information cannot silently produce a favorable
execution assumption.

### V7 — Permission Boundary

Verify that an agent cannot interpret a research
candidate as authorization for implementation,
broker access, or live execution.

These checks are conceptual proposals only.

---

## 8. Governance Boundary

The existing project state remains unchanged:

- DB1: PARKED
- EF2: PARKED
- Measurement Pipeline: UNVALIDATED
- Research Constitution RC2: NOT RATIFIED
- Schema v0.3: DRAFT / NOT CANONICAL /
  NOT IMPLEMENTED
- NM-01: CANDIDATE ONLY
- New strategy implementation: NOT AUTHORIZED
- New backtesting activity: NOT AUTHORIZED
- Repository modifications: NOT AUTHORIZED
- Broker write access: NOT AUTHORIZED
- Live trading: NOT AUTHORIZED
- Wallet access: NOT AUTHORIZED

This Insight does not ratify a new policy,
change an existing decision, or grant permission.

David remains the final human authority.

---

## 9. Security Boundary

Long-term digital asset custody must remain
separate from experimental AI agent environments.

The following information must not be exposed
to research or coding agents:

- Private keys
- Wallet recovery material
- Recovery shares
- Wallet passphrases
- Unauthorized exchange credentials

Hardware custody and recovery mechanisms address
specific security risks but do not independently
resolve potential future weaknesses in the
underlying Bitcoin cryptographic protocol.

Security claims require appropriately scoped evidence.

No wallet inspection, transaction, credential
access, or cryptographic attack was performed.

---

## 10. Verification Ledger

| Item | Status |
|---|---|
| Federal Reserve decision | PRIMARY SOURCE VERIFIED |
| November CPI release | PRIMARY SOURCE VERIFIED |
| Codex release documentation | SOURCE VERIFIED |
| Claude Code release documentation | SOURCE VERIFIED |
| Joint cryptographic disclosure | SOURCE VERIFIED |
| Independent cryptographic reproduction | NOT VERIFIED |
| Local agent behavior | NOT TESTED |
| Strategy Radar hypothesis | UNVALIDATED |
| Execution cost illustration | SYNTHETIC |
| Proposed research control | PROPOSED |
| Independent verification checks | NOT EXECUTED |
| Measurement Pipeline | UNVALIDATED |
| Live execution | NOT AUTHORIZED |
| Repository modification | NOT PERFORMED |
| Wallet inspection | NOT PERFORMED |
| GitHub publication of Insight 155 | NOT VERIFIED |

---

## 11. Continuity and Provenance

Previous Insight:
INSIGHT_154.md

Its presence in the main branch was supported by
a user-provided GitHub screenshot dated 2026-12-10.

The current repository contents were not independently
queried for this edition.

The current Insight number follows that documented
publication.

Intended destination:

ai-trading-workflow-notes/
docs/projects-hq/insights/INSIGHT_155.md

This replacement edition was prepared on 2026-12-11
following a missing scheduled delivery.

No claim is made that this document has been
committed, pushed, or independently verified
on the remote repository.

---

## 12. Closing Principle

A research system must not confuse a promising
observation with a proven economic opportunity.

A trading system must not confuse theoretical
profitability with executable profitability.

An AI agent must not confuse technical capability
with human authorization.

Protect capital.
Preserve evidence.
Validate assumptions.
Respect authorization.

WE SEE. WE VERIFY. WE BUILD.

NEKONECNY MIR — INFINITE PEACE

END OF INSIGHT #155
