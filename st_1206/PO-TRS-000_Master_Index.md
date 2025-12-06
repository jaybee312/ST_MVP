# Portfolio Optimization System
## Master Technical Requirements Specification Index

**Document ID:** PO-TRS-000  
**Version:** 1.0  
**Status:** Ready for Implementation

---

## 1. Document Overview

This document serves as the master index for the Portfolio Optimization System Technical Requirements Specifications. The system transforms market analysis signals into optimized portfolio allocations with support for long/short positions, correlation management, and regime-aware risk estimation.

---

## 2. Document Index

| Doc ID | Title | Component Path | Description |
|--------|-------|----------------|-------------|
| PO-TRS-001 | Signal Stacking Engine | `R/portfolio/signal_stacking/` | Aggregates all analysis signals into μ/σ vectors |
| PO-TRS-002 | Covariance & Volatility | `R/portfolio/covariance/` | Regime-adjusted covariance estimation |
| PO-TRS-003 | Correlation & Diversification | `R/portfolio/correlation/` | Correlation constraints and diversification |
| PO-TRS-004 | Long/Short Optimizer | `R/portfolio/optimizer/` | Portfolio optimization with L/S support |
| PO-TRS-005 | Universe Screening | `R/portfolio/screening/` | Multi-stage filtering pipeline |
| PO-TRS-006 | Pipeline Orchestration | `R/portfolio/pipeline/` | End-to-end orchestration |
| PO-TRS-007 | Interactive UI | `R/portfolio/ui/` | Shiny modules for user interaction |
| PO-TRS-008 | Configuration Schema | `config/` | All YAML configuration specifications |
| PO-TRS-009 | Testing Requirements | `tests/` | Test specifications and acceptance criteria |

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        MARKET SNAPSHOT                               │
│  (regime, forecasts, GARCH, cross_asset, miner_rankings, prices)    │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    UNIVERSE SCREENING (TRS-005)                      │
│  Data Quality → Liquidity → Signal Strength → Correlation Filter    │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                              ▼
┌─────────────────────────────┐    ┌─────────────────────────────────┐
│  SIGNAL STACKING (TRS-001)  │    │  COVARIANCE ESTIMATION (TRS-002)│
│  • Extract 6 signal types   │    │  • Shrinkage/EWMA/DCC           │
│  • Regime adjustments       │    │  • Regime correlation boost     │
│  • Combine → μ, σ vectors   │    │  • GARCH vol override           │
└─────────────────────────────┘    └─────────────────────────────────┘
                    │                              │
                    └──────────────┬──────────────┘
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PORTFOLIO SPEC CREATION                           │
│  Symbols + μ + σ + Σ + Groups + Constraints                         │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    OPTIMIZATION (TRS-004)                            │
│  Objective: max_sharpe | min_variance | risk_parity | min_cvar      │
│  Constraints: gross/net exposure, position limits, groups, corr     │
│  + Correlation Penalties (TRS-003)                                  │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    POST-OPTIMIZATION                                 │
│  Constraint Validation → Scenario Analysis → Allocation Generation  │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    OUTPUT                                            │
│  Weights, Positions, Orders, Metrics, Scenarios                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4. Implementation Phases

### Phase 1: Signal Foundation (1.5 weeks)
- [ ] TRS-001: Signal Stacking Engine
  - Signal extraction functions
  - Regime sensitivity matrix
  - Signal combination algorithm
  - Short signal identification

### Phase 2: Risk Estimation (1 week)
- [ ] TRS-002: Covariance & Volatility
  - Multiple estimation methods
  - Regime adjustments
  - GARCH integration
  - Positive definiteness enforcement
- [ ] TRS-003: Correlation Constraints
  - Correlation metrics
  - Penalty functions
  - Diversification optimizer

### Phase 3: Optimization Core (1 week)
- [ ] TRS-004: Long/Short Optimizer
  - Portfolio specification
  - All objectives
  - Constraint handling
  - Metrics calculation
- [ ] TRS-005: Universe Screening
  - Filter stages
  - Ranking algorithm
  - Short candidate identification

### Phase 4: Integration (1.5 weeks)
- [ ] TRS-006: Pipeline Orchestration
  - Step sequencing
  - Error handling
  - Output generation
- [ ] TRS-008: Configuration
  - All YAML schemas
  - Profile management

### Phase 5: UI & Testing (1 week)
- [ ] TRS-007: Interactive UI
  - Shiny modules
  - Charts
  - Export functionality
- [ ] TRS-009: Testing
  - Unit tests
  - Integration tests
  - Performance benchmarks

---

## 5. Key Data Flows

### 5.1 Signal Flow
```
Snapshot.forecasts ────────┐
Snapshot.garch_forecasts ──┤
Snapshot.regime ───────────┼──▶ extract_asset_signals() ──▶ combine_signals()
Snapshot.cross_asset ──────┤                                      │
Snapshot.miner_rankings ───┤                                      ▼
Snapshot.technical ────────┘                              SignalVectors {μ, σ}
```

### 5.2 Covariance Flow
```
Snapshot.market_data ──▶ get_returns() ──▶ estimate_covariance()
                                                    │
Snapshot.regime ───────────────────────────────────┼──▶ adjust_for_regime()
                                                    │
Snapshot.garch_forecasts ──────────────────────────┴──▶ apply_garch_vols()
                                                              │
                                                              ▼
                                                     CovarianceResult {Σ}
```

### 5.3 Optimization Flow
```
SignalVectors + CovarianceResult + Config
              │
              ▼
    new_long_short_spec()
              │
              ▼
    optimize_long_short()
              │
              ├──▶ objective_function()
              ├──▶ constraint_function()
              └──▶ correlation_penalty()
              │
              ▼
    OptimizationResult {weights, metrics}
```

---

## 6. Critical Requirements Summary

### 6.1 Performance Targets

| Operation | Target | Priority |
|-----------|--------|----------|
| Full pipeline | < 30s | HIGH |
| Universe screening | < 5s | HIGH |
| Signal building | < 3s | MEDIUM |
| Covariance estimation | < 2s | HIGH |
| Optimization | < 5s | HIGH |
| Chart rendering | < 500ms | MEDIUM |

### 6.2 Constraint Satisfaction

| Constraint | Tolerance | Validation |
|------------|-----------|------------|
| Gross exposure | ±1% | Post-optimization check |
| Net exposure | ±1% | Post-optimization check |
| Position limits | Exact | Optimizer bounds |
| Group limits | ±0.5% | Post-optimization check |
| Correlation targets | Soft | Penalty-based |

### 6.3 Data Quality

| Requirement | Threshold |
|-------------|-----------|
| Minimum data quality score | 90 |
| Maximum data staleness | 48 hours |
| Minimum price bars | 100 |
| Maximum NA rate | 10% |

---

## 7. Configuration Defaults

```yaml
# Quick reference for default settings

capital: 100000
horizon_days: 20

long_short:
  enabled: true
  gross_exposure: 1.3      # 130%
  net_exposure: [0.5, 1.0] # 50-100%
  max_long: 0.15           # 15%
  max_short: 0.10          # 10%

screening:
  max_candidates: 30
  correlation_threshold: 0.85

optimization:
  objective: max_sharpe
  covariance_method: shrinkage

correlation:
  max_avg: 0.5
  min_diversification_ratio: 1.3
```

---

## 8. File Structure

```
R/portfolio/
├── signal_stacking/        # TRS-001
│   ├── extract_signals.R
│   ├── combine_signals.R
│   ├── build_vectors.R
│   └── regime_sensitivity.R
│
├── covariance/             # TRS-002
│   ├── estimate.R
│   ├── shrinkage.R
│   ├── ewma.R
│   ├── regime_adjust.R
│   └── positive_definite.R
│
├── correlation/            # TRS-003
│   ├── metrics.R
│   ├── constraints.R
│   ├── penalty.R
│   └── diversification.R
│
├── optimizer/              # TRS-004
│   ├── spec.R
│   ├── objectives.R
│   ├── constraints.R
│   ├── optimize.R
│   └── metrics.R
│
├── screening/              # TRS-005
│   ├── pipeline.R
│   ├── data_quality.R
│   ├── liquidity.R
│   ├── signal_strength.R
│   ├── correlation.R
│   └── ranking.R
│
├── pipeline/               # TRS-006
│   ├── run_pipeline.R
│   ├── steps.R
│   └── output.R
│
└── ui/                     # TRS-007
    ├── app.R
    ├── allocation_controls.R
    ├── optimization_panel.R
    ├── results_display.R
    └── charts.R

config/
├── pipeline.yml
├── signal_stacking.yml
├── covariance.yml
├── correlation.yml
├── screening.yml
└── optimizer.yml

tests/testthat/
├── test-signal-stacking.R
├── test-covariance.R
├── test-correlation.R
├── test-optimizer.R
├── test-screening.R
├── test-pipeline.R
└── test-ui.R
```

---

## 9. Dependencies

### 9.1 Required Packages

```r
# Core
library(PortfolioAnalytics)
library(ROI)
library(ROI.plugin.quadprog)
library(nloptr)

# Covariance
library(corpcor)      # Ledoit-Wolf shrinkage
library(robustbase)   # Robust MCD (optional)
library(rmgarch)      # DCC-GARCH (optional)

# UI
library(shiny)
library(plotly)
library(DT)

# Utilities
library(dplyr)
library(tidyr)
library(purrr)
library(jsonlite)
library(yaml)
```

### 9.2 Optional Dependencies

| Package | Used For | Fallback |
|---------|----------|----------|
| rmgarch | DCC-GARCH covariance | Shrinkage |
| robustbase | Robust MCD | Shrinkage |
| highcharter | Alternative charts | Plotly |

---

## 10. Acceptance Checklist

### Pre-Implementation
- [ ] All TRS documents reviewed
- [ ] Dependencies installed
- [ ] Config files created
- [ ] Test fixtures prepared

### Post-Implementation
- [ ] All unit tests passing (>85% coverage)
- [ ] Integration tests passing
- [ ] Performance benchmarks met
- [ ] UI functional
- [ ] Documentation complete

---

## 11. Related Documents

- Previous system documentation (Phases 1-8)
- Market snapshot schema
- Miner ranking system specs
- Regime classification specs

---

*End of Master Index*
