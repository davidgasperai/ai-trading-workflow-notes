# PROJECTS HQ INSIGHT #157

## A Missing Bar Is Not a Quiet Market

**Project:** Nekonecny Mir / David Bot  
**Date:** 2026-12-13  
**Status:** PREPARED / NOT PUBLISHED  
**Scope:** Measurement note, no experiment or strategy authorization.

### Current clean state

Insight #156 was independently matched to publication commit 894c80fe7e5b473213976d358a7255b048a1b2f5. Measurement Pipeline Phase 1 remains UNVALIDATED in the checked records. The DB1/EF2 closure draft is separate; this note does not change either branch's recorded state.

### Strategy Radar: data completeness as an eligibility filter

A quiet interval has observations; a missing interval lacks them. Before scoring a research signal, check that its required closed bars are present for the exact venue, instrument, time frame and UTC range. Missing, duplicate, or incomplete observations are a separate state from weak or absent signal. Do not silently fill missing returns with zero.

The filter is meant to protect measurement, not generate alpha. It matters in both quiet and fast markets: diluted volatility in the former and selective loss of data in the latter can both distort a backtest. If an eligibility filter changes which observations remain, measure whether excluded intervals cluster in certain regimes before comparing P&L, trades or execution-cost assumptions.

### Evidence and proposed check

TradingView distinguishes bar opening time from closing time. Bybit's public kline documentation says results are returned in reverse start-time order and a candle's close field can represent the last trade before the candle closes. These describe source semantics; they do not prove comparable or complete coverage.

**PROPOSED:** In the first regular-mode Phase 1 preflight, check the chart CSV's UTC coverage and Entry anchor column alongside List of Trades from the same run. Count signal bars separately from fills. Check timestamps for gaps and duplicates before interpreting an empty report. Do not pair chart markers with a Deep Backtesting report. No Pine changes, trading test or evidence of edge.

### Sources

- TradingView, Time: https://www.tradingview.com/pine-script-docs/concepts/time/
- TradingView, indicator and strategy export FAQ: https://www.tradingview.com/pine-script-docs/faq/indicators/#is-it-possible-to-export-indicator-data-to-a-file
- Bybit, Get Kline: https://bybit-exchange.github.io/docs/v5/market/kline
