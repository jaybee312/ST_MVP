# Phase 4: Miner Analytics & Beta Modeling
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 5-6  
**Status:** Specification Complete  
**Dependencies:** Phase 1-3 (Foundation, Data, Analysis)

---

## 1. Executive Summary

Phase 4 implements comprehensive miner analytics including dynamic beta calculation, correlation analysis, scenario modeling, and options-informed position sizing. This phase enables the system to evaluate 50+ BTC-related equities, gold miners, and silver miners with accurate beta modeling and risk/reward quantification for both spot and options strategies.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Dynamic beta calculation | Rolling 20/60/120-day betas for all miners | P0 |
| Correlation matrix | Real-time cross-asset correlations | P0 |
| Scenario analysis | 5-scenario price projections per miner | P0 |
| Options-aware sizing | IV-adjusted position recommendations | P1 |
| Miner ranking system | Regime-adaptive scoring | P0 |
| Profit/exit triggers | Automated level calculation | P1 |

---

## 2. Beta Calculation Engine

### 2.1 Multi-Window Beta Computation

```r
# R/miners/beta_calculator.R

#' Calculate rolling beta with multiple windows
#' @param miner_data Miner price series
#' @param reference_data Reference asset (BTC or Gold) price series
#' @param windows Rolling window sizes in days
#' @return Beta analysis object
calculate_miner_beta <- function(miner_data, 
                                  reference_data,
                                  windows = c(20, 60, 120),
                                  min_observations = 15) {
  
  if (is.null(miner_data) || is.null(reference_data)) {
    return(NULL)
  }
  
  # Align data
  aligned <- align_price_series(miner_data$data, reference_data$data)
  
  if (nrow(aligned$miner) < min_observations) {
    logger::log_warn("Insufficient data for beta calculation")
    return(NULL)
  }
  
  # Calculate returns
  miner_returns <- diff(log(as.numeric(aligned$miner[, "Close"])))
  ref_returns <- diff(log(as.numeric(aligned$reference[, "Close"])))
  
  betas <- list()
  
  for (window in windows) {
    window_name <- paste0("beta_", window, "d")
    
    if (length(miner_returns) >= window) {
      # Rolling beta
      rolling_beta <- calculate_rolling_beta(
        miner_returns, 
        ref_returns, 
        window
      )
      
      # Current beta (last value)
      current_beta <- tail(rolling_beta$beta, 1)
      
      # Beta trend (is it increasing or decreasing?)
      if (length(rolling_beta$beta) >= 10) {
        recent_betas <- tail(rolling_beta$beta, 10)
        beta_trend <- lm(recent_betas ~ seq_along(recent_betas))$coefficients[2]
        beta_trend_dir <- case_when(
          beta_trend > 0.01 ~ "increasing",
          beta_trend < -0.01 ~ "decreasing",
          TRUE ~ "stable"
        )
      } else {
        beta_trend_dir <- "unknown"
      }
      
      betas[[window_name]] <- list(
        window = window,
        current = round(current_beta, 3),
        mean = round(mean(rolling_beta$beta, na.rm = TRUE), 3),
        min = round(min(rolling_beta$beta, na.rm = TRUE), 3),
        max = round(max(rolling_beta$beta, na.rm = TRUE), 3),
        std = round(sd(rolling_beta$beta, na.rm = TRUE), 3),
        trend = beta_trend_dir,
        history = rolling_beta
      )
    }
  }
  
  # Calculate R-squared (explanatory power)
  full_model <- lm(miner_returns ~ ref_returns)
  r_squared <- summary(full_model)$r.squared
  
  # Calculate alpha (excess return)
  alpha_daily <- full_model$coefficients[1]
  alpha_annualized <- (1 + alpha_daily)^252 - 1
  
  # Residual volatility (idiosyncratic risk)
  residual_vol <- sd(full_model$residuals) * sqrt(252) * 100
  
  list(
    ticker = miner_data$instrument$ticker,
    reference = reference_data$instrument$ticker,
    betas = betas,
    primary_beta = betas$beta_60d$current %||% betas$beta_20d$current,
    r_squared = round(r_squared, 3),
    alpha_annualized = round(alpha_annualized * 100, 2),
    residual_volatility = round(residual_vol, 2),
    data_points = length(miner_returns),
    calculated_at = Sys.time()
  )
}

#' Calculate rolling beta using covariance/variance method
calculate_rolling_beta <- function(asset_returns, market_returns, window) {
  
  n <- length(asset_returns)
  betas <- rep(NA, n)
  correlations <- rep(NA, n)
  
  for (i in window:n) {
    start_idx <- i - window + 1
    
    asset_window <- asset_returns[start_idx:i]
    market_window <- market_returns[start_idx:i]
    
    # Remove any NA values
    valid_idx <- !is.na(asset_window) & !is.na(market_window)
    
    if (sum(valid_idx) >= window * 0.8) {
      cov_am <- cov(asset_window[valid_idx], market_window[valid_idx])
      var_m <- var(market_window[valid_idx])
      
      betas[i] <- cov_am / var_m
      correlations[i] <- cor(asset_window[valid_idx], market_window[valid_idx])
    }
  }
  
  list(
    beta = betas,
    correlation = correlations,
    window = window
  )
}

#' Calculate beta for entire miner universe
calculate_universe_betas <- function(miner_universe, 
                                      btc_data, 
                                      gold_data = NULL,
                                      silver_data = NULL,
                                      parallel = TRUE) {
  
  logger::log_info("Calculating betas for {length(miner_universe)} miners")
  
  results <- list()
  
  process_miner <- function(miner_data) {
    ticker <- miner_data$instrument$ticker
    category <- miner_data$instrument$metadata$category %||% "unknown"
    
    # Determine reference asset
    reference <- switch(category,
      "btc_miner" = btc_data,
      "btc_treasury" = btc_data,
      "gold_miner" = gold_data,
      "silver_miner" = silver_data,
      btc_data  # default to BTC
    )
    
    if (is.null(reference)) {
      return(NULL)
    }
    
    beta_result <- calculate_miner_beta(miner_data, reference)
    
    if (!is.null(beta_result)) {
      beta_result$category <- category
      beta_result$reference_asset <- reference$instrument$ticker
    }
    
    beta_result
  }
  
  if (parallel && length(miner_universe) > 10) {
    n_cores <- min(parallel::detectCores() - 1, 8)
    results <- parallel::mclapply(miner_universe, process_miner, mc.cores = n_cores)
  } else {
    results <- lapply(miner_universe, process_miner)
  }
  
  # Name results by ticker
  names(results) <- sapply(miner_universe, function(m) m$instrument$ticker)
  
  # Remove NULLs
  results <- Filter(Negate(is.null), results)
  
  logger::log_info("Calculated betas for {length(results)} miners")
  
  structure(results, class = c("universe_betas", "list"))
}
```

### 2.2 Correlation Analysis

```r
# R/miners/correlation_analysis.R

#' Build comprehensive correlation matrix
#' @param universe_data All price series
#' @param lookback Correlation lookback period
#' @return Correlation analysis object
build_correlation_matrix <- function(universe_data, lookback = 60) {
  
  logger::log_info("Building correlation matrix (lookback: {lookback} days)")
  
  # Extract aligned returns
  returns_list <- list()
  
  for (name in names(universe_data)) {
    data <- universe_data[[name]]
    if (!is.null(data) && !is.null(data$data) && nrow(data$data) >= lookback) {
      close <- as.numeric(data$data[, "Close"])
      returns <- tail(diff(log(close)), lookback)
      returns_list[[name]] <- returns
    }
  }
  
  if (length(returns_list) < 3) {
    logger::log_warn("Insufficient assets for correlation matrix")
    return(NULL)
  }
  
  # Build matrix
  returns_matrix <- do.call(cbind, returns_list)
  cor_matrix <- cor(returns_matrix, use = "pairwise.complete.obs")
  
  # Identify clusters
  clusters <- identify_correlation_clusters(cor_matrix)
  
  # Key correlations for BTC-related trading
  key_correlations <- extract_key_correlations(cor_matrix)
  
  # Correlation regime detection
  avg_correlation <- mean(cor_matrix[upper.tri(cor_matrix)], na.rm = TRUE)
  
  correlation_regime <- case_when(
    avg_correlation > 0.7 ~ "high_correlation",
    avg_correlation > 0.4 ~ "moderate_correlation",
    avg_correlation > 0.2 ~ "low_correlation",
    TRUE ~ "decorrelated"
  )
  
  list(
    matrix = cor_matrix,
    n_assets = ncol(cor_matrix),
    lookback = lookback,
    clusters = clusters,
    key_correlations = key_correlations,
    average_correlation = round(avg_correlation, 3),
    correlation_regime = correlation_regime,
    diversification_benefit = round(1 - avg_correlation, 3),
    calculated_at = Sys.time()
  )
}

#' Identify correlation clusters using hierarchical clustering
identify_correlation_clusters <- function(cor_matrix) {
  
  # Convert correlation to distance
  dist_matrix <- as.dist(1 - cor_matrix)
  
  # Hierarchical clustering
  hc <- hclust(dist_matrix, method = "ward.D2")
  
  # Cut tree to get clusters
  n_clusters <- min(5, floor(ncol(cor_matrix) / 3))
  clusters <- cutree(hc, k = n_clusters)
  
  # Organize by cluster
  cluster_members <- split(names(clusters), clusters)
  
  # Calculate within-cluster correlation
  cluster_stats <- lapply(seq_along(cluster_members), function(i) {
    members <- cluster_members[[i]]
    if (length(members) > 1) {
      sub_matrix <- cor_matrix[members, members]
      avg_cor <- mean(sub_matrix[upper.tri(sub_matrix)])
    } else {
      avg_cor <- 1
    }
    
    list(
      cluster_id = i,
      members = members,
      n_members = length(members),
      avg_internal_correlation = round(avg_cor, 3)
    )
  })
  
  list(
    assignments = clusters,
    cluster_details = cluster_stats,
    n_clusters = n_clusters
  )
}

#' Extract key correlations for trading decisions
extract_key_correlations <- function(cor_matrix) {
  
  key_pairs <- list(
    c("BTC", "SPY"),
    c("BTC", "GOLD"),
    c("BTC", "MSTR"),
    c("BTC", "MARA"),
    c("BTC", "RIOT"),
    c("MSTR", "MARA"),
    c("GOLD", "GDX"),
    c("GOLD", "SILVER"),
    c("SPY", "VIX")
  )
  
  results <- list()
  
  for (pair in key_pairs) {
    asset1 <- pair[1]
    asset2 <- pair[2]
    
    # Find matching columns (case-insensitive partial match)
    col1 <- grep(asset1, colnames(cor_matrix), ignore.case = TRUE, value = TRUE)[1]
    col2 <- grep(asset2, colnames(cor_matrix), ignore.case = TRUE, value = TRUE)[1]
    
    if (!is.na(col1) && !is.na(col2)) {
      correlation <- cor_matrix[col1, col2]
      
      pair_name <- paste(asset1, asset2, sep = "_")
      results[[pair_name]] <- list(
        asset1 = col1,
        asset2 = col2,
        correlation = round(correlation, 3),
        strength = case_when(
          abs(correlation) > 0.7 ~ "strong",
          abs(correlation) > 0.4 ~ "moderate",
          abs(correlation) > 0.2 ~ "weak",
          TRUE ~ "negligible"
        ),
        direction = if (correlation > 0) "positive" else "negative"
      )
    }
  }
  
  results
}
```

---

## 3. Scenario Analysis Engine

### 3.1 Multi-Scenario Price Projections

```r
# R/miners/scenario_analysis.R

#' Generate scenario-based price projections
#' @param miner_beta Beta analysis for miner
#' @param current_miner_price Current miner price
#' @param btc_scenarios BTC scenario definitions
#' @param horizon_days Projection horizon
#' @return Scenario projections
generate_miner_scenarios <- function(miner_beta,
                                      current_miner_price,
                                      btc_scenarios = NULL,
                                      horizon_days = 30) {
  
  if (is.null(btc_scenarios)) {
    btc_scenarios <- get_default_btc_scenarios()
  }
  
  beta <- miner_beta$primary_beta
  alpha <- miner_beta$alpha_annualized / 100 / 252 * horizon_days
  residual_vol <- miner_beta$residual_volatility / 100 / sqrt(252) * sqrt(horizon_days)
  
  scenarios <- list()
  
  for (scenario_name in names(btc_scenarios)) {
    scenario <- btc_scenarios[[scenario_name]]
    
    btc_return <- scenario$btc_return_pct / 100
    
    # Expected miner return = alpha + beta * market_return
    expected_miner_return <- alpha + beta * btc_return
    
    # Price projections with confidence bands
    expected_price <- current_miner_price * (1 + expected_miner_return)
    
    # Use residual volatility for confidence bands
    price_low <- current_miner_price * (1 + expected_miner_return - 1.96 * residual_vol)
    price_high <- current_miner_price * (1 + expected_miner_return + 1.96 * residual_vol)
    
    scenarios[[scenario_name]] <- list(
      scenario = scenario_name,
      probability = scenario$probability,
      btc_return_pct = scenario$btc_return_pct,
      
      miner_expected_return_pct = round(expected_miner_return * 100, 2),
      miner_price_expected = round(expected_price, 2),
      miner_price_low = round(price_low, 2),
      miner_price_high = round(price_high, 2),
      
      dollar_gain_expected = round(expected_price - current_miner_price, 2),
      
      # Risk metrics
      max_drawdown_estimate = round(-beta * abs(scenario$max_btc_drawdown_pct), 2),
      volatility_contribution = round(residual_vol * 100, 2)
    )
  }
  
  # Expected value across scenarios
  ev <- sum(sapply(scenarios, function(s) {
    s$probability * s$miner_expected_return_pct
  }))
  
  list(
    ticker = miner_beta$ticker,
    current_price = current_miner_price,
    beta_used = beta,
    horizon_days = horizon_days,
    scenarios = scenarios,
    expected_value_pct = round(ev, 2),
    generated_at = Sys.time()
  )
}

#' Default BTC scenario definitions
get_default_btc_scenarios <- function() {
  list(
    extreme_bear = list(
      btc_return_pct = -40,
      max_btc_drawdown_pct = -50,
      probability = 0.05,
      description = "Black swan / major crash"
    ),
    bear = list(
      btc_return_pct = -20,
      max_btc_drawdown_pct = -30,
      probability = 0.15,
      description = "Significant correction"
    ),
    base = list(
      btc_return_pct = 5,
      max_btc_drawdown_pct = -15,
      probability = 0.40,
      description = "Consolidation / slight uptrend"
    ),
    bull = list(
      btc_return_pct = 25,
      max_btc_drawdown_pct = -10,
      probability = 0.30,
      description = "Continuation of uptrend"
    ),
    extreme_bull = list(
      btc_return_pct = 50,
      max_btc_drawdown_pct = -15,
      probability = 0.10,
      description = "Euphoric rally / new ATH"
    )
  )
}

#' Calculate risk/reward metrics for a miner
calculate_risk_reward <- function(scenario_analysis) {
  
  scenarios <- scenario_analysis$scenarios
  current <- scenario_analysis$current_price
  
  # Probability-weighted upside
  upside_scenarios <- Filter(function(s) s$btc_return_pct > 0, scenarios)
  weighted_upside <- sum(sapply(upside_scenarios, function(s) {
    s$probability * s$miner_expected_return_pct
  }))
  
  # Probability-weighted downside
  downside_scenarios <- Filter(function(s) s$btc_return_pct < 0, scenarios)
  weighted_downside <- sum(sapply(downside_scenarios, function(s) {
    s$probability * abs(s$miner_expected_return_pct)
  }))
  
  # Risk/reward ratio
  risk_reward <- if (weighted_downside > 0) {
    weighted_upside / weighted_downside
  } else {
    Inf
  }
  
  # Maximum potential loss (extreme bear scenario)
  max_loss <- min(sapply(scenarios, function(s) s$miner_expected_return_pct))
  
  # Maximum potential gain (extreme bull scenario)
  max_gain <- max(sapply(scenarios, function(s) s$miner_expected_return_pct))
  
  list(
    risk_reward_ratio = round(risk_reward, 2),
    weighted_upside_pct = round(weighted_upside, 2),
    weighted_downside_pct = round(weighted_downside, 2),
    max_loss_pct = round(max_loss, 2),
    max_gain_pct = round(max_gain, 2),
    expected_value_pct = scenario_analysis$expected_value_pct,
    attractiveness = case_when(
      risk_reward > 2.0 && scenario_analysis$expected_value_pct > 5 ~ "highly_attractive",
      risk_reward > 1.5 && scenario_analysis$expected_value_pct > 0 ~ "attractive",
      risk_reward > 1.0 ~ "neutral",
      TRUE ~ "unattractive"
    )
  )
}
```

---

## 4. Options-Aware Position Sizing

### 4.1 Implied Volatility Integration

```r
# R/miners/options_integration.R

#' Options-aware miner analysis
#' @param miner_ticker Miner symbol
#' @param miner_analysis Miner scenario analysis
#' @param options_data Options chain data (if available)
#' @return Options-enhanced analysis
analyze_miner_options <- function(miner_ticker,
                                   miner_analysis,
                                   options_data = NULL) {
  
  result <- list(
    ticker = miner_ticker,
    options_available = !is.null(options_data)
  )
  
  if (!is.null(options_data)) {
    # Extract IV data
    result$iv_analysis <- analyze_implied_volatility(options_data)
    
    # Calculate IV percentile
    result$iv_percentile <- calculate_iv_percentile(miner_ticker, result$iv_analysis$atm_iv)
    
    # Recommended strategies based on IV
    result$strategy_recommendations <- recommend_options_strategies(
      miner_analysis,
      result$iv_analysis,
      result$iv_percentile
    )
    
    # Strike recommendations
    result$strike_recommendations <- recommend_strikes(
      miner_analysis$current_price,
      miner_analysis$scenarios,
      options_data
    )
  } else {
    # Without options data, provide spot-only recommendations
    result$strategy_recommendations <- list(
      primary = "spot_position",
      rationale = "Options data unavailable"
    )
  }
  
  result
}

#' Analyze implied volatility from options chain
analyze_implied_volatility <- function(options_data) {
  
  # ATM IV (30-day equivalent)
  atm_calls <- options_data$calls[abs(options_data$calls$strike - options_data$spot) < options_data$spot * 0.02, ]
  atm_puts <- options_data$puts[abs(options_data$puts$strike - options_data$spot) < options_data$spot * 0.02, ]
  
  atm_iv <- mean(c(atm_calls$impliedVolatility, atm_puts$impliedVolatility), na.rm = TRUE) * 100
  
  # IV skew (put IV - call IV at same delta)
  otm_put_iv <- mean(options_data$puts[options_data$puts$strike < options_data$spot * 0.95, "impliedVolatility"], na.rm = TRUE) * 100
  otm_call_iv <- mean(options_data$calls[options_data$calls$strike > options_data$spot * 1.05, "impliedVolatility"], na.rm = TRUE) * 100
  
  skew <- otm_put_iv - otm_call_iv
  
  list(
    atm_iv = round(atm_iv, 1),
    put_iv = round(otm_put_iv, 1),
    call_iv = round(otm_call_iv, 1),
    skew = round(skew, 1),
    skew_interpretation = case_when(
      skew > 10 ~ "fear_elevated",
      skew > 5 ~ "slightly_fearful",
      skew > -5 ~ "neutral",
      TRUE ~ "complacent"
    )
  )
}

#' Recommend options strategies based on outlook and IV
recommend_options_strategies <- function(miner_analysis, iv_analysis, iv_percentile) {
  
  ev <- miner_analysis$expected_value_pct
  iv <- iv_analysis$atm_iv
  skew <- iv_analysis$skew
  
  strategies <- list()
  
  # High IV environment
  if (iv_percentile > 70) {
    if (ev > 10) {
      strategies$primary <- list(
        strategy = "bull_put_spread",
        rationale = "High IV favors selling premium; bullish outlook",
        risk_level = "moderate"
      )
      strategies$alternative <- list(
        strategy = "covered_call",
        rationale = "Collect premium while holding spot"
      )
    } else if (ev < -5) {
      strategies$primary <- list(
        strategy = "bear_call_spread",
        rationale = "High IV, bearish outlook",
        risk_level = "moderate"
      )
    } else {
      strategies$primary <- list(
        strategy = "iron_condor",
        rationale = "High IV, neutral outlook - collect time decay",
        risk_level = "moderate"
      )
    }
  }
  # Low IV environment
  else if (iv_percentile < 30) {
    if (ev > 10) {
      strategies$primary <- list(
        strategy = "long_call",
        rationale = "Low IV makes options cheap; bullish outlook",
        risk_level = "defined"
      )
      strategies$alternative <- list(
        strategy = "call_debit_spread",
        rationale = "Reduce cost while maintaining upside"
      )
    } else if (ev < -5) {
      strategies$primary <- list(
        strategy = "long_put",
        rationale = "Low IV, bearish protection is cheap",
        risk_level = "defined"
      )
    }
  }
  # Normal IV
  else {
    if (ev > 15) {
      strategies$primary <- list(
        strategy = "call_debit_spread",
        rationale = "Moderate IV, strong bullish outlook",
        risk_level = "defined"
      )
    } else if (ev > 5) {
      strategies$primary <- list(
        strategy = "long_stock_with_protective_put",
        rationale = "Bullish with downside protection",
        risk_level = "protected"
      )
    } else {
      strategies$primary <- list(
        strategy = "cash_secured_put",
        rationale = "Generate income at lower entry price",
        risk_level = "moderate"
      )
    }
  }
  
  strategies$iv_context <- list(
    iv_percentile = iv_percentile,
    iv_level = iv,
    environment = case_when(
      iv_percentile > 70 ~ "high_iv",
      iv_percentile < 30 ~ "low_iv",
      TRUE ~ "normal_iv"
    )
  )
  
  strategies
}

#' Recommend specific strikes based on scenarios
recommend_strikes <- function(current_price, scenarios, options_data) {
  
  # Bull case target
  bull_target <- scenarios$bull$miner_price_expected
  
  # Bear case floor
  bear_floor <- scenarios$bear$miner_price_low
  
  # Find appropriate strikes
  call_strikes <- options_data$calls$strike
  put_strikes <- options_data$puts$strike
  
  # Long call strike: slightly OTM, near bull target probability
  recommended_long_call <- call_strikes[which.min(abs(call_strikes - current_price * 1.05))]
  
  # Protective put strike: at bear floor level
  recommended_protective_put <- put_strikes[which.min(abs(put_strikes - bear_floor))]
  
  # Short put strike (for CSP): below bear case
  recommended_short_put <- put_strikes[which.min(abs(put_strikes - current_price * 0.85))]
  
  list(
    long_call = list(
      strike = recommended_long_call,
      distance_pct = round((recommended_long_call / current_price - 1) * 100, 1),
      scenario_alignment = "bull"
    ),
    protective_put = list(
      strike = recommended_protective_put,
      distance_pct = round((recommended_protective_put / current_price - 1) * 100, 1),
      scenario_alignment = "bear_protection"
    ),
    short_put = list(
      strike = recommended_short_put,
      distance_pct = round((recommended_short_put / current_price - 1) * 100, 1),
      scenario_alignment = "income_generation"
    )
  )
}
```

---

## 5. Miner Ranking System

### 5.1 Regime-Adaptive Ranking

```r
# R/miners/miner_ranking.R

#' Rank miners based on current regime and analysis
#' @param miner_analyses List of miner analysis objects
#' @param regime Current regime classification
#' @param cross_asset Cross-asset context
#' @return Ranked miner list
rank_miners <- function(miner_analyses, regime, cross_asset = NULL) {
  
  logger::log_info("Ranking {length(miner_analyses)} miners for regime: {regime$regime}")
  
  # Get regime-specific weights
  weights <- get_ranking_weights(regime$regime)
  
  rankings <- lapply(names(miner_analyses), function(ticker) {
    analysis <- miner_analyses[[ticker]]
    
    if (is.null(analysis)) return(NULL)
    
    # Calculate component scores
    scores <- list()
    
    # 1. Risk/Reward Score (0-100)
    rr <- analysis$risk_reward
    scores$risk_reward <- min(100, max(0, rr$risk_reward_ratio * 30))
    
    # 2. Expected Value Score (0-100)
    ev <- analysis$expected_value_pct
    scores$expected_value <- min(100, max(0, 50 + ev * 2))
    
    # 3. Beta Score (regime-dependent)
    beta <- analysis$beta_used
    if (regime$regime %in% c("risk_on", "mixed")) {
      # Higher beta is better in risk-on
      scores$beta <- min(100, max(0, beta * 40))
    } else {
      # Lower beta is better in risk-off
      scores$beta <- min(100, max(0, 100 - beta * 30))
    }
    
    # 4. Correlation Score (diversification benefit)
    if (!is.null(cross_asset) && !is.null(cross_asset$correlations)) {
      # Lower correlation with SPY = higher diversification score
      # This is simplified; actual implementation would look up specific correlation
      scores$diversification <- 50  # Placeholder
    } else {
      scores$diversification <- 50
    }
    
    # 5. Liquidity Score (based on options availability)
    scores$liquidity <- if (!is.null(analysis$options_analysis) && 
                            analysis$options_analysis$options_available) 80 else 50
    
    # Calculate weighted total
    total_score <- sum(sapply(names(scores), function(s) {
      scores[[s]] * weights[[s]]
    }))
    
    list(
      ticker = ticker,
      total_score = round(total_score, 1),
      component_scores = scores,
      risk_reward_ratio = rr$risk_reward_ratio,
      expected_value_pct = ev,
      beta = beta,
      attractiveness = rr$attractiveness,
      category = analysis$category %||% "unknown"
    )
  })
  
  # Remove NULLs and sort
  rankings <- Filter(Negate(is.null), rankings)
  rankings <- rankings[order(sapply(rankings, `[[`, "total_score"), decreasing = TRUE)]
  
  # Add rank position
  for (i in seq_along(rankings)) {
    rankings[[i]]$rank <- i
  }
  
  structure(
    list(
      rankings = rankings,
      regime = regime$regime,
      weights_used = weights,
      top_picks = head(rankings, 5),
      avoid_list = tail(rankings, 3),
      generated_at = Sys.time()
    ),
    class = c("miner_rankings", "list")
  )
}

#' Get regime-specific ranking weights
get_ranking_weights <- function(regime) {
  
  weights <- switch(regime,
    "risk_on" = list(
      risk_reward = 0.20,
      expected_value = 0.35,
      beta = 0.25,
      diversification = 0.10,
      liquidity = 0.10
    ),
    "mixed" = list(
      risk_reward = 0.30,
      expected_value = 0.25,
      beta = 0.15,
      diversification = 0.15,
      liquidity = 0.15
    ),
    "risk_off" = list(
      risk_reward = 0.35,
      expected_value = 0.15,
      beta = 0.25,  # Negative weight effect via scoring
      diversification = 0.15,
      liquidity = 0.10
    ),
    "stress" = list(
      risk_reward = 0.40,
      expected_value = 0.10,
      beta = 0.30,  # Strong preference for low beta
      diversification = 0.10,
      liquidity = 0.10
    ),
    # Default
    list(
      risk_reward = 0.25,
      expected_value = 0.25,
      beta = 0.20,
      diversification = 0.15,
      liquidity = 0.15
    )
  )
  
  weights
}

#' Print miner rankings summary
print.miner_rankings <- function(x, top_n = 10, ...) {
  cat("=== Miner Rankings ===\n")
  cat(sprintf("Regime: %s | Generated: %s\n\n", 
              x$regime, format(x$generated_at, "%Y-%m-%d %H:%M")))
  
  cat("Top Picks:\n")
  for (i in seq_len(min(top_n, length(x$rankings)))) {
    r <- x$rankings[[i]]
    cat(sprintf("  %2d. %-6s | Score: %5.1f | RR: %4.2f | EV: %+5.1f%% | Beta: %4.2f\n",
                r$rank, r$ticker, r$total_score, r$risk_reward_ratio, 
                r$expected_value_pct, r$beta))
  }
  
  cat("\nAvoid List:\n")
  for (r in x$avoid_list) {
    cat(sprintf("  - %-6s | Score: %5.1f | %s\n",
                r$ticker, r$total_score, r$attractiveness))
  }
  
  invisible(x)
}
```

---

## 6. Profit Taking & Exit Triggers

### 6.1 Dynamic Level Calculation

```r
# R/miners/exit_management.R

#' Calculate profit taking and exit levels
#' @param entry_price Entry price
#' @param miner_analysis Miner analysis object
#' @param position_type "long" or "short"
#' @param risk_tolerance "conservative", "moderate", "aggressive"
#' @return Exit level recommendations
calculate_exit_levels <- function(entry_price,
                                   miner_analysis,
                                   position_type = "long",
                                   risk_tolerance = "moderate") {
  
  scenarios <- miner_analysis$scenarios
  beta <- miner_analysis$beta_used
  
  # Risk multipliers
  risk_mult <- switch(risk_tolerance,
    "conservative" = list(stop = 0.7, target1 = 0.8, target2 = 0.6),
    "moderate" = list(stop = 1.0, target1 = 1.0, target2 = 1.0),
    "aggressive" = list(stop = 1.3, target1 = 1.2, target2 = 1.5),
    list(stop = 1.0, target1 = 1.0, target2 = 1.0)
  )
  
  if (position_type == "long") {
    
    # Stop loss based on bear scenario
    bear_loss <- abs(scenarios$bear$miner_expected_return_pct) / 100
    stop_loss_pct <- bear_loss * risk_mult$stop
    stop_loss_price <- entry_price * (1 - stop_loss_pct)
    
    # Target 1: Base case profit
    base_gain <- scenarios$base$miner_expected_return_pct / 100
    target1_pct <- max(base_gain, 0.05) * risk_mult$target1
    target1_price <- entry_price * (1 + target1_pct)
    
    # Target 2: Bull case profit
    bull_gain <- scenarios$bull$miner_expected_return_pct / 100
    target2_pct <- bull_gain * risk_mult$target2
    target2_price <- entry_price * (1 + target2_pct)
    
    # Target 3: Extreme bull (moon shot)
    extreme_gain <- scenarios$extreme_bull$miner_expected_return_pct / 100
    target3_price <- entry_price * (1 + extreme_gain)
    
    # Trailing stop activation
    trailing_activation <- entry_price * 1.10  # Activate after 10% gain
    trailing_pct <- 0.08 + (beta - 1) * 0.02  # Higher beta = wider trailing stop
    
  } else {
    # Short position (inverse logic)
    
    bull_loss <- scenarios$bull$miner_expected_return_pct / 100
    stop_loss_pct <- bull_loss * risk_mult$stop
    stop_loss_price <- entry_price * (1 + stop_loss_pct)
    
    base_gain <- abs(scenarios$base$miner_expected_return_pct) / 100
    target1_pct <- max(base_gain, 0.05) * risk_mult$target1
    target1_price <- entry_price * (1 - target1_pct)
    
    bear_gain <- abs(scenarios$bear$miner_expected_return_pct) / 100
    target2_pct <- bear_gain * risk_mult$target2
    target2_price <- entry_price * (1 - target2_pct)
    
    extreme_gain <- abs(scenarios$extreme_bear$miner_expected_return_pct) / 100
    target3_price <- entry_price * (1 - extreme_gain)
    
    trailing_activation <- entry_price * 0.90
    trailing_pct <- 0.08 + (beta - 1) * 0.02
  }
  
  # Scale-out plan
  scale_out <- list(
    at_target1 = list(
      price = target1_price,
      action = "sell 30% of position",
      move_stop = "to breakeven"
    ),
    at_target2 = list(
      price = target2_price,
      action = "sell 40% of position",
      move_stop = "to target 1"
    ),
    at_target3 = list(
      price = target3_price,
      action = "sell remaining or trail",
      move_stop = "trailing stop active"
    )
  )
  
  list(
    position_type = position_type,
    entry_price = entry_price,
    risk_tolerance = risk_tolerance,
    
    stop_loss = list(
      price = round(stop_loss_price, 2),
      pct_from_entry = round(stop_loss_pct * 100, 1),
      dollar_risk = round(entry_price - stop_loss_price, 2)
    ),
    
    targets = list(
      target1 = list(
        price = round(target1_price, 2),
        pct_gain = round(target1_pct * 100, 1),
        scenario = "base"
      ),
      target2 = list(
        price = round(target2_price, 2),
        pct_gain = round(target2_pct * 100, 1),
        scenario = "bull"
      ),
      target3 = list(
        price = round(target3_price, 2),
        pct_gain = round((target3_price / entry_price - 1) * 100, 1),
        scenario = "extreme_bull"
      )
    ),
    
    trailing_stop = list(
      activation_price = round(trailing_activation, 2),
      trail_pct = round(trailing_pct * 100, 1)
    ),
    
    scale_out_plan = scale_out,
    
    risk_reward_at_target1 = round(target1_pct / stop_loss_pct, 2),
    risk_reward_at_target2 = round(target2_pct / stop_loss_pct, 2),
    
    beta_adjustment = sprintf("Adjusted for beta %.2f", beta)
  )
}

#' Generate scalping levels for short-term trades
calculate_scalp_levels <- function(current_price,
                                    volatility_pct,
                                    regime,
                                    direction = "long") {
  
  # ATR-based scalping levels
  atr_mult <- switch(regime,
    "risk_on" = 0.8,
    "mixed" = 1.0,
    "risk_off" = 1.2,
    "stress" = 1.5,
    1.0
  )
  
  atr_approx <- current_price * volatility_pct / 100
  scalp_range <- atr_approx * atr_mult
  
  if (direction == "long") {
    list(
      entry_zone = list(
        low = round(current_price - scalp_range * 0.3, 2),
        high = round(current_price, 2)
      ),
      scalp_target = round(current_price + scalp_range * 0.5, 2),
      stop_loss = round(current_price - scalp_range * 0.7, 2),
      risk_reward = round(0.5 / 0.7, 2),
      hold_time = "intraday to 2 days",
      confidence = if (regime == "risk_on") "high" else "moderate"
    )
  } else {
    list(
      entry_zone = list(
        low = round(current_price, 2),
        high = round(current_price + scalp_range * 0.3, 2)
      ),
      scalp_target = round(current_price - scalp_range * 0.5, 2),
      stop_loss = round(current_price + scalp_range * 0.7, 2),
      risk_reward = round(0.5 / 0.7, 2),
      hold_time = "intraday to 2 days",
      confidence = if (regime == "risk_off") "high" else "moderate"
    )
  }
}
```

---

## 7. Trend Confidence Scoring

### 7.1 Multi-Factor Trend Confidence

```r
# R/miners/trend_confidence.R

#' Calculate trend confidence score for position sizing
#' @param miner_data Miner price data
#' @param miner_beta Beta analysis
#' @param reference_ta Reference asset TA (BTC or Gold)
#' @return Trend confidence score
calculate_trend_confidence <- function(miner_data,
                                        miner_beta,
                                        reference_ta) {
  
  confidence_factors <- list()
  
  # Factor 1: Reference asset trend alignment (0-25)
  ref_trend <- reference_ta$daily$trend %||% "unknown"
  ref_score <- switch(ref_trend,
    "uptrend" = 25,
    "downtrend" = 0,
    "sideways" = 12,
    12
  )
  confidence_factors$reference_trend <- ref_score
  
  # Factor 2: Miner price vs MAs (0-25)
  if (!is.null(miner_data$data)) {
    close <- as.numeric(miner_data$data[, "Close"])
    n <- length(close)
    current <- close[n]
    
    sma20 <- if (n >= 20) mean(tail(close, 20)) else NA
    sma50 <- if (n >= 50) mean(tail(close, 50)) else NA
    
    above_20 <- !is.na(sma20) && current > sma20
    above_50 <- !is.na(sma50) && current > sma50
    
    ma_score <- (above_20 * 12) + (above_50 * 13)
  } else {
    ma_score <- 12
  }
  confidence_factors$moving_averages <- ma_score
  
  # Factor 3: Beta stability (0-20)
  beta_trend <- miner_beta$betas$beta_60d$trend %||% "unknown"
  beta_stability_score <- switch(beta_trend,
    "stable" = 20,
    "increasing" = 15,  # Could be good or bad depending on direction
    "decreasing" = 10,
    10
  )
  confidence_factors$beta_stability <- beta_stability_score
  
  # Factor 4: R-squared (model fit) (0-15)
  r_squared <- miner_beta$r_squared %||% 0.5
  r_squared_score <- r_squared * 15
  confidence_factors$model_fit <- round(r_squared_score, 1)
  
  # Factor 5: Momentum confirmation (0-15)
  if (!is.null(miner_data$data) && nrow(miner_data$data) >= 10) {
    close <- as.numeric(miner_data$data[, "Close"])
    mom_5d <- (tail(close, 1) / tail(close, 6)[1] - 1) * 100
    
    momentum_score <- case_when(
      mom_5d > 5 ~ 15,
      mom_5d > 2 ~ 12,
      mom_5d > 0 ~ 8,
      mom_5d > -2 ~ 5,
      TRUE ~ 0
    )
  } else {
    momentum_score <- 7
  }
  confidence_factors$momentum <- momentum_score
  
  # Calculate total
  total_confidence <- sum(unlist(confidence_factors))
  
  list(
    total_score = round(total_confidence, 1),
    max_possible = 100,
    confidence_level = case_when(
      total_confidence >= 75 ~ "high",
      total_confidence >= 50 ~ "medium",
      total_confidence >= 30 ~ "low",
      TRUE ~ "very_low"
    ),
    factors = confidence_factors,
    position_sizing_mult = case_when(
      total_confidence >= 75 ~ 1.0,
      total_confidence >= 60 ~ 0.75,
      total_confidence >= 45 ~ 0.50,
      total_confidence >= 30 ~ 0.25,
      TRUE ~ 0
    ),
    recommendation = case_when(
      total_confidence >= 75 ~ "Full position size appropriate",
      total_confidence >= 60 ~ "Reduced position size recommended",
      total_confidence >= 45 ~ "Small position or paper trade",
      total_confidence >= 30 ~ "Wait for better setup",
      TRUE ~ "Avoid position"
    )
  )
}
```

---

## 8. Acceptance Criteria

### 8.1 Functional Tests

| Test ID | Description | Pass Criteria |
|---------|-------------|---------------|
| M4-01 | Beta calculation | Returns valid beta for all liquid miners |
| M4-02 | Multi-window beta | 20/60/120 day windows calculated |
| M4-03 | Correlation matrix | All pairwise correlations computed |
| M4-04 | Scenario generation | 5 scenarios per miner |
| M4-05 | Risk/reward calc | Ratio computed with probability weights |
| M4-06 | Miner ranking | Ordered list with scores |
| M4-07 | Exit levels | Stop/targets calculated |
| M4-08 | Trend confidence | 0-100 score with breakdown |

### 8.2 Performance Benchmarks

| Operation | Target |
|-----------|--------|
| Single miner beta calculation | <100ms |
| Universe beta (50 miners) | <10s |
| Correlation matrix (50 assets) | <2s |
| Full miner ranking | <5s |

---

## 9. Deliverables Checklist

- [ ] `R/miners/beta_calculator.R`
- [ ] `R/miners/correlation_analysis.R`
- [ ] `R/miners/scenario_analysis.R`
- [ ] `R/miners/options_integration.R`
- [ ] `R/miners/miner_ranking.R`
- [ ] `R/miners/exit_management.R`
- [ ] `R/miners/trend_confidence.R`
- [ ] Unit tests for all modules
- [ ] Documentation

---

*Phase 4 TRS Complete*
