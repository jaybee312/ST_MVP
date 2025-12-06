# Testing Requirements
## Technical Requirements Specification

**Document ID:** PO-TRS-009  
**Version:** 1.0  
**Component:** tests/

---

## 1. Overview

### 1.1 Purpose

Define comprehensive testing requirements for the portfolio optimization system including unit tests, integration tests, performance benchmarks, and acceptance criteria.

### 1.2 Testing Levels

| Level | Scope | Coverage Target |
|-------|-------|-----------------|
| Unit | Individual functions | > 85% |
| Integration | Component interactions | All critical paths |
| Performance | Speed benchmarks | All targets met |
| Acceptance | End-to-end validation | All criteria passed |

### 1.3 Testing Framework

- Framework: `testthat` (R)
- Coverage: `covr`
- Mocking: `mockery` or `testthat::local_mock`
- Performance: `bench` or `microbenchmark`

---

## 2. Test Data Requirements

### 2.1 Mock Snapshot

Create a consistent mock snapshot for testing:

```r
create_mock_snapshot <- function(
  n_miners = 10,
  n_days = 100,
  regime = "mixed",
  seed = 42
) {
  set.seed(seed)
  
  list(
    timestamp = Sys.time(),
    
    # Market data with returns
    market_data = list(
      BTC = generate_mock_prices("BTC", n_days),
      # ... miners
    ),
    
    # Regime classification
    regime = list(
      current_regime = regime,
      regime_confidence = 0.75,
      regime_probs = list(
        risk_on = 0.2,
        mixed = 0.5,
        risk_off = 0.2,
        stress = 0.1
      )
    ),
    
    # Forecasts
    forecasts = generate_mock_forecasts(symbols),
    
    # GARCH
    garch_forecasts = generate_mock_garch(symbols),
    
    # Miner rankings
    miner_rankings = generate_mock_rankings(n_miners),
    
    # Cross-asset
    cross_asset = list(
      backdrop = "neutral",
      backdrop_score = 0.5,
      btc_spy_corr = 0.4,
      btc_gold_corr = 0.1
    )
  )
}
```

### 2.2 Test Fixtures

| Fixture | Description | Location |
|---------|-------------|----------|
| `snapshot_normal` | Normal market conditions | `tests/fixtures/` |
| `snapshot_stress` | Stress regime | `tests/fixtures/` |
| `snapshot_minimal` | Minimum valid data | `tests/fixtures/` |
| `snapshot_missing` | Missing components | `tests/fixtures/` |
| `returns_matrix` | 100-day returns, 20 assets | `tests/fixtures/` |
| `cov_matrix_valid` | Valid covariance matrix | `tests/fixtures/` |
| `weights_equal` | Equal weight portfolio | `tests/fixtures/` |
| `weights_optimized` | Sample optimized weights | `tests/fixtures/` |

### 2.3 Fixture Generation

```r
# tests/fixtures/generate_fixtures.R

generate_all_fixtures <- function() {
  # Normal snapshot
  saveRDS(
    create_mock_snapshot(regime = "mixed"),
    "tests/fixtures/snapshot_normal.rds"
  )
  
  # Stress snapshot
  saveRDS(
    create_mock_snapshot(regime = "stress"),
    "tests/fixtures/snapshot_stress.rds"
  )
  
  # Returns matrix
  set.seed(123)
  returns <- matrix(
    rnorm(100 * 20, mean = 0.0005, sd = 0.02),
    nrow = 100, ncol = 20
  )
  colnames(returns) <- paste0("ASSET", 1:20)
  saveRDS(returns, "tests/fixtures/returns_matrix.rds")
  
  # Valid covariance
  cov_mat <- cov(returns)
  saveRDS(cov_mat, "tests/fixtures/cov_matrix_valid.rds")
}
```

---

## 3. Unit Tests by Component

### 3.1 Signal Stacking (TRS-001)

```r
# tests/testthat/test-signal-stacking.R

test_that("extract_asset_signals returns correct structure", {
  snapshot <- load_fixture("snapshot_normal")
  signals <- extract_asset_signals("BTC", snapshot, horizon_days = 20)
  
  expect_s3_class(signals, "asset_signals")
  expect_true("ts_forecast" %in% names(signals))
  expect_true("garch" %in% names(signals))
  expect_true("regime" %in% names(signals))
  expect_true("cross_asset" %in% names(signals))
  expect_true("score" %in% names(signals))
  expect_true("technical" %in% names(signals))
})

test_that("combine_signals produces valid expected return", {
  signals <- create_mock_signals()
  combined <- combine_signals(signals)
  
  expect_true(is.numeric(combined$expected_return))
  expect_true(combined$expected_return >= -1 && combined$expected_return <= 2)
})

test_that("combine_signals applies regime adjustment", {
  signals_risk_on <- create_mock_signals(regime = "risk_on")
  signals_stress <- create_mock_signals(regime = "stress")
  
  combined_on <- combine_signals(signals_risk_on)
  combined_stress <- combine_signals(signals_stress)
  
  # Crypto should have higher return in risk_on
  expect_gt(combined_on$expected_return, combined_stress$expected_return)
})

test_that("combine_signals handles missing components", {
  signals <- create_mock_signals()
  signals$ts_forecast <- NULL
  
  combined <- combine_signals(signals)
  
  expect_false(is.na(combined$expected_return))
  expect_true(sum(combined$return_weights) == 1)
})

test_that("short signal identified for negative return", {
  signals <- create_mock_signals(expected_return = -0.10)
  combined <- combine_signals(signals)
  
  expect_true(combined$short_signal$attractive)
  expect_gt(combined$short_signal$strength, 0)
})

test_that("build_signal_vectors creates valid vectors", {
  snapshot <- load_fixture("snapshot_normal")
  symbols <- c("BTC", "MARA", "RIOT", "GLD")
  
  vectors <- build_signal_vectors(symbols, snapshot, horizon_days = 20)
  
  expect_equal(length(vectors$mu), length(symbols))
  expect_equal(length(vectors$sigma), length(symbols))
  expect_true(all(vectors$sigma > 0))
})

test_that("regime sensitivity returns correct adjustments", {
  adj_crypto <- get_regime_sensitivity("BTC", "stress")
  adj_gold <- get_regime_sensitivity("GLD", "stress")
  
  expect_lt(adj_crypto$return_adjustment, 0)
  expect_gt(adj_gold$return_adjustment, 0)
  expect_equal(adj_crypto$vol_multiplier, 2.0)
})

test_that("weight normalization sums to 1", {
  signals <- create_mock_signals()
  combined <- combine_signals(signals)
  
  expect_equal(sum(combined$return_weights), 1, tolerance = 0.001)
})

test_that("direction probability is clamped", {
  signals <- create_mock_signals(direction_up = 1.0)
  combined <- combine_signals(signals)
  
  expect_lte(combined$direction_prob_up, 0.95)
  expect_gte(combined$direction_prob_down, 0.05)
})

test_that("volatility fallback to beta proxy works", {
  signals <- create_mock_signals()
  signals$garch <- NULL
  signals$score$beta <- 1.5
  
  combined <- combine_signals(signals)
  
  expect_equal(combined$vol_source, "beta_proxy")
  expect_true(combined$volatility > 0)
})

test_that("signal extraction under 50ms per asset", {
  snapshot <- load_fixture("snapshot_normal")
  
  timing <- bench::mark(
    extract_asset_signals("BTC", snapshot, 20),
    iterations = 10
  )
  
  expect_lt(median(timing$time), 0.05)  # 50ms
})
```

### 3.2 Covariance (TRS-002)

```r
# tests/testthat/test-covariance.R

test_that("sample covariance is positive definite", {
  returns <- load_fixture("returns_matrix")
  cov_result <- estimate_covariance(returns, method = "sample")
  
  eigenvalues <- eigen(cov_result$cov_matrix)$values
  expect_true(all(eigenvalues > 0))
})

test_that("shrinkage intensity is in [0, 1]", {
  returns <- load_fixture("returns_matrix")
  cov_result <- estimate_covariance(returns, method = "shrinkage")
  
  expect_gte(cov_result$shrinkage_intensity, 0)
  expect_lte(cov_result$shrinkage_intensity, 1)
})

test_that("EWMA with lambda=0.94 produces valid matrix", {
  returns <- load_fixture("returns_matrix")
  cov_result <- estimate_covariance(returns, method = "ewma", lambda = 0.94)
  
  expect_true(cov_result$is_positive_definite)
  expect_equal(nrow(cov_result$cov_matrix), ncol(returns))
})

test_that("regime adjustment increases correlations in stress", {
  returns <- load_fixture("returns_matrix")
  regime <- list(current_regime = "stress", regime_confidence = 0.8)
  
  base_cov <- estimate_covariance(returns, method = "shrinkage")
  regime_cov <- estimate_regime_covariance(returns, regime, method = "shrinkage")
  
  base_avg_cor <- mean(abs(cov2cor(base_cov$cov_matrix)[upper.tri(base_cov$cov_matrix)]))
  regime_avg_cor <- mean(abs(regime_cov$cor_matrix[upper.tri(regime_cov$cor_matrix)]))
  
  expect_gt(regime_avg_cor, base_avg_cor)
})

test_that("regime volatility multiplier applied correctly", {
  returns <- load_fixture("returns_matrix")
  regime_stress <- list(current_regime = "stress")
  regime_normal <- list(current_regime = "mixed")
  
  cov_stress <- estimate_regime_covariance(returns, regime_stress)
  cov_normal <- estimate_regime_covariance(returns, regime_normal)
  
  vol_stress <- sqrt(diag(cov_stress$cov_matrix))
  vol_normal <- sqrt(diag(cov_normal$cov_matrix))
  
  # Stress vols should be ~2x normal
  expect_equal(mean(vol_stress / vol_normal), 2.0, tolerance = 0.1)
})

test_that("nearest_positive_definite fixes non-PD matrix", {
  # Create non-PD matrix
  mat <- matrix(c(1, 0.9, 0.9, 0.9, 1, 0.9, 0.9, 0.9, 0.8), 3, 3)
  
  pd_mat <- nearest_positive_definite(mat)
  eigenvalues <- eigen(pd_mat)$values
  
  expect_true(all(eigenvalues > 0))
})

test_that("GARCH volatility override works", {
  cov_matrix <- load_fixture("cov_matrix_valid")
  garch_vols <- c(ASSET1 = 0.5, ASSET2 = 0.3)
  
  updated_cov <- apply_garch_volatilities(cov_matrix, garch_vols)
  
  expect_equal(sqrt(updated_cov["ASSET1", "ASSET1"]), 0.5, tolerance = 0.001)
  expect_equal(sqrt(updated_cov["ASSET2", "ASSET2"]), 0.3, tolerance = 0.001)
})

test_that("DCC falls back to shrinkage on failure", {
  # Small dataset that will cause DCC to fail
  returns <- matrix(rnorm(20), 10, 2)
  colnames(returns) <- c("A", "B")
  
  result <- estimate_covariance(returns, method = "dcc")
  
  expect_equal(result$method, "shrinkage")
})

test_that("covariance estimation handles NAs", {
  returns <- load_fixture("returns_matrix")
  returns[1:5, 1] <- NA
  
  cov_result <- estimate_covariance(returns, method = "shrinkage")
  
  expect_false(any(is.na(cov_result$cov_matrix)))
})

test_that("covariance estimation < 200ms for 50 assets", {
  returns <- matrix(rnorm(100 * 50), 100, 50)
  
  timing <- bench::mark(
    estimate_covariance(returns, method = "shrinkage"),
    iterations = 5
  )
  
  expect_lt(median(timing$time), 0.2)  # 200ms
})
```

### 3.3 Correlation (TRS-003)

```r
# tests/testthat/test-correlation.R

test_that("average correlation of identity matrix is 0", {
  cor_matrix <- diag(5)
  
  avg_cor <- calculate_average_correlation(cor_matrix)
  
  expect_equal(avg_cor, 0)
})

test_that("average correlation of all-ones matrix is 1", {
  cor_matrix <- matrix(1, 5, 5)
  
  avg_cor <- calculate_average_correlation(cor_matrix)
  
  expect_equal(avg_cor, 1)
})

test_that("diversification ratio equals sqrt(N) for uncorrelated equal weight", {
  n <- 5
  weights <- rep(1/n, n)
  cov_matrix <- diag(rep(0.04, n))  # 20% vol each
  
  dr <- calculate_diversification_ratio(weights, cov_matrix)
  
  expect_equal(dr, sqrt(n), tolerance = 0.01)
})

test_that("diversification ratio equals 1 for perfectly correlated", {
  n <- 5
  weights <- rep(1/n, n)
  cor_matrix <- matrix(1, n, n)
  vols <- rep(0.2, n)
  cov_matrix <- diag(vols) %*% cor_matrix %*% diag(vols)
  
  dr <- calculate_diversification_ratio(weights, cov_matrix)
  
  expect_equal(dr, 1, tolerance = 0.01)
})

test_that("effective N equals N for equal weights", {
  n <- 10
  weights <- rep(1/n, n)
  
  eff_n <- calculate_effective_n(weights)
  
  expect_equal(eff_n, n)
})

test_that("effective N equals 1 for single position", {
  weights <- c(1, 0, 0, 0, 0)
  
  eff_n <- calculate_effective_n(weights)
  
  expect_equal(eff_n, 1)
})

test_that("correlation filter removes lower-scored of pair", {
  candidates <- c("A", "B", "C")
  scores <- c(A = 80, B = 60, C = 70)
  # A and B are highly correlated
  cor_matrix <- matrix(c(1, 0.9, 0.3, 0.9, 1, 0.2, 0.3, 0.2, 1), 3, 3)
  rownames(cor_matrix) <- colnames(cor_matrix) <- candidates
  
  result <- filter_by_correlation(candidates, cor_matrix, scores, max_correlation = 0.85)
  
  expect_true("A" %in% result$passed)
  expect_true("B" %in% result$removed)
  expect_true("C" %in% result$passed)
})

test_that("correlation penalty is 0 when constraints satisfied", {
  weights <- rep(0.1, 10)
  cor_matrix <- diag(10) + 0.3 * (matrix(1, 10, 10) - diag(10))
  cov_matrix <- diag(rep(0.04, 10)) %*% cor_matrix %*% diag(rep(0.04, 10))
  
  constraints <- list(
    max_avg_correlation = 0.5,
    min_diversification_ratio = 1.0
  )
  
  penalty <- correlation_penalty(weights, cor_matrix, cov_matrix, constraints)
  
  expect_equal(penalty, 0)
})

test_that("correlation penalty > 0 when constraint violated", {
  weights <- rep(0.1, 10)
  cor_matrix <- matrix(0.8, 10, 10)
  diag(cor_matrix) <- 1
  cov_matrix <- diag(rep(0.04, 10)) %*% cor_matrix %*% diag(rep(0.04, 10))
  
  constraints <- list(max_avg_correlation = 0.5)
  
  penalty <- correlation_penalty(weights, cor_matrix, cov_matrix, constraints)
  
  expect_gt(penalty, 0)
})

test_that("correlation metrics handle single position", {
  weights <- c(1, 0, 0)
  cor_matrix <- matrix(c(1, 0.5, 0.3, 0.5, 1, 0.4, 0.3, 0.4, 1), 3, 3)
  cov_matrix <- cor_matrix * 0.04
  
  metrics <- calculate_correlation_metrics(weights, cor_matrix, cov_matrix)
  
  expect_true(is.na(metrics$avg_correlation) || metrics$n_active_positions == 1)
})

test_that("correlation metrics filter zero weights", {
  weights <- c(0.5, 0.5, 0, 0, 0)
  cor_matrix <- diag(5)
  cov_matrix <- diag(5) * 0.04
  
  metrics <- calculate_correlation_metrics(weights, cor_matrix, cov_matrix)
  
  expect_equal(metrics$n_active_positions, 2)
})
```

### 3.4 Optimizer (TRS-004)

```r
# tests/testthat/test-optimizer.R

test_that("long-only optimization produces non-negative weights", {
  spec <- create_mock_spec(allow_short = FALSE)
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  expect_true(all(result$weights >= 0))
})

test_that("long/short optimization can produce negative weights", {
  spec <- create_mock_spec(allow_short = TRUE)
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  # Should have at least one short if short candidates exist
  expect_true(any(result$weights < 0) || !any(spec$short_attractive))
})

test_that("gross exposure constraint satisfied", {
  spec <- create_mock_spec(gross_exposure = 1.3)
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  actual_gross <- sum(abs(result$weights))
  
  expect_lte(actual_gross, 1.31)  # 1% tolerance
})

test_that("net exposure constraint satisfied", {
  spec <- create_mock_spec(net_exposure_range = c(0.5, 1.0))
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  actual_net <- sum(result$weights)
  
  expect_gte(actual_net, 0.49)
  expect_lte(actual_net, 1.01)
})

test_that("position limits respected", {
  spec <- create_mock_spec(max_long = 0.15, max_short = 0.10)
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  expect_true(all(result$weights <= 0.151))
  expect_true(all(result$weights >= -0.101))
})

test_that("max_sharpe improves on equal weight", {
  spec <- create_mock_spec()
  
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  # Calculate equal weight Sharpe
  n <- spec$n_assets
  equal_weights <- rep(1/n, n)
  equal_return <- sum(equal_weights * spec$expected_returns)
  equal_vol <- sqrt(t(equal_weights) %*% spec$cov_matrix %*% equal_weights)
  equal_sharpe <- (equal_return - 0.05) / equal_vol
  
  expect_gte(result$metrics$sharpe_ratio, equal_sharpe - 0.01)
})

test_that("min_variance minimizes variance", {
  spec <- create_mock_spec()
  
  result <- optimize_long_short(spec, objective = "min_variance")
  
  # Variance should be low
  expect_lt(result$metrics$volatility, 30)  # Reasonable bound
})

test_that("risk_parity produces equal risk contributions", {
  spec <- create_mock_spec(allow_short = FALSE)
  
  result <- optimize_long_short(spec, objective = "risk_parity")
  
  # Calculate risk contributions
  port_vol <- result$metrics$volatility / 100
  marginal <- (spec$cov_matrix %*% result$weights) / port_vol
  risk_contrib <- result$weights * marginal
  risk_pct <- risk_contrib / sum(risk_contrib)
  
  # Should be approximately equal for active positions
  active <- result$weights > 0.01
  active_risk <- risk_pct[active]
  expect_lt(sd(active_risk), 0.1)  # Low dispersion
})

test_that("group constraints satisfied", {
  spec <- create_mock_spec()
  spec$group_constraints <- list(
    crypto = list(min_weight = 0.0, max_weight = 0.25, enabled = TRUE)
  )
  
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  crypto_weight <- sum(result$weights[spec$groups == "crypto"])
  expect_lte(crypto_weight, 0.26)
})

test_that("optimizer handles infeasible constraints gracefully", {
  spec <- create_mock_spec()
  # Set impossible constraints
  spec$long_short$net_exposure_min <- 2.0
  spec$long_short$net_exposure_max <- 2.5
  spec$long_short$gross_exposure <- 1.0
  
  result <- optimize_long_short(spec, objective = "max_sharpe")
  
  expect_false(result$solver_status == "optimal")
})

test_that("separate_long_short correctly splits weights", {
  weights <- c(A = 0.4, B = 0.3, C = -0.2, D = -0.1, E = 0.001)
  
  split <- separate_long_short(weights)
  
  expect_equal(length(split$long$symbols), 2)
  expect_equal(length(split$short$symbols), 2)
  expect_equal(sum(split$long$weights), 0.7, tolerance = 0.01)
  expect_equal(sum(split$short$weights), 0.3, tolerance = 0.01)
})

test_that("transaction costs calculated correctly", {
  current <- c(A = 0.3, B = 0.3, C = 0.4)
  target <- c(A = 0.4, B = 0.2, C = 0.4)
  capital <- 100000
  costs <- list(buy_rate = 0.001, sell_rate = 0.001)
  
  result <- estimate_transaction_costs(current, target, capital, costs)
  
  # Buys: A increases by 0.1 × 100k = 10k
  # Sells: B decreases by 0.1 × 100k = 10k
  expect_equal(result$buy_costs, 10, tolerance = 1)
  expect_equal(result$sell_costs, 10, tolerance = 1)
  expect_equal(result$turnover, 0.1)
})

test_that("optimization completes in < 5s for 30 assets", {
  spec <- create_mock_spec(n_assets = 30)
  
  timing <- bench::mark(
    optimize_long_short(spec, objective = "max_sharpe"),
    iterations = 3
  )
  
  expect_lt(median(timing$time), 5)
})
```

### 3.5 Screening (TRS-005)

```r
# tests/testthat/test-screening.R

test_that("data quality filter removes low score", {
  candidates <- c("A", "B", "C")
  snapshot <- create_mock_snapshot()
  snapshot$data_quality <- list(A = 95, B = 80, C = 90)
  
  result <- filter_by_data_quality(
    candidates, snapshot, 
    config = list(min_score = 90)
  )
  
  expect_true("B" %in% result$removed)
  expect_true("A" %in% result$passed)
})

test_that("liquidity filter removes low volume", {
  candidates <- c("A", "B")
  snapshot <- create_mock_snapshot()
  snapshot$liquidity <- list(
    A = list(avg_volume_usd = 200000),
    B = list(avg_volume_usd = 50000)
  )
  
  result <- filter_by_liquidity(
    candidates, snapshot,
    config = list(min_volume = 100000)
  )
  
  expect_true("B" %in% result$removed)
})

test_that("liquidity filter passes when data unavailable", {
  candidates <- c("A", "B")
  snapshot <- create_mock_snapshot()
  snapshot$liquidity <- list(A = list(avg_volume_usd = 200000))
  
  result <- filter_by_liquidity(
    candidates, snapshot,
    config = list(min_volume = 100000, skip_if_unavailable = TRUE)
  )
  
  expect_true("B" %in% result$passed)
})

test_that("signal filter removes low confidence", {
  candidates <- c("A", "B")
  snapshot <- create_mock_snapshot()
  
  result <- filter_by_signal_strength(
    candidates, snapshot,
    config = list(min_score = 50, min_confidence = 0.5)
  )
  
  # Check that filtering occurred based on config
  expect_true(is.list(result))
})

test_that("ranking orders by composite score", {
  candidates <- c("A", "B", "C")
  snapshot <- create_mock_snapshot()
  
  result <- rank_candidates(
    candidates, snapshot,
    config = list(max_candidates = 2)
  )
  
  expect_equal(length(result$top_n), 2)
  expect_equal(result$rankings[[1]]$rank, 1)
})

test_that("short candidates identified correctly", {
  snapshot <- create_mock_snapshot()
  # Set up negative expected returns for some assets
  
  result <- identify_short_candidates(
    c("A", "B", "C"), snapshot,
    config = list(max_candidates = 10, min_negative_return = -0.05)
  )
  
  expect_true(is.list(result))
  expect_true("symbols" %in% names(result))
})

test_that("full pipeline executes", {
  snapshot <- load_fixture("snapshot_normal")
  universe <- c("BTC", "MARA", "RIOT", "GLD", "SPY")
  
  result <- screen_universe(universe, snapshot, config = list())
  
  expect_s3_class(result, "screening_result")
  expect_true("long_candidates" %in% names(result))
  expect_true("short_candidates" %in% names(result))
})

test_that("screening handles empty universe", {
  snapshot <- load_fixture("snapshot_normal")
  
  result <- screen_universe(c(), snapshot, config = list())
  
  expect_equal(length(result$all_candidates), 0)
})

test_that("screening < 5s for 100 assets", {
  snapshot <- create_mock_snapshot(n_assets = 100)
  universe <- paste0("ASSET", 1:100)
  
  timing <- bench::mark(
    screen_universe(universe, snapshot, config = list()),
    iterations = 3
  )
  
  expect_lt(median(timing$time), 5)
})
```

### 3.6 Pipeline (TRS-006)

```r
# tests/testthat/test-pipeline.R

test_that("full pipeline executes successfully", {
  snapshot <- load_fixture("snapshot_normal")
  config <- load_config("config/pipeline.yml")
  
  result <- run_optimization_pipeline(snapshot, config)
  
  expect_s3_class(result, "optimization_pipeline_result")
  expect_true("allocation" %in% names(result))
  expect_true("metrics" %in% names(result))
})

test_that("pipeline produces valid allocation", {
  snapshot <- load_fixture("snapshot_normal")
  
  result <- run_optimization_pipeline(snapshot)
  
  expect_true(sum(abs(result$optimization$weights)) > 0)
  expect_true(result$allocation$capital > 0)
})

test_that("pipeline handles missing signals gracefully", {
  snapshot <- load_fixture("snapshot_normal")
  snapshot$forecasts <- NULL
  
  result <- run_optimization_pipeline(snapshot)
  
  # Should still produce result, possibly with warnings
expect_s3_class(result, "optimization_pipeline_result")
})

test_that("pipeline with long-only mode", {
  snapshot <- load_fixture("snapshot_normal")
  config <- list(allow_short = FALSE)
  
  result <- run_optimization_pipeline(snapshot, config)
  
  expect_true(all(result$optimization$weights >= 0))
})

test_that("pipeline with market neutral mode", {
  snapshot <- load_fixture("snapshot_normal")
  config <- list(
    allow_short = TRUE,
    long_short = list(
      net_exposure_min = -0.1,
      net_exposure_max = 0.1
    )
  )
  
  result <- run_optimization_pipeline(snapshot, config)
  
  net <- sum(result$optimization$weights)
  expect_gte(net, -0.15)
  expect_lte(net, 0.15)
})

test_that("pipeline saves and loads result", {
  snapshot <- load_fixture("snapshot_normal")
  result <- run_optimization_pipeline(snapshot)
  
  temp_dir <- tempdir()
  save_path <- save_pipeline_result(result, temp_dir)
  loaded <- load_pipeline_result(paste0(save_path, ".rds"))
  
  expect_equal(result$metrics$sharpe_ratio, loaded$metrics$sharpe_ratio)
})

test_that("pipeline < 30s total", {
  snapshot <- load_fixture("snapshot_normal")
  
  timing <- bench::mark(
    run_optimization_pipeline(snapshot),
    iterations = 1
  )
  
  expect_lt(timing$time, 30)
})
```

---

## 4. Integration Tests

### 4.1 Component Integration

```r
# tests/testthat/test-integration.R

test_that("signals → optimization flow works", {
  snapshot <- load_fixture("snapshot_normal")
  
  # Step 1: Build signals
  symbols <- c("BTC", "MARA", "RIOT", "GLD")
  signal_vectors <- build_signal_vectors(symbols, snapshot, 20)
  
  # Step 2: Estimate covariance
  returns <- get_returns_for_symbols(snapshot, symbols)
  cov_result <- estimate_regime_covariance(returns, snapshot$regime)
  
  # Step 3: Create spec
  spec <- new_long_short_spec(
    symbols = symbols,
    returns = returns,
    signal_vectors = signal_vectors,
    cov_matrix = cov_result$cov_matrix
  )
  
  # Step 4: Optimize
  result <- optimize_long_short(spec, "max_sharpe")
  
  expect_equal(length(result$weights), 4)
  expect_true(result$solver_status %in% c("optimal", "suboptimal"))
})

test_that("screening → optimization flow works", {
  snapshot <- load_fixture("snapshot_normal")
  universe <- c("BTC", "MARA", "RIOT", "CLSK", "GLD", "SPY")
  
  # Screen
  screened <- screen_universe(universe, snapshot)
  
  # Build signals for screened candidates
  signals <- build_signal_vectors(screened$all_candidates, snapshot, 20)
  
  # Should have valid signals
  expect_true(length(signals$mu) > 0)
  expect_false(any(is.na(signals$mu)))
})

test_that("optimization → UI data flow works", {
  snapshot <- load_fixture("snapshot_normal")
  result <- run_optimization_pipeline(snapshot)
  
  # Extract data for UI
  positions <- result$allocation$positions
  metrics <- result$metrics
  scenarios <- result$scenarios
  
  # Verify structure
  expect_true("symbol" %in% names(positions))
  expect_true("sharpe_ratio" %in% names(metrics))
  expect_true("expected_return" %in% names(scenarios))
})
```

---

## 5. Performance Benchmarks

### 5.1 Benchmark Suite

```r
# tests/bench/benchmarks.R

run_benchmarks <- function() {
  results <- list()
  
  # Signal stacking
  results$signal_extraction <- bench::mark(
    extract_asset_signals("BTC", snapshot, 20),
    iterations = 20
  )
  
  # Covariance (50 assets)
  returns_50 <- matrix(rnorm(100 * 50), 100, 50)
  results$covariance_50 <- bench::mark(
    estimate_covariance(returns_50, "shrinkage"),
    iterations = 10
  )
  
  # Optimization (30 assets)
  spec_30 <- create_mock_spec(n_assets = 30)
  results$optimization_30 <- bench::mark(
    optimize_long_short(spec_30, "max_sharpe"),
    iterations = 5
  )
  
  # Full pipeline
  results$full_pipeline <- bench::mark(
    run_optimization_pipeline(snapshot),
    iterations = 3
  )
  
  return(results)
}
```

### 5.2 Performance Targets

| Operation | Target | Benchmark |
|-----------|--------|-----------|
| Signal extraction (1 asset) | < 50ms | `bench_signal` |
| Covariance (50 assets) | < 200ms | `bench_cov` |
| Optimization (30 assets) | < 5s | `bench_opt` |
| Full pipeline | < 30s | `bench_pipeline` |
| Chart rendering | < 500ms | `bench_charts` |

---

## 6. Acceptance Tests

### 6.1 Functional Acceptance

```r
# tests/acceptance/test-acceptance.R

test_that("ACC-01: Pipeline produces valid portfolio", {
  snapshot <- load_real_snapshot()  # Use production-like data
  result <- run_optimization_pipeline(snapshot)
  
  # Weights sum correctly
  expect_equal(sum(result$optimization$weights), result$metrics$net_exposure / 100, tolerance = 0.01)
  
  # Gross exposure within bounds
  expect_lte(result$metrics$gross_exposure, 135)
  
  # Has reasonable number of positions
  expect_gte(result$metrics$n_long + result$metrics$n_short, 5)
  expect_lte(result$metrics$n_long + result$metrics$n_short, 25)
})

test_that("ACC-02: Sharpe ratio is positive", {
  snapshot <- load_fixture("snapshot_normal")
  result <- run_optimization_pipeline(snapshot)
  
  expect_gt(result$metrics$sharpe_ratio, 0)
})

test_that("ACC-03: Diversification achieved", {
  snapshot <- load_fixture("snapshot_normal")
  result <- run_optimization_pipeline(snapshot)
  
  expect_gt(result$metrics$diversification_ratio, 1.0)
  expect_lt(result$metrics$avg_correlation, 0.7)
})

test_that("ACC-04: All constraints satisfied", {
  snapshot <- load_fixture("snapshot_normal")
  config <- get_default_config()
  result <- run_optimization_pipeline(snapshot, config)
  
  expect_true(result$validation$valid)
  expect_equal(length(result$validation$violations), 0)
})

test_that("ACC-05: Scenario analysis complete", {
  snapshot <- load_fixture("snapshot_normal")
  result <- run_optimization_pipeline(snapshot)
  
  expect_true(!is.null(result$scenarios))
  expect_true(!is.na(result$scenarios$expected_return))
  expect_true(!is.null(result$scenarios$best_case))
  expect_true(!is.null(result$scenarios$worst_case))
})
```

---

## 7. Test Coverage Requirements

### 7.1 Minimum Coverage by Component

| Component | Line Coverage | Branch Coverage |
|-----------|---------------|-----------------|
| signal_stacking | 85% | 80% |
| covariance | 85% | 80% |
| correlation | 85% | 80% |
| optimizer | 80% | 75% |
| screening | 85% | 80% |
| pipeline | 80% | 75% |
| ui | 70% | 60% |

### 7.2 Coverage Reporting

```r
# Generate coverage report
library(covr)

coverage <- package_coverage(
  type = "tests",
  line_exclusions = list(
    "R/portfolio/ui/"  # Lower coverage acceptable for UI
  )
)

report(coverage, file = "coverage-report.html")

# Check threshold
if (percent_coverage(coverage) < 80) {
  stop("Coverage below 80%")
}
```

---

## 8. Test Organization

### 8.1 Directory Structure

```
tests/
├── testthat/
│   ├── setup.R                 # Test setup and fixtures
│   ├── helper-mocks.R          # Mock creation functions
│   ├── test-signal-stacking.R
│   ├── test-covariance.R
│   ├── test-correlation.R
│   ├── test-optimizer.R
│   ├── test-screening.R
│   ├── test-pipeline.R
│   ├── test-integration.R
│   └── test-ui.R
│
├── fixtures/
│   ├── snapshot_normal.rds
│   ├── snapshot_stress.rds
│   ├── returns_matrix.rds
│   └── cov_matrix_valid.rds
│
├── bench/
│   ├── benchmarks.R
│   └── results/
│
└── acceptance/
    └── test-acceptance.R
```

### 8.2 Running Tests

```r
# Run all tests
devtools::test()

# Run specific test file
testthat::test_file("tests/testthat/test-optimizer.R")

# Run with coverage
covr::package_coverage()

# Run benchmarks
source("tests/bench/benchmarks.R")
run_benchmarks()
```

---

## 9. Continuous Integration

### 9.1 CI Configuration

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      
      - uses: r-lib/actions/setup-r@v2
      
      - name: Install dependencies
        run: |
          install.packages(c("testthat", "covr", "bench"))
          # Install package dependencies
        shell: Rscript {0}
        
      - name: Run tests
        run: devtools::test()
        shell: Rscript {0}
        
      - name: Check coverage
        run: |
          cov <- covr::package_coverage()
          if (covr::percent_coverage(cov) < 80) {
            stop("Coverage below threshold")
          }
        shell: Rscript {0}
```

---

## 10. Acceptance Checklist

### Pre-Release

- [ ] All unit tests passing
- [ ] Coverage > 80%
- [ ] All integration tests passing
- [ ] Performance benchmarks met
- [ ] Acceptance tests passing
- [ ] No critical/high severity issues

### Test Documentation

- [ ] Test cases documented
- [ ] Fixtures documented
- [ ] Coverage report generated
- [ ] Performance results recorded

---

*End of Testing Requirements TRS*
