# Phase 3: Core Analysis Engines
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 3-5  
**Status:** Specification Complete  
**Dependencies:** Phase 1 (Foundation), Phase 2 (Data)

---

## 1. Executive Summary

Phase 3 implements the analytical core of the trading system: regime classification, cross-asset flow analysis, multi-timeframe technical analysis, and time series forecasting. This phase establishes the composite scoring framework that synthesizes multiple signals into probabilistic price range predictions with accuracy tracking.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Regime classifier | 4 states with >75% accuracy | P0 |
| Cross-asset context | 6+ assets analyzed, signal reliability >70% | P0 |
| BTC/Metals TA engine | Multi-TF analysis in <500ms | P0 |
| Time series forecasting | MAPE <15% on 1-day horizons | P1 |
| Composite scoring | Unified score 0-100 with confidence intervals | P0 |
| Price range predictions | Short/long term with probability bands | P1 |

---

## 2. Regime Classification Engine

### 2.1 Regime State Definitions

```yaml
# config/regime_definitions.yml

regime_states:
  
  risk_on:
    id: "RISK_ON"
    description: "Favorable conditions for risk assets"
    characteristics:
      - VIX below 20th percentile
      - SPY above 50-day SMA
      - DXY weakening
      - Yields stable or declining
      - Gold flat or declining
    btc_expectation: "bullish"
    miner_expectation: "outperform BTC"
    recommended_posture: "aggressive_long"
    historical_btc_avg_return_30d: 12.5%
    
  mixed:
    id: "MIXED"
    description: "Conflicting signals, no clear direction"
    characteristics:
      - VIX 20th-60th percentile
      - SPY near 50-day SMA
      - Cross-asset signals diverging
    btc_expectation: "range_bound"
    miner_expectation: "track BTC"
    recommended_posture: "light_long"
    historical_btc_avg_return_30d: 3.2%
    
  risk_off:
    id: "RISK_OFF"
    description: "Defensive positioning favored"
    characteristics:
      - VIX 60th-85th percentile
      - SPY below 50-day SMA
      - DXY strengthening
      - Gold rising
      - Yields volatile
    btc_expectation: "bearish"
    miner_expectation: "underperform BTC"
    recommended_posture: "defensive"
    historical_btc_avg_return_30d: -8.3%
    
  stress:
    id: "STRESS"
    description: "Crisis conditions, capital preservation"
    characteristics:
      - VIX above 85th percentile (>30)
      - SPY in sharp decline
      - Credit spreads widening
      - Correlation spike across assets
    btc_expectation: "highly_volatile"
    miner_expectation: "severe_underperformance"
    recommended_posture: "wait"
    historical_btc_avg_return_30d: -22.1%
```

### 2.2 Regime Classification Algorithm

```r
# R/analysis/classify_regime.R

#' Multi-factor regime classification with confidence scoring
#' @param market_data List of price_series objects
#' @param config Configuration
#' @return Regime classification with confidence
classify_regime <- function(market_data, config = NULL) {
  
  if (is.null(config)) config <- load_config()
  
  logger::log_info("Starting regime classification...")
  start_time <- Sys.time()
  
  # ============================================
  # EXTRACT CURRENT VALUES
  # ============================================
  
  values <- extract_regime_inputs(market_data)
  
  if (is.null(values)) {
    logger::log_error("Failed to extract regime inputs")
    return(create_default_regime("mixed", "Data unavailable"))
  }
  
  # ============================================
  # COMPUTE INDIVIDUAL FACTOR SCORES
  # ============================================
  
  factors <- list()
  
  # Factor 1: VIX Level and Percentile
  factors$vix <- score_vix_factor(
    vix_level = values$vix,
    vix_percentile = values$vix_percentile,
    vix_5d_change = values$vix_5d_change
  )
  
  # Factor 2: Equity Trend (SPY)
  factors$equity_trend <- score_equity_trend(
    spy_vs_sma50 = values$spy_vs_sma50,
    spy_5d_return = values$spy_5d_return,
    spy_20d_return = values$spy_20d_return
  )
  
  # Factor 3: Dollar Strength (DXY)
  factors$dollar <- score_dollar_factor(
    dxy_level = values$dxy,
    dxy_vs_sma20 = values$dxy_vs_sma20,
    dxy_5d_change = values$dxy_5d_change
  )
  
  # Factor 4: Yields
  factors$yields <- score_yields_factor(
    us10y = values$us10y,
    us10y_5d_change = values$us10y_5d_change,
    us10y_20d_change = values$us10y_20d_change
  )
  
  # Factor 5: Gold (Safe Haven)
  factors$gold <- score_gold_factor(
    gold_vs_sma20 = values$gold_vs_sma20,
    gold_20d_return = values$gold_20d_return
  )
  
  # Factor 6: Credit Conditions (if available)
  if (!is.null(values$hyg_spread)) {
    factors$credit <- score_credit_factor(values$hyg_spread)
  }
  
  # ============================================
  # AGGREGATE INTO REGIME SCORES
  # ============================================
  
  regime_scores <- aggregate_regime_scores(factors)
  
  # ============================================
  # DETERMINE FINAL REGIME
  # ============================================
  
  regime <- determine_regime(regime_scores)
  
  # ============================================
  # CALCULATE CONFIDENCE
  # ============================================
  
  confidence <- calculate_regime_confidence(regime_scores, regime)
  
  # ============================================
  # BUILD RESULT
  # ============================================
  
  duration_ms <- as.numeric(difftime(Sys.time(), start_time, units = "secs")) * 1000
  
  result <- list(
    regime = regime,
    confidence = confidence$level,
    confidence_score = confidence$score,
    
    # Detailed scores
    regime_scores = regime_scores,
    factor_scores = factors,
    
    # Input values
    input_values = values,
    
    # Metadata
    timestamp = Sys.time(),
    duration_ms = round(duration_ms, 1),
    
    # Historical context
    regime_duration_days = NULL,  # Filled by comparison with cache
    transition_probability = calculate_transition_prob(regime, factors)
  )
  
  logger::log_info(
    "Regime: {regime} | Confidence: {confidence$level} ({confidence$score}%) | Time: {duration_ms}ms"
  )
  
  structure(result, class = c("regime_classification", "list"))
}

#' Extract inputs needed for regime classification
extract_regime_inputs <- function(market_data) {
  
  safe_extract <- function(data, field = "Close", n = 1) {
    if (is.null(data) || is.null(data$data)) return(NA)
    as.numeric(tail(data$data[, field], n))
  }
  
  safe_sma <- function(data, n = 50) {
    if (is.null(data) || is.null(data$data) || nrow(data$data) < n) return(NA)
    mean(tail(as.numeric(data$data[, "Close"]), n))
  }
  
  safe_return <- function(data, n = 5) {
    if (is.null(data) || is.null(data$data) || nrow(data$data) < n + 1) return(NA)
    closes <- as.numeric(data$data[, "Close"])
    (tail(closes, 1) / tail(closes, n + 1)[1] - 1) * 100
  }
  
  # VIX
  vix_current <- safe_extract(market_data$vix)
  vix_history <- if (!is.null(market_data$vix$data)) {
    as.numeric(market_data$vix$data[, "Close"])
  } else NA
  
  vix_percentile <- if (!all(is.na(vix_history))) {
    sum(vix_history < vix_current, na.rm = TRUE) / length(vix_history) * 100
  } else 50
  
  # SPY
  spy_current <- safe_extract(market_data$spy)
  spy_sma50 <- safe_sma(market_data$spy, 50)
  
  # DXY
  dxy_current <- safe_extract(market_data$dxy)
  dxy_sma20 <- safe_sma(market_data$dxy, 20)
  
  # US10Y
  us10y_current <- safe_extract(market_data$us10y)
  us10y_5d_ago <- if (!is.null(market_data$us10y$data) && nrow(market_data$us10y$data) > 5) {
    as.numeric(tail(market_data$us10y$data[, "Close"], 6)[1])
  } else NA
  
  # Gold
  gold_current <- safe_extract(market_data$gold)
  gold_sma20 <- safe_sma(market_data$gold, 20)
  
  list(
    # VIX
    vix = vix_current,
    vix_percentile = vix_percentile,
    vix_5d_change = vix_current - safe_extract(market_data$vix, n = 6)[1],
    
    # SPY
    spy = spy_current,
    spy_sma50 = spy_sma50,
    spy_vs_sma50 = if (!is.na(spy_sma50)) (spy_current / spy_sma50 - 1) * 100 else NA,
    spy_5d_return = safe_return(market_data$spy, 5),
    spy_20d_return = safe_return(market_data$spy, 20),
    
    # DXY
    dxy = dxy_current,
    dxy_sma20 = dxy_sma20,
    dxy_vs_sma20 = if (!is.na(dxy_sma20)) (dxy_current / dxy_sma20 - 1) * 100 else NA,
    dxy_5d_change = safe_return(market_data$dxy, 5),
    
    # US10Y
    us10y = us10y_current,
    us10y_5d_change = if (!is.na(us10y_5d_ago)) us10y_current - us10y_5d_ago else NA,
    us10y_20d_change = safe_return(market_data$us10y, 20),
    
    # Gold
    gold = gold_current,
    gold_sma20 = gold_sma20,
    gold_vs_sma20 = if (!is.na(gold_sma20)) (gold_current / gold_sma20 - 1) * 100 else NA,
    gold_20d_return = safe_return(market_data$gold, 20)
  )
}

#' Score VIX factor (-100 to +100, negative = risk-off)
score_vix_factor <- function(vix_level, vix_percentile, vix_5d_change) {
  
  score <- 0
  signals <- character()
  
  # Level scoring
  if (!is.na(vix_level)) {
    if (vix_level < 15) {
      score <- score + 40
      signals <- c(signals, "VIX_LOW")
    } else if (vix_level < 20) {
      score <- score + 20
      signals <- c(signals, "VIX_MODERATE")
    } else if (vix_level < 25) {
      score <- score - 20
      signals <- c(signals, "VIX_ELEVATED")
    } else if (vix_level < 30) {
      score <- score - 40
      signals <- c(signals, "VIX_HIGH")
    } else {
      score <- score - 60
      signals <- c(signals, "VIX_EXTREME")
    }
  }
  
  # Percentile scoring
  if (!is.na(vix_percentile)) {
    if (vix_percentile < 20) {
      score <- score + 30
      signals <- c(signals, "VIX_PCTL_LOW")
    } else if (vix_percentile > 80) {
      score <- score - 30
      signals <- c(signals, "VIX_PCTL_HIGH")
    }
  }
  
  # Change scoring (rising VIX = risk-off)
  if (!is.na(vix_5d_change)) {
    if (vix_5d_change > 5) {
      score <- score - 20
      signals <- c(signals, "VIX_SPIKING")
    } else if (vix_5d_change < -3) {
      score <- score + 10
      signals <- c(signals, "VIX_FALLING")
    }
  }
  
  list(
    score = max(-100, min(100, score)),
    weight = 0.25,
    signals = signals,
    inputs = list(level = vix_level, percentile = vix_percentile, change_5d = vix_5d_change)
  )
}

#' Score equity trend factor
score_equity_trend <- function(spy_vs_sma50, spy_5d_return, spy_20d_return) {
  
  score <- 0
  signals <- character()
  
  # Position vs SMA
  if (!is.na(spy_vs_sma50)) {
    if (spy_vs_sma50 > 2) {
      score <- score + 40
      signals <- c(signals, "SPY_ABOVE_SMA50")
    } else if (spy_vs_sma50 > 0) {
      score <- score + 20
      signals <- c(signals, "SPY_AT_SMA50")
    } else if (spy_vs_sma50 > -2) {
      score <- score - 20
      signals <- c(signals, "SPY_BELOW_SMA50")
    } else {
      score <- score - 40
      signals <- c(signals, "SPY_WELL_BELOW_SMA50")
    }
  }
  
  # Short-term momentum
  if (!is.na(spy_5d_return)) {
    if (spy_5d_return > 2) {
      score <- score + 25
      signals <- c(signals, "SPY_5D_STRONG")
    } else if (spy_5d_return < -2) {
      score <- score - 25
      signals <- c(signals, "SPY_5D_WEAK")
    }
  }
  
  # Medium-term momentum
  if (!is.na(spy_20d_return)) {
    if (spy_20d_return > 5) {
      score <- score + 15
      signals <- c(signals, "SPY_20D_BULLISH")
    } else if (spy_20d_return < -5) {
      score <- score - 15
      signals <- c(signals, "SPY_20D_BEARISH")
    }
  }
  
  list(
    score = max(-100, min(100, score)),
    weight = 0.25,
    signals = signals,
    inputs = list(vs_sma50 = spy_vs_sma50, return_5d = spy_5d_return, return_20d = spy_20d_return)
  )
}

#' Score dollar factor (strong dollar = risk-off for BTC/commodities)
score_dollar_factor <- function(dxy_level, dxy_vs_sma20, dxy_5d_change) {
  
  score <- 0
  signals <- character()
  
  # Trend vs SMA
  if (!is.na(dxy_vs_sma20)) {
    if (dxy_vs_sma20 > 1) {
      score <- score - 30  # Strong dollar = risk-off
      signals <- c(signals, "DXY_STRONG")
    } else if (dxy_vs_sma20 < -1) {
      score <- score + 30  # Weak dollar = risk-on
      signals <- c(signals, "DXY_WEAK")
    }
  }
  
  # Momentum
  if (!is.na(dxy_5d_change)) {
    if (dxy_5d_change > 1) {
      score <- score - 20
      signals <- c(signals, "DXY_RISING")
    } else if (dxy_5d_change < -1) {
      score <- score + 20
      signals <- c(signals, "DXY_FALLING")
    }
  }
  
  list(
    score = max(-100, min(100, score)),
    weight = 0.15,
    signals = signals,
    inputs = list(level = dxy_level, vs_sma20 = dxy_vs_sma20, change_5d = dxy_5d_change)
  )
}

#' Score yields factor
score_yields_factor <- function(us10y, us10y_5d_change, us10y_20d_change) {
  
  score <- 0
  signals <- character()
  
  # Rapid rise = risk-off
  if (!is.na(us10y_5d_change)) {
    if (us10y_5d_change > 0.15) {
      score <- score - 30
      signals <- c(signals, "YIELDS_SPIKING")
    } else if (us10y_5d_change < -0.15) {
      score <- score + 30
      signals <- c(signals, "YIELDS_FALLING")
    }
  }
  
  # Level context
  if (!is.na(us10y)) {
    if (us10y > 5.0) {
      score <- score - 20
      signals <- c(signals, "YIELDS_HIGH")
    } else if (us10y < 3.5) {
      score <- score + 15
      signals <- c(signals, "YIELDS_LOW")
    }
  }
  
  list(
    score = max(-100, min(100, score)),
    weight = 0.15,
    signals = signals,
    inputs = list(level = us10y, change_5d = us10y_5d_change)
  )
}

#' Score gold factor (strong gold = uncertainty/inflation)
score_gold_factor <- function(gold_vs_sma20, gold_20d_return) {
  
  score <- 0
  signals <- character()
  
  # Gold strength can be either:
  # - Positive (inflation hedge, weak dollar) -> neutral to slight positive for BTC
  # - Fear-driven (risk-off) -> negative for BTC
  
  # We interpret strong gold as mixed/cautious
  if (!is.na(gold_vs_sma20)) {
    if (gold_vs_sma20 > 3) {
      score <- score - 15  # Very strong gold suggests fear
      signals <- c(signals, "GOLD_SURGE")
    } else if (gold_vs_sma20 < -2) {
      score <- score + 10  # Weak gold suggests risk-on
      signals <- c(signals, "GOLD_WEAK")
    }
  }
  
  if (!is.na(gold_20d_return)) {
    if (gold_20d_return > 8) {
      score <- score - 10
      signals <- c(signals, "GOLD_20D_STRONG")
    }
  }
  
  list(
    score = max(-100, min(100, score)),
    weight = 0.10,
    signals = signals,
    inputs = list(vs_sma20 = gold_vs_sma20, return_20d = gold_20d_return)
  )
}

#' Aggregate factor scores into regime scores
aggregate_regime_scores <- function(factors) {
  
  # Calculate weighted average
  total_weight <- sum(sapply(factors, function(f) f$weight))
  weighted_score <- sum(sapply(factors, function(f) f$score * f$weight)) / total_weight
  
  # Map to regime probabilities
  # Score range: -100 (extreme risk-off) to +100 (extreme risk-on)
  
  list(
    risk_on = max(0, min(100, 50 + weighted_score / 2)),
    mixed = max(0, 100 - abs(weighted_score) * 0.8),
    risk_off = max(0, min(100, 50 - weighted_score / 2)),
    stress = if (factors$vix$score < -50) max(0, min(100, abs(factors$vix$score) - 30)) else 0,
    
    raw_score = weighted_score,
    factor_contributions = lapply(factors, function(f) {
      list(score = f$score, contribution = f$score * f$weight / total_weight)
    })
  )
}

#' Determine final regime from scores
determine_regime <- function(regime_scores) {
  
  # Check for stress override
  if (regime_scores$stress > 40) {
    return("stress")
  }
  
  # Find highest probability regime
  probs <- c(
    risk_on = regime_scores$risk_on,
    mixed = regime_scores$mixed,
    risk_off = regime_scores$risk_off
  )
  
  names(which.max(probs))
}

#' Calculate confidence in regime classification
calculate_regime_confidence <- function(regime_scores, regime) {
  
  probs <- c(
    risk_on = regime_scores$risk_on,
    mixed = regime_scores$mixed,
    risk_off = regime_scores$risk_off,
    stress = regime_scores$stress
  )
  
  winning_prob <- probs[regime]
  second_prob <- sort(probs, decreasing = TRUE)[2]
  
  margin <- winning_prob - second_prob
  
  score <- min(100, winning_prob + margin / 2)
  
  level <- case_when(
    score >= 80 ~ "high",
    score >= 60 ~ "medium",
    score >= 40 ~ "low",
    TRUE ~ "very_low"
  )
  
  list(
    score = round(score, 1),
    level = level,
    margin = round(margin, 1)
  )
}

#' Calculate probability of regime transition
calculate_transition_prob <- function(current_regime, factors) {
  
  # Based on factor momentum, estimate likelihood of regime change
  
  momentum_signals <- 0
  
  # Check if factors are moving against current regime
  if (current_regime == "risk_on") {
    if (factors$vix$score < 0) momentum_signals <- momentum_signals - 1
    if (factors$equity_trend$score < 0) momentum_signals <- momentum_signals - 1
    if (factors$dollar$score < 0) momentum_signals <- momentum_signals - 1
  } else if (current_regime == "risk_off") {
    if (factors$vix$score > 0) momentum_signals <- momentum_signals + 1
    if (factors$equity_trend$score > 0) momentum_signals <- momentum_signals + 1
    if (factors$dollar$score > 0) momentum_signals <- momentum_signals + 1
  }
  
  # Convert to probability
  base_prob <- 10  # Base 10% daily transition probability
  adjusted_prob <- base_prob + abs(momentum_signals) * 10
  
  list(
    probability_pct = min(50, adjusted_prob),
    direction = if (momentum_signals > 0) "improving" else if (momentum_signals < 0) "deteriorating" else "stable"
  )
}
```

### 2.3 Regime Accuracy Tracking

```r
# R/analysis/regime_accuracy.R

#' Track regime classification accuracy over time
#' @param regime_history Historical regime classifications
#' @param price_history Historical price data
#' @param forward_window Days to measure accuracy
#' @return Accuracy metrics
calculate_regime_accuracy <- function(regime_history, 
                                      price_history,
                                      forward_window = 5) {
  
  results <- list()
  
  for (i in 1:(length(regime_history) - forward_window)) {
    regime <- regime_history[[i]]
    
    # Get forward returns
    start_idx <- which(index(price_history) >= regime$timestamp)[1]
    end_idx <- min(start_idx + forward_window, nrow(price_history))
    
    if (is.na(start_idx) || is.na(end_idx)) next
    
    forward_return <- (price_history[end_idx, "Close"] / 
                       price_history[start_idx, "Close"] - 1) * 100
    
    # Determine if regime was "correct"
    correct <- case_when(
      regime$regime == "risk_on" && forward_return > 0 ~ TRUE,
      regime$regime == "risk_off" && forward_return < 0 ~ TRUE,
      regime$regime == "stress" && forward_return < -5 ~ TRUE,
      regime$regime == "mixed" && abs(forward_return) < 3 ~ TRUE,
      TRUE ~ FALSE
    )
    
    results[[length(results) + 1]] <- list(
      timestamp = regime$timestamp,
      regime = regime$regime,
      confidence = regime$confidence_score,
      forward_return = as.numeric(forward_return),
      correct = correct
    )
  }
  
  # Aggregate
  df <- do.call(rbind, lapply(results, as.data.frame))
  
  list(
    overall_accuracy = mean(df$correct) * 100,
    by_regime = aggregate(correct ~ regime, df, mean),
    by_confidence = aggregate(correct ~ cut(confidence, c(0, 50, 70, 90, 100)), df, mean),
    avg_return_by_regime = aggregate(forward_return ~ regime, df, mean),
    n_observations = nrow(df)
  )
}
```

---

## 3. Cross-Asset Context Engine

### 3.1 Cross-Asset Analysis Implementation

```r
# R/analysis/cross_asset_context.R

#' Comprehensive cross-asset analysis
#' @param market_data List of price_series
#' @param regime_info Regime classification
#' @return Cross-asset context with signals
cross_asset_context <- function(market_data, regime_info) {
  
  logger::log_info("Analyzing cross-asset context...")
  
  context <- list()
  
  # ============================================
  # INDIVIDUAL ASSET ANALYSIS
  # ============================================
  
  # SPY Analysis
  context$spy <- analyze_asset(
    market_data$spy,
    name = "SPY",
    signal_logic = function(metrics) {
      case_when(
        metrics$trend == "uptrend" && metrics$momentum_5d > 0 ~ "supportive",
        metrics$trend == "downtrend" && metrics$momentum_5d < -1 ~ "fighting",
        TRUE ~ "neutral"
      )
    }
  )
  
  # VIX Analysis
  context$vix <- analyze_vix(market_data$vix)
  
  # DXY Analysis
  context$dxy <- analyze_asset(
    market_data$dxy,
    name = "DXY",
    signal_logic = function(metrics) {
      # Inverse relationship: weak dollar = supportive
      case_when(
        metrics$vs_sma20 < -1 ~ "supportive",
        metrics$vs_sma20 > 1 ~ "fighting",
        TRUE ~ "neutral"
      )
    }
  )
  
  # US10Y Analysis
  context$us10y <- analyze_yields(market_data$us10y)
  
  # Gold Analysis
  context$gold <- analyze_asset(
    market_data$gold,
    name = "GOLD",
    signal_logic = function(metrics) {
      # Strong gold is mixed signal
      case_when(
        metrics$vs_sma20 > 3 && metrics$momentum_5d > 2 ~ "cautious",  # Fear-driven surge
        metrics$vs_sma20 > 1 ~ "strong",
        metrics$vs_sma20 < -1 ~ "weak",
        TRUE ~ "neutral"
      )
    }
  )
  
  # Silver Analysis
  context$silver <- analyze_asset(
    market_data$silver,
    name = "SILVER",
    signal_logic = function(metrics) {
      case_when(
        metrics$vs_sma20 > 3 ~ "strong",
        metrics$vs_sma20 < -2 ~ "weak",
        TRUE ~ "neutral"
      )
    }
  )
  
  # ============================================
  # CORRELATION ANALYSIS
  # ============================================
  
  context$correlations <- calculate_cross_correlations(market_data)
  
  # ============================================
  # OVERALL BACKDROP DETERMINATION
  # ============================================
  
  context$overall <- determine_overall_backdrop(context)
  
  # ============================================
  # SIGNAL RELIABILITY SCORING
  # ============================================
  
  context$signal_reliability <- calculate_signal_reliability(context, regime_info)
  
  logger::log_info("Cross-asset context: {context$overall} | Reliability: {context$signal_reliability$score}%")
  
  context
}

#' Analyze individual asset
analyze_asset <- function(price_series, name, signal_logic) {
  
  if (is.null(price_series) || is.null(price_series$data)) {
    return(list(name = name, available = FALSE, signal = "unknown"))
  }
  
  data <- price_series$data
  close <- as.numeric(data[, "Close"])
  n <- length(close)
  
  current <- close[n]
  
  # Calculate metrics
  sma20 <- if (n >= 20) mean(tail(close, 20)) else NA
  sma50 <- if (n >= 50) mean(tail(close, 50)) else NA
  
  vs_sma20 <- if (!is.na(sma20)) (current / sma20 - 1) * 100 else NA
  vs_sma50 <- if (!is.na(sma50)) (current / sma50 - 1) else NA
  
  momentum_5d <- if (n >= 6) (current / close[n - 5] - 1) * 100 else NA
  momentum_20d <- if (n >= 21) (current / close[n - 20] - 1) * 100 else NA
  
  # Trend determination
  trend <- case_when(
    !is.na(vs_sma20) && !is.na(vs_sma50) && vs_sma20 > 0 && vs_sma50 > 0 ~ "uptrend",
    !is.na(vs_sma20) && !is.na(vs_sma50) && vs_sma20 < 0 && vs_sma50 < 0 ~ "downtrend",
    TRUE ~ "sideways"
  )
  
  # Compile metrics
  metrics <- list(
    current = current,
    sma20 = sma20,
    sma50 = sma50,
    vs_sma20 = vs_sma20,
    vs_sma50 = vs_sma50,
    momentum_5d = momentum_5d,
    momentum_20d = momentum_20d,
    trend = trend
  )
  
  # Determine signal
  signal <- signal_logic(metrics)
  
  list(
    name = name,
    available = TRUE,
    current = current,
    trend = trend,
    vs_sma20 = round(vs_sma20, 2),
    momentum_5d = round(momentum_5d, 2),
    momentum_20d = round(momentum_20d, 2),
    signal = signal,
    metrics = metrics
  )
}

#' Calculate cross-asset correlations
calculate_cross_correlations <- function(market_data, lookback = 30) {
  
  # Extract aligned close prices
  assets <- c("btc_daily", "spy", "gold", "silver", "dxy")
  
  returns_list <- list()
  
  for (asset in assets) {
    if (!is.null(market_data[[asset]]) && !is.null(market_data[[asset]]$data)) {
      close <- as.numeric(market_data[[asset]]$data[, "Close"])
      if (length(close) >= lookback) {
        returns_list[[asset]] <- diff(log(tail(close, lookback + 1)))
      }
    }
  }
  
  if (length(returns_list) < 2) {
    return(list(available = FALSE))
  }
  
  # Calculate correlation matrix
  returns_df <- do.call(cbind, returns_list)
  cor_matrix <- cor(returns_df, use = "pairwise.complete.obs")
  
  # Key correlations
  btc_spy_cor <- if ("btc_daily" %in% colnames(cor_matrix) && "spy" %in% colnames(cor_matrix)) {
    cor_matrix["btc_daily", "spy"]
  } else NA
  
  btc_gold_cor <- if ("btc_daily" %in% colnames(cor_matrix) && "gold" %in% colnames(cor_matrix)) {
    cor_matrix["btc_daily", "gold"]
  } else NA
  
  list(
    available = TRUE,
    btc_spy = round(btc_spy_cor, 3),
    btc_gold = round(btc_gold_cor, 3),
    matrix = cor_matrix,
    correlation_regime = case_when(
      !is.na(btc_spy_cor) && btc_spy_cor > 0.6 ~ "high_risk_correlation",
      !is.na(btc_spy_cor) && btc_spy_cor < 0.2 ~ "decoupled",
      TRUE ~ "moderate_correlation"
    )
  )
}

#' Determine overall backdrop
determine_overall_backdrop <- function(context) {
  
  signals <- c(
    context$spy$signal,
    context$vix$signal,
    context$dxy$signal,
    context$us10y$signal
  )
  
  supportive_count <- sum(signals == "supportive", na.rm = TRUE)
  fighting_count <- sum(signals == "fighting", na.rm = TRUE)
  
  case_when(
    supportive_count >= 3 ~ "supportive",
    fighting_count >= 3 ~ "fighting",
    supportive_count >= 2 && fighting_count == 0 ~ "supportive",
    fighting_count >= 2 && supportive_count == 0 ~ "fighting",
    TRUE ~ "neutral"
  )
}
```

---

## 4. Time Series Forecasting Engine

### 4.1 Ensemble Forecasting Framework

```r
# R/analysis/forecasting.R

#' Generate time series forecasts with multiple methods
#' @param price_series price_series object
#' @param horizons Forecast horizons in periods
#' @param methods Methods to use in ensemble
#' @return Forecast ensemble with accuracy metrics
generate_forecast <- function(price_series,
                              horizons = c(1, 5, 10, 20),
                              methods = c("arima", "ets", "garch", "naive"),
                              confidence_levels = c(0.50, 0.80, 0.95)) {
  
  if (is.null(price_series) || is.null(price_series$data)) {
    return(NULL)
  }
  
  logger::log_info("Generating forecasts for {price_series$instrument$ticker}")
  
  data <- price_series$data
  close <- as.numeric(data[, "Close"])
  returns <- diff(log(close))
  
  forecasts <- list()
  
  # ============================================
  # METHOD 1: ARIMA
  # ============================================
  if ("arima" %in% methods) {
    forecasts$arima <- safe_execute(
      forecast_arima(close, horizons, confidence_levels),
      fallback = NULL,
      context = "ARIMA forecast"
    )$value
  }
  
  # ============================================
  # METHOD 2: ETS (Exponential Smoothing)
  # ============================================
  if ("ets" %in% methods) {
    forecasts$ets <- safe_execute(
      forecast_ets(close, horizons, confidence_levels),
      fallback = NULL,
      context = "ETS forecast"
    )$value
  }
  
  # ============================================
  # METHOD 3: GARCH (Volatility-based)
  # ============================================
  if ("garch" %in% methods) {
    forecasts$garch <- safe_execute(
      forecast_garch(returns, tail(close, 1), horizons, confidence_levels),
      fallback = NULL,
      context = "GARCH forecast"
    )$value
  }
  
  # ============================================
  # METHOD 4: Naive (Random Walk)
  # ============================================
  if ("naive" %in% methods) {
    forecasts$naive <- forecast_naive(close, horizons, confidence_levels)
  }
  
  # ============================================
  # ENSEMBLE COMBINATION
  # ============================================
  
  ensemble <- combine_forecasts(forecasts, horizons, confidence_levels)
  
  # ============================================
  # ACCURACY METRICS (on historical data)
  # ============================================
  
  accuracy <- calculate_forecast_accuracy(close, methods, horizons)
  
  list(
    instrument = price_series$instrument$ticker,
    current_price = tail(close, 1),
    generated_at = Sys.time(),
    horizons = horizons,
    individual_forecasts = forecasts,
    ensemble = ensemble,
    accuracy = accuracy,
    confidence_levels = confidence_levels
  )
}

#' ARIMA forecasting
forecast_arima <- function(prices, horizons, conf_levels) {
  
  # Auto-fit ARIMA
  model <- forecast::auto.arima(
    prices,
    seasonal = FALSE,
    stepwise = TRUE,
    approximation = TRUE,
    max.p = 5,
    max.q = 5,
    max.d = 2
  )
  
  max_h <- max(horizons)
  fc <- forecast::forecast(model, h = max_h, level = conf_levels * 100)
  
  results <- list()
  for (h in horizons) {
    results[[paste0("h", h)]] <- list(
      horizon = h,
      point = as.numeric(fc$mean[h]),
      lower = as.numeric(fc$lower[h, ]),
      upper = as.numeric(fc$upper[h, ]),
      model_info = list(
        order = arimaorder(model),
        aic = model$aic
      )
    )
  }
  
  results
}

#' ETS forecasting
forecast_ets <- function(prices, horizons, conf_levels) {
  
  ts_prices <- ts(prices, frequency = 1)
  model <- forecast::ets(ts_prices)
  
  max_h <- max(horizons)
  fc <- forecast::forecast(model, h = max_h, level = conf_levels * 100)
  
  results <- list()
  for (h in horizons) {
    results[[paste0("h", h)]] <- list(
      horizon = h,
      point = as.numeric(fc$mean[h]),
      lower = as.numeric(fc$lower[h, ]),
      upper = as.numeric(fc$upper[h, ]),
      model_info = list(
        method = model$method
      )
    )
  }
  
  results
}

#' GARCH volatility forecasting
forecast_garch <- function(returns, current_price, horizons, conf_levels) {
  
  # Fit GARCH(1,1)
  spec <- rugarch::ugarchspec(
    variance.model = list(model = "sGARCH", garchOrder = c(1, 1)),
    mean.model = list(armaOrder = c(1, 0), include.mean = TRUE),
    distribution.model = "std"
  )
  
  fit <- rugarch::ugarchfit(spec, returns, solver = "hybrid")
  
  max_h <- max(horizons)
  fc <- rugarch::ugarchforecast(fit, n.ahead = max_h)
  
  # Extract forecasted returns and volatility
  fc_returns <- as.numeric(fitted(fc))
  fc_sigma <- as.numeric(sigma(fc))
  
  results <- list()
  for (h in horizons) {
    # Cumulative return and volatility
    cum_return <- sum(fc_returns[1:h])
    cum_sigma <- sqrt(sum(fc_sigma[1:h]^2))
    
    point_price <- current_price * exp(cum_return)
    
    # Confidence intervals
    z_scores <- qnorm(0.5 + conf_levels / 2)
    lower <- current_price * exp(cum_return - z_scores * cum_sigma)
    upper <- current_price * exp(cum_return + z_scores * cum_sigma)
    
    results[[paste0("h", h)]] <- list(
      horizon = h,
      point = point_price,
      lower = lower,
      upper = upper,
      volatility_forecast = cum_sigma * sqrt(252) * 100,  # Annualized %
      model_info = list(
        persistence = sum(coef(fit)[c("alpha1", "beta1")])
      )
    )
  }
  
  results
}

#' Naive random walk forecast
forecast_naive <- function(prices, horizons, conf_levels) {
  
  current <- tail(prices, 1)
  
  # Calculate historical volatility
  returns <- diff(log(prices))
  daily_vol <- sd(returns, na.rm = TRUE)
  
  results <- list()
  for (h in horizons) {
    # Random walk: future price = current + drift (assume 0) + volatility
    vol_h <- daily_vol * sqrt(h)
    
    z_scores <- qnorm(0.5 + conf_levels / 2)
    
    results[[paste0("h", h)]] <- list(
      horizon = h,
      point = current,  # Best guess is current price
      lower = current * exp(-z_scores * vol_h),
      upper = current * exp(z_scores * vol_h),
      model_info = list(method = "random_walk")
    )
  }
  
  results
}

#' Combine forecasts into ensemble
combine_forecasts <- function(forecasts, horizons, conf_levels) {
  
  # Remove NULL forecasts
  forecasts <- Filter(Negate(is.null), forecasts)
  
  if (length(forecasts) == 0) {
    return(NULL)
  }
  
  # Weight forecasts (equal weight for now, can be accuracy-based)
  n_methods <- length(forecasts)
  weight <- 1 / n_methods
  
  ensemble <- list()
  
  for (h in horizons) {
    h_key <- paste0("h", h)
    
    # Collect point forecasts
    points <- sapply(forecasts, function(f) {
      if (!is.null(f[[h_key]])) f[[h_key]]$point else NA
    })
    points <- points[!is.na(points)]
    
    if (length(points) == 0) next
    
    # Ensemble point forecast (weighted average)
    ensemble_point <- mean(points)
    
    # Collect interval bounds
    all_lowers <- lapply(forecasts, function(f) {
      if (!is.null(f[[h_key]])) f[[h_key]]$lower else NA
    })
    all_uppers <- lapply(forecasts, function(f) {
      if (!is.null(f[[h_key]])) f[[h_key]]$upper else NA
    })
    
    # Average the intervals
    ensemble_lower <- rowMeans(do.call(cbind, all_lowers), na.rm = TRUE)
    ensemble_upper <- rowMeans(do.call(cbind, all_uppers), na.rm = TRUE)
    
    # Forecast dispersion (disagreement between methods)
    dispersion <- sd(points) / mean(points) * 100
    
    ensemble[[h_key]] <- list(
      horizon = h,
      point = ensemble_point,
      lower = ensemble_lower,
      upper = ensemble_upper,
      n_methods = length(points),
      dispersion_pct = round(dispersion, 2),
      confidence = case_when(
        dispersion < 2 ~ "high",
        dispersion < 5 ~ "medium",
        TRUE ~ "low"
      )
    )
  }
  
  ensemble
}

#' Calculate historical forecast accuracy
calculate_forecast_accuracy <- function(prices, methods, horizons) {
  
  n <- length(prices)
  min_history <- 100
  
  if (n < min_history + max(horizons)) {
    return(list(available = FALSE, reason = "Insufficient history"))
  }
  
  # Walk-forward validation
  errors <- list()
  
  test_start <- min_history
  test_end <- n - max(horizons)
  
  # Sample test points (every 5th day to speed up)
  test_points <- seq(test_start, test_end, by = 5)
  
  for (h in horizons) {
    h_errors <- numeric()
    
    for (t in test_points) {
      train_data <- prices[1:t]
      actual <- prices[t + h]
      
      # Simple ARIMA forecast for accuracy check
      fc <- tryCatch({
        model <- forecast::auto.arima(train_data, stepwise = TRUE, approximation = TRUE)
        as.numeric(forecast::forecast(model, h = h)$mean[h])
      }, error = function(e) NA)
      
      if (!is.na(fc)) {
        error_pct <- abs(fc - actual) / actual * 100
        h_errors <- c(h_errors, error_pct)
      }
    }
    
    errors[[paste0("h", h)]] <- list(
      horizon = h,
      mape = round(mean(h_errors, na.rm = TRUE), 2),
      median_ape = round(median(h_errors, na.rm = TRUE), 2),
      n_tests = length(h_errors)
    )
  }
  
  list(
    available = TRUE,
    by_horizon = errors,
    overall_mape = round(mean(sapply(errors, `[[`, "mape")), 2)
  )
}
```

### 4.2 Price Range Prediction

```r
# R/analysis/price_ranges.R

#' Generate short-term and long-term price range predictions
#' @param forecast Forecast object from generate_forecast()
#' @param regime Current regime
#' @param ta Technical analysis results
#' @return Price range predictions with probabilities
predict_price_ranges <- function(forecast, regime, ta) {
  
  if (is.null(forecast) || is.null(forecast$ensemble)) {
    return(NULL)
  }
  
  current_price <- forecast$current_price
  
  # ============================================
  # SHORT-TERM RANGES (1-5 days)
  # ============================================
  
  short_term <- list()
  
  # Use 1-day and 5-day horizons
  for (h in c(1, 5)) {
    h_key <- paste0("h", h)
    fc <- forecast$ensemble[[h_key]]
    
    if (!is.null(fc)) {
      # Adjust ranges based on regime
      regime_adj <- get_regime_adjustment(regime$regime, h)
      
      short_term[[h_key]] <- list(
        horizon_days = h,
        point_estimate = round(fc$point * regime_adj$point_mult, 2),
        
        # Probability bands
        range_50pct = list(
          low = round(fc$lower[1] * regime_adj$range_mult, 2),
          high = round(fc$upper[1] * regime_adj$range_mult, 2)
        ),
        range_80pct = list(
          low = round(fc$lower[2] * regime_adj$range_mult, 2),
          high = round(fc$upper[2] * regime_adj$range_mult, 2)
        ),
        range_95pct = list(
          low = round(fc$lower[3] * regime_adj$range_mult, 2),
          high = round(fc$upper[3] * regime_adj$range_mult, 2)
        ),
        
        # Direction probability
        prob_up = calculate_direction_prob(fc, current_price, "up"),
        prob_down = calculate_direction_prob(fc, current_price, "down"),
        
        confidence = fc$confidence
      )
    }
  }
  
  # ============================================
  # LONG-TERM RANGES (10-20 days)
  # ============================================
  
  long_term <- list()
  
  for (h in c(10, 20)) {
    h_key <- paste0("h", h)
    fc <- forecast$ensemble[[h_key]]
    
    if (!is.null(fc)) {
      regime_adj <- get_regime_adjustment(regime$regime, h)
      
      long_term[[h_key]] <- list(
        horizon_days = h,
        point_estimate = round(fc$point * regime_adj$point_mult, 2),
        
        range_50pct = list(
          low = round(fc$lower[1] * regime_adj$range_mult, 2),
          high = round(fc$upper[1] * regime_adj$range_mult, 2)
        ),
        range_80pct = list(
          low = round(fc$lower[2] * regime_adj$range_mult, 2),
          high = round(fc$upper[2] * regime_adj$range_mult, 2)
        ),
        range_95pct = list(
          low = round(fc$lower[3] * regime_adj$range_mult, 2),
          high = round(fc$upper[3] * regime_adj$range_mult, 2)
        ),
        
        prob_up = calculate_direction_prob(fc, current_price, "up"),
        prob_down = calculate_direction_prob(fc, current_price, "down"),
        
        confidence = fc$confidence
      )
    }
  }
  
  # ============================================
  # TA-BASED KEY LEVELS
  # ============================================
  
  key_levels <- list()
  
  if (!is.null(ta)) {
    if (!is.null(ta$key_levels)) {
      key_levels$support <- ta$key_levels$h4_support %||% ta$key_levels$daily_support
      key_levels$resistance <- ta$key_levels$h4_resistance %||% ta$key_levels$daily_resistance
    }
    
    # Check if forecast ranges align with TA levels
    key_levels$support_within_80pct <- !is.null(short_term$h5) && 
      short_term$h5$range_80pct$low <= key_levels$support
    
    key_levels$resistance_within_80pct <- !is.null(short_term$h5) &&
      short_term$h5$range_80pct$high >= key_levels$resistance
  }
  
  list(
    current_price = current_price,
    short_term = short_term,
    long_term = long_term,
    key_levels = key_levels,
    generated_at = Sys.time(),
    regime_used = regime$regime,
    forecast_accuracy = forecast$accuracy
  )
}

#' Get regime-based adjustment factors
get_regime_adjustment <- function(regime, horizon) {
  
  # Adjustments based on historical regime performance
  adjustments <- list(
    risk_on = list(
      point_mult = 1.02,  # Slight upward bias
      range_mult = 0.95   # Tighter ranges in calm markets
    ),
    mixed = list(
      point_mult = 1.0,
      range_mult = 1.0
    ),
    risk_off = list(
      point_mult = 0.98,  # Slight downward bias
      range_mult = 1.1    # Wider ranges
    ),
    stress = list(
      point_mult = 0.95,  # Stronger downward bias
      range_mult = 1.3    # Much wider ranges
    )
  )
  
  adj <- adjustments[[regime]] %||% adjustments$mixed
  
  # Increase range widening for longer horizons
  if (horizon > 5) {
    adj$range_mult <- adj$range_mult * (1 + 0.05 * (horizon - 5))
  }
  
  adj
}

#' Calculate direction probability
calculate_direction_prob <- function(fc, current_price, direction) {
  
  # Use normal distribution assumption
  point <- fc$point
  
  # Estimate standard deviation from 80% interval
  if (length(fc$upper) >= 2 && length(fc$lower) >= 2) {
    interval_width <- fc$upper[2] - fc$lower[2]
    # 80% interval ≈ 2.56 standard deviations
    sigma <- interval_width / 2.56
    
    if (direction == "up") {
      prob <- 1 - pnorm(current_price, mean = point, sd = sigma)
    } else {
      prob <- pnorm(current_price, mean = point, sd = sigma)
    }
    
    return(round(prob * 100, 1))
  }
  
  50  # Default to 50/50 if can't calculate
}
```

---

## 5. Composite Scoring System

### 5.1 Unified Composite Score

```r
# R/analysis/composite_score.R

#' Calculate comprehensive composite score for trading decisions
#' @param regime Regime classification
#' @param cross_asset Cross-asset context
#' @param ta Technical analysis
#' @param forecast Forecasts
#' @param instrument Instrument being scored
#' @return Composite score with breakdown
calculate_composite_score <- function(regime, 
                                      cross_asset, 
                                      ta, 
                                      forecast = NULL,
                                      instrument = "BTC") {
  
  logger::log_info("Calculating composite score for {instrument}")
  
  components <- list()
  weights <- list()
  
  # ============================================
  # COMPONENT 1: REGIME SCORE (25%)
  # ============================================
  
  regime_score <- switch(regime$regime,
    "risk_on" = 80 + regime$confidence_score * 0.2,
    "mixed" = 50,
    "risk_off" = 20 - regime$confidence_score * 0.1,
    "stress" = 10,
    50
  )
  
  components$regime <- list(
    score = regime_score,
    label = regime$regime,
    confidence = regime$confidence
  )
  weights$regime <- 0.25
  
  # ============================================
  # COMPONENT 2: CROSS-ASSET SCORE (20%)
  # ============================================
  
  cross_asset_score <- switch(cross_asset$overall,
    "supportive" = 80,
    "neutral" = 50,
    "fighting" = 20,
    50
  )
  
  # Adjust for correlation regime
  if (!is.null(cross_asset$correlations) && cross_asset$correlations$available) {
    if (cross_asset$correlations$correlation_regime == "decoupled") {
      # When BTC is decoupled, cross-asset matters less
      cross_asset_score <- 50 + (cross_asset_score - 50) * 0.5
    }
  }
  
  components$cross_asset <- list(
    score = cross_asset_score,
    backdrop = cross_asset$overall,
    correlation_regime = cross_asset$correlations$correlation_regime
  )
  weights$cross_asset <- 0.20
  
  # ============================================
  # COMPONENT 3: TECHNICAL SCORE (30%)
  # ============================================
  
  ta_score <- 50  # Default
  
  if (!is.null(ta)) {
    # Daily trend contribution
    daily_contrib <- switch(ta$daily$trend %||% "unknown",
      "uptrend" = 25,
      "downtrend" = -25,
      0
    )
    
    # 4H structure contribution
    h4_contrib <- switch(ta$h4$structure %||% "unknown",
      "uptrend" = 20,
      "downtrend" = -20,
      "range" = 0,
      0
    )
    
    # EMA state contribution
    ema_contrib <- switch(ta$ema_state$state %||% "unknown",
      "strong_bull" = 15,
      "bull" = 10,
      "strong_bear" = -15,
      "bear" = -10,
      0
    )
    
    # RSI contribution
    rsi_contrib <- 0
    if (!is.null(ta$h4$rsi)) {
      if (ta$h4$rsi < 30) rsi_contrib <- 10  # Oversold = bullish
      else if (ta$h4$rsi > 70) rsi_contrib <- -10  # Overbought = bearish
    }
    
    ta_score <- 50 + daily_contrib + h4_contrib + ema_contrib + rsi_contrib
    ta_score <- max(0, min(100, ta_score))
  }
  
  components$technical <- list(
    score = ta_score,
    daily_trend = ta$daily$trend,
    h4_structure = ta$h4$structure,
    ema_state = ta$ema_state$state
  )
  weights$technical <- 0.30
  
  # ============================================
  # COMPONENT 4: FORECAST SCORE (15%)
  # ============================================
  
  forecast_score <- 50  # Default
  
  if (!is.null(forecast) && !is.null(forecast$ensemble)) {
    h5_fc <- forecast$ensemble$h5
    
    if (!is.null(h5_fc)) {
      # Score based on expected return
      expected_return <- (h5_fc$point / forecast$current_price - 1) * 100
      
      forecast_score <- 50 + expected_return * 5  # Scale: 1% expected return = 5 points
      forecast_score <- max(0, min(100, forecast_score))
      
      # Adjust for forecast confidence
      conf_mult <- switch(h5_fc$confidence,
        "high" = 1.0,
        "medium" = 0.8,
        "low" = 0.6,
        0.7
      )
      
      forecast_score <- 50 + (forecast_score - 50) * conf_mult
    }
  }
  
  components$forecast <- list(
    score = forecast_score,
    available = !is.null(forecast)
  )
  weights$forecast <- 0.15
  
  # ============================================
  # COMPONENT 5: MOMENTUM/FLOW SCORE (10%)
  # ============================================
  
  momentum_score <- 50
  
  if (!is.null(ta) && !is.null(ta$h4)) {
    # MACD momentum
    if (!is.null(ta$h4$macd_bullish)) {
      momentum_score <- if (ta$h4$macd_bullish) 65 else 35
    }
    
    # Recent momentum
    if (!is.null(cross_asset$spy$momentum_5d)) {
      spy_momentum <- cross_asset$spy$momentum_5d
      momentum_score <- momentum_score + spy_momentum * 2
    }
  }
  
  components$momentum <- list(
    score = max(0, min(100, momentum_score))
  )
  weights$momentum <- 0.10
  
  # ============================================
  # CALCULATE FINAL COMPOSITE
  # ============================================
  
  total_weight <- sum(unlist(weights))
  
  weighted_sum <- sum(sapply(names(components), function(comp) {
    components[[comp]]$score * weights[[comp]]
  }))
  
  composite_score <- weighted_sum / total_weight
  
  # ============================================
  # DETERMINE SIGNAL AND CONFIDENCE
  # ============================================
  
  signal <- case_when(
    composite_score >= 70 ~ "strong_bullish",
    composite_score >= 60 ~ "bullish",
    composite_score >= 45 ~ "neutral",
    composite_score >= 30 ~ "bearish",
    TRUE ~ "strong_bearish"
  )
  
  # Confidence based on component agreement
  component_scores <- sapply(components, `[[`, "score")
  score_sd <- sd(component_scores)
  
  confidence <- case_when(
    score_sd < 10 ~ "high",
    score_sd < 20 ~ "medium",
    TRUE ~ "low"
  )
  
  list(
    score = round(composite_score, 1),
    signal = signal,
    confidence = confidence,
    components = components,
    weights = weights,
    component_agreement = round(100 - score_sd, 1),
    instrument = instrument,
    timestamp = Sys.time()
  )
}

#' Print composite score summary
print_composite_score <- function(cs) {
  cat("=== Composite Score Summary ===\n")
  cat(sprintf("Instrument: %s\n", cs$instrument))
  cat(sprintf("Score: %.1f/100 | Signal: %s | Confidence: %s\n\n",
              cs$score, cs$signal, cs$confidence))
  
  cat("Component Breakdown:\n")
  for (comp_name in names(cs$components)) {
    comp <- cs$components[[comp_name]]
    weight <- cs$weights[[comp_name]] * 100
    cat(sprintf("  %s: %.1f (weight: %.0f%%)\n", 
                comp_name, comp$score, weight))
  }
  
  cat(sprintf("\nComponent Agreement: %.1f%%\n", cs$component_agreement))
}
```

---

## 6. Accuracy Tracking & Quality Metrics

### 6.1 Accuracy Targets

| Component | Metric | Target | Measurement Period |
|-----------|--------|--------|-------------------|
| Regime Classification | Directional Accuracy | >75% | 30-day forward |
| Cross-Asset Signals | Signal Reliability | >70% | 5-day forward |
| Price Forecasts (1-day) | MAPE | <3% | Rolling 60-day |
| Price Forecasts (5-day) | MAPE | <8% | Rolling 60-day |
| Price Forecasts (20-day) | MAPE | <15% | Rolling 60-day |
| Composite Score | Directional Hit Rate | >65% | 5-day forward |

### 6.2 Accuracy Tracking Implementation

```r
# R/analysis/accuracy_tracking.R

#' Track and store prediction accuracy
#' @param predictions Historical predictions
#' @param actuals Actual outcomes
#' @return Accuracy metrics database
track_accuracy <- function(predictions, actuals) {
  
  # Calculate metrics for each prediction type
  metrics <- list()
  
  # Regime accuracy
  if (!is.null(predictions$regime)) {
    metrics$regime <- calculate_regime_accuracy(
      predictions$regime,
      actuals$prices
    )
  }
  
  # Forecast accuracy
  if (!is.null(predictions$forecasts)) {
    metrics$forecasts <- calculate_forecast_accuracy_rolling(
      predictions$forecasts,
      actuals$prices
    )
  }
  
  # Composite score accuracy
  if (!is.null(predictions$composite)) {
    metrics$composite <- calculate_composite_accuracy(
      predictions$composite,
      actuals$prices
    )
  }
  
  # Store metrics
  store_accuracy_metrics(metrics)
  
  metrics
}

#' Generate accuracy report
generate_accuracy_report <- function(lookback_days = 30) {
  
  metrics <- load_accuracy_metrics(lookback_days)
  
  report <- list(
    period = sprintf("Last %d days", lookback_days),
    generated_at = Sys.time(),
    
    regime = list(
      accuracy = metrics$regime$overall_accuracy,
      by_regime = metrics$regime$by_regime,
      trend = metrics$regime$accuracy_trend
    ),
    
    forecasts = list(
      mape_1d = metrics$forecasts$mape_1d,
      mape_5d = metrics$forecasts$mape_5d,
      mape_20d = metrics$forecasts$mape_20d,
      coverage_80pct = metrics$forecasts$coverage_80pct
    ),
    
    composite = list(
      directional_accuracy = metrics$composite$directional,
      avg_score_when_correct = metrics$composite$score_correct,
      avg_score_when_wrong = metrics$composite$score_wrong
    ),
    
    recommendations = generate_improvement_recommendations(metrics)
  )
  
  structure(report, class = c("accuracy_report", "list"))
}
```

---

## 7. Acceptance Criteria

### 7.1 Functional Tests

| Test | Pass Criteria |
|------|---------------|
| Regime classification | Returns one of 4 valid states |
| Regime confidence | Returns high/medium/low/very_low |
| Cross-asset analysis | All 6 assets analyzed |
| Forecast generation | Ensemble produces all horizons |
| Composite score | Returns 0-100 with breakdown |
| Price ranges | Probability bands calculated |

### 7.2 Performance Benchmarks

| Operation | Target | Actual |
|-----------|--------|--------|
| Regime classification | <200ms | TBD |
| Cross-asset context | <300ms | TBD |
| BTC TA (multi-TF) | <500ms | TBD |
| Forecast generation | <2s | TBD |
| Composite score | <100ms | TBD |
| Full analysis pipeline | <5s | TBD |

---

## 8. Deliverables Checklist

- [ ] `R/analysis/classify_regime.R`
- [ ] `R/analysis/regime_accuracy.R`
- [ ] `R/analysis/cross_asset_context.R`
- [ ] `R/analysis/btc_ta_engine.R`
- [ ] `R/analysis/metals_ta_engine.R`
- [ ] `R/analysis/forecasting.R`
- [ ] `R/analysis/price_ranges.R`
- [ ] `R/analysis/composite_score.R`
- [ ] `R/analysis/accuracy_tracking.R`
- [ ] `config/regime_definitions.yml`
- [ ] Unit tests for all modules

---

## 9. Phase Exit Criteria

| Criterion | Verification |
|-----------|--------------|
| All unit tests pass | `devtools::test()` |
| Regime accuracy >70% | Backtesting |
| Forecast MAPE <10% (5-day) | Validation set |
| Composite score correlates with returns | Statistical test |
| Full pipeline <5s | Benchmark |
| Documentation complete | Review |

---

*Phase 3 TRS Complete*
