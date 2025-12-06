# Portfolio Optimization Pipeline
## Technical Requirements Specification

**Document ID:** PO-TRS-006  
**Version:** 1.0  
**Component:** R/portfolio/pipeline/

---

## 1. Overview

### 1.1 Purpose

Orchestrate the end-to-end portfolio optimization process from market snapshot to actionable portfolio allocation. This is the main entry point that coordinates all other components.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Pipeline orchestration | Individual component logic (covered in TRS-001 to TRS-005) |
| Step sequencing | Trade execution |
| Error handling & recovery | Real-time updates |
| Result aggregation | Backtesting |
| Configuration management | |
| Logging & timing | |

### 1.3 Pipeline Steps

```
Step 1: Extract Universe
    │
Step 2: Screen Universe (TRS-005)
    │
Step 3: Build Signal Vectors (TRS-001)
    │
Step 4: Estimate Covariance (TRS-002)
    │
Step 5: Create Portfolio Spec (TRS-004)
    │
Step 6: Run Optimization (TRS-004)
    │
Step 7: Apply Constraints Check (TRS-003, TRS-004)
    │
Step 8: Run Scenario Analysis
    │
Step 9: Generate Allocation
    │
Step 10: Calculate Final Metrics
```

---

## 2. Pipeline Configuration

### 2.1 Configuration Schema

```yaml
# config/pipeline.yml

pipeline:
  name: "default"
  version: "1.0"

# Capital and horizon
capital: 100000
horizon_days: 20

# Screening configuration
screening:
  max_candidates: 30
  filters:
    data_quality:
      min_score: 90
      max_stale_hours: 48
    liquidity:
      min_volume: 100000
      min_market_cap: 50000000
    signal:
      min_score: 50
      min_confidence: 0.4
    correlation:
      max_pairwise: 0.85
    short:
      max_candidates: 10

# Covariance estimation
covariance:
  method: shrinkage
  shrinkage_target: constant_correlation

# Long/short configuration
allow_short: true
long_short:
  gross_exposure: 1.3
  net_exposure_range: [0.5, 1.0]

# Position constraints
constraints:
  max_long: 0.15
  max_short: 0.10
  max_positions: 20

# Group constraints
group_constraints:
  crypto:
    min_weight: 0.0
    max_weight: 0.25
    enabled: true
  miner:
    min_weight: 0.0
    max_weight: 0.40
    enabled: true
  gold:
    min_weight: 0.0
    max_weight: 0.20
    enabled: true
  etf:
    min_weight: 0.0
    max_weight: 0.25
    enabled: true

# Correlation constraints
correlation_constraints:
  max_avg_correlation: 0.5
  min_diversification_ratio: 1.3
  enabled: true

# Optimization
objective: max_sharpe
risk_free_rate: 0.05

# Scenarios
scenarios:
  btc_crash:
    probability: 0.10
    shocks:
      crypto: -0.30
      miner: -0.45
      gold: 0.05
  btc_rally:
    probability: 0.25
    shocks:
      crypto: 0.20
      miner: 0.35
      gold: -0.02
  # ... more scenarios

# Execution
execution:
  log_level: info
  save_intermediate: true
  output_dir: "output/optimization"
```

### 2.2 Config Profiles

| Profile | Use Case | Key Differences |
|---------|----------|-----------------|
| conservative | Low risk | Lower gross, higher cash |
| moderate | Balanced | Default settings |
| aggressive | Higher risk | Higher gross, more positions |
| market_neutral | L/S neutral | Net exposure near 0 |

---

## 3. Pipeline Steps

### 3.1 Step 1: Extract Universe

```
ALGORITHM: extract_universe

INPUT: snapshot

1. # Collect all available symbols
   symbols = []
   
   # Core instruments
   symbols.append("BTC")
   
   # Miners from rankings
   IF snapshot.miner_rankings:
     FOR ranking in snapshot.miner_rankings.rankings:
       symbols.append(ranking.ticker)
   
   # Metals
   symbols.append(["GLD", "SLV", "GDX", "GDXJ"])
   
   # ETFs from cross-asset
   IF snapshot.cross_asset:
     symbols.append(["SPY", "QQQ"])
   
   # Additional from config
   IF config.additional_symbols:
     symbols.append(config.additional_symbols)

2. symbols = unique(symbols)

3. LOG "Extracted universe: {length(symbols)} symbols"

4. RETURN symbols
```

### 3.2 Step 2: Screen Universe

```
ALGORITHM: step_screen_universe

INPUT: universe, snapshot, config

1. screening_result = screen_universe(
     universe, 
     snapshot, 
     config.screening
   )

2. LOG "Screening complete:"
   LOG "  Long candidates: {length(screening_result.long_candidates)}"
   LOG "  Short candidates: {length(screening_result.short_candidates)}"
   LOG "  Total: {length(screening_result.all_candidates)}"

3. RETURN screening_result
```

### 3.3 Step 3: Build Signal Vectors

```
ALGORITHM: step_build_signals

INPUT: candidates, snapshot, config

1. signal_vectors = build_signal_vectors(
     candidates,
     snapshot,
     config.horizon_days
   )

2. # Validate
   n_valid_mu = sum(!is.na(signal_vectors.mu))
   n_valid_sigma = sum(!is.na(signal_vectors.sigma))
   
   LOG "Signal vectors built:"
   LOG "  Valid expected returns: {n_valid_mu}/{length(candidates)}"
   LOG "  Valid volatilities: {n_valid_sigma}/{length(candidates)}"

3. # Remove assets with invalid signals
   valid_symbols = names(signal_vectors.mu)[
     !is.na(signal_vectors.mu) & !is.na(signal_vectors.sigma)
   ]
   
   signal_vectors = filter_to_symbols(signal_vectors, valid_symbols)

4. RETURN signal_vectors
```

### 3.4 Step 4: Estimate Covariance

```
ALGORITHM: step_estimate_covariance

INPUT: candidates, snapshot, config

1. # Get returns
   returns = get_returns_for_symbols(snapshot, candidates)
   
   # Validate
   IF ncol(returns) < length(candidates):
     LOG_WARN "Missing returns for some symbols"
     candidates = colnames(returns)

2. # Estimate with regime adjustment
   cov_result = estimate_regime_covariance(
     returns,
     snapshot.regime,
     method = config.covariance.method
   )

3. # Apply GARCH volatilities if available
   garch_vols = extract_garch_volatilities(snapshot, candidates)
   IF length(garch_vols) > 0:
     cov_result.cov_matrix = apply_garch_volatilities(
       cov_result.cov_matrix,
       garch_vols
     )

4. LOG "Covariance estimated:"
   LOG "  Method: {config.covariance.method}"
   LOG "  Regime adjustment: {cov_result.correlation_adjustment}"
   LOG "  Vol multiplier: {cov_result.vol_multiplier}"

5. RETURN cov_result
```

### 3.5 Step 5: Create Portfolio Spec

```
ALGORITHM: step_create_spec

INPUT: candidates, signal_vectors, cov_result, config

1. # Get group assignments
   groups = get_group_assignments(candidates)

2. # Get current prices
   prices = get_current_prices(snapshot, candidates)

3. # Create spec based on long/short setting
   IF config.allow_short:
     spec = new_long_short_spec(
       symbols = candidates,
       returns = cov_result.returns,  # Keep for metrics
       signal_vectors = signal_vectors,
       gross_exposure = config.long_short.gross_exposure,
       net_exposure_range = config.long_short.net_exposure_range,
       max_long = config.constraints.max_long,
       max_short = config.constraints.max_short,
       group_assignments = groups
     )
   ELSE:
     spec = new_portfolio_spec(
       symbols = candidates,
       returns_matrix = cov_result.returns,
       signal_scores = signal_vectors.confidence * 100,
       group_assignments = groups,
       current_prices = prices
     )

4. # Attach covariance
   spec.cov_matrix = cov_result.cov_matrix
   spec.expected_returns = signal_vectors.mu

5. # Apply group constraints
   spec.group_constraints = config.group_constraints

6. # Apply correlation constraints
   spec.correlation_constraints = config.correlation_constraints

7. LOG "Portfolio spec created:"
   LOG "  Assets: {spec.n_assets}"
   LOG "  Long/Short: {config.allow_short}"
   LOG "  Groups: {length(unique(groups))}"

8. RETURN spec
```

### 3.6 Step 6: Run Optimization

```
ALGORITHM: step_optimize

INPUT: spec, config

1. # Run optimization
   IF config.allow_short:
     result = optimize_long_short(
       spec,
       objective = config.objective
     )
   ELSE:
     result = optimize_portfolio(
       spec,
       objective = config.objective
     )

2. # Check result
   IF result.solver_status != "optimal":
     LOG_WARN "Optimization status: {result.solver_status}"
   
   LOG "Optimization complete:"
   LOG "  Objective: {config.objective}"
   LOG "  Status: {result.solver_status}"
   LOG "  Time: {result.solve_time_ms}ms"

3. RETURN result
```

### 3.7 Step 7: Validate Constraints

```
ALGORITHM: step_validate_constraints

INPUT: weights, spec, config

1. violations = []

2. # Check box constraints
   FOR i, w in enumerate(weights):
     IF w > config.constraints.max_long + 0.001:
       violations.append("Position {i} exceeds max_long: {w}")
     IF w < -config.constraints.max_short - 0.001:
       violations.append("Position {i} exceeds max_short: {w}")

3. # Check gross/net exposure
   gross = sum(abs(weights))
   net = sum(weights)
   
   IF gross > config.long_short.gross_exposure + 0.01:
     violations.append("Gross exposure exceeded: {gross}")
   
   IF net < config.long_short.net_exposure_range[1] - 0.01:
     violations.append("Net exposure below min: {net}")
   
   IF net > config.long_short.net_exposure_range[2] + 0.01:
     violations.append("Net exposure above max: {net}")

4. # Check group constraints
   FOR group_name, constraint in config.group_constraints:
     IF constraint.enabled:
       group_weight = sum(weights[spec.groups == group_name])
       IF group_weight < constraint.min_weight - 0.01:
         violations.append("Group {group_name} below min")
       IF group_weight > constraint.max_weight + 0.01:
         violations.append("Group {group_name} above max")

5. # Check correlation constraints
   IF config.correlation_constraints.enabled:
     metrics = calculate_correlation_metrics(weights, spec.cor_matrix, spec.cov_matrix)
     
     IF metrics.avg_correlation > config.correlation_constraints.max_avg_correlation:
       LOG_WARN "Avg correlation {metrics.avg_correlation} exceeds target"
     
     IF metrics.diversification_ratio < config.correlation_constraints.min_diversification_ratio:
       LOG_WARN "Diversification ratio {metrics.diversification_ratio} below target"

6. IF length(violations) > 0:
     LOG_WARN "Constraint violations found:"
     FOR v in violations:
       LOG_WARN "  - {v}"

7. RETURN {
     valid: length(violations) == 0,
     violations: violations
   }
```

### 3.8 Step 8: Scenario Analysis

```
ALGORITHM: step_scenario_analysis

INPUT: spec, weights, config

1. scenarios = run_scenario_analysis(
     spec,
     weights,
     config.scenarios
   )

2. LOG "Scenario analysis:"
   LOG "  Expected return: {scenarios.expected_return}%"
   LOG "  Best case: {scenarios.best_case.portfolio_return}% ({scenarios.best_case.scenario})"
   LOG "  Worst case: {scenarios.worst_case.portfolio_return}% ({scenarios.worst_case.scenario})"

3. RETURN scenarios
```

### 3.9 Step 9: Generate Allocation

```
ALGORITHM: step_generate_allocation

INPUT: weights, spec, config

1. prices = get_current_prices(snapshot, names(weights))
2. groups = get_group_assignments(names(weights))

3. allocation = new_portfolio_allocation(
     symbols = names(weights),
     weights = weights,
     prices = prices,
     capital = config.capital,
     groups = groups
   )

4. # Separate long/short if applicable
   IF config.allow_short:
     allocation.long_short_split = separate_long_short(weights)

5. LOG "Allocation generated:"
   LOG "  Capital: ${format(config.capital)}"
   LOG "  Invested: ${format(allocation.invested)}"
   LOG "  Cash: ${format(allocation.cash)} ({allocation.cash_pct * 100}%)"
   LOG "  Positions: {allocation.n_positions}"

6. RETURN allocation
```

### 3.10 Step 10: Final Metrics

```
ALGORITHM: step_calculate_metrics

INPUT: opt_result, allocation, scenarios

1. metrics = opt_result.metrics

2. # Add scenario metrics
   metrics.scenario_expected_return = scenarios.expected_return
   metrics.scenario_best = scenarios.best_case.portfolio_return
   metrics.scenario_worst = scenarios.worst_case.portfolio_return

3. # Add allocation summary
   metrics.capital = allocation.capital
   metrics.invested = allocation.invested
   metrics.cash = allocation.cash
   metrics.n_positions = allocation.n_positions

4. RETURN metrics
```

---

## 4. Main Pipeline Function

### 4.1 Algorithm

```
ALGORITHM: run_optimization_pipeline

INPUT: snapshot, config = NULL

1. # Load config
   IF config is NULL:
     config = load_pipeline_config("config/pipeline.yml")

2. LOG "========================================"
   LOG "Starting Portfolio Optimization Pipeline"
   LOG "========================================"
   
   start_time = Sys.time()
   result = {}

3. # Step 1: Extract Universe
   LOG "Step 1: Extracting universe..."
   universe = extract_universe(snapshot, config)
   result.universe_size = length(universe)

4. # Step 2: Screen Universe
   LOG "Step 2: Screening universe..."
   screening = step_screen_universe(universe, snapshot, config)
   result.screening = screening
   candidates = screening.all_candidates

5. # Step 3: Build Signal Vectors
   LOG "Step 3: Building signal vectors..."
   signal_vectors = step_build_signals(candidates, snapshot, config)
   result.signal_vectors = signal_vectors
   candidates = names(signal_vectors.mu)

6. # Step 4: Estimate Covariance
   LOG "Step 4: Estimating covariance..."
   cov_result = step_estimate_covariance(candidates, snapshot, config)
   result.covariance = cov_result

7. # Step 5: Create Portfolio Spec
   LOG "Step 5: Creating portfolio specification..."
   spec = step_create_spec(candidates, signal_vectors, cov_result, config)
   result.spec = spec

8. # Step 6: Run Optimization
   LOG "Step 6: Running optimization..."
   opt_result = step_optimize(spec, config)
   result.optimization = opt_result

9. # Step 7: Validate Constraints
   LOG "Step 7: Validating constraints..."
   validation = step_validate_constraints(opt_result.weights, spec, config)
   result.validation = validation

10. # Step 8: Scenario Analysis
    LOG "Step 8: Running scenario analysis..."
    scenarios = step_scenario_analysis(spec, opt_result.weights, config)
    result.scenarios = scenarios

11. # Step 9: Generate Allocation
    LOG "Step 9: Generating allocation..."
    allocation = step_generate_allocation(opt_result.weights, spec, config)
    result.allocation = allocation

12. # Step 10: Final Metrics
    LOG "Step 10: Calculating final metrics..."
    metrics = step_calculate_metrics(opt_result, allocation, scenarios)
    result.metrics = metrics

13. # Finalize
    duration = difftime(Sys.time(), start_time, units = "secs")
    
    result.metadata = {
      config: config,
      duration_seconds: as.numeric(duration),
      timestamp: Sys.time(),
      pipeline_version: "1.0"
    }

14. LOG "========================================"
    LOG "Pipeline complete in {round(duration, 1)}s"
    LOG "========================================"

15. RETURN structure(result, class = "optimization_pipeline_result")
```

---

## 5. Error Handling

### 5.1 Error Recovery Strategy

| Step | Error Type | Recovery Action |
|------|------------|-----------------|
| Extract Universe | Empty universe | Return error immediately |
| Screen Universe | All filtered out | Relax filters, warn user |
| Build Signals | Missing signals | Skip assets, continue |
| Estimate Covariance | Insufficient data | Use shorter window, warn |
| Optimization | Solver failure | Try alternative solver |
| Scenario Analysis | Missing scenarios | Use defaults |

### 5.2 Error Handling Algorithm

```
ALGORITHM: safe_pipeline_step

INPUT: step_fn, step_name, ...args

1. result = tryCatch({
     step_fn(...args)
   }, error = function(e) {
     LOG_ERROR "Step {step_name} failed: {e$message}"
     NULL
   })

2. IF result is NULL:
     recovery = get_recovery_action(step_name)
     IF recovery.action == "retry_with_fallback":
       result = recovery.fallback_fn(...args)
     ELSE IF recovery.action == "skip":
       result = recovery.default_value
     ELSE:
       STOP "Pipeline failed at step {step_name}"

3. RETURN result
```

---

## 6. Output Formats

### 6.1 Pipeline Result Structure

```yaml
PipelineResult:
  type: object
  properties:
    universe_size:
      type: integer
    screening:
      $ref: '#/ScreeningResult'
    signal_vectors:
      $ref: '#/SignalVectors'
    covariance:
      $ref: '#/CovarianceResult'
    spec:
      $ref: '#/LongShortSpec'
    optimization:
      $ref: '#/OptimizationResult'
    validation:
      type: object
      properties:
        valid: {type: boolean}
        violations: {type: array}
    scenarios:
      $ref: '#/ScenarioResult'
    allocation:
      $ref: '#/PortfolioAllocation'
    metrics:
      $ref: '#/FinalMetrics'
    metadata:
      type: object
      properties:
        config: {type: object}
        duration_seconds: {type: number}
        timestamp: {type: string, format: datetime}
        pipeline_version: {type: string}
```

### 6.2 Summary Print Method

```
ALGORITHM: print.optimization_pipeline_result

INPUT: result

1. PRINT "
═══════════════════════════════════════════════════════════
           PORTFOLIO OPTIMIZATION RESULTS                   
═══════════════════════════════════════════════════════════

UNIVERSE SCREENING
  Full universe: {result.universe_size} assets
  Long candidates: {length(result.screening.long_candidates)}
  Short candidates: {length(result.screening.short_candidates)}

OPTIMIZATION
  Objective: {result.optimization.objective_type}
  Status: {result.optimization.solver_status}
  Expected Return: {result.metrics.expected_return}%
  Volatility: {result.metrics.volatility}%
  Sharpe Ratio: {result.metrics.sharpe_ratio}
  Gross Exposure: {result.metrics.gross_exposure}%
  Net Exposure: {result.metrics.net_exposure}%
  Positions: {result.metrics.n_long} long, {result.metrics.n_short} short

DIVERSIFICATION
  Avg Correlation: {result.metrics.avg_correlation}
  Diversification Ratio: {result.metrics.diversification_ratio}
  Effective Positions: {result.metrics.effective_positions}

ALLOCATION
  Capital: ${format(result.allocation.capital)}
  Invested: ${format(result.allocation.invested)}
  Cash: ${format(result.allocation.cash)} ({result.allocation.cash_pct * 100}%)

SCENARIO ANALYSIS
  Expected Return: {result.scenarios.expected_return}%
  Best Case: {result.scenarios.best_case.portfolio_return}%
  Worst Case: {result.scenarios.worst_case.portfolio_return}%

═══════════════════════════════════════════════════════════
Generated: {result.metadata.timestamp} | Duration: {result.metadata.duration_seconds}s
═══════════════════════════════════════════════════════════
"
```

---

## 7. Saving & Loading

### 7.1 Save Result

```
ALGORITHM: save_pipeline_result

INPUT: result, output_dir

1. # Create output directory
   dir.create(output_dir, recursive = TRUE, showWarnings = FALSE)

2. # Generate filename with timestamp
   timestamp = format(result.metadata.timestamp, "%Y%m%d_%H%M%S")
   base_name = "{output_dir}/optimization_{timestamp}"

3. # Save full result as RDS
   saveRDS(result, "{base_name}.rds")

4. # Save allocation as CSV
   write.csv(result.allocation.positions, "{base_name}_positions.csv")

5. # Save summary as JSON
   summary = extract_summary(result)
   jsonlite::write_json(summary, "{base_name}_summary.json")

6. LOG "Results saved to {output_dir}"

7. RETURN base_name
```

### 7.2 Load Result

```
ALGORITHM: load_pipeline_result

INPUT: filepath

1. IF endsWith(filepath, ".rds"):
     result = readRDS(filepath)
   ELSE:
     STOP "Unsupported file format"

2. # Validate structure
   IF !inherits(result, "optimization_pipeline_result"):
     STOP "Invalid pipeline result file"

3. RETURN result
```

---

## 8. Integration Points

### 8.1 Input: Market Snapshot

Required fields in snapshot:
- `regime`: Regime classification result
- `cross_asset`: Cross-asset context
- `miner_rankings`: Miner rankings (if using miners)
- `forecasts`: Time series forecasts
- `garch_forecasts`: GARCH volatility forecasts
- `market_data`: Price/return data for all assets

### 8.2 Output: To UI

The pipeline result is consumed by:
- Shiny dashboard (TRS-007)
- Report generator
- Order generation system

---

## 9. Performance Requirements

| Metric | Target |
|--------|--------|
| Total pipeline time | < 30s for 50 assets |
| Screening | < 5s |
| Signal building | < 3s |
| Covariance estimation | < 2s |
| Optimization | < 5s |
| Scenario analysis | < 2s |

---

## 10. Test Cases

### 10.1 Integration Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| PIP-IT-001 | Full pipeline with mock snapshot | Completes successfully |
| PIP-IT-002 | Pipeline with real snapshot | Produces valid allocation |
| PIP-IT-003 | Pipeline with empty universe | Fails gracefully |
| PIP-IT-004 | Pipeline with missing signals | Handles gracefully |
| PIP-IT-005 | Long-only mode | No short positions |
| PIP-IT-006 | Market-neutral mode | Net exposure ≈ 0 |
| PIP-IT-007 | Save and load result | Identical after round-trip |
| PIP-IT-008 | Multiple config profiles | Each produces valid result |

---

## 11. Acceptance Criteria

- [ ] All pipeline steps execute in sequence
- [ ] Error handling for each step
- [ ] Configuration-driven behavior
- [ ] Comprehensive logging
- [ ] Result saving and loading
- [ ] Performance targets met
- [ ] Integration with UI components
- [ ] Multiple config profiles supported

---

## 12. File Structure

```
R/portfolio/pipeline/
├── run_pipeline.R          # run_optimization_pipeline()
├── steps.R                 # Individual step functions
├── config.R                # Config loading
├── error_handling.R        # Recovery strategies
├── output.R                # Saving, loading, printing
└── profiles.R              # Config profiles

config/
├── pipeline.yml            # Default config
├── pipeline_conservative.yml
├── pipeline_aggressive.yml
└── pipeline_neutral.yml

tests/testthat/
└── test-pipeline.R
```

---

*End of Portfolio Optimization Pipeline TRS*
