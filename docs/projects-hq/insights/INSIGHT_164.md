# PROJECTS HQ INSIGHT — # 164

## Holiday Liquidity, Agent Security and Execution Integrity

**Edition date:** 2026-12-20 (Europe/Prague)
**Project:** Nekonecny Mir / David Bot
**Volume:** III
**Expected editorial number:** 164, pending verification
**Status:** PREPARED — NOT VERIFIED ON GITHUB

## EXECUTIVE SUMMARY

Today's research focuses on two risks relevant to
autonomous trading infrastructure: untrusted instructions
encountered by coding agents and potentially deteriorating
execution conditions during holiday periods. The official
ChatGPT and Codex changelog documents Codex CLI 0.179.0,
including improvements to agent-task organization.
Separately, Coinbase Institutional reports substantial
Bitcoin market stress, while Reuters highlights the
upcoming holiday-shortened trading week. These developments
support a proposed investigation of calendar-dependent
execution costs. No trading edge, strategy activation,
software installation or governance change is established.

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
supplied instructions, not a fresh governance audit.

No lifecycle transition has been established.

## 2. NEW FINDINGS / EVIDENCE AND LIMITS

### Finding A: Codex CLI 0.179.0

The official ChatGPT and Codex changelog documents
Codex CLI 0.179.0, dated December 17, 2026.

Documented improvements include:

- Pinning cloud tasks in the agents overview.
- Improved transcript navigation and copying.
- Expanding individual commands within grouped
  transcript entries.
- Opening files from the terminal interface sidebar
  on supported desktop operating systems.

Source:
https://learn.chatgpt.com/docs/changelog

Potential project relevance:

Improved task organization and transcript inspection
may make autonomous research supervision easier.

These features do not establish improved research
accuracy, independent verification or unrestricted
cloud execution.

No installation, configuration change or local
compatibility test was performed.

### Finding B: Untrusted GitHub issue instructions

A newly surfaced BleepingComputer report describes
malicious instructions presented as software fixes
in GitHub issues associated with Codex and Claude Code.

Source:
https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/

The report is secondary security reporting.

The underlying malicious artifacts and incident
timeline were not independently examined.

This is not evidence that the official Codex or
Claude Code software distributions are compromised.

Methodological implication:

An autonomous agent should not treat instructions
inside external GitHub issues, comments, webpages
or downloaded research artifacts as authorization
to execute commands or expand its permissions.

No project-specific compromise was established.

### Finding C: Bitcoin market stress

Coinbase Institutional published its weekly market
commentary on December 17, 2026.

The report states:

- US spot Bitcoin ETFs experienced approximately
  USD 778 million in net outflows across four
  trading sessions through December 15.
- Long-term holder supply declined by approximately
  647,000 BTC over the reported 30-day period.
- Bitcoin was down approximately 47% quarter-to-date
  at the time of the report.

Source:
https://www.coinbase.com/institutional/research-insights/research/weekly-market-commentary/weekly-2026-12-17

These are historical publisher-reported observations,
not independently reproduced calculations or live
market quotations.

Coinbase acknowledges uncertainty about whether
some observed coin movements represent selling
or transfers between wallets.

On-chain movement must not automatically be
classified as executed market selling.

The report's market outlook is an analyst opinion,
not a verified forecast or trading signal.

### Finding D: Holiday market conditions

Reuters published a December 18 report concerning
the upcoming holiday-shortened US trading week.

Source:
https://www.reuters.com/business/wall-st-week-ahead-inflation-data-headlines-holiday-shortened-week-investors-2026-12-18/

The official US Bureau of Labor Statistics calendar
also identifies December 25 as Christmas Day.

Source:
https://www.bls.gov/schedule/2026/12_sched_list.htm

Traditional financial market schedules and
continuous cryptocurrency trading schedules differ.

Holiday-related deterioration in Bitcoin liquidity
is a research hypothesis, not a verified observation
for the upcoming week.

No current order-book depth, spread or execution
cost measurement was obtained.

### Finding E: Editorial continuity

David supplied a December 19 screenshot showing
INSIGHT_163.md in the canonical publication directory
on branch main.

This supports editorial continuity through issue 163.

Six consecutive editions, 158 through 163,
have been acknowledged in the conversation.

The screenshot is user-supplied publication evidence,
not independent remote repository verification.

No publication commit permalink was obtained.

## 3. STRATEGY RADAR

### Concept: Calendar-Dependent Execution Friction

**Classification:** Research hypothesis.
**Status:** PROPOSED — NOT IMPLEMENTED.

### Mechanism

Bitcoin markets generally operate continuously,
while traditional financial markets and many
institutional trading operations follow business
hours and holiday schedules.

Changes in market participation may affect:

- Bid/ask spreads.
- Available order-book depth.
- Price impact.
- Execution latency.
- Short-term volatility.

A future authorized research framework could examine
whether predefined holiday periods exhibit different
execution characteristics from comparable ordinary
trading periods.

### Required data

- Authorized timestamped Bitcoin bid and ask prices.
- Exact venue and instrument identifiers.
- Order-book depth, if available.
- Explicit UTC timestamp convention.
- Predefined holiday calendar.
- Comparable non-holiday observation windows.
- Trading fees.
- Conservative execution-cost assumptions.
- Missing-data and exchange-outage records.

OHLC candles alone cannot establish executable
bid/ask spreads or realistic market-order slippage.

### Possible source of edge — HYPOTHESIS

Calendar-dependent liquidity information may help
identify periods when execution costs are unusually
high relative to ordinary market conditions.

If reproducible, this information might improve
future execution planning or risk management.

No directional advantage, profitable trading rule
or positive expected return is assumed.

### Costs and failure modes

- Wider spreads.
- Reduced order-book depth.
- Increased market impact.
- Adverse selection.
- Partial fills.
- Exchange-specific liquidity differences.
- Confounding macroeconomic announcements.
- Weekend versus holiday effects.
- Time-of-day selection bias.
- Overfitting to a small number of holidays.

A calendar filter may also exclude favorable
trading opportunities.

### Smallest falsifiable test — PROPOSED

Subject to separate authorization:

Select one existing authorized historical dataset
containing timestamped bid and ask observations.

Before examining the results, define:

1. One holiday observation window.
2. One comparable non-holiday observation window.
3. Identical venue and instrument requirements.
4. Matching UTC observation times.
5. Median relative bid/ask spread as the primary
   measurement.
6. A minimum economically meaningful difference.

Relative spread:

(ask - bid) / ((ask + bid) / 2)

Compare the two predefined observation windows.

Falsification condition:

If the holiday window does not exhibit the
predefined increase in relative spread, reject
the specified hypothesis for that comparison.

If quotes are missing, stale or not comparable,
classify the result as INSUFFICIENT EVIDENCE.

A positive result from one comparison would
justify further investigation only.

It would not establish a general holiday effect,
realizable trading profit or Measurement Pipeline
validity.

No experiment, simulation or backtest was performed.

## 4. OPEN QUESTIONS / RISKS

- Can autonomous agents distinguish external content
  from trusted operational instructions?
- Can agent execution remain constrained when
  processing potentially malicious GitHub content?
- Are new Codex interface features available and
  useful in David's actual environment?
- Can authorized bid/ask data be obtained reliably?
- Can holiday effects be separated from weekend,
  volatility and macroeconomic effects?
- Can execution-cost estimates be independently
  reproduced?
- Can on-chain transfers be distinguished from
  actual market selling?
- Is editorial assignment 164 still unassigned?

## 5. RECOMMENDED NEXT ACTION (PROPOSED)

Prioritize two research prerequisites during
the next separately authorized technical review:

A. Agent trust boundaries

Consider documenting the distinction between:

- Trusted project instructions.
- External research content.
- Proposed commands.
- Authorized commands.
- Performed actions.
- Independently verified results.

B. Execution-data requirements

Consider documenting which market-data fields
would be necessary for future execution-cost
research.

These are proposed documentation concepts,
not approved governance rules or schema fields.

Preserve all existing lifecycle restrictions.

Do not install software, execute external
instructions or activate strategies based on
this Insight.

## 6. DECISION AND ACTION REGISTER

OBSERVATION:

The official changelog documents Codex CLI 0.179.0.

Secondary security reporting describes malicious
instructions presented as GitHub software fixes.

Coinbase Institutional reports substantial
Bitcoin market stress.

The upcoming week includes Christmas Day.

PROPOSAL:

Consider explicit agent trust boundaries and a
minimal calendar-dependent spread comparison
during separately authorized research.

APPROVED DECISION:

No new governance decision recorded.

PERFORMED ACTION:

Conducted a bounded public-source search across
AI, coding agents, Bitcoin and macroeconomic topics.

Reviewed the supplied editorial continuity evidence.

Prepared this standalone Insight.

VERIFIED RESULT:

Located the dated official Codex changelog entry,
Coinbase Institutional research publication,
Reuters holiday-week report and official BLS calendar.

No underlying market-data calculation, malware
analysis, strategy experiment or project-specific
implementation result was independently reproduced.

No new external evidence of trading edge was verified.

## 7. SOURCES AND PROVENANCE

1. ChatGPT and Codex official changelog.
   Codex CLI 0.179.0, December 17, 2026.
   https://learn.chatgpt.com/docs/changelog

2. BleepingComputer.
   Fake fixes in OpenAI Codex, Claude Code GitHub
   Issues push malware.
   Newly surfaced in the December 20 search.
   Secondary reporting; incident date not
   independently established.
   https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/

3. Coinbase Institutional.
   Weekly: Carry and Consequence.
   December 17, 2026.
   https://www.coinbase.com/institutional/research-insights/research/weekly-market-commentary/weekly-2026-12-17

4. Reuters.
   Wall Street Week Ahead.
   December 18, 2026.
   https://www.reuters.com/business/wall-st-week-ahead-inflation-data-headlines-holiday-shortened-week-investors-2026-12-18/

5. US Bureau of Labor Statistics.
   December 2026 official release calendar.
   https://www.bls.gov/schedule/2026/12_sched_list.htm

Internal context:

- Supplied Daily Brief governance instructions.
- David's December 19 publication screenshot.
- Previous Daily Brief editions and acknowledgments.

## 8. PUBLICATION STATUS

PREPARED — NOT VERIFIED ON GITHUB

Edition date: 2026-12-20
Editorial number: NUMBER PENDING
Expected next number: 164

Canonical publication directory:

davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights
branch: main

David may assign number 164 after confirming
editorial continuity.

Independent remote repository verification and
a publication commit permalink were not obtained.

No repository changes, strategy implementation,
backtests, trades, wallet access, API-key access
or governance changes were performed.

CLOUD FIRST.
SECURITY FIRST.
EVIDENCE BEFORE EXECUTION.
SEE. VERIFY. BUILD.

Nekonecny Mir
