# PROJECTS HQ INSIGHT — NUMBER # 167

## A New Agent Version Is a New Experimental Condition

- Edition date: 2026-12-23 (Europe/Prague)
- Project: NEKONEČNÝ MÍR
- Editorial series: Daily AI & Trading Brief — Volume III
- Expected editorial number: #167, pending verification
- Status: PREPARED — NOT VERIFIED ON GITHUB

## EXECUTIVE SUMMARY

The December 23 Codex CLI 0.180.0 release introduces additional execution controls, automatic approval review for eligible workspace-write sessions, and progress tracking for long-running MCP tasks. OpenAI also previously announced model substitutions in affected legacy Codex threads beginning December 23. These developments reinforce an important methodological principle: an agent's model, execution environment, permissions and reviewer configuration are part of the experimental conditions. Changes to these conditions must not be silently treated as equivalent to previously evaluated configurations. Nekonečný Mír should preserve reproducibility and human authority while evaluating future autonomous research capabilities.

## CURRENT CLEAN STATE

Recorded governance baseline:

- DB1: PARKED.
- EF2: PARKED.
- NM-01: CANDIDATE ONLY.
- Measurement Pipeline Phase 1: PRE-RUN / UNVALIDATED.
- RC2: NOT RATIFIED.
- Schema v0.3: DRAFT / NOT CANONICAL.
- Live trading: NOT AUTHORIZED.
- David retains final human authority.
- Cloud First. MacBook Optional.

No lifecycle transition or new trading authorization is established by this edition.

## NEW FINDINGS / EVIDENCE AND LIMITS

### Observation 1 — Codex execution controls

OpenAI's December 23 changelog lists Codex CLI 0.180.0.

Reported additions include:

- Configurable reasoning effort for execution and review.
- Additional controls over local execution settings.
- Automatic approval review in eligible workspace-write sessions.
- Progress tracking for long-running MCP tasks.

Practical implication:

Future agent experiments should record the effective execution configuration, rather than relying solely on the task prompt or model name.

Evidence limit:

Release documentation establishes reported product capabilities. It does not establish their availability in every account or environment, nor their reliability in Nekonečný Mír.

### Observation 2 — Model substitution

OpenAI's December 2 announcement identifies December 23 as the beginning of automatic model substitution when affected legacy Codex threads receive another message.

Announced substitutions:

- GPT-5.6 Sol to GPT-6.2 Sol.
- GPT-5.6 Terra to GPT-6.1 Terra.

Practical implication:

Historical agent evaluations must remain associated with their original model and execution conditions.

A resumed conversation is not necessarily a continuation of an identical experimental environment.

### Observation 3 — Editorial migration

David approved the controlled migration of the Daily AI & Trading Brief into Volume III.

The migration requires three demonstrably delivered morning editions before receiving VERIFIED status.

This report does not independently establish its own successful delivery to the intended destination.

### Proposed methodological improvement

For future authorized agent evaluations, record:

- Requested and effective model identifiers.
- Agent or CLI version.
- Reasoning configuration.
- Execution environment.
- Repository commit and input-data identifiers.
- Effective permissions and approval reviewer.
- Tool availability and execution outcomes.
- Artifact location and independent verification status.

Missing configuration information should be recorded as UNKNOWN, not inferred.

## STRATEGY RADAR — PROPOSED

### Research candidate: Liquidity-conditioned breakout continuation

Status: RESEARCH HYPOTHESIS ONLY.

Mechanism:

A price breakout occurring under relatively strong liquidity and narrow spreads may have different continuation characteristics from an otherwise similar breakout during thin liquidity.

Required data:

- Timestamped BTC perpetual OHLCV.
- Historical bid-ask spreads.
- Order-book depth where available.
- Trade timestamps and volume.
- Exchange fee and funding schedules.

Possible source of edge — hypothesis:

Liquidity conditioning may help distinguish sustainable directional movement from temporary price displacement caused by insufficient market depth.

This is not an established market edge.

Relevant risks:

- Bid-ask spread and execution slippage.
- Adverse selection.
- Funding and transaction costs.
- Incomplete historical order-book coverage.
- Look-ahead bias.
- Threshold optimization and multiple-testing bias.
- Exchange-specific behavior.

Smallest falsifiable test — PROPOSED:

1. Select one exchange and one fixed instrument.
2. Define a simple independent breakout event.
3. Classify liquidity using only information available before the event.
4. Predefine the forward observation horizon.
5. Compare net forward returns between liquidity groups.
6. Apply identical conservative execution-cost assumptions.
7. Reserve a chronological holdout period.
8. Reject the hypothesis if the predefined improvement is absent or disappears after costs.

No thresholds are selected in this edition.
No backtest is performed.
No connection to DB1 or EF2 is authorized.

## OPEN QUESTIONS / RISKS

- Can future cloud-agent runs reliably expose their effective model and execution configuration?
- Can automatic approval review be distinguished from explicit human authorization in task receipts?
- Can long-running tool completion be independently linked to the expected output artifact?
- Can historical liquidity data be obtained with sufficient completeness and reproducibility?
- Measurement Pipeline Phase 1 remains without a validated verdict.
- Editorial assignment and remote publication continuity remain unverified in this edition.

## RECOMMENDED NEXT ACTION (PROPOSED)

Define a minimal, read-only agent execution provenance receipt before authorizing any new autonomous evaluation.

The receipt should distinguish:

1. Requested action.
2. Effective execution conditions.
3. Authorization boundary.
4. Recorded execution outcome.
5. Independently verified artifact.

Do not deploy the receipt as canonical governance without David's approval.

Preserve the existing Phase 1 validation requirements, including the need to establish a genuinely shifted calculation start for Run C rather than a cropped output.

## DECISION AND ACTION REGISTER

- Approved decision: controlled editorial migration, as recorded in David's approval.
- Observation: new Codex capabilities reported in official documentation.
- Proposal: agent execution provenance receipt.
- Proposal: liquidity-conditioned breakout research candidate.
- Performed action: read-only review of public release documentation.
- Verified result: relevant release announcements identified.
- Experimental results: NONE.
- Repository changes: NONE.
- Trading actions: NONE.
- Governance changes: NONE.

## SOURCES

1. OpenAI — ChatGPT & Codex changelog.
   Codex CLI 0.180.0, dated 2026-12-23.
   https://learn.chatgpt.com/docs/changelog?date=2026-10-15

2. OpenAI — Retiring GPT-5.6 Sol and Terra in Codex.
   Announcement dated 2026-12-02; affected thread substitutions beginning 2026-12-23.
   https://learn.chatgpt.com/docs/changelog

3. David's editorial migration approval and supplied operational handoff, dated 2026-12-22.
   Internal project context; not independently verified against a repository.

## PUBLICATION STATUS

PREPARED — NOT VERIFIED ON GITHUB.

David reports that HQ #166 was manually published on December 22.

Expected next editorial number: #167.

The canonical publication directory is:

https://github.com/davidgasperai/ai-trading-workflow-notes/tree/main/docs/projects-hq/insights

Remote publication continuity and the complete assignment trail have not been independently established in this edition.

NUMBER PENDING is retained to prevent duplicate assignments.

Publication requires David's manual action.

Migration delivery verification: PENDING.

SEE. VERIFY. BUILD.

Nekonečný Mír!
