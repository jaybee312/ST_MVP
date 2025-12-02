# Phase 5: Decision Systems & Posture Engine
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 6-7  
**Status:** Specification Complete  
**Dependencies:** Phase 1-4 (Foundation, Data, Analysis, Miners)  
**Milestone:** MVP COMPLETE

---

## 1. Executive Summary

Phase 5 integrates all analytical components into a unified decision engine that produces actionable trading postures. This phase implements the scoring algorithms that synthesize regime, cross-asset, technical, and miner analysis into clear recommendations for position sizing, instrument selection, and trade timing.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Posture determination | 5 discrete postures with confidence | P0 |
| Position sizing engine | Risk-adjusted sizes for each posture | P0 |
| Trade recommendations | Specific entry/exit guidance | P0 |
| Risk assessment | Unified risk score 0-100 | P0 |
| Economic calendar integration | Event-aware adjustments | P1 |
| Signal aggregation | Multi-factor confirmation scoring | P0 |

### 1.2 Posture States

| Posture | Description | Typical Allocation | Risk Level |
|---------|-------------|-------------------|------------|
| `aggressive_long` | Strong conviction long | 80-100% | High |
| `light_long` | Cautious long exposure | 40-60% | Moderate |
| `scalp_only` | Short-term trades only | 10-25% | Low-Moderate |
| `defensive` | Reduced exposure, hedges active | 0-20% | Low |
| `wait` | Cash, no new positions | 0% | Minimal |

---

## 2. Posture Decision Engine

### 2.1 Core Decision Algorithm

```r
# R/decision/posture_decision.R

#' Main posture decision function
#' @param regime Regime classification from Phase 3
#' @param cross_asset Cross-asset context from Phase 3
#' @param btc_ta BTC technical analysis from Phase 3
#' @param miner_rankings Miner rankings from Phase 4
#' @param forecast Forecast data from Phase 3
#' @param calendar Economic calendar
#' @return Posture decision object
posture_decision <- function(regime,
                              cross_asset,
                              btc_ta,
                              miner_rankings = NULL,
                              forecast = NULL,
                              calendar = NULL) {
  
  logger::log_info("Calculating posture decision...")
  start_time <- Sys.time()
  
  # ============================================
  # INITIALIZE SCORE ACCUMULATORS
  # ============================================
  
  posture_scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  
  reasons <- list()
  adjustments <- list()
  
  # ============================================
  # FACTOR 1: REGIME (Weight: 35%)
  # ============================================
  
  regime_contribution <- score_regime_factor(regime)
  posture_scores <- add_scores(posture_scores, regime_contribution$scores)
  reasons <- c(reasons, regime_contribution$reasons)
  
  # ============================================
  # FACTOR 2: CROSS-ASSET BACKDROP (Weight: 20%)
  # ============================================
  
  cross_asset_contribution <- score_cross_asset_factor(cross_asset)
  posture_scores <- add_scores(posture_scores, cross_asset_contribution$scores)
  reasons <- c(reasons, cross_asset_contribution$reasons)
  
  # ============================================
  # FACTOR 3: BTC TECHNICAL ANALYSIS (Weight: 25%)
  # ============================================
  
  ta_contribution <- score_ta_factor(btc_ta)
  posture_scores <- add_scores(posture_scores, ta_contribution$scores)
  reasons <- c(reasons, ta_contribution$reasons)
  
  # ============================================
  # FACTOR 4: FORECAST OUTLOOK (Weight: 10%)
  # ============================================
  
  if (!is.null(forecast)) {
    forecast_contribution <- score_forecast_factor(forecast)
    posture_scores <- add_scores(posture_scores, forecast_contribution$scores)
    reasons <- c(reasons, forecast_contribution$reasons)
  }
  
  # ============================================
  # FACTOR 5: ECONOMIC CALENDAR (Weight: 10%)
  # ============================================
  
  if (!is.null(calendar)) {
    calendar_contribution <- score_calendar_factor(calendar)
    posture_scores <- add_scores(posture_scores, calendar_contribution$scores)
    adjustments <- c(adjustments, calendar_contribution$adjustments)
  }
  
  # ============================================
  # DETERMINE WINNING POSTURE
  # ============================================
  
  # Normalize scores
  total <- sum(unlist(posture_scores))
  if (total > 0) {
    posture_scores <- lapply(posture_scores, function(s) s / total * 100)
  }
  
  # Find top posture
  winning_posture <- names(which.max(unlist(posture_scores)))
  winning_score <- posture_scores[[winning_posture]]
  
  # Calculate confidence
  sorted_scores <- sort(unlist(posture_scores), decreasing = TRUE)
  margin <- sorted_scores[1] - sorted_scores[2]
  
  confidence <- case_when(
    margin >= 20 ~ "high",
    margin >= 10 ~ "medium",
    margin >= 5 ~ "low",
    TRUE ~ "very_low"
  )
  
  confidence_score <- min(100, winning_score + margin / 2)
  
  # ============================================
  # GENERATE RECOMMENDATIONS
  # ============================================
  
  recommendations <- generate_posture_recommendations(
    winning_posture,
    confidence,
    regime,
    btc_ta,
    miner_rankings
  )
  
  # ============================================
  # CALCULATE POSITION SIZING
  # ============================================
  
  sizing <- calculate_position_sizing(
    winning_posture,
    confidence,
    regime
  )
  
  # ============================================
  # BUILD RESULT
  # ============================================
  
  duration_ms <- as.numeric(difftime(Sys.time(), start_time, units = "secs")) * 1000
  
  result <- list(
    posture = winning_posture,
    confidence = confidence,
    confidence_score = round(confidence_score, 1),
    
    posture_scores = posture_scores,
    margin = round(margin, 1),
    
    reasons = reasons,
    adjustments = adjustments,
    
    recommendations = recommendations,
    sizing = sizing,
    
    inputs_summary = list(
      regime = regime$regime,
      regime_confidence = regime$confidence,
      backdrop = cross_asset$overall,
      btc_trend = btc_ta$daily$trend,
      btc_structure = btc_ta$h4$structure
    ),
    
    timestamp = Sys.time(),
    duration_ms = round(duration_ms, 1)
  )
  
  logger::log_info(
    "Posture: {winning_posture} | Confidence: {confidence} ({confidence_score}%) | Time: {duration_ms}ms"
  )
  
  structure(result, class = c("posture_decision", "list"))
}

#' Score regime factor
score_regime_factor <- function(regime) {
  
  scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  reasons <- character()
  
  # Base scoring by regime
  if (regime$regime == "risk_on") {
    scores$aggressive_long <- 30
    scores$light_long <- 20
    reasons <- c(reasons, sprintf("REGIME: Risk-on (%s confidence) -> favors aggressive_long", regime$confidence))
    
    # Confidence adjustment
    if (regime$confidence == "high") {
      scores$aggressive_long <- scores$aggressive_long + 10
    }
    
  } else if (regime$regime == "mixed") {
    scores$light_long <- 25
    scores$scalp_only <- 20
    scores$aggressive_long <- 10
    reasons <- c(reasons, "REGIME: Mixed -> favors light_long/scalp_only")
    
  } else if (regime$regime == "risk_off") {
    scores$defensive <- 30
    scores$scalp_only <- 15
    scores$light_long <- 5
    reasons <- c(reasons, sprintf("REGIME: Risk-off (%s confidence) -> favors defensive", regime$confidence))
    
    if (regime$confidence == "high") {
      scores$defensive <- scores$defensive + 10
      scores$wait <- 10
    }
    
  } else if (regime$regime == "stress") {
    scores$wait <- 40
    scores$defensive <- 25
    reasons <- c(reasons, "REGIME: STRESS -> strong wait signal")
  }
  
  list(scores = scores, reasons = reasons)
}

#' Score cross-asset backdrop factor
score_cross_asset_factor <- function(cross_asset) {
  
  scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  reasons <- character()
  
  backdrop <- cross_asset$overall
  
  if (backdrop == "supportive") {
    scores$aggressive_long <- 15
    scores$light_long <- 10
    reasons <- c(reasons, "BACKDROP: Supportive cross-asset flows")
    
  } else if (backdrop == "neutral") {
    scores$light_long <- 10
    scores$scalp_only <- 10
    reasons <- c(reasons, "BACKDROP: Neutral cross-asset context")
    
  } else if (backdrop == "fighting") {
    scores$defensive <- 15
    scores$scalp_only <- 10
    reasons <- c(reasons, "BACKDROP: Cross-assets fighting BTC direction")
  }
  
  # VIX-specific adjustment
  if (!is.null(cross_asset$vix)) {
    vix_signal <- cross_asset$vix$signal
    if (vix_signal == "elevated" || vix_signal == "extreme") {
      scores$defensive <- scores$defensive + 10
      scores$wait <- scores$wait + 5
      reasons <- c(reasons, sprintf("VIX: %s -> adds defensive bias", vix_signal))
    }
  }
  
  # Correlation regime adjustment
  if (!is.null(cross_asset$correlations)) {
    if (cross_asset$correlations$correlation_regime == "high_correlation") {
      scores$defensive <- scores$defensive + 5
      reasons <- c(reasons, "CORRELATION: High cross-asset correlation (systemic risk)")
    }
  }
  
  list(scores = scores, reasons = reasons)
}

#' Score technical analysis factor
score_ta_factor <- function(btc_ta) {
  
  scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  reasons <- character()
  
  # Daily trend
  daily_trend <- btc_ta$daily$trend %||% "unknown"
  
  if (daily_trend == "uptrend") {
    scores$aggressive_long <- 15
    scores$light_long <- 10
    reasons <- c(reasons, "DAILY: Uptrend intact")
  } else if (daily_trend == "downtrend") {
    scores$defensive <- 15
    scores$scalp_only <- 10
    reasons <- c(reasons, "DAILY: Downtrend active")
  }
  
  # 4H structure
  h4_structure <- btc_ta$h4$structure %||% "unknown"
  
  if (h4_structure == "uptrend") {
    scores$aggressive_long <- scores$aggressive_long + 10
    reasons <- c(reasons, "4H: Higher highs/higher lows structure")
  } else if (h4_structure == "downtrend") {
    scores$defensive <- scores$defensive + 10
    reasons <- c(reasons, "4H: Lower highs/lower lows structure")
  }
  
  # EMA state
  ema_state <- btc_ta$ema_state$state %||% "unknown"
  
  if (ema_state == "strong_bull") {
    scores$aggressive_long <- scores$aggressive_long + 10
    reasons <- c(reasons, "EMA: Strong bullish alignment (price > 8 > 21 > 50)")
  } else if (ema_state == "bull") {
    scores$light_long <- scores$light_long + 8
  } else if (ema_state == "strong_bear") {
    scores$defensive <- scores$defensive + 10
    reasons <- c(reasons, "EMA: Strong bearish alignment")
  } else if (ema_state == "bear") {
    scores$defensive <- scores$defensive + 8
  }
  
  # Sweep detection (contrarian signals)
  if (!is.null(btc_ta$h4$sweep)) {
    if (btc_ta$h4$sweep == "low_sweep") {
      scores$light_long <- scores$light_long + 8
      reasons <- c(reasons, "SWEEP: Low sweep detected -> potential reversal long")
    } else if (btc_ta$h4$sweep == "high_sweep") {
      scores$defensive <- scores$defensive + 8
      reasons <- c(reasons, "SWEEP: High sweep detected -> potential reversal short")
    }
  }
  
  # RSI extreme readings
  rsi <- btc_ta$h4$rsi %||% 50
  if (rsi < 30) {
    scores$light_long <- scores$light_long + 5
    reasons <- c(reasons, sprintf("RSI: Oversold (%.1f)", rsi))
  } else if (rsi > 70) {
    scores$scalp_only <- scores$scalp_only + 5
    scores$defensive <- scores$defensive + 3
    reasons <- c(reasons, sprintf("RSI: Overbought (%.1f)", rsi))
  }
  
  list(scores = scores, reasons = reasons)
}

#' Score forecast factor
score_forecast_factor <- function(forecast) {
  
  scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  reasons <- character()
  
  if (!is.null(forecast$ensemble$h5)) {
    h5 <- forecast$ensemble$h5
    expected_return <- (h5$point / forecast$current_price - 1) * 100
    
    if (expected_return > 5) {
      scores$aggressive_long <- 10
      reasons <- c(reasons, sprintf("FORECAST: 5-day expected return +%.1f%%", expected_return))
    } else if (expected_return > 2) {
      scores$light_long <- 8
      reasons <- c(reasons, sprintf("FORECAST: 5-day expected return +%.1f%%", expected_return))
    } else if (expected_return < -5) {
      scores$defensive <- 10
      reasons <- c(reasons, sprintf("FORECAST: 5-day expected return %.1f%%", expected_return))
    } else if (expected_return < -2) {
      scores$scalp_only <- 8
    }
  }
  
  list(scores = scores, reasons = reasons)
}

#' Score economic calendar factor
score_calendar_factor <- function(calendar) {
  
  scores <- list(
    aggressive_long = 0,
    light_long = 0,
    scalp_only = 0,
    defensive = 0,
    wait = 0
  )
  adjustments <- character()
  
  # Check for high-impact events in next 24-48 hours
  high_impact_events <- Filter(function(e) {
    e$impact == "high" && 
    as.numeric(difftime(e$datetime, Sys.time(), units = "hours")) < 48 &&
    as.numeric(difftime(e$datetime, Sys.time(), units = "hours")) > 0
  }, calendar$events)
  
  if (length(high_impact_events) > 0) {
    # Reduce aggressive postures before major events
    scores$aggressive_long <- -10
    scores$scalp_only <- 5
    scores$wait <- 5
    
    event_names <- sapply(high_impact_events, `[[`, "name")
    adjustments <- c(adjustments, 
                     sprintf("EVENT WARNING: %s in next 48h -> reduce size before event",
                             paste(event_names, collapse = ", ")))
  }
  
  # Check if FOMC/NFP/CPI is today
  critical_today <- Filter(function(e) {
    e$impact == "high" &&
    e$name %in% c("FOMC", "NFP", "CPI", "PPI") &&
    as.Date(e$datetime) == Sys.Date()
  }, calendar$events)
  
  if (length(critical_today) > 0) {
    scores$wait <- 15
    scores$aggressive_long <- -15
    adjustments <- c(adjustments, "CRITICAL EVENT TODAY: Consider flat until release")
  }
  
  list(scores = scores, adjustments = adjustments)
}

#' Add scores helper
add_scores <- function(base_scores, new_scores) {
  for (posture in names(base_scores)) {
    base_scores[[posture]] <- base_scores[[posture]] + (new_scores[[posture]] %||% 0)
  }
  base_scores
}
```

### 2.2 Position Sizing Engine

```r
# R/decision/position_sizing.R

#' Calculate position sizing based on posture and risk parameters
#' @param posture Current posture
#' @param confidence Confidence level
#' @param regime Regime info
#' @param account_size Account size (default $100K for scaling)
#' @param max_risk_pct Maximum portfolio risk percentage
#' @return Position sizing recommendations
calculate_position_sizing <- function(posture,
                                       confidence,
                                       regime,
                                       account_size = 100000,
                                       max_risk_pct = 2.0) {
  
  # Base allocation by posture
  base_allocation <- switch(posture,
    "aggressive_long" = list(
      btc_exposure = 0.40,
      miner_exposure = 0.40,
      cash = 0.20,
      hedges = 0.00
    ),
    "light_long" = list(
      btc_exposure = 0.25,
      miner_exposure = 0.25,
      cash = 0.45,
      hedges = 0.05
    ),
    "scalp_only" = list(
      btc_exposure = 0.10,
      miner_exposure = 0.15,
      cash = 0.70,
      hedges = 0.05
    ),
    "defensive" = list(
      btc_exposure = 0.05,
      miner_exposure = 0.10,
      cash = 0.75,
      hedges = 0.10
    ),
    "wait" = list(
      btc_exposure = 0.00,
      miner_exposure = 0.00,
      cash = 0.95,
      hedges = 0.05
    ),
    # Default
    list(btc_exposure = 0.20, miner_exposure = 0.20, cash = 0.55, hedges = 0.05)
  )
  
  # Confidence adjustment
  conf_mult <- switch(confidence,
    "high" = 1.0,
    "medium" = 0.8,
    "low" = 0.6,
    "very_low" = 0.4,
    0.7
  )
  
  # Apply confidence multiplier to risk assets
  adjusted_allocation <- list(
    btc_exposure = base_allocation$btc_exposure * conf_mult,
    miner_exposure = base_allocation$miner_exposure * conf_mult,
    cash = 1 - (base_allocation$btc_exposure + base_allocation$miner_exposure) * conf_mult - base_allocation$hedges,
    hedges = base_allocation$hedges
  )
  
  # Dollar amounts
  dollar_allocation <- lapply(adjusted_allocation, function(pct) {
    round(pct * account_size, 0)
  })
  
  # Per-position sizing (max 5 miners, max 10% per position)
  max_positions <- switch(posture,
    "aggressive_long" = 8,
    "light_long" = 5,
    "scalp_only" = 3,
    "defensive" = 2,
    "wait" = 0,
    3
  )
  
  max_per_position_pct <- switch(posture,
    "aggressive_long" = 0.15,
    "light_long" = 0.12,
    "scalp_only" = 0.08,
    "defensive" = 0.05,
    "wait" = 0,
    0.10
  )
  
  # Risk per trade calculation
  risk_per_trade <- account_size * max_risk_pct / 100
  
  list(
    posture = posture,
    confidence = confidence,
    
    allocation = list(
      percentages = adjusted_allocation,
      dollars = dollar_allocation
    ),
    
    position_limits = list(
      max_positions = max_positions,
      max_per_position_pct = max_per_position_pct * 100,
      max_per_position_dollars = round(account_size * max_per_position_pct, 0)
    ),
    
    risk_parameters = list(
      max_risk_per_trade_pct = max_risk_pct,
      max_risk_per_trade_dollars = risk_per_trade,
      suggested_stop_distance_pct = switch(posture,
        "aggressive_long" = 8,
        "light_long" = 6,
        "scalp_only" = 4,
        "defensive" = 3,
        0
      )
    ),
    
    guidance = generate_sizing_guidance(posture, confidence)
  )
}

#' Generate sizing guidance text
generate_sizing_guidance <- function(posture, confidence) {
  
  guidance <- switch(posture,
    "aggressive_long" = list(
      summary = "Full position sizes, add on dips",
      entry = "Scale in: 50% now, 50% on pullback to key support",
      stops = "Wide stops (8-10%) to allow for volatility",
      targets = "Trail stops, let winners run"
    ),
    "light_long" = list(
      summary = "Reduced size, selective entries",
      entry = "Wait for pullbacks to support before adding",
      stops = "Moderate stops (5-7%)",
      targets = "Take partial profits at first resistance"
    ),
    "scalp_only" = list(
      summary = "Quick trades only, tight risk management",
      entry = "Only enter at clear support/resistance levels",
      stops = "Tight stops (3-5%)",
      targets = "Take profits quickly, don't hold overnight"
    ),
    "defensive" = list(
      summary = "Minimal exposure, protect capital",
      entry = "Only high-conviction setups",
      stops = "Very tight stops (2-4%)",
      targets = "Quick exits, consider hedges"
    ),
    "wait" = list(
      summary = "No new positions",
      entry = "Stay in cash until conditions improve",
      stops = "N/A",
      targets = "N/A"
    ),
    list(summary = "Unknown posture")
  )
  
  # Add confidence modifier
  if (confidence == "low" || confidence == "very_low") {
    guidance$warning <- "LOW CONFIDENCE: Consider further reducing sizes or waiting"
  }
  
  guidance
}
```

### 2.3 Trade Recommendations Generator

```r
# R/decision/recommendations.R

#' Generate specific trade recommendations
#' @param posture Current posture
#' @param confidence Confidence level
#' @param regime Regime classification
#' @param btc_ta BTC technical analysis
#' @param miner_rankings Miner rankings
#' @return Trade recommendations
generate_posture_recommendations <- function(posture,
                                              confidence,
                                              regime,
                                              btc_ta,
                                              miner_rankings = NULL) {
  
  recommendations <- list()
  
  # ============================================
  # BTC RECOMMENDATIONS
  # ============================================
  
  btc_rec <- list()
  
  if (posture %in% c("aggressive_long", "light_long")) {
    btc_rec$action <- "LONG"
    btc_rec$timing <- if (posture == "aggressive_long") "enter now" else "wait for pullback"
    
    # Key levels from TA
    if (!is.null(btc_ta$key_levels)) {
      btc_rec$entry_zone <- btc_ta$key_levels$support
      btc_rec$stop_loss <- btc_ta$key_levels$h4_support * 0.98
      btc_rec$target_1 <- btc_ta$key_levels$resistance
      btc_rec$target_2 <- btc_ta$key_levels$daily_resistance
    }
    
  } else if (posture == "scalp_only") {
    btc_rec$action <- "SCALP_LONG"
    btc_rec$timing <- "only at clear support bounces"
    btc_rec$note <- "Quick exits, don't hold through consolidation"
    
  } else if (posture == "defensive") {
    btc_rec$action <- "REDUCE/HEDGE"
    btc_rec$timing <- "trim on bounces"
    btc_rec$note <- "Consider put protection"
    
  } else {  # wait
    btc_rec$action <- "FLAT"
    btc_rec$timing <- "no positions"
  }
  
  recommendations$btc <- btc_rec
  
  # ============================================
  # MINER RECOMMENDATIONS
  # ============================================
  
  miner_rec <- list()
  
  if (!is.null(miner_rankings) && posture %in% c("aggressive_long", "light_long", "scalp_only")) {
    
    # Select top miners based on posture
    n_miners <- switch(posture,
      "aggressive_long" = 5,
      "light_long" = 3,
      "scalp_only" = 2,
      0
    )
    
    top_miners <- head(miner_rankings$rankings, n_miners)
    
    miner_rec$top_picks <- lapply(top_miners, function(m) {
      list(
        ticker = m$ticker,
        score = m$total_score,
        risk_reward = m$risk_reward_ratio,
        expected_value = m$expected_value_pct,
        category = m$category,
        action = switch(posture,
          "aggressive_long" = "ACCUMULATE",
          "light_long" = "BUY_WEAKNESS",
          "scalp_only" = "SCALP",
          "HOLD"
        )
      )
    })
    
    # Avoid list
    miner_rec$avoid <- sapply(miner_rankings$avoid_list, `[[`, "ticker")
    
  } else if (posture == "defensive") {
    miner_rec$action <- "REDUCE_ALL"
    miner_rec$priority <- "Reduce highest beta positions first"
    
  } else {
    miner_rec$action <- "NO_POSITIONS"
  }
  
  recommendations$miners <- miner_rec
  
  # ============================================
  # METALS RECOMMENDATIONS (if applicable)
  # ============================================
  
  metals_rec <- list()
  
  # Gold as hedge in risk-off
  if (regime$regime %in% c("risk_off", "stress")) {
    metals_rec$gold <- list(
      action = "CONSIDER_LONG",
      rationale = "Safe haven bid in risk-off environment",
      instruments = c("GLD", "GDX")
    )
  }
  
  recommendations$metals <- metals_rec
  
  # ============================================
  # OPTIONS RECOMMENDATIONS
  # ============================================
  
  options_rec <- list()
  
  if (posture == "aggressive_long" && confidence %in% c("high", "medium")) {
    options_rec$strategy <- "SELL_PUTS"
    options_rec$rationale <- "Generate income on conviction long"
    options_rec$timing <- "30-45 DTE, 20-25 delta"
    
  } else if (posture == "light_long") {
    options_rec$strategy <- "PROTECTIVE_PUTS"
    options_rec$rationale <- "Hedge downside while maintaining upside"
    
  } else if (posture == "defensive") {
    options_rec$strategy <- "PUT_SPREADS"
    options_rec$rationale <- "Defined risk downside protection"
  }
  
  recommendations$options <- options_rec
  
  recommendations
}
```

---

## 3. Risk Assessment Module

### 3.1 Unified Risk Scoring

```r
# R/decision/risk_assessment.R

#' Calculate comprehensive risk assessment
#' @param regime Regime classification
#' @param cross_asset Cross-asset context
#' @param miner_data Miner portfolio data
#' @param calendar Economic calendar
#' @return Risk assessment object
risk_assessment <- function(regime, 
                            cross_asset, 
                            miner_data = NULL,
                            calendar = NULL) {
  
  logger::log_info("Calculating risk assessment...")
  
  risk_components <- list()
  
  # ============================================
  # COMPONENT 1: MACRO RISK (0-40 points)
  # ============================================
  
  macro_risk <- 0
  macro_factors <- list()
  
  # VIX contribution
  if (!is.null(cross_asset$vix)) {
    vix_level <- cross_asset$vix$current %||% 20
    vix_risk <- case_when(
      vix_level > 35 ~ 15,
      vix_level > 25 ~ 10,
      vix_level > 20 ~ 5,
      TRUE ~ 0
    )
    macro_risk <- macro_risk + vix_risk
    macro_factors$vix <- list(level = vix_level, risk_contribution = vix_risk)
  }
  
  # Regime contribution
  regime_risk <- switch(regime$regime,
    "risk_on" = 0,
    "mixed" = 8,
    "risk_off" = 15,
    "stress" = 25,
    10
  )
  macro_risk <- macro_risk + regime_risk
  macro_factors$regime <- list(state = regime$regime, risk_contribution = regime_risk)
  
  risk_components$macro <- list(
    score = min(40, macro_risk),
    factors = macro_factors
  )
  
  # ============================================
  # COMPONENT 2: CONCENTRATION RISK (0-30 points)
  # ============================================
  
  concentration_risk <- 0
  concentration_factors <- list()
  
  if (!is.null(miner_data) && length(miner_data) > 0) {
    # Beta dispersion
    betas <- sapply(miner_data, function(m) m$beta %||% 1.5)
    avg_beta <- mean(betas, na.rm = TRUE)
    beta_dispersion <- sd(betas, na.rm = TRUE)
    
    # High average beta = more risk
    beta_risk <- min(15, avg_beta * 5)
    concentration_risk <- concentration_risk + beta_risk
    concentration_factors$beta <- list(
      average = round(avg_beta, 2),
      dispersion = round(beta_dispersion, 2),
      risk_contribution = beta_risk
    )
    
    # Correlation concentration
    if (!is.null(cross_asset$correlations) && cross_asset$correlations$available) {
      avg_corr <- cross_asset$correlations$average_correlation
      corr_risk <- min(15, avg_corr * 20)
      concentration_risk <- concentration_risk + corr_risk
      concentration_factors$correlation <- list(
        average = avg_corr,
        risk_contribution = corr_risk
      )
    }
  }
  
  risk_components$concentration <- list(
    score = min(30, concentration_risk),
    factors = concentration_factors
  )
  
  # ============================================
  # COMPONENT 3: EVENT RISK (0-30 points)
  # ============================================
  
  event_risk <- 0
  event_factors <- list()
  
  if (!is.null(calendar) && length(calendar$events) > 0) {
    # High-impact events in next 72 hours
    upcoming_high_impact <- Filter(function(e) {
      e$impact == "high" &&
      as.numeric(difftime(e$datetime, Sys.time(), units = "hours")) < 72 &&
      as.numeric(difftime(e$datetime, Sys.time(), units = "hours")) > 0
    }, calendar$events)
    
    n_high_impact <- length(upcoming_high_impact)
    
    event_risk <- min(30, n_high_impact * 10)
    
    if (n_high_impact > 0) {
      event_factors$high_impact_events <- sapply(upcoming_high_impact, `[[`, "name")
    }
    
    event_factors$count <- n_high_impact
    event_factors$risk_contribution <- event_risk
  }
  
  risk_components$events <- list(
    score = event_risk,
    factors = event_factors
  )
  
  # ============================================
  # CALCULATE TOTAL RISK SCORE
  # ============================================
  
  total_risk <- sum(sapply(risk_components, `[[`, "score"))
  
  risk_level <- case_when(
    total_risk >= 70 ~ "extreme",
    total_risk >= 50 ~ "high",
    total_risk >= 30 ~ "moderate",
    total_risk >= 15 ~ "low",
    TRUE ~ "minimal"
  )
  
  # Risk-adjusted recommendations
  risk_adjustments <- generate_risk_adjustments(risk_level, risk_components)
  
  list(
    total_score = round(total_risk, 1),
    max_score = 100,
    risk_level = risk_level,
    components = risk_components,
    adjustments = risk_adjustments,
    timestamp = Sys.time()
  )
}

#' Generate risk-based adjustments
generate_risk_adjustments <- function(risk_level, components) {
  
  adjustments <- list()
  
  if (risk_level %in% c("extreme", "high")) {
    adjustments$position_size <- "Reduce all positions by 50%"
    adjustments$new_entries <- "Avoid new entries until risk subsides"
    adjustments$hedging <- "Consider put protection on existing positions"
  } else if (risk_level == "moderate") {
    adjustments$position_size <- "Maintain normal sizes, tighter stops"
    adjustments$new_entries <- "Selective entries only"
    adjustments$hedging <- "Monitor for hedge opportunities"
  } else {
    adjustments$position_size <- "Normal position sizing"
    adjustments$new_entries <- "Proceed with strategy"
    adjustments$hedging <- "Hedges optional"
  }
  
  # Specific adjustments based on components
  if (components$events$score >= 20) {
    adjustments$event_specific <- "Reduce size before high-impact events"
  }
  
  if (components$concentration$score >= 20) {
    adjustments$concentration_specific <- "Diversify across lower-correlation assets"
  }
  
  adjustments
}
```

---

## 4. Economic Calendar Integration

### 4.1 Calendar Fetching and Processing

```r
# R/decision/economic_calendar.R

#' Get economic calendar events
#' @param days_ahead Number of days to look ahead
#' @param filter_impact Filter by impact level
#' @return Economic calendar object
get_econ_calendar <- function(days_ahead = 7, 
                               filter_impact = c("high", "medium")) {
  
  logger::log_info("Fetching economic calendar ({days_ahead} days ahead)")
  
  # Primary source: Trading Economics or Investing.com
  events <- safe_execute(
    fetch_calendar_data(days_ahead),
    fallback = list(),
    context = "economic_calendar"
  )$value
  
  if (length(events) == 0) {
    logger::log_warn("No calendar data available, using fallback events")
    events <- get_known_recurring_events(days_ahead)
  }
  
  # Filter by impact
  events <- Filter(function(e) e$impact %in% filter_impact, events)
  
  # Categorize events
  btc_relevant <- Filter(function(e) {
    e$name %in% c("FOMC", "NFP", "CPI", "PPI", "GDP", "PCE", "Retail Sales",
                  "Bitcoin ETF Flows", "Crypto Regulation")
  }, events)
  
  metals_relevant <- Filter(function(e) {
    e$name %in% c("FOMC", "CPI", "Gold Demand Report", "COT Report", "Dollar Index")
  }, events)
  
  list(
    events = events,
    btc_relevant = btc_relevant,
    metals_relevant = metals_relevant,
    next_high_impact = get_next_high_impact(events),
    days_covered = days_ahead,
    fetched_at = Sys.time()
  )
}

#' Get next high-impact event
get_next_high_impact <- function(events) {
  
  high_impact <- Filter(function(e) {
    e$impact == "high" && e$datetime > Sys.time()
  }, events)
  
  if (length(high_impact) == 0) {
    return(NULL)
  }
  
  # Sort by datetime
  datetimes <- sapply(high_impact, function(e) as.numeric(e$datetime))
  next_event <- high_impact[[which.min(datetimes)]]
  
  next_event$hours_until <- as.numeric(difftime(next_event$datetime, Sys.time(), units = "hours"))
  
  next_event
}

#' Known recurring events as fallback
get_known_recurring_events <- function(days_ahead) {
  
  today <- Sys.Date()
  end_date <- today + days_ahead
  
  events <- list()
  
  # FOMC meetings (check if any scheduled)
  fomc_dates <- c(
    as.Date("2025-01-29"), as.Date("2025-03-19"), as.Date("2025-05-07"),
    as.Date("2025-06-18"), as.Date("2025-07-30"), as.Date("2025-09-17"),
    as.Date("2025-11-05"), as.Date("2025-12-17")
  )
  
  upcoming_fomc <- fomc_dates[fomc_dates >= today & fomc_dates <= end_date]
  
  for (d in upcoming_fomc) {
    events[[length(events) + 1]] <- list(
      name = "FOMC",
      datetime = as.POSIXct(paste(d, "14:00:00"), tz = "America/New_York"),
      impact = "high",
      description = "Federal Reserve Interest Rate Decision"
    )
  }
  
  # NFP - First Friday of month
  current_month_first <- as.Date(format(today, "%Y-%m-01"))
  for (month_offset in 0:2) {
    month_start <- seq(current_month_first, by = "month", length.out = month_offset + 1)[month_offset + 1]
    first_friday <- month_start + (5 - as.numeric(format(month_start, "%u"))) %% 7
    
    if (first_friday >= today && first_friday <= end_date) {
      events[[length(events) + 1]] <- list(
        name = "NFP",
        datetime = as.POSIXct(paste(first_friday, "08:30:00"), tz = "America/New_York"),
        impact = "high",
        description = "Non-Farm Payrolls"
      )
    }
  }
  
  events
}
```

---

## 5. MVP Integration: Run Snapshot

### 5.1 Complete Snapshot Function

```r
# R/core/run_snapshot.R

#' Run complete market snapshot
#' @param mode Run mode: "daily", "hourly", "four_hour", "adhoc"
#' @param force_refresh Force data refresh ignoring cache
#' @return Complete snapshot object
run_snapshot <- function(mode = "daily", force_refresh = FALSE) {
  
  logger::log_info("========================================")
  logger::log_info("Starting {toupper(mode)} snapshot")
  logger::log_info("========================================")
  
  start_time <- Sys.time()
  snapshot <- list()
  
  # Load configuration
  config <- load_config()
  
  # ============================================
  # STEP 1: LOAD MARKET DATA
  # ============================================
  
  logger::log_info("Step 1/7: Loading market data...")
  
  # Core instruments
  core_data <- load_core_market_data(config, mode, force_refresh)
  snapshot$core_data <- core_data
  
  # Miner data (if daily mode)
  if (mode %in% c("daily", "adhoc")) {
    miner_data <- load_miner_data(config, force_refresh)
    snapshot$miner_data <- miner_data
  }
  
  # ============================================
  # STEP 2: REGIME CLASSIFICATION
  # ============================================
  
  logger::log_info("Step 2/7: Classifying regime...")
  
  regime <- classify_regime(core_data, config)
  snapshot$regime <- regime
  
  # ============================================
  # STEP 3: CROSS-ASSET CONTEXT
  # ============================================
  
  logger::log_info("Step 3/7: Analyzing cross-asset context...")
  
  cross_asset <- cross_asset_context(core_data, regime)
  snapshot$cross_asset <- cross_asset
  
  # ============================================
  # STEP 4: BTC TECHNICAL ANALYSIS
  # ============================================
  
  logger::log_info("Step 4/7: Running BTC technical analysis...")
  
  btc_ta <- btc_ta_engine(
    daily = core_data$btc_daily,
    h4 = core_data$btc_4h,
    h1 = core_data$btc_1h
  )
  snapshot$btc_ta <- btc_ta
  
  # ============================================
  # STEP 5: FORECASTING
  # ============================================
  
  logger::log_info("Step 5/7: Generating forecasts...")
  
  btc_forecast <- generate_forecast(core_data$btc_daily)
  snapshot$btc_forecast <- btc_forecast
  
  price_ranges <- predict_price_ranges(btc_forecast, regime, btc_ta)
  snapshot$price_ranges <- price_ranges
  
  # ============================================
  # STEP 6: MINER ANALYSIS (if applicable)
  # ============================================
  
  if (!is.null(snapshot$miner_data)) {
    logger::log_info("Step 6/7: Analyzing miners...")
    
    # Calculate betas
    betas <- calculate_universe_betas(
      snapshot$miner_data,
      core_data$btc_daily
    )
    snapshot$miner_betas <- betas
    
    # Generate scenarios
    miner_analyses <- lapply(names(betas), function(ticker) {
      if (!is.null(betas[[ticker]]) && !is.null(snapshot$miner_data[[ticker]])) {
        current_price <- tail(as.numeric(snapshot$miner_data[[ticker]]$data[, "Close"]), 1)
        
        scenarios <- generate_miner_scenarios(
          betas[[ticker]],
          current_price
        )
        
        scenarios$risk_reward <- calculate_risk_reward(scenarios)
        scenarios
      } else {
        NULL
      }
    })
    names(miner_analyses) <- names(betas)
    snapshot$miner_analyses <- Filter(Negate(is.null), miner_analyses)
    
    # Rank miners
    miner_rankings <- rank_miners(snapshot$miner_analyses, regime, cross_asset)
    snapshot$miner_rankings <- miner_rankings
  }
  
  # ============================================
  # STEP 7: POSTURE DECISION
  # ============================================
  
  logger::log_info("Step 7/7: Determining posture...")
  
  # Get economic calendar
  calendar <- safe_execute(
    get_econ_calendar(days_ahead = 7),
    fallback = list(events = list()),
    context = "calendar"
  )$value
  snapshot$calendar <- calendar
  
  # Final posture decision
  posture <- posture_decision(
    regime = regime,
    cross_asset = cross_asset,
    btc_ta = btc_ta,
    miner_rankings = snapshot$miner_rankings,
    forecast = btc_forecast,
    calendar = calendar
  )
  snapshot$posture <- posture
  
  # Risk assessment
  risk <- risk_assessment(
    regime = regime,
    cross_asset = cross_asset,
    miner_data = snapshot$miner_analyses,
    calendar = calendar
  )
  snapshot$risk <- risk
  
  # Composite score
  composite <- calculate_composite_score(
    regime = regime,
    cross_asset = cross_asset,
    ta = btc_ta,
    forecast = btc_forecast
  )
  snapshot$composite <- composite
  
  # ============================================
  # FINALIZE SNAPSHOT
  # ============================================
  
  duration <- difftime(Sys.time(), start_time, units = "secs")
  
  snapshot$metadata <- list(
    mode = mode,
    timestamp = Sys.time(),
    duration_seconds = round(as.numeric(duration), 2),
    version = config$config_version %||% "1.0"
  )
  
  # Cache the snapshot
  cache_snapshot(snapshot, mode)
  
  logger::log_info("========================================")
  logger::log_info("Snapshot complete in {round(duration, 1)}s")
  logger::log_info("Posture: {posture$posture} | Regime: {regime$regime}")
  logger::log_info("========================================")
  
  structure(snapshot, class = c("market_snapshot", "list"))
}

#' Print snapshot summary
print.market_snapshot <- function(x, ...) {
  cat("\n")
  cat("================== MARKET SNAPSHOT ==================\n")
  cat(sprintf("Generated: %s | Mode: %s\n", 
              format(x$metadata$timestamp, "%Y-%m-%d %H:%M"), 
              x$metadata$mode))
  cat("=====================================================\n\n")
  
  cat("POSTURE: ", toupper(x$posture$posture), "\n")
  cat(sprintf("  Confidence: %s (%.1f%%)\n", 
              x$posture$confidence, x$posture$confidence_score))
  cat(sprintf("  Regime: %s | Backdrop: %s\n",
              x$regime$regime, x$cross_asset$overall))
  
  cat("\nKEY SIGNALS:\n")
  for (reason in head(x$posture$reasons, 5)) {
    cat(sprintf("  • %s\n", reason))
  }
  
  cat("\nRISK ASSESSMENT:\n")
  cat(sprintf("  Score: %.1f/100 | Level: %s\n",
              x$risk$total_score, x$risk$risk_level))
  
  if (!is.null(x$miner_rankings)) {
    cat("\nTOP MINERS:\n")
    for (m in head(x$miner_rankings$rankings, 3)) {
      cat(sprintf("  %d. %s (Score: %.1f, RR: %.2f)\n",
                  m$rank, m$ticker, m$total_score, m$risk_reward_ratio))
    }
  }
  
  cat("\n=====================================================\n")
  invisible(x)
}
```

---

## 6. Acceptance Criteria

### 6.1 MVP Acceptance Matrix

| ID | Requirement | Test | Pass Criteria |
|----|-------------|------|---------------|
| MVP-01 | Full snapshot runs | run_snapshot("daily") | Completes without error |
| MVP-02 | Posture in valid set | Check posture value | One of 5 valid postures |
| MVP-03 | Confidence calculated | Check confidence | high/medium/low/very_low |
| MVP-04 | Reasons populated | Check reasons list | At least 3 reasons |
| MVP-05 | Sizing generated | Check sizing object | All fields present |
| MVP-06 | Risk score valid | Check risk score | 0-100 range |
| MVP-07 | Miner rankings | Check rankings | Sorted list with scores |
| MVP-08 | End-to-end time | Measure duration | <60 seconds |

### 6.2 Quality Targets

| Metric | Target |
|--------|--------|
| Posture directional accuracy | >60% (5-day forward) |
| Regime-posture alignment | 100% |
| Recommendation completeness | All sections filled |
| Error handling | Zero unhandled exceptions |

---

## 7. Deliverables Checklist

- [ ] `R/decision/posture_decision.R`
- [ ] `R/decision/position_sizing.R`
- [ ] `R/decision/recommendations.R`
- [ ] `R/decision/risk_assessment.R`
- [ ] `R/decision/economic_calendar.R`
- [ ] `R/core/run_snapshot.R` (MVP integration)
- [ ] Unit tests for all decision modules
- [ ] Integration test: full snapshot

---

## 8. Phase Exit Criteria (MVP)

| Criterion | Verification |
|-----------|--------------|
| Full snapshot executes | Manual test |
| All postures reachable | Test with mock data |
| Sizing recommendations sensible | Review output |
| Risk score correlates with regime | Statistical check |
| Documentation complete | README review |
| Demo ready | Walkthrough complete |

---

*Phase 5 TRS Complete - MVP MILESTONE*
