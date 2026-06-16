# Agentic Due Diligence Platform

A modular research system for public-equity due diligence.

This project explores how agentic software patterns can break a broad investment research task into independent analysis modules, then combine those outputs into a structured report.

## Summary

The platform takes a stock ticker and coordinates multiple research modules covering fundamentals, valuation, risk, narrative, alternative data, prediction-market signals, and quantitative validation. The goal is not to produce a trading recommendation, but to turn fragmented research inputs into a repeatable, auditable report structure.

## What I Built

- A Python orchestration layer that runs independent due diligence modules in parallel
- A SQLite caching layer to avoid repeated API calls and preserve prior run context
- Fault-tolerant module execution so one failed data source does not kill the full report
- A weighted scoring model for combining fundamentals, valuation, narrative, and quant signals
- JSON report output for structured analysis
- Self-contained HTML report output for readable review and sharing
- HMM/regime-analysis experiments for market context and backtesting research

## Architecture

```text
Ticker Input
    |
    v
Parallel Research Modules
    |-- Price and fundamentals
    |-- Smart money / ownership
    |-- Alternative data
    |-- Narrative analysis
    |-- Prediction-market context
    |
    v
Dependent Analysis
    |-- Valuation
    |-- Risk matrix
    |-- Quant validation
    |
    v
Report Builder
    |-- JSON report
    |-- HTML report
```

## Technical Highlights

- Python module orchestration with `ThreadPoolExecutor`
- Structured data handling with Pandas and JSON
- Local caching with SQLite
- Failure isolation between data modules
- Weighted scoring and plain-English report generation
- Visualization/reporting pipeline for HTML output

## Why This Matters

Equity research involves many small, messy tasks: pulling fundamentals, checking valuation, reading narrative signals, watching market expectations, and deciding which evidence actually matters. This project was built to practice turning that messy workflow into a more systematic software pipeline.

## Skills Demonstrated

- Python
- Data pipelines
- Financial modeling
- Quantitative analysis
- API integration
- SQLite caching
- Report generation
- AI-agent style orchestration

## Status

Prototype / portfolio case study.

The full implementation is kept private because it contains active research logic and API-specific integrations. This repository documents the system architecture and engineering work at a high level.

## Disclaimer

This project is for educational and portfolio purposes only. It is not financial advice.
