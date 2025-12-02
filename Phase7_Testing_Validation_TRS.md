# Phase 7: Testing & Validation
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 8-9  
**Status:** Specification Complete  
**Dependencies:** Phase 1-6 (All implementation phases)

---

## 1. Executive Summary

Phase 7 establishes comprehensive testing and validation infrastructure to ensure system reliability, accuracy, and performance. This phase implements unit tests, integration tests, backtesting frameworks, and accuracy validation pipelines that verify the trading system performs as specified.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Unit test coverage | >80% code coverage | P0 |
| Integration tests | All pipelines pass | P0 |
| Backtesting framework | Historical validation | P0 |
| Accuracy tracking | Regime/forecast accuracy logged | P1 |
| Performance benchmarks | All targets met | P1 |
| Stress testing | Handles edge cases | P1 |

---

## 2. Testing Strategy

### 2.1 Test Pyramid

```
                    /\
                   /  \
                  / E2E \        <- End-to-End (5%)
                 /________\
                /          \
               / Integration \   <- Integration (20%)
              /______________\
             /                \
            /    Unit Tests    \ <- Unit (75%)
           /____________________\
```

### 2.2 Test Categories

| Category | Scope | Tools | Count Target |
|----------|-------|-------|--------------|
| Unit | Individual functions | testthat | 200+ tests |
| Integration | Module interactions | testthat | 50+ tests |
| End-to-End | Full snapshot flow | testthat + manual | 20+ tests |
| Performance | Timing benchmarks | bench | 30+ benchmarks |
| Accuracy | Prediction validation | custom | Continuous |

---

## 3. Unit Testing Framework

### 3.1 Test Organization

```r
# tests/testthat.R
library(testthat)
library(TradingSystem)

test_check("TradingSystem")
```

```
tests/
├── testthat/
│   ├── setup.R                    # Test setup and fixtures
│   ├── helper-mocks.R             # Mock data generators
│   │
│   ├── test-config.R              # Phase 1: Configuration
│   ├── test-logging.R             # Phase 1: Logging
│   ├── test-error-handling.R      # Phase 1: Error handling
│   │
│   ├── test-data-fetch.R          # Phase 2: Data fetching
│   ├── test-data-validation.R     # Phase 2: Data validation
│   ├── test-data-cache.R          # Phase 2: Caching
│   │
│   ├── test-regime.R              # Phase 3: Regime classification
│   ├── test-cross-asset.R         # Phase 3: Cross-asset analysis
│   ├── test-btc-ta.R              # Phase 3: Technical analysis
│   ├── test-forecasting.R         # Phase 3: Time series forecasting
│   │
│   ├── test-beta.R                # Phase 4: Beta calculation
│   ├── test-correlation.R         # Phase 4: Correlation analysis
│   ├── test-scenarios.R           # Phase 4: Scenario analysis
│   ├── test-miner-ranking.R       # Phase 4: Miner ranking
│   │
│   ├── test-posture.R             # Phase 5: Posture decision
│   ├── test-sizing.R              # Phase 5: Position sizing
│   ├── test-risk.R                # Phase 5: Risk assessment
│   │
│   ├── test-report.R              # Phase 6: Report generation
│   ├── test-visualizations.R      # Phase 6: Chart generation
│   │
│   └── test-integration.R         # Integration tests
│
└── benchmarks/
    ├── bench-data-load.R
    ├── bench-analysis.R
    └── bench-report.R
```

### 3.2 Mock Data Generators

```r
# tests/testthat/helper-mocks.R

#' Generate mock OHLCV price data
#' @param n Number of bars
#' @param start_price Starting price
#' @param volatility Daily volatility (as decimal)
#' @param trend Drift direction ("up", "down", "flat")
#' @return xts object with OHLCV data
create_mock_price_data <- function(n = 100,
                                    start_price = 100,
                                    volatility = 0.02,
                                    trend = "flat") {
  
  # Set seed for reproducibility in tests
  set.seed(42)
  
  # Drift based on trend
  drift <- switch(trend,
    "up" = 0.001,
    "down" = -0.001,
    "flat" = 0,
    0
  )
  
  # Generate returns
  returns <- rnorm(n, mean = drift, sd = volatility)
  
  # Generate prices
  log_prices <- cumsum(c(log(start_price), returns))
  close_prices <- exp(log_prices)
  
  # Generate OHLC from close
  intraday_vol <- volatility * 0.5
  
  high <- close_prices * (1 + abs(rnorm(n + 1, 0, intraday_vol)))
  low <- close_prices * (1 - abs(rnorm(n + 1, 0, intraday_vol)))
  open <- c(start_price, close_prices[1:n])
  
  # Ensure OHLC consistency
  high <- pmax(high, open, close_prices)
  low <- pmin(low, open, close_prices)
  
  # Generate volume
  volume <- abs(rnorm(n + 1, mean = 1000000, sd = 200000))
  
  # Create xts
  dates <- seq(Sys.Date() - n, Sys.Date(), by = "day")
  
  data <- xts::xts(
    data.frame(
      Open = open,
      High = high,
      Low = low,
      Close = close_prices,
      Volume = volume,
      Adjusted = close_prices
    ),
    order.by = dates
  )
  
  data
}

#' Create mock price_series object
#' @param ticker Symbol
#' @param asset_class Asset class
#' @param ... Arguments passed to create_mock_price_data
#' @return price_series object
create_mock_price_series <- function(ticker = "TEST",
                                      asset_class = "equity",
                                      ...) {
  data <- create_mock_price_data(...)
  
  new_price_series(
    data = data,
    instrument = list(
      ticker = ticker,
      asset_class = asset_class
    ),
    source = "mock"
  )
}

#' Create mock market data bundle
#' @return List of price_series for all core instruments
create_mock_market_data <- function() {
  list(
    btc_daily = create_mock_price_series("BTC-USD", "crypto", 
                                          start_price = 90000, volatility = 0.03),
    btc_4h = create_mock_price_series("BTC-USD-4H", "crypto",
                                       n = 500, start_price = 90000, volatility = 0.015),
    btc_1h = create_mock_price_series("BTC-USD-1H", "crypto",
                                       n = 1000, start_price = 90000, volatility = 0.008),
    spy = create_mock_price_series("SPY", "equity",
                                    start_price = 550, volatility = 0.012),
    vix = create_mock_price_series("^VIX", "index",
                                    start_price = 18, volatility = 0.05),
    dxy = create_mock_price_series("DX-Y.NYB", "fx",
                                    start_price = 104, volatility = 0.005),
    us10y = create_mock_price_series("^TNX", "rates",
                                      start_price = 4.5, volatility = 0.02),
    gold = create_mock_price_series("GC=F", "commodity",
                                     start_price = 2000, volatility = 0.01),
    silver = create_mock_price_series("SI=F", "commodity",
                                       start_price = 28, volatility = 0.02)
  )
}

#' Create mock miner data
#' @param tickers Vector of ticker symbols
#' @return List of price_series for miners
create_mock_miner_data <- function(tickers = c("MARA", "RIOT", "MSTR", "CLSK")) {
  
  btc_returns <- diff(log(create_mock_price_data(100, 90000, 0.03)[, "Close"]))
  
  lapply(setNames(tickers, tickers), function(ticker) {
    # Beta varies by miner
    beta <- switch(ticker,
      "MSTR" = 2.0,
      "MARA" = 1.8,
      "RIOT" = 1.6,
      "CLSK" = 1.7,
      1.5
    )
    
    start_price <- switch(ticker,
      "MSTR" = 350,
      "MARA" = 25,
      "RIOT" = 15,
      "CLSK" = 18,
      20
    )
    
    # Generate correlated returns
    idio_vol <- 0.03
    miner_returns <- beta * btc_returns + rnorm(length(btc_returns), 0, idio_vol)
    
    log_prices <- cumsum(c(log(start_price), miner_returns))
    close_prices <- exp(log_prices)
    
    data <- xts::xts(
      data.frame(
        Open = close_prices,
        High = close_prices * 1.02,
        Low = close_prices * 0.98,
        Close = close_prices,
        Volume = abs(rnorm(length(close_prices), 5000000, 1000000))
      ),
      order.by = seq(Sys.Date() - length(close_prices) + 1, Sys.Date(), by = "day")
    )
    
    new_price_series(
      data = data,
      instrument = list(
        ticker = ticker,
        asset_class = "equity",
        metadata = list(category = "btc_miner")
      ),
      source = "mock"
    )
  })
}

#' Create mock regime for testing
#' @param regime_type One of "risk_on", "mixed", "risk_off", "stress"
#' @return Regime classification object
create_mock_regime <- function(regime_type = "mixed") {
  
  confidence <- sample(c("high", "medium", "low"), 1)
  
  list(
    regime = regime_type,
    confidence = confidence,
    confidence_score = switch(confidence,
      "high" = runif(1, 75, 95),
      "medium" = runif(1, 50, 75),
      "low" = runif(1, 30, 50),
      50
    ),
    regime_scores = list(
      risk_on = if (regime_type == "risk_on") 60 else runif(1, 10, 40),
      mixed = if (regime_type == "mixed") 60 else runif(1, 10, 40),
      risk_off = if (regime_type == "risk_off") 60 else runif(1, 10, 40),
      stress = if (regime_type == "stress") 60 else runif(1, 0, 20)
    ),
    timestamp = Sys.time()
  )
}

#' Create mock cross-asset context
#' @param backdrop One of "supportive", "neutral", "fighting"
#' @return Cross-asset context object
create_mock_cross_asset <- function(backdrop = "neutral") {
  
  signal <- switch(backdrop,
    "supportive" = "supportive",
    "fighting" = "fighting",
    "neutral"
  )
  
  list(
    spy = list(available = TRUE, trend = "uptrend", signal = signal, momentum_5d = 1.5),
    vix = list(available = TRUE, current = 18, signal = signal),
    dxy = list(available = TRUE, trend = "sideways", signal = signal, vs_sma20 = -0.5),
    us10y = list(available = TRUE, current = 4.5, signal = signal),
    gold = list(available = TRUE, trend = "uptrend", signal = "strong"),
    silver = list(available = TRUE, trend = "uptrend", signal = "strong"),
    overall = backdrop,
    correlations = list(
      available = TRUE,
      btc_spy = 0.45,
      btc_gold = 0.20,
      average_correlation = 0.35,
      correlation_regime = "moderate_correlation"
    )
  )
}

#' Create mock BTC TA results
#' @param trend Daily trend
#' @param structure 4H structure
#' @return BTC TA object
create_mock_btc_ta <- function(trend = "uptrend", structure = "uptrend") {
  
  list(
    daily = list(
      trend = trend,
      sma20 = 88000,
      sma50 = 85000,
      rsi = 55
    ),
    h4 = list(
      structure = structure,
      sweep = NULL,
      rsi = 52,
      macd_bullish = TRUE
    ),
    h1 = list(
      trend = "sideways"
    ),
    ema_state = list(
      state = switch(trend,
        "uptrend" = "bull",
        "downtrend" = "bear",
        "mixed"
      )
    ),
    key_levels = list(
      support = c(88000, 85000),
      resistance = c(95000, 100000),
      daily_support = 85000,
      daily_resistance = 100000,
      h4_support = 88000,
      h4_resistance = 95000
    )
  )
}
```

### 3.3 Unit Test Examples

```r
# tests/testthat/test-regime.R

test_that("classify_regime returns valid regime", {
  market_data <- create_mock_market_data()
  
  result <- classify_regime(market_data)
  
  expect_true(result$regime %in% c("risk_on", "mixed", "risk_off", "stress"))
})

test_that("classify_regime confidence is valid", {
  market_data <- create_mock_market_data()
  
  result <- classify_regime(market_data)
  
  expect_true(result$confidence %in% c("high", "medium", "low", "very_low"))
  expect_gte(result$confidence_score, 0)
  expect_lte(result$confidence_score, 100)
})

test_that("classify_regime handles missing VIX gracefully", {
  market_data <- create_mock_market_data()
  market_data$vix <- NULL
  
  result <- classify_regime(market_data)
  
  expect_true(!is.null(result$regime))
})

test_that("classify_regime produces consistent results", {
  set.seed(42)
  market_data <- create_mock_market_data()
  
  result1 <- classify_regime(market_data)
  result2 <- classify_regime(market_data)
  
  expect_equal(result1$regime, result2$regime)
})

# tests/testthat/test-posture.R

test_that("posture_decision returns valid posture", {
  regime <- create_mock_regime("risk_on")
  cross_asset <- create_mock_cross_asset("supportive")
  btc_ta <- create_mock_btc_ta("uptrend")
  
  result <- posture_decision(regime, cross_asset, btc_ta)
  
  expect_true(result$posture %in% c("aggressive_long", "light_long", 
                                     "scalp_only", "defensive", "wait"))
})

test_that("posture_decision has valid confidence", {
  regime <- create_mock_regime()
  cross_asset <- create_mock_cross_asset()
  btc_ta <- create_mock_btc_ta()
  
  result <- posture_decision(regime, cross_asset, btc_ta)
  
  expect_true(result$confidence %in% c("high", "medium", "low", "very_low"))
})

test_that("posture_decision generates reasons", {
  regime <- create_mock_regime()
  cross_asset <- create_mock_cross_asset()
  btc_ta <- create_mock_btc_ta()
  
  result <- posture_decision(regime, cross_asset, btc_ta)
  
  expect_true(length(result$reasons) >= 3)
})

test_that("risk_on regime favors aggressive_long", {
  regime <- create_mock_regime("risk_on")
  regime$confidence <- "high"
  cross_asset <- create_mock_cross_asset("supportive")
  btc_ta <- create_mock_btc_ta("uptrend", "uptrend")
  
  result <- posture_decision(regime, cross_asset, btc_ta)
  
  expect_true(result$posture %in% c("aggressive_long", "light_long"))
})

test_that("stress regime favors wait", {
  regime <- create_mock_regime("stress")
  regime$confidence <- "high"
  cross_asset <- create_mock_cross_asset("fighting")
  btc_ta <- create_mock_btc_ta("downtrend", "downtrend")
  
  result <- posture_decision(regime, cross_asset, btc_ta)
  
  expect_true(result$posture %in% c("wait", "defensive"))
})

# tests/testthat/test-beta.R

test_that("calculate_miner_beta returns valid beta", {
  btc_data <- create_mock_price_series("BTC", "crypto", volatility = 0.03)
  miner_data <- create_mock_miner_data()$MARA
  
  result <- calculate_miner_beta(miner_data, btc_data)
  
  expect_true(!is.null(result$primary_beta))
  expect_true(result$primary_beta > 0)
  expect_true(result$primary_beta < 5)
})

test_that("calculate_miner_beta handles insufficient data", {
  short_data <- create_mock_price_series("TEST", "equity", n = 10)
  btc_data <- create_mock_price_series("BTC", "crypto", n = 10)
  
  result <- calculate_miner_beta(short_data, btc_data)
  
  expect_true(is.null(result) || is.na(result$primary_beta))
})

test_that("correlation is between -1 and 1", {
  market_data <- create_mock_market_data()
  
  result <- build_correlation_matrix(market_data, lookback = 30)
  
  expect_true(all(result$matrix >= -1 & result$matrix <= 1, na.rm = TRUE))
})

# tests/testthat/test-forecasting.R

test_that("generate_forecast returns all horizons", {
  price_series <- create_mock_price_series("BTC", "crypto", n = 200)
  
  result <- generate_forecast(price_series, horizons = c(1, 5, 10, 20))
  
  expect_true(!is.null(result$ensemble$h1))
  expect_true(!is.null(result$ensemble$h5))
  expect_true(!is.null(result$ensemble$h10))
  expect_true(!is.null(result$ensemble$h20))
})

test_that("forecast intervals are ordered correctly", {
  price_series <- create_mock_price_series("BTC", "crypto", n = 200)
  
  result <- generate_forecast(price_series)
  
  for (h in names(result$ensemble)) {
    fc <- result$ensemble[[h]]
    # Lower bounds should be less than upper bounds
    expect_true(all(fc$lower < fc$upper))
    # Point estimate should be within bounds
    expect_true(fc$point >= min(fc$lower) && fc$point <= max(fc$upper))
  }
})

# tests/testthat/test-data-validation.R

test_that("validate_price_data catches OHLC inconsistency", {
  # Create bad data where High < Low
  bad_data <- xts::xts(
    data.frame(
      Open = c(100, 105),
      High = c(95, 106),  # Invalid: High < Open
      Low = c(98, 103),
      Close = c(104, 107)
    ),
    order.by = Sys.Date() - 1:0
  )
  
  series <- new_price_series(bad_data, list(ticker = "BAD"), "test")
  result <- validate_price_data(series)
  
  expect_false(result$valid)
  expect_true(any(grepl("OHLC", result$issues)))
})

test_that("validate_price_data catches extreme moves", {
  # Create data with 60% single-day move
  extreme_data <- xts::xts(
    data.frame(
      Open = c(100, 160),
      High = c(105, 165),
      Low = c(98, 155),
      Close = c(100, 160)
    ),
    order.by = Sys.Date() - 1:0
  )
  
  series <- new_price_series(extreme_data, list(ticker = "EXTREME"), "test")
  result <- validate_price_data(series)
  
  expect_true(any(grepl("extreme", result$issues, ignore.case = TRUE)))
})
```

---

## 4. Integration Testing

### 4.1 Integration Test Suite

```r
# tests/testthat/test-integration.R

test_that("full snapshot executes without error", {
  skip_on_cran()
  skip_if_offline()
  
  # Use mock data to avoid network calls
  with_mock(
    load_core_market_data = function(...) create_mock_market_data(),
    load_miner_data = function(...) create_mock_miner_data(),
    get_econ_calendar = function(...) list(events = list()),
    {
      result <- run_snapshot(mode = "daily")
      
      expect_s3_class(result, "market_snapshot")
      expect_true(!is.null(result$posture))
      expect_true(!is.null(result$regime))
    }
  )
})

test_that("all run modes execute", {
  skip_on_cran()
  
  modes <- c("daily", "hourly", "four_hour", "adhoc")
  
  for (mode in modes) {
    with_mock(
      load_core_market_data = function(...) create_mock_market_data(),
      load_miner_data = function(...) create_mock_miner_data(),
      get_econ_calendar = function(...) list(events = list()),
      {
        result <- run_snapshot(mode = mode)
        expect_true(!is.null(result$posture$posture),
                    info = sprintf("Mode %s failed", mode))
      }
    )
  }
})

test_that("report generation works", {
  skip_on_cran()
  
  # Create mock snapshot
  mock_snapshot <- list(
    posture = list(
      posture = "light_long",
      confidence = "medium",
      confidence_score = 65,
      reasons = c("Test reason 1", "Test reason 2"),
      adjustments = list(),
      sizing = calculate_position_sizing("light_long", "medium", 
                                         create_mock_regime())
    ),
    regime = create_mock_regime("mixed"),
    cross_asset = create_mock_cross_asset("neutral"),
    btc_ta = create_mock_btc_ta(),
    risk = list(
      total_score = 35,
      risk_level = "moderate",
      components = list(
        macro = list(score = 15),
        concentration = list(score = 10),
        events = list(score = 10)
      ),
      adjustments = list()
    ),
    composite = list(score = 55, signal = "neutral"),
    core_data = create_mock_market_data(),
    metadata = list(
      mode = "daily",
      timestamp = Sys.time()
    )
  )
  class(mock_snapshot) <- c("market_snapshot", "list")
  
  # Test HTML generation
  output <- generate_report(mock_snapshot, output_format = "html", 
                            output_dir = tempdir())
  
  expect_true(file.exists(output))
  expect_true(file.size(output) > 0)
})

test_that("data pipeline handles missing instruments", {
  # Create market data with some missing
  market_data <- create_mock_market_data()
  market_data$vix <- NULL
  market_data$silver <- NULL
  
  # Should still produce valid regime
  regime <- classify_regime(market_data)
  expect_true(!is.null(regime$regime))
  
  # Should still produce valid cross-asset
  cross_asset <- cross_asset_context(market_data, regime)
  expect_true(!is.null(cross_asset$overall))
})

test_that("miner ranking with empty data returns gracefully", {
  empty_analyses <- list()
  regime <- create_mock_regime()
  
  result <- rank_miners(empty_analyses, regime)
  
  expect_true(length(result$rankings) == 0)
})
```

---

## 5. Backtesting Framework

### 5.1 Historical Validation

```r
# R/testing/backtesting.R

#' Run backtest on historical data
#' @param start_date Backtest start date
#' @param end_date Backtest end date
#' @param mode Snapshot mode to test
#' @return Backtest results
run_backtest <- function(start_date,
                          end_date,
                          mode = "daily") {
  
  logger::log_info("Starting backtest from {start_date} to {end_date}")
  
  # Load historical data
  historical_data <- load_historical_data(start_date, end_date)
  
  results <- list()
  
  dates <- seq(as.Date(start_date), as.Date(end_date), by = "day")
  
  for (i in seq_along(dates)) {
    date <- dates[i]
    
    # Skip weekends for equity-based analysis
    if (weekdays(date) %in% c("Saturday", "Sunday")) {
      next
    }
    
    # Get data as of this date
    as_of_data <- filter_data_as_of(historical_data, date)
    
    if (is.null(as_of_data)) next
    
    # Run analysis
    regime <- safe_execute(
      classify_regime(as_of_data),
      fallback = NULL,
      context = sprintf("regime_%s", date)
    )$value
    
    if (is.null(regime)) next
    
    cross_asset <- cross_asset_context(as_of_data, regime)
    btc_ta <- btc_ta_engine(as_of_data$btc_daily, as_of_data$btc_4h, as_of_data$btc_1h)
    
    posture <- posture_decision(regime, cross_asset, btc_ta)
    
    # Get forward returns for validation
    forward_returns <- calculate_forward_returns(historical_data, date, c(1, 5, 10, 20))
    
    results[[as.character(date)]] <- list(
      date = date,
      regime = regime$regime,
      regime_confidence = regime$confidence_score,
      posture = posture$posture,
      posture_confidence = posture$confidence_score,
      forward_returns = forward_returns
    )
    
    if (i %% 20 == 0) {
      logger::log_info("Backtest progress: {i}/{length(dates)}")
    }
  }
  
  # Analyze results
  analysis <- analyze_backtest_results(results)
  
  list(
    results = results,
    analysis = analysis,
    start_date = start_date,
    end_date = end_date,
    n_observations = length(results)
  )
}

#' Calculate forward returns from a given date
calculate_forward_returns <- function(data, as_of_date, horizons) {
  
  btc_close <- as.numeric(data$btc$data[, "Close"])
  btc_dates <- index(data$btc$data)
  
  current_idx <- which(btc_dates == as_of_date)
  
  if (length(current_idx) == 0) {
    return(NULL)
  }
  
  current_price <- btc_close[current_idx]
  
  returns <- list()
  
  for (h in horizons) {
    future_idx <- current_idx + h
    
    if (future_idx <= length(btc_close)) {
      future_price <- btc_close[future_idx]
      returns[[paste0("return_", h, "d")]] <- (future_price / current_price - 1) * 100
    } else {
      returns[[paste0("return_", h, "d")]] <- NA
    }
  }
  
  returns
}

#' Analyze backtest results
analyze_backtest_results <- function(results) {
  
  df <- do.call(rbind, lapply(results, function(r) {
    data.frame(
      date = r$date,
      regime = r$regime,
      posture = r$posture,
      return_1d = r$forward_returns$return_1d %||% NA,
      return_5d = r$forward_returns$return_5d %||% NA,
      return_10d = r$forward_returns$return_10d %||% NA,
      return_20d = r$forward_returns$return_20d %||% NA,
      stringsAsFactors = FALSE
    )
  }))
  
  # Regime accuracy
  regime_accuracy <- df |>
    dplyr::group_by(regime) |>
    dplyr::summarise(
      count = dplyr::n(),
      avg_5d_return = mean(return_5d, na.rm = TRUE),
      pct_positive_5d = mean(return_5d > 0, na.rm = TRUE) * 100,
      .groups = "drop"
    )
  
  # Posture accuracy
  posture_accuracy <- df |>
    dplyr::group_by(posture) |>
    dplyr::summarise(
      count = dplyr::n(),
      avg_5d_return = mean(return_5d, na.rm = TRUE),
      pct_positive_5d = mean(return_5d > 0, na.rm = TRUE) * 100,
      .groups = "drop"
    )
  
  # Directional accuracy by regime
  df$regime_correct <- case_when(
    df$regime == "risk_on" & df$return_5d > 0 ~ TRUE,
    df$regime == "risk_off" & df$return_5d < 0 ~ TRUE,
    df$regime == "stress" & df$return_5d < -5 ~ TRUE,
    df$regime == "mixed" & abs(df$return_5d) < 5 ~ TRUE,
    TRUE ~ FALSE
  )
  
  overall_accuracy <- mean(df$regime_correct, na.rm = TRUE) * 100
  
  list(
    regime_accuracy = regime_accuracy,
    posture_accuracy = posture_accuracy,
    overall_regime_accuracy = overall_accuracy,
    n_observations = nrow(df)
  )
}
```

---

## 6. Performance Benchmarking

### 6.1 Benchmark Suite

```r
# tests/benchmarks/bench-analysis.R

library(bench)

# Benchmark regime classification
bench_regime <- bench::mark(
  classify_regime(create_mock_market_data()),
  iterations = 100,
  check = FALSE
)

# Benchmark posture decision
bench_posture <- bench::mark(
  {
    regime <- create_mock_regime()
    cross_asset <- create_mock_cross_asset()
    btc_ta <- create_mock_btc_ta()
    posture_decision(regime, cross_asset, btc_ta)
  },
  iterations = 100,
  check = FALSE
)

# Benchmark forecast generation
bench_forecast <- bench::mark(
  generate_forecast(create_mock_price_series("BTC", "crypto", n = 200)),
  iterations = 20,
  check = FALSE
)

# Benchmark beta calculation
bench_beta <- bench::mark(
  {
    btc <- create_mock_price_series("BTC", "crypto")
    miner <- create_mock_miner_data()$MARA
    calculate_miner_beta(miner, btc)
  },
  iterations = 50,
  check = FALSE
)

# Print results
cat("=== Performance Benchmarks ===\n\n")
cat("Regime Classification:\n")
print(bench_regime)
cat("\nPosture Decision:\n")
print(bench_posture)
cat("\nForecast Generation:\n")
print(bench_forecast)
cat("\nBeta Calculation:\n")
print(bench_beta)
```

### 6.2 Performance Targets

| Operation | Target | Measurement |
|-----------|--------|-------------|
| Config load | <50ms | `load_config()` |
| Single data fetch | <2s | `get_market_data()` |
| Universe load (50 symbols) | <30s | `load_universe_data()` |
| Regime classification | <200ms | `classify_regime()` |
| Cross-asset analysis | <300ms | `cross_asset_context()` |
| BTC TA (multi-TF) | <500ms | `btc_ta_engine()` |
| Forecast generation | <2s | `generate_forecast()` |
| Beta calculation (single) | <100ms | `calculate_miner_beta()` |
| Miner ranking (50 miners) | <5s | `rank_miners()` |
| Posture decision | <100ms | `posture_decision()` |
| Full snapshot | <60s | `run_snapshot()` |
| Report generation | <10s | `generate_report()` |

---

## 7. Acceptance Criteria

### 7.1 Test Coverage Requirements

| Module | Minimum Coverage |
|--------|------------------|
| Core (Phase 1) | 90% |
| Data (Phase 2) | 85% |
| Analysis (Phase 3) | 80% |
| Miners (Phase 4) | 80% |
| Decision (Phase 5) | 85% |
| Report (Phase 6) | 70% |
| Overall | 80% |

### 7.2 Quality Gates

| Gate | Requirement |
|------|-------------|
| All unit tests pass | `devtools::test()` green |
| No critical warnings | `R CMD check` clean |
| Code coverage >80% | `covr::package_coverage()` |
| No linting errors | `lintr::lint_package()` |
| Performance targets met | All benchmarks pass |
| Integration tests pass | Full pipeline works |

---

## 8. Deliverables Checklist

- [ ] `tests/testthat/setup.R`
- [ ] `tests/testthat/helper-mocks.R`
- [ ] `tests/testthat/test-*.R` (all modules)
- [ ] `tests/testthat/test-integration.R`
- [ ] `tests/benchmarks/bench-*.R`
- [ ] `R/testing/backtesting.R`
- [ ] `R/testing/accuracy_validation.R`
- [ ] Test coverage report
- [ ] Benchmark results documentation

---

*Phase 7 TRS Complete*
