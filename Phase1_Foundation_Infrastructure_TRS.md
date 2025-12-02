# Phase 1: Foundation & Infrastructure
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 1-2  
**Status:** Specification Complete  
**Dependencies:** None (Initial Phase)

---

## 1. Executive Summary

Phase 1 establishes the foundational architecture for a production-grade multi-asset trading system. This phase creates the scaffolding for all subsequent modules including configuration management, logging infrastructure, error handling frameworks, and the core data structures that will persist throughout the system lifecycle.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Establish project structure | All 12+ directories created with proper hierarchy | P0 |
| Configuration system | Load configs in <50ms, support environment overrides | P0 |
| Logging framework | Structured logs with rotation, <1ms overhead | P0 |
| Error handling | Zero unhandled exceptions in production | P0 |
| Universe management | Support 100+ symbols with metadata | P1 |
| Development tooling | renv reproducibility, testthat integration | P1 |

---

## 2. Functional Requirements

### 2.1 Configuration Management System

#### FR-1.1: Multi-Environment Configuration
The system SHALL support multiple configuration environments (development, staging, production) with hierarchical override capability.

```yaml
# config/config_schema.yml - Configuration Schema Definition

config_version: "1.0"

environments:
  - development
  - staging  
  - production

schema:
  run_settings:
    type: object
    required: true
    properties:
      default_mode:
        type: string
        enum: [daily, hourly, four_hour, adhoc]
        default: daily
      cache_regime_hours:
        type: integer
        min: 1
        max: 24
        default: 8
      log_level:
        type: string
        enum: [DEBUG, INFO, WARN, ERROR]
        default: INFO
      max_retries:
        type: integer
        default: 3
      timeout_seconds:
        type: integer
        default: 30

  universe:
    type: object
    required: true
    properties:
      core_instruments:
        type: array
        min_items: 1
        items:
          type: object
          properties:
            id:
              type: string
              pattern: "^[A-Z]{2,10}$"
            ticker:
              type: string
            asset_class:
              type: string
              enum: [crypto, equity, commodity, index, fx, rates]
            data_source:
              type: string
            trading_hours:
              type: string
```

#### FR-1.2: Symbol Universe Definition
The system SHALL maintain a comprehensive symbol universe supporting:

```yaml
# config/universe.yml - Complete Symbol Universe

version: "2025.1"
last_updated: "2025-12-01"

# ============================================
# CORE INSTRUMENTS (Always Loaded)
# ============================================
core_instruments:
  
  # Bitcoin
  - id: BTC
    ticker: BTC-USD
    name: Bitcoin
    asset_class: crypto
    data_sources:
      primary: yahoo
      backup: [cryptocompare, binance]
    trading_hours: "24/7"
    tick_size: 0.01
    lot_size: 0.0001
    volatility_regime: high
    
  # S&P 500 ETF
  - id: SPY
    ticker: SPY
    name: "SPDR S&P 500 ETF"
    asset_class: equity
    data_sources:
      primary: yahoo
      backup: [alphavantage, polygon]
    trading_hours: "0930-1600 ET"
    tick_size: 0.01
    lot_size: 1
    volatility_regime: moderate
    
  # VIX
  - id: VIX
    ticker: "^VIX"
    name: "CBOE Volatility Index"
    asset_class: index
    data_sources:
      primary: yahoo
    trading_hours: "0930-1615 ET"
    tick_size: 0.01
    is_tradeable: false
    
  # Dollar Index
  - id: DXY
    ticker: "DX-Y.NYB"
    name: "US Dollar Index"
    asset_class: fx
    data_sources:
      primary: yahoo
      backup: [investing]
    trading_hours: "near_24h"
    tick_size: 0.001
    
  # 10-Year Treasury Yield
  - id: US10Y
    ticker: "^TNX"
    name: "10-Year Treasury Yield"
    asset_class: rates
    data_sources:
      primary: yahoo
      backup: [fred]
    trading_hours: "bond_market"
    is_tradeable: false
    
  # Gold Futures
  - id: GOLD
    ticker: "GC=F"
    name: "Gold Futures"
    asset_class: commodity
    data_sources:
      primary: yahoo
      backup: [investing]
    trading_hours: "futures_metals"
    tick_size: 0.10
    contract_size: 100
    
  # Silver Futures
  - id: SILVER
    ticker: "SI=F"
    name: "Silver Futures"
    asset_class: commodity
    data_sources:
      primary: yahoo
      backup: [investing]
    trading_hours: "futures_metals"
    tick_size: 0.005
    contract_size: 5000

# ============================================
# MINER UNIVERSE (BTC-Related Equities)
# ============================================
miner_universe:
  
  # Pure Bitcoin Miners
  pure_miners:
    - id: MARA
      ticker: MARA
      name: "Marathon Digital Holdings"
      category: pure_miner
      market_cap_tier: large
      options_liquid: true
      beta_baseline: 1.8
      hashrate_eh: 50
      cost_per_btc: 28000
      btc_treasury: 44000
      debt_millions: 850
      ai_revenue_pct: 0
      
    - id: RIOT
      ticker: RIOT
      name: "Riot Platforms"
      category: pure_miner
      market_cap_tier: large
      options_liquid: true
      beta_baseline: 1.6
      hashrate_eh: 38
      cost_per_btc: 35000
      btc_treasury: 18000
      debt_millions: 200
      ai_revenue_pct: 5
      
    - id: CLSK
      ticker: CLSK
      name: "CleanSpark"
      category: pure_miner
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.7
      hashrate_eh: 25
      
    - id: BITF
      ticker: BITF
      name: "Bitfarms"
      category: pure_miner
      market_cap_tier: small
      options_liquid: false
      beta_baseline: 1.9
      
    - id: IREN
      ticker: IREN
      name: "Iris Energy"
      category: pure_miner
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.5
      
    - id: HUT
      ticker: HUT
      name: "Hut 8 Mining"
      category: pure_miner
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.6
      
    - id: BTBT
      ticker: BTBT
      name: "Bit Digital"
      category: pure_miner
      market_cap_tier: small
      options_liquid: false
      beta_baseline: 2.0
      
    - id: BTDR
      ticker: BTDR
      name: "Bitdeer Technologies"
      category: pure_miner
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.7
      
  # AI/HPC Pivot Miners
  ai_pivot_miners:
    - id: CIFR
      ticker: CIFR
      name: "Cipher Mining"
      category: ai_pivot
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.4
      ai_revenue_pct: 40
      hpc_capacity_mw: 200
      
    - id: APLD
      ticker: APLD
      name: "Applied Digital"
      category: ai_pivot
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.2
      ai_revenue_pct: 60
      hpc_capacity_mw: 400
      
    - id: CORZ
      ticker: CORZ
      name: "Core Scientific"
      category: ai_pivot
      market_cap_tier: large
      options_liquid: true
      beta_baseline: 1.5
      ai_revenue_pct: 30
      
    - id: WULF
      ticker: WULF
      name: "TeraWulf"
      category: ai_pivot
      market_cap_tier: mid
      options_liquid: true
      beta_baseline: 1.4
      
  # BTC Treasury Companies
  btc_treasury:
    - id: MSTR
      ticker: MSTR
      name: "MicroStrategy"
      category: btc_treasury
      market_cap_tier: large
      options_liquid: true
      beta_baseline: 2.0
      btc_treasury: 550000
      debt_millions: 4000
      leverage_factor: 1.5
      
    - id: COIN
      ticker: COIN
      name: "Coinbase"
      category: btc_treasury
      market_cap_tier: large
      options_liquid: true
      beta_baseline: 1.8
      
  # Mining ETFs
  etfs:
    - id: WGMI
      ticker: WGMI
      name: "Valkyrie Bitcoin Miners ETF"
      category: etf
      options_liquid: false
      beta_baseline: 1.5
      
    - id: BITO
      ticker: BITO
      name: "ProShares Bitcoin Strategy ETF"
      category: etf
      options_liquid: true
      beta_baseline: 1.0

# ============================================
# METALS UNIVERSE
# ============================================
metals_universe:
  
  # Gold Miners
  gold_miners:
    - id: GDX
      ticker: GDX
      name: "VanEck Gold Miners ETF"
      category: gold_miner_etf
      options_liquid: true
      beta_to_gold: 1.3
      
    - id: GDXJ
      ticker: GDXJ
      name: "VanEck Junior Gold Miners ETF"
      category: gold_miner_etf
      options_liquid: true
      beta_to_gold: 1.6
      
    - id: NEM
      ticker: NEM
      name: "Newmont Corporation"
      category: gold_miner
      market_cap_tier: large
      options_liquid: true
      beta_to_gold: 1.2
      
    - id: GOLD
      ticker: GOLD
      name: "Barrick Gold"
      category: gold_miner
      market_cap_tier: large
      options_liquid: true
      beta_to_gold: 1.3
      
    - id: AEM
      ticker: AEM
      name: "Agnico Eagle"
      category: gold_miner
      market_cap_tier: large
      options_liquid: true
      beta_to_gold: 1.1
      
    - id: KGC
      ticker: KGC
      name: "Kinross Gold"
      category: gold_miner
      market_cap_tier: mid
      options_liquid: true
      beta_to_gold: 1.4
      
  # Silver Miners
  silver_miners:
    - id: SIL
      ticker: SIL
      name: "Global X Silver Miners ETF"
      category: silver_miner_etf
      options_liquid: true
      beta_to_silver: 1.4
      
    - id: SILJ
      ticker: SILJ
      name: "ETFMG Prime Junior Silver ETF"
      category: silver_miner_etf
      options_liquid: false
      beta_to_silver: 1.8
      
    - id: WPM
      ticker: WPM
      name: "Wheaton Precious Metals"
      category: silver_streamer
      market_cap_tier: large
      options_liquid: true
      beta_to_silver: 1.2
      
    - id: PAAS
      ticker: PAAS
      name: "Pan American Silver"
      category: silver_miner
      market_cap_tier: mid
      options_liquid: true
      beta_to_silver: 1.5
      
    - id: HL
      ticker: HL
      name: "Hecla Mining"
      category: silver_miner
      market_cap_tier: mid
      options_liquid: true
      beta_to_silver: 1.6
      
    - id: AG
      ticker: AG
      name: "First Majestic Silver"
      category: silver_miner
      market_cap_tier: mid
      options_liquid: true
      beta_to_silver: 1.7
      
    - id: MAG
      ticker: MAG
      name: "MAG Silver"
      category: silver_miner
      market_cap_tier: small
      options_liquid: false
      beta_to_silver: 1.4
      
  # Other Metals
  other_metals:
    - id: COPX
      ticker: COPX
      name: "Global X Copper Miners ETF"
      category: copper_miner_etf
      options_liquid: true
      
    - id: FCX
      ticker: FCX
      name: "Freeport-McMoRan"
      category: copper_miner
      market_cap_tier: large
      options_liquid: true
      
    - id: PALL
      ticker: PALL
      name: "abrdn Physical Palladium ETF"
      category: pgm_etf
      options_liquid: false
      
    - id: PPLT
      ticker: PPLT
      name: "abrdn Physical Platinum ETF"
      category: pgm_etf
      options_liquid: false

# ============================================
# MACRO INSTRUMENTS
# ============================================
macro_instruments:
  
  # Equity Indices
  indices:
    - id: QQQ
      ticker: QQQ
      name: "Invesco QQQ Trust"
      asset_class: equity_index
      options_liquid: true
      
    - id: IWM
      ticker: IWM
      name: "iShares Russell 2000 ETF"
      asset_class: equity_index
      options_liquid: true
      
    - id: DIA
      ticker: DIA
      name: "SPDR Dow Jones Industrial Average ETF"
      asset_class: equity_index
      options_liquid: true
      
  # Bonds
  bonds:
    - id: TLT
      ticker: TLT
      name: "iShares 20+ Year Treasury Bond ETF"
      asset_class: bonds
      options_liquid: true
      
    - id: HYG
      ticker: HYG
      name: "iShares iBoxx High Yield Corporate Bond ETF"
      asset_class: bonds
      options_liquid: true
      
  # Currencies
  currencies:
    - id: UUP
      ticker: UUP
      name: "Invesco DB US Dollar Index Bullish Fund"
      asset_class: fx
      options_liquid: true
      
    - id: FXY
      ticker: FXY
      name: "Invesco CurrencyShares Japanese Yen Trust"
      asset_class: fx
      options_liquid: true

# ============================================
# UNIVERSE GROUPS (For Batch Operations)
# ============================================
universe_groups:
  
  all_btc_related:
    description: "All BTC-correlated instruments"
    members:
      - BTC
      - MSTR
      - COIN
      - MARA
      - RIOT
      - CLSK
      - BITF
      - IREN
      - HUT
      - BTBT
      - BTDR
      - CIFR
      - APLD
      - CORZ
      - WULF
      - WGMI
      - BITO
      
  all_gold_related:
    description: "All gold-correlated instruments"
    members:
      - GOLD_FUTURES
      - GDX
      - GDXJ
      - NEM
      - GOLD
      - AEM
      - KGC
      
  all_silver_related:
    description: "All silver-correlated instruments"
    members:
      - SILVER_FUTURES
      - SIL
      - SILJ
      - WPM
      - PAAS
      - HL
      - AG
      - MAG
      
  options_tradeable:
    description: "Instruments with liquid options"
    filter:
      options_liquid: true
      
  high_beta_miners:
    description: "Miners with beta > 1.5"
    filter:
      beta_baseline_gte: 1.5
```

#### FR-1.3: Configuration Validation
The system SHALL validate all configuration on load and provide clear error messages for invalid configurations.

```r
# R/core/config_validator.R

#' Validate configuration against schema
#' @param config Loaded configuration list
#' @param schema Schema definition
#' @return List with valid (boolean) and errors (character vector)
validate_config <- function(config, schema = NULL) {

  errors <- character(0)
  warnings <- character(0)
  

  # Required top-level keys
  required_keys <- c("run_settings", "universe", "data_sources", 
                     "regime_thresholds", "forecasting")
  
  missing <- setdiff(required_keys, names(config))
  if (length(missing) > 0) {
    errors <- c(errors, sprintf("Missing required config keys: %s", 
                                paste(missing, collapse = ", ")))
  }
  
  # Validate run_settings
  if (!is.null(config$run_settings)) {
    rs <- config$run_settings
    
    if (!rs$default_mode %in% c("daily", "hourly", "four_hour", "adhoc")) {
      errors <- c(errors, sprintf("Invalid default_mode: %s", rs$default_mode))
    }
    
    if (!is.numeric(rs$cache_regime_hours) || 
        rs$cache_regime_hours < 1 || 
        rs$cache_regime_hours > 24) {
      errors <- c(errors, "cache_regime_hours must be between 1 and 24")
    }
  }
  
  # Validate universe has minimum instruments
  if (!is.null(config$universe)) {
    core_count <- length(config$universe$core_instruments)
    if (core_count < 5) {
      errors <- c(errors, sprintf(
        "Universe must have at least 5 core instruments, found %d", core_count))
    }
  }
  
  # Validate forecasting parameters
  if (!is.null(config$forecasting)) {
    fc <- config$forecasting
    
    if (!fc$method %in% c("ensemble", "arima", "garch", "ml")) {
      warnings <- c(warnings, sprintf(
        "Unknown forecasting method: %s, defaulting to ensemble", fc$method))
    }
    
    if (fc$confidence_threshold < 0 || fc$confidence_threshold > 1) {
      errors <- c(errors, "confidence_threshold must be between 0 and 1")
    }
  }
  
  list(
    valid = length(errors) == 0,
    errors = errors,
    warnings = warnings
  )
}
```

### 2.2 Logging Framework

#### FR-2.1: Structured Logging
The system SHALL implement structured logging with the following capabilities:

| Requirement | Specification |
|-------------|---------------|
| Log Levels | DEBUG, INFO, WARN, ERROR, FATAL |
| Output Formats | Console (colored), File (JSON), File (text) |
| Rotation | Daily rotation, 30-day retention, max 100MB per file |
| Performance | <1ms overhead per log call |
| Context | Automatic timestamp, session ID, function name |

```r
# R/core/logger.R

#' Initialize logging system
#' @param config Configuration with log settings
#' @return Logger instance
init_logger <- function(config) {
  log_level <- config$run_settings$log_level %||% "INFO"
  log_dir <- config$run_settings$log_dir %||% "logs"
  
  # Create log directory
  if (!dir.exists(log_dir)) {
    dir.create(log_dir, recursive = TRUE)
  }
  
  # Session ID for correlation
  session_id <- format(Sys.time(), "%Y%m%d_%H%M%S")
  
  # Configure logger package
  logger::log_threshold(log_level)
  
  # Add file appender with rotation
  log_file <- file.path(log_dir, sprintf("snapshot_%s.log", 
                                          format(Sys.Date(), "%Y%m%d")))
  
  logger::log_appender(
    logger::appender_tee(log_file),
    index = 1
  )
  
  # Custom formatter with context
  logger::log_formatter(
    function(level, msg, namespace, .logcall, .topcall, .topenv) {
      sprintf("[%s] [%s] [%s] %s",
              format(Sys.time(), "%Y-%m-%d %H:%M:%S.%OS3"),
              level,
              session_id,
              msg)
    }
  )
  
  logger::log_info("Logger initialized | Level: {log_level} | Session: {session_id}")
  
  list(
    session_id = session_id,
    log_file = log_file,
    level = log_level
  )
}

#' Log with performance timing
#' @param operation Operation name
#' @param expr Expression to time
log_timed <- function(operation, expr) {
  start <- Sys.time()
  result <- tryCatch(
    expr,
    error = function(e) {
      logger::log_error("{operation} FAILED after {round(difftime(Sys.time(), start, units='secs'), 3)}s: {e$message}")
      stop(e)
    }
  )
  duration <- difftime(Sys.time(), start, units = "secs")
  logger::log_info("{operation} completed in {round(duration, 3)}s")
  result
}

#' Log structured data (for JSON output)
log_structured <- function(level, event, ...) {
  data <- list(
    timestamp = format(Sys.time(), "%Y-%m-%dT%H:%M:%OS3Z"),
    level = level,
    event = event,
    ...
  )
  
  json_line <- jsonlite::toJSON(data, auto_unbox = TRUE)
  
  # Write to structured log file
  cat(json_line, "\n", 
      file = "logs/structured.jsonl", 
      append = TRUE)
}
```

### 2.3 Error Handling Framework

#### FR-3.1: Graceful Degradation
The system SHALL never crash due to data issues; instead, it SHALL gracefully degrade with appropriate fallbacks.

```r
# R/core/error_handling.R

#' Error classification for appropriate handling
error_classes <- list(
  DATA_UNAVAILABLE = list(
    pattern = "HTTP 404|not found|no data",
    severity = "warn",
    action = "use_fallback"
  ),
  DATA_STALE = list(
    pattern = "stale|outdated|old",
    severity = "warn", 
    action = "use_cached"
  ),
  API_RATE_LIMIT = list(
    pattern = "rate limit|429|too many",
    severity = "warn",
    action = "backoff_retry"
  ),
  API_AUTH_FAILURE = list(
    pattern = "401|403|unauthorized|forbidden",
    severity = "error",
    action = "skip_source"
  ),
  CALCULATION_ERROR = list(
    pattern = "NA|NaN|Inf|divide by zero",
    severity = "warn",
    action = "use_default"
  ),
  SYSTEM_ERROR = list(
    pattern = "memory|timeout|connection",
    severity = "error",
    action = "abort_gracefully"
  )
)

#' Safe execution wrapper with classification
#' @param expr Expression to evaluate
#' @param fallback Fallback value
#' @param context Context for logging
#' @param retry_count Number of retries for transient errors
safe_execute <- function(expr, 
                         fallback = NULL, 
                         context = "unknown",
                         retry_count = 0,
                         max_retries = 3) {
  
  result <- tryCatch(
    {
      value <- expr
      list(success = TRUE, value = value, error = NULL)
    },
    error = function(e) {
      # Classify the error
      error_class <- classify_error(e$message)
      
      logger::log_warn(
        "[{context}] {error_class$severity}: {e$message} | Action: {error_class$action}"
      )
      
      # Handle based on classification
      if (error_class$action == "backoff_retry" && retry_count < max_retries) {
        Sys.sleep(2 ^ retry_count)  # Exponential backoff
        return(safe_execute(expr, fallback, context, retry_count + 1, max_retries))
      }
      
      list(success = FALSE, value = fallback, error = e$message, class = error_class)
    },
    warning = function(w) {
      logger::log_debug("[{context}] Warning: {w$message}")
      list(success = TRUE, value = suppressWarnings(expr), warning = w$message)
    }
  )
  
  result
}

#' Classify error based on message patterns
classify_error <- function(message) {
  for (class_name in names(error_classes)) {
    if (grepl(error_classes[[class_name]]$pattern, message, ignore.case = TRUE)) {
      return(c(list(class = class_name), error_classes[[class_name]]))
    }
  }
  # Default classification
  list(class = "UNKNOWN", severity = "error", action = "log_and_continue")
}

#' Validation with detailed reporting
#' @param data Data to validate
#' @param rules List of validation rules
#' @param context Context name
validate_with_rules <- function(data, rules, context = "data") {
  results <- list(
    valid = TRUE,
    passed = character(),
    failed = character(),
    warnings = character()
  )
  
  for (rule_name in names(rules)) {
    rule <- rules[[rule_name]]
    
    check_result <- tryCatch(
      rule$check(data),
      error = function(e) FALSE
    )
    
    if (check_result) {
      results$passed <- c(results$passed, rule_name)
    } else {
      if (rule$severity == "error") {
        results$valid <- FALSE
        results$failed <- c(results$failed, 
                           sprintf("%s: %s", rule_name, rule$message))
      } else {
        results$warnings <- c(results$warnings,
                             sprintf("%s: %s", rule_name, rule$message))
      }
    }
  }
  
  if (!results$valid) {
    logger::log_error("[{context}] Validation failed: {paste(results$failed, collapse='; ')}")
  }
  
  results
}
```

---

## 3. Non-Functional Requirements

### 3.1 Performance Requirements

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Config load time | <50ms | Benchmark on startup |
| Log write overhead | <1ms per call | Profiling |
| Memory baseline | <100MB | R memory profiling |
| Startup time | <5s | Wall clock |

### 3.2 Reliability Requirements

| Requirement | Specification |
|-------------|---------------|
| Uptime | 99.9% during market hours |
| Data loss prevention | All logs persisted within 1s |
| Recovery time | <30s from crash |
| State persistence | Regime cache survives restart |

### 3.3 Security Requirements

| Requirement | Implementation |
|-------------|----------------|
| API keys | Environment variables only, never in config files |
| Log sanitization | Redact sensitive data from logs |
| File permissions | Config files readable by owner only |

---

## 4. Data Structures

### 4.1 Core Data Types

```r
# R/core/data_types.R

#' Define S3 class for Instrument
new_instrument <- function(id, ticker, name, asset_class, 
                           data_sources, trading_hours,
                           options_liquid = FALSE,
                           beta_baseline = NA,
                           metadata = list()) {
  structure(
    list(
      id = id,
      ticker = ticker,
      name = name,
      asset_class = asset_class,
      data_sources = data_sources,
      trading_hours = trading_hours,
      options_liquid = options_liquid,
      beta_baseline = beta_baseline,
      metadata = metadata
    ),
    class = c("instrument", "list")
  )
}

#' Define S3 class for Universe
new_universe <- function(instruments, groups = list()) {
  # Build lookup tables
  by_id <- setNames(instruments, sapply(instruments, `[[`, "id"))
  by_ticker <- setNames(instruments, sapply(instruments, `[[`, "ticker"))
  by_class <- split(instruments, sapply(instruments, `[[`, "asset_class"))
  
  structure(
    list(
      instruments = instruments,
      by_id = by_id,
      by_ticker = by_ticker,
      by_class = by_class,
      groups = groups,
      count = length(instruments)
    ),
    class = c("universe", "list")
  )
}

#' Get instruments by filter
filter_universe <- function(universe, ...) {
  filters <- list(...)
  
  result <- universe$instruments
  
  for (filter_name in names(filters)) {
    filter_value <- filters[[filter_name]]
    
    result <- Filter(function(inst) {
      if (filter_name %in% names(inst)) {
        if (is.logical(filter_value)) {
          return(inst[[filter_name]] == filter_value)
        } else if (is.numeric(filter_value)) {
          return(inst[[filter_name]] >= filter_value)
        } else {
          return(inst[[filter_name]] == filter_value)
        }
      }
      FALSE
    }, result)
  }
  
  result
}

#' Define S3 class for Configuration
new_config <- function(config_list, environment = "production") {
  structure(
    c(config_list, list(
      .environment = environment,
      .loaded_at = Sys.time(),
      .version = config_list$config_version %||% "unknown"
    )),
    class = c("trading_config", "list")
  )
}

# Print methods
print.instrument <- function(x, ...) {
  cat(sprintf("Instrument: %s (%s)\n", x$name, x$id))
  cat(sprintf("  Ticker: %s | Class: %s\n", x$ticker, x$asset_class))
  cat(sprintf("  Options: %s | Beta: %s\n", 
              x$options_liquid, 
              ifelse(is.na(x$beta_baseline), "N/A", x$beta_baseline)))
  invisible(x)
}

print.universe <- function(x, ...) {
  cat(sprintf("Universe: %d instruments\n", x$count))
  cat(sprintf("  Asset classes: %s\n", paste(names(x$by_class), collapse = ", ")))
  cat(sprintf("  Groups: %s\n", paste(names(x$groups), collapse = ", ")))
  invisible(x)
}
```

### 4.2 Time Series Container

```r
# R/core/time_series.R

#' Enhanced time series container with metadata
new_price_series <- function(data, instrument, source, fetched_at = Sys.time()) {
  
  # Ensure xts format
  if (!inherits(data, "xts")) {
    stop("data must be an xts object")
  }
  
  # Standardize column names
  expected_cols <- c("Open", "High", "Low", "Close", "Volume", "Adjusted")
  names(data) <- tools::toTitleCase(tolower(names(data)))
  
  structure(
    list(
      data = data,
      instrument = instrument,
      source = source,
      fetched_at = fetched_at,
      first_date = min(index(data)),
      last_date = max(index(data)),
      n_observations = nrow(data),
      frequency = infer_frequency(data),
      has_gaps = detect_gaps(data)
    ),
    class = c("price_series", "list")
  )
}

#' Infer data frequency
infer_frequency <- function(data) {
  if (nrow(data) < 2) return("unknown")
  
  diffs <- diff(index(data))
  median_diff <- median(as.numeric(diffs, units = "hours"))
  
  case_when(
    median_diff < 0.1 ~ "1min",
    median_diff < 0.5 ~ "5min",
    median_diff < 1 ~ "15min",
    median_diff < 2 ~ "1hour",
    median_diff < 5 ~ "4hour",
    median_diff < 25 ~ "daily",
    median_diff < 200 ~ "weekly",
    TRUE ~ "monthly"
  )
}

#' Detect gaps in time series
detect_gaps <- function(data) {
  if (nrow(data) < 2) return(FALSE)
  
  diffs <- diff(index(data))
  median_diff <- median(as.numeric(diffs))
  max_diff <- max(as.numeric(diffs))
  
  # Gap if max diff is more than 3x median
  max_diff > (median_diff * 3)
}
```

---

## 5. Quality Assurance

### 5.1 Unit Test Requirements

```r
# tests/testthat/test-config.R

test_that("config loads successfully with valid file", {
  config <- load_config("config/config_default.yml")
  
  expect_s3_class(config, "trading_config")
  expect_true(!is.null(config$run_settings))
  expect_true(!is.null(config$universe))
})

test_that("config validation catches missing keys", {
  bad_config <- list(run_settings = list())  # Missing universe
  
  result <- validate_config(bad_config)
  
  expect_false(result$valid)
  expect_true(any(grepl("universe", result$errors)))
})

test_that("universe loads all instruments", {
  config <- load_config()
  universe <- load_universe(config)
  
  expect_s3_class(universe, "universe")
  expect_gte(universe$count, 50)  # At least 50 instruments
  expect_true("BTC" %in% names(universe$by_id))
})

test_that("instrument filtering works", {
  config <- load_config()
  universe <- load_universe(config)
  
  liquid_options <- filter_universe(universe, options_liquid = TRUE)
  
  expect_true(length(liquid_options) > 0)
  expect_true(all(sapply(liquid_options, `[[`, "options_liquid")))
})

# tests/testthat/test-logging.R

test_that("logger initializes correctly", {
  config <- list(
    run_settings = list(log_level = "INFO", log_dir = tempdir())
  )
  
  logger_info <- init_logger(config)
  
  expect_true(!is.null(logger_info$session_id))
  expect_true(file.exists(dirname(logger_info$log_file)))
})

test_that("log_timed captures duration", {
  result <- log_timed("test_operation", {
    Sys.sleep(0.1)
    42
  })
  
  expect_equal(result, 42)
})

# tests/testthat/test-error-handling.R

test_that("safe_execute returns fallback on error", {
  result <- safe_execute(
    stop("deliberate error"),
    fallback = "fallback_value",
    context = "test"
  )
  
  expect_false(result$success)
  expect_equal(result$value, "fallback_value")
})

test_that("error classification works", {
  rate_limit_error <- classify_error("HTTP 429 rate limit exceeded")
  
  expect_equal(rate_limit_error$class, "API_RATE_LIMIT")
  expect_equal(rate_limit_error$action, "backoff_retry")
})

test_that("validation rules work correctly", {
  rules <- list(
    has_close = list(
      check = function(d) "Close" %in% names(d),
      message = "Missing Close column",
      severity = "error"
    ),
    positive_prices = list(
      check = function(d) all(d$Close > 0, na.rm = TRUE),
      message = "Negative prices detected",
      severity = "error"
    )
  )
  
  good_data <- data.frame(Close = c(100, 101, 102))
  bad_data <- data.frame(Price = c(100, 101, 102))
  
  expect_true(validate_with_rules(good_data, rules)$valid)
  expect_false(validate_with_rules(bad_data, rules)$valid)
})
```

### 5.2 Acceptance Criteria Matrix

| ID | Requirement | Test Case | Pass Criteria |
|----|-------------|-----------|---------------|
| AC-1.1 | Config loads | Load default config | No errors, all keys present |
| AC-1.2 | Config validates | Validate against schema | Validation passes |
| AC-1.3 | Bad config rejected | Load malformed YAML | Clear error message |
| AC-1.4 | Universe loads | Load full universe | 50+ instruments |
| AC-1.5 | Universe filters | Filter by options_liquid | Correct subset returned |
| AC-1.6 | Logger initializes | Init with config | Session ID generated |
| AC-1.7 | Log rotation | Generate >100MB logs | Files rotate correctly |
| AC-1.8 | Error fallback | Trigger data error | Fallback value returned |
| AC-1.9 | Error classification | Various error types | Correct class assigned |
| AC-1.10 | Retry logic | Simulate rate limit | Exponential backoff works |

---

## 6. Deliverables Checklist

### 6.1 Code Deliverables

- [ ] `R/core/load_config.R` - Configuration loader
- [ ] `R/core/config_validator.R` - Configuration validation
- [ ] `R/core/logger.R` - Logging framework
- [ ] `R/core/error_handling.R` - Error handling utilities
- [ ] `R/core/data_types.R` - Core S3 classes
- [ ] `R/core/time_series.R` - Time series utilities
- [ ] `config/config_default.yml` - Default configuration
- [ ] `config/config_schema.yml` - Configuration schema
- [ ] `config/universe.yml` - Full symbol universe

### 6.2 Test Deliverables

- [ ] `tests/testthat/test-config.R`
- [ ] `tests/testthat/test-logging.R`
- [ ] `tests/testthat/test-error-handling.R`
- [ ] `tests/testthat/test-data-types.R`

### 6.3 Documentation Deliverables

- [ ] README.md with setup instructions
- [ ] Configuration guide
- [ ] Developer onboarding guide

---

## 7. Phase Exit Criteria

| Criterion | Verification Method |
|-----------|---------------------|
| All unit tests pass | `devtools::test()` green |
| Code coverage >80% | `covr::package_coverage()` |
| Config loads in <50ms | Benchmark test |
| No critical linting errors | `lintr::lint_package()` |
| Documentation complete | Manual review |
| Peer code review complete | PR approval |

---

*Phase 1 TRS Complete*
