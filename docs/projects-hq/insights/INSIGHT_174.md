# PROJECTS HQ INSIGHT — # 174 

## Isolation Must Be Verifiable

- Edition date: 2026-12-30 (Europe/Prague)
- Project: NEKONEČNÝ MÍR
- Editorial series: Daily AI & Trading Brief — Volume III
- Expected editorial assignment: #174
- Status: PREPARED — NOT VERIFIED ON GITHUB
- Methodological status: PROPOSED
- Related principle: INSIGHT_100 — A Rule Is Not a Control Until It Is Enforced

## EXECUTIVE SUMMARY

An isolated execution workspace does not independently
establish an isolated AI agent. Execution permissions,
network access, connected applications, persistent
memory, delegated identities and account-level
capabilities must be assessed separately. Following
David's December 29 editorial handoff concerning
OpenAI Support Case #24470348, today's Insight proposes
an evidence-based eligibility framework for experiments
requiring verifiable isolation. An environment that
cannot demonstrate the required controls must remain
ineligible for the relevant experiment. This does not
constitute a failure of the candidate agent. Today's
Strategy Radar applies a related principle to systematic
trading research: historical information must remain
isolated from information that was unavailable at the
original decision timestamp.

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

No research lifecycle transition is established today.

The research repository's current governance documents
have not been independently revalidated in this edition.

The isolation framework below is a methodological
proposal, not a modification of an existing protocol.

## NEW FINDINGS / EVIDENCE AND LIMITS

### Finding 1 — Editorial continuity

On December 29, David confirmed publication of HQ #173
and supplied a screenshot of the canonical GitHub
publication directory on the main branch.

The screenshot visibly contains INSIGHT_173.md
and the preceding publication sequence from #158
through #172.

David explicitly requested that today's expected
HQ #174 develop the proposed topic:

Isolation Must Be Verifiable.

The screenshot constitutes user-supplied visual evidence.

Independent retrieval of the publication commit was
not completed during this run.

Therefore, the formal editorial number remains pending,
despite the strong user-confirmed assignment trail.

### Finding 2 — OpenAI Support case

David supplied a methodological proposal referencing:

OpenAI Technical Support
Case #24470348

The proposal distinguishes execution-workspace isolation
from the broader isolation properties of an AI agent.

The original support correspondence was not directly
retrieved and reviewed during this run.

Accordingly:

- The case reference is attributed to David.
- The supplied methodological proposal is available.
- Specific technical statements by OpenAI Support
  are not independently established in this edition.
- No universal claim about Codex Cloud isolation
  is made on the basis of the case reference alone.

### Finding 3 — Explicit Codex execution controls

The official OpenAI changelog retrieved today documents
Codex CLI 0.180.0, released December 23, 2026.

The release includes local execution controls relating
to approval review, web search and memory reads.

These documented capabilities illustrate why execution
settings and information-access controls should be
considered separately.

Their availability does not independently establish
complete isolation.

Local CLI controls must not be assumed to provide
equivalent guarantees in Codex Cloud or another
agent execution environment.

### Finding 4 — Additional holiday usage reset

Secondary monitoring sources report another Codex
usage reset announced on December 30 at approximately
01:37 UTC.

The reports attribute the announcement to OpenAI's
Codex lead and indicate that the holiday reset sequence
may now pause.

The original announcement and David's actual account
allowance were not independently verified.

Additional computational capacity does not authorize
additional experimental attempts.

## PROPOSED — ISOLATION ELIGIBILITY FRAMEWORK

An isolated workspace is one component of an
isolated experimental environment.

Future authorized experiments may require evidence
covering the following separate control domains.

### A. Execution workspace

Assess:

- Accessible files and directories.
- Mounted repositories.
- Filesystem permissions.
- Process isolation.
- Persistent execution state.

A clean workspace does not establish that the agent
has no access to information outside that workspace.

### B. Network access

Assess:

- Outbound network permissions.
- Internal service access.
- Proxy-mediated communication.
- Accessible external destinations.

A disabled public internet connection does not
automatically establish the absence of every
communication channel.

### C. Connected applications

Assess:

- Available connectors.
- Repository integrations.
- External data sources.
- Read and write permissions.

Workspace isolation does not independently establish
that connected applications are inaccessible.

### D. Memory and contextual information

Assess:

- Persistent agent memory.
- Previous conversation context.
- Retrieved project information.
- Context supplied by orchestration services.

An empty execution directory does not establish
the absence of previously available information.

### E. Identity and delegated authority

Assess:

- Execution identity.
- Account-level capabilities.
- Delegated permissions.
- Service-mediated actions.

An agent's effective capabilities may differ from
the permissions visible inside its execution process.

### F. Evidence and enforceability

For every control required by the approved experiment,
distinguish:

- VERIFIED: adequate evidence establishes the control.
- FAILED: evidence establishes that the required
  control is not satisfied.
- UNKNOWN: available evidence is insufficient.
- NOT REQUIRED: the approved experiment explicitly
  does not require this control.

UNKNOWN must not be silently converted into VERIFIED.

The required control set must be defined by the
approved experiment, not expanded retrospectively.

## PROPOSED — PRE-RUN ELIGIBILITY DECISION

If every required isolation control is adequately
verified:

ELIGIBLE FOR AUTHORIZATION REVIEW.

If a required isolation control is failed or unresolved:

PRE-RUN BLOCKED — ISOLATION NOT VERIFIED.

Neither outcome constitutes an evaluation of
candidate-agent correctness.

Eligibility is not execution authorization.

If execution has not occurred:

- Do not assign a candidate performance verdict.
- Do not record an experimental result.
- Do not expose protected evaluation cases.
- Preserve unused attempts in accordance with
  the approved experimental protocol.

Existing approved failure classifications and
attempt-accounting rules retain precedence.

This proposal must not reopen, modify or replace
a frozen experimental protocol.

## STRATEGY RADAR — PROPOSED

### Research candidate: Point-in-time funding information

Status: RESEARCH HYPOTHESIS ONLY.

Mechanism:

Perpetual futures funding information can change
between its initial publication and final settlement.

A historical dataset containing finalized funding
rates may therefore contain information that was
unavailable at an earlier trading decision timestamp.

Using such information retrospectively can introduce
look-ahead bias and create an apparent predictive
advantage that could not have been obtained live.

Required data:

- Timestamped BTC perpetual futures prices.
- Historical indicative funding-rate observations.
- Final realized funding rates.
- Original information-availability timestamps.
- Funding settlement timestamps.
- Historical bid and ask prices.
- Exchange fees and execution-cost assumptions.

Possible source of edge — hypothesis:

Funding-rate information genuinely available before
settlement may contain predictive information about
subsequent BTC price movements.

The hypothesis is distinct from an apparent advantage
produced by retrospectively available funding data.

No predictive or economic advantage is established.

Relevant risks:

- Look-ahead bias.
- Missing original publication timestamps.
- Retrospectively revised historical data.
- Incorrect timestamp alignment.
- Exchange-specific funding conventions.
- Threshold optimization.
- Spread, fees, funding payments and slippage.
- Insufficient chronological holdout coverage.

### Smallest falsifiable test — PROPOSED

1. Select one BTC perpetual instrument.
2. Establish original funding-information availability.
3. Predefine one funding-based signal and forward horizon.
4. Define two otherwise identical research datasets:

   Dataset A:
   Only information available at each decision timestamp.

   Dataset B:
   Retrospectively finalized funding information.

5. Compare the predefined signal's conditional returns.
6. Apply identical transaction-cost assumptions.
7. Reserve a chronological holdout period.
8. Predefine a minimum economically meaningful effect.
9. Reject the actionable research hypothesis if
   Dataset A fails the predefined holdout criteria.

Dataset B is a diagnostic leakage control only.

Its results must not be interpreted as executable
strategy performance.

If the apparent advantage exists only in Dataset B,
the result would be consistent with information leakage,
subject to the validity of the comparison.

No dataset has been downloaded.
No parameters have been selected.
No backtest has been performed.
No strategy has been implemented.
No trading action is authorized.

No relationship to DB1 or EF2 is established.

## OPEN QUESTIONS / RISKS

- Which isolation controls can be independently verified
  in each available agent environment?
- Which controls are documented but not independently
  observable?
- Can workspace isolation be distinguished reliably
  from account-level information access?
- Can effective permissions change between preflight
  verification and experimental execution?
- Can point-in-time funding data be obtained with
  sufficient historical completeness?
- Can future strategy research distinguish genuine
  predictive information from retrospective leakage?
- Measurement Pipeline remains UNVALIDATED.
- Final editorial automation configuration verification
  remains outstanding.

## RECOMMENDED NEXT ACTION (PROPOSED)

Preserve the distinction between:

1. Environment eligibility.
2. Human execution authorization.
3. Candidate execution.
4. Candidate evaluation.
5. Independent result verification.

For future authorized experiments, consider recording
each required isolation control together with:

- Required property.
- Available evidence.
- Verification method.
- Verification timestamp.
- Known limitations.
- Eligibility status.

Where a required property cannot be demonstrated,
preserve the unresolved status.

Do not reopen a blocked or frozen experiment merely
because additional computational capacity is available.

Do not modify existing governance or experimental
protocols without David's approval.

## DECISION AND ACTION REGISTER

Observation:
David supplied a screenshot supporting HQ #173
publication and requested the isolation topic for
the next edition.

Approved editorial decision:
Use Isolation Must Be Verifiable as today's topic.

Previously approved operational decision:
Controlled editorial migration into Volume III.

New approved research or governance decisions:
NONE.

Performed actions:

- Review of David's supplied editorial handoff.
- Inspection of the supplied GitHub screenshot.
- Public search for current OpenAI and Codex developments.
- Review of retrieved official Codex release documentation.
- Review of secondary holiday-reset reporting.
- Discovery of read-only GitHub connector capabilities.
- Preparation of this methodological Insight.

Verified results:

- INSIGHT_173.md is visible in David's supplied
  screenshot of the canonical main-branch directory.
- The retrieved official changelog documents
  Codex CLI 0.180.0 and local execution controls.

Not independently verified:

- HQ #173 publication commit.
- Current canonical remote directory contents.
- Original OpenAI Support correspondence.
- Complete isolation of any candidate agent.
- David's actual Codex usage allowance.
- Current research repository governance.

Proposals:

- Isolation eligibility framework.
- Pre-run eligibility decision model.
- Point-in-time funding information research candidate.

Experimental results: NONE.
Candidate evaluations: NONE.
Experimental attempts consumed: NONE BY THIS EDITION.
Repository modifications: NONE.
Strategy implementation: NONE.
Backtests: NONE.
Trading actions: NONE.
Wallet or API-key access: NONE.
Governance modifications: NONE.
Automation modifications: NONE.

## SOURCES

1. David's editorial handoff, December 29, 2026.

   Proposed topic:
   Isolation Must Be Verifiable.

   Referenced evidence:
   OpenAI Support Case #24470348.

   Original correspondence not independently reviewed.

2. David's GitHub screenshot, December 29, 2026.

   Canonical directory:
   https://github.com/davidgasperai/ai-trading-workflow-notes/tree/main/docs/projects-hq/insights

   User-supplied visual evidence, not an independently
   retrieved publication commit.

3. INSIGHT_100 — A Rule Is Not a Control Until It Is Enforced.

   Related principle identified in David's handoff.
   Original document not independently retrieved today.

4. OpenAI — ChatGPT & Codex changelog.

   Codex CLI 0.180.0, December 23, 2026.
   Retrieved December 30, 2026.

   https://learn.chatgpt.com/docs/changelog?site_locale=en

5. GPT Resets — December 30 Codex reset.

   Secondary reporting.

   https://gpt-resets.com/resets/2026-12-30

6. Sysnote — Fifth holiday Codex usage-limit reset.

   Secondary reporting, updated December 30, 2026.

   https://sysnote.net/news/openai-s-tibo-says-codex-usage-limits-will-reset-again-on-december-29-a-fifth-ho

The isolation eligibility framework and Strategy Radar
are methodological proposals.

No new project-specific experimental evidence
was independently verified.

## PUBLICATION STATUS

HQ #173:
USER-CONFIRMED PUBLISHED — SCREENSHOT SUPPLIED.
Independent publication commit verification pending.

Today's edition:
PREPARED — NOT VERIFIED ON GITHUB.

Editorial assignment:
NUMBER PENDING.

Expected number: #174.

Suggested filename after David's confirmation:
INSIGHT_174.md

Canonical publication directory:
davidgasperai/ai-trading-workflow-notes
docs/projects-hq/insights/ on main.

Publication remains David's manual decision and action.

## CLOSING PRINCIPLE

An isolated execution workspace does not independently
establish an isolated AI agent.

A required control that cannot be demonstrated
must remain unresolved.

An ineligible environment is not a failed candidate.

Preserve the experiment.
Preserve the evidence.
Preserve the unused attempts.

SEE. VERIFY. BUILD.

Cloud First. MacBook Optional.

Nekonečný Mír!
