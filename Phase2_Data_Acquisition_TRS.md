# Phase 2: Data Acquisition & Processing
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 2-3  
**Status:** Specification Complete  
**Dependencies:** Phase 1 (Foundation)

---

## 1. Executive Summary

Phase 2 establishes the data pipeline infrastructure for acquiring, validating, caching, and processing market data across 100+ instruments spanning crypto, equities, commodities, indices, and rates. This phase implements multi-source redundancy, intelligent caching, and comprehensive data quality validation to ensure the trading system has reliable access to accurate market data.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Multi-source data fetching | 3+ sources per asset class | P0 |
| Data validation pipeline | 99.9% data quality score | P0 |
| Intelligent caching | 80% cache hit rate | P0 |
| Multi-timeframe support | 1m to monthly | P1 |
| Batch universe loading | 100+ symbols in <60s | P1 |
| Failover handling | Automatic source switching | P0 |

---

## 2. Data Source Architecture

### 2.1 Data Source Registry

```yaml
# config/data_sources.yml

data_sources:
  
  # ============================================
  # PRIMARY SOURCES
  # ============================================
  
  yahoo_finance:
    id: yahoo
    type: rest_api
    base_url: "https://query1.finance.yahoo.com"
    rate_limit: 2000/hour
    auth_required: false
    supported_asset_classes:
      - equity
      - etf
      - index
      - commodity
      - fx
      - crypto
    supported_intervals:
      - 1m
      - 5m
      - 15m
      - 30m
      - 1h
      - 1d
      - 1wk
      - 1mo
    max_history:
      intraday: 7d
      daily: 30y
    data_fields:
      - open
      - high
      - low
      - close
      - volume
      - adjusted_close
    reliability_score: 0.95
    latency_ms: 200
    
  alpha_vantage:
    id: alphavantage
    type: rest_api
    base_url: "https://www.alphavantage.co/query"
    rate_limit: 5/minute  # Free tier
    rate_limit_premium: 75/minute
    auth_required: true
    auth_type: api_key
    env_var: ALPHAVANTAGE_KEY
    supported_asset_classes:
      - equity
      - etf
      - fx
      - crypto
    supported_intervals:
      - 1min
      - 5min
      - 15min
      - 30min
      - 60min
      - daily
      - weekly
      - monthly
    reliability_score: 0.90
    latency_ms: 500
    
  polygon:
    id: polygon
    type: rest_api
    base_url: "https://api.polygon.io"
    rate_limit: unlimited  # Paid tier
    auth_required: true
    auth_type: api_key
    env_var: POLYGON_KEY
    supported_asset_classes:
      - equity
      - etf
      - index
      - fx
      - crypto
    features:
      - real_time_quotes
      - options_data
      - fundamentals
    reliability_score: 0.98
    latency_ms: 50
    
  cryptocompare:
    id: cryptocompare
    type: rest_api
    base_url: "https://min-api.cryptocompare.com/data"
    rate_limit: 100000/month
    auth_required: true
    auth_type: api_key
    env_var: CRYPTOCOMPARE_KEY
    supported_asset_classes:
      - crypto
    supported_intervals:
      - minute
      - hourly
      - daily
    features:
      - 24_7_data
      - exchange_specific
      - social_metrics
    reliability_score: 0.95
    latency_ms: 150
    
  binance:
    id: binance
    type: rest_api
    base_url: "https://api.binance.com/api/v3"
    rate_limit: 1200/minute
    auth_required: false  # For public data
    supported_asset_classes:
      - crypto
    supported_intervals:
      - 1m
      - 3m
      - 5m
      - 15m
      - 30m
      - 1h
      - 2h
      - 4h
      - 6h
      - 8h
      - 12h
      - 1d
      - 3d
      - 1w
      - 1M
    features:
      - order_book
      - trades
      - 24h_ticker
    reliability_score: 0.97
    latency_ms: 100
    
  fred:
    id: fred
    type: rest_api
    base_url: "https://api.stlouisfed.org/fred"
    rate_limit: 120/minute
    auth_required: true
    auth_type: api_key
    env_var: FRED_KEY
    supported_asset_classes:
      - rates
      - economic
    features:
      - economic_indicators
      - interest_rates
      - inflation_data
    reliability_score: 0.99
    latency_ms: 300

  # ============================================
  # SOURCE PRIORITY BY ASSET CLASS
  # ============================================
  
  source_priority:
    crypto:
      primary: binance
      fallback: [cryptocompare, yahoo]
    equity:
      primary: yahoo
      fallback: [polygon, alphavantage]
    etf:
      primary: yahoo
      fallback: [polygon, alphavantage]
    commodity:
      primary: yahoo
      fallback: [investing]
    index:
      primary: yahoo
      fallback: [polygon]
    fx:
      primary: yahoo
      fallback: [alphavantage, polygon]
    rates:
      primary: fred
      fallback: [yahoo]
```

### 2.2 Data Fetcher Implementation

```r
# R/data/get_market_data.R

#' Multi-source market data fetcher
#' @param symbol Symbol ID from universe
#' @param interval Data interval
#' @param period Lookback period
#' @param source Specific source (NULL for auto-select)
#' @return price_series object
get_market_data <- function(symbol, 
                            interval = "1d",
                            period = "3mo",
                            source = NULL,
                            config = NULL) {
  
  if (is.null(config)) config <- load_config()
  
  # Get instrument metadata
  instrument <- get_instrument(symbol, config)
  if (is.null(instrument)) {
    logger::log_error("Unknown symbol: {symbol}")
    return(NULL)
  }
  
  # Determine source priority
  if (is.null(source)) {
    sources <- get_source_priority(instrument$asset_class, config)
  } else {
    sources <- source
  }
  
  # Check cache first
  cache_key <- generate_cache_key(symbol, interval, period)
  cached_data <- cache_get(cache_key)
  
  if (!is.null(cached_data) && is_cache_valid(cached_data, interval)) {
    logger::log_debug("Cache hit for {symbol} [{interval}]")
    return(cached_data)
  }
  
  # Try each source in priority order
  data <- NULL
  errors <- list()
  
  for (src in sources) {
    logger::log_debug("Trying {src} for {symbol}")
    
    result <- safe_execute(
      fetch_from_source(instrument, src, interval, period, config),
      fallback = NULL,
      context = sprintf("fetch_%s_%s", symbol, src)
    )
    
    if (result$success && !is.null(result$value)) {
      data <- result$value
      logger::log_info("Fetched {symbol} from {src} | {nrow(data$data)} bars")
      break
    } else {
      errors[[src]] <- result$error
    }
  }
  
  if (is.null(data)) {
    logger::log_error("All sources failed for {symbol}: {paste(names(errors), collapse=', ')}")
    
    # Try returning stale cache if available
    if (!is.null(cached_data)) {
      logger::log_warn("Using stale cache for {symbol}")
      return(cached_data)
    }
    
    return(NULL)
  }
  
  # Validate data quality
  validation <- validate_price_data(data)
  if (!validation$valid) {
    logger::log_warn("Data quality issues for {symbol}: {paste(validation$issues, collapse='; ')}")
  }
  
  data$quality_score <- validation$score
  data$quality_issues <- validation$issues
  
  # Cache the result
  cache_set(cache_key, data, ttl = get_cache_ttl(interval))
  
  data
}

#' Fetch data from specific source
fetch_from_source <- function(instrument, source, interval, period, config) {
  
  ticker <- instrument$ticker
  
  switch(source,
    "yahoo" = fetch_yahoo(ticker, interval, period),
    "alphavantage" = fetch_alphavantage(ticker, interval, config),
    "polygon" = fetch_polygon(ticker, interval, period, config),
    "binance" = fetch_binance(ticker, interval, period),
    "cryptocompare" = fetch_cryptocompare(ticker, interval, period, config),
    "fred" = fetch_fred(ticker, config),
    stop("Unknown source: ", source)
  )
}

#' Yahoo Finance fetcher using quantmod
fetch_yahoo <- function(ticker, interval, period) {
  
  # Map period to dates
  end_date <- Sys.Date()
  start_date <- switch(period,
    "1d" = end_date - 1,
    "5d" = end_date - 5,
    "1mo" = end_date - 30,
    "3mo" = end_date - 90,
    "6mo" = end_date - 180,
    "1y" = end_date - 365,
    "2y" = end_date - 730,
    "5y" = end_date - 1825,
    end_date - 90  # default
  )
  
  # Map interval to quantmod format
  qm_interval <- switch(interval,
    "1m" = "1min",
    "5m" = "5min", 
    "15m" = "15min",
    "30m" = "30min",
    "1h" = "hourly",
    "1d" = "daily",
    "1wk" = "weekly",
    "1mo" = "monthly",
    "daily"
  )
  
  if (qm_interval %in% c("1min", "5min", "15min", "30min", "hourly")) {
    # Intraday data
    data <- quantmod::getSymbols(
      ticker, 
      src = "yahoo",
      from = start_date,
      to = end_date,
      auto.assign = FALSE,
      periodicity = qm_interval
    )
  } else {
    # Daily+ data
    data <- quantmod::getSymbols(
      ticker,
      src = "yahoo", 
      from = start_date,
      to = end_date,
      auto.assign = FALSE
    )
  }
  
  # Standardize column names
  colnames(data) <- c("Open", "High", "Low", "Close", "Volume", "Adjusted")
  
  new_price_series(
    data = data,
    instrument = list(ticker = ticker),
    source = "yahoo"
  )
}

#' Binance fetcher for crypto
fetch_binance <- function(ticker, interval, period) {
  
  # Convert ticker format (BTC-USD -> BTCUSDT)
  symbol <- gsub("-USD$", "USDT", ticker)
  symbol <- gsub("\\^", "", symbol)
  
  # Calculate limit from period
  bars <- switch(period,
    "1d" = 24,
    "5d" = 120,
    "1mo" = 720,
    "3mo" = 2000,
    "6mo" = 4000,
    1000
  )
  bars <- min(bars, 1000)  # Binance limit
  
  # Map interval
  binance_interval <- switch(interval,
    "1m" = "1m",
    "5m" = "5m",
    "15m" = "15m",
    "30m" = "30m",
    "1h" = "1h",
    "4h" = "4h",
    "1d" = "1d",
    "1wk" = "1w",
    "1h"
  )
  
  url <- sprintf(
    "https://api.binance.com/api/v3/klines?symbol=%s&interval=%s&limit=%d",
    symbol, binance_interval, bars
  )
  
  response <- httr2::request(url) |>
    httr2::req_timeout(30) |>
    httr2::req_perform() |>
    httr2::resp_body_json()
  
  # Parse response
  df <- do.call(rbind, lapply(response, function(x) {
    data.frame(
      timestamp = as.numeric(x[[1]]) / 1000,
      Open = as.numeric(x[[2]]),
      High = as.numeric(x[[3]]),
      Low = as.numeric(x[[4]]),
      Close = as.numeric(x[[5]]),
      Volume = as.numeric(x[[6]])
    )
  }))
  
  df$datetime <- as.POSIXct(df$timestamp, origin = "1970-01-01", tz = "UTC")
  
  data <- xts::xts(
    df[, c("Open", "High", "Low", "Close", "Volume")],
    order.by = df$datetime
  )
  
  new_price_series(
    data = data,
    instrument = list(ticker = ticker),
    source = "binance"
  )
}

#' CryptoCompare fetcher
fetch_cryptocompare <- function(ticker, interval, period, config) {
  
  api_key <- Sys.getenv("CRYPTOCOMPARE_KEY")
  
  # Parse ticker
  fsym <- gsub("-.*$", "", ticker)
  tsym <- gsub("^.*-", "", ticker)
  if (tsym == fsym) tsym <- "USD"
  
  # Determine endpoint
  endpoint <- switch(interval,
    "1m" = "histominute",
    "5m" = "histominute",
    "15m" = "histominute",
    "1h" = "histohour",
    "4h" = "histohour",
    "1d" = "histoday",
    "histohour"
  )
  
  # Calculate limit
  bars <- switch(period,
    "1d" = ifelse(interval == "1h", 24, 96),
    "5d" = ifelse(interval == "1h", 120, 480),
    "1mo" = ifelse(interval == "1h", 720, 30),
    "3mo" = ifelse(interval == "1d", 90, 2000),
    500
  )
  
  url <- sprintf(
    "https://min-api.cryptocompare.com/data/v2/%s?fsym=%s&tsym=%s&limit=%d",
    endpoint, fsym, tsym, min(bars, 2000)
  )
  
  response <- httr2::request(url) |>
    httr2::req_headers(authorization = paste("Apikey", api_key)) |>
    httr2::req_timeout(30) |>
    httr2::req_perform() |>
    httr2::resp_body_json()
  
  if (response$Response != "Success") {
    stop("CryptoCompare error: ", response$Message)
  }
  
  bars_data <- response$Data$Data
  
  df <- do.call(rbind, lapply(bars_data, function(x) {
    data.frame(
      timestamp = x$time,
      Open = x$open,
      High = x$high,
      Low = x$low,
      Close = x$close,
      Volume = x$volumeto
    )
  }))
  
  df$datetime <- as.POSIXct(df$timestamp, origin = "1970-01-01", tz = "UTC")
  
  data <- xts::xts(
    df[, c("Open", "High", "Low", "Close", "Volume")],
    order.by = df$datetime
  )
  
  new_price_series(
    data = data,
    instrument = list(ticker = ticker),
    source = "cryptocompare"
  )
}
```

### 2.3 Batch Data Loading

```r
# R/data/batch_loader.R

#' Load market data for entire universe or subset
#' @param universe Universe object or character vector of symbol IDs
#' @param interval Data interval
#' @param period Lookback period
#' @param parallel Use parallel processing
#' @param progress Show progress bar
#' @return Named list of price_series objects
load_universe_data <- function(universe,
                               interval = "1d",
                               period = "3mo", 
                               parallel = TRUE,
                               progress = TRUE,
                               config = NULL) {
  
  if (is.null(config)) config <- load_config()
  
  # Extract symbol list
  if (inherits(universe, "universe")) {
    symbols <- names(universe$by_id)
  } else if (is.character(universe)) {
    symbols <- universe
  } else {
    stop("universe must be a universe object or character vector")
  }
  
  logger::log_info("Loading data for {length(symbols)} symbols [{interval}/{period}]")
  start_time <- Sys.time()
  
  # Group by asset class for efficient batching
  instruments <- lapply(symbols, function(s) get_instrument(s, config))
  by_class <- split(symbols, sapply(instruments, function(i) i$asset_class %||% "unknown"))
  
  results <- list()
  errors <- list()
  
  if (parallel && length(symbols) > 10) {
    # Parallel processing
    n_cores <- min(parallel::detectCores() - 1, 8)
    
    results <- parallel::mclapply(symbols, function(sym) {
      tryCatch(
        get_market_data(sym, interval, period, config = config),
        error = function(e) {
          list(error = e$message, symbol = sym)
        }
      )
    }, mc.cores = n_cores)
    
    names(results) <- symbols
    
  } else {
    # Sequential with progress
    if (progress) {
      pb <- txtProgressBar(min = 0, max = length(symbols), style = 3)
    }
    
    for (i in seq_along(symbols)) {
      sym <- symbols[i]
      
      result <- safe_execute(
        get_market_data(sym, interval, period, config = config),
        fallback = NULL,
        context = sprintf("batch_load_%s", sym)
      )
      
      if (result$success && !is.null(result$value)) {
        results[[sym]] <- result$value
      } else {
        errors[[sym]] <- result$error
      }
      
      if (progress) setTxtProgressBar(pb, i)
      
      # Rate limiting
      Sys.sleep(0.1)
    }
    
    if (progress) close(pb)
  }
  
  # Summary
  success_count <- sum(sapply(results, function(x) !is.null(x) && !is.list(x$error)))
  error_count <- length(errors)
  duration <- difftime(Sys.time(), start_time, units = "secs")
  
  logger::log_info(
    "Batch load complete | Success: {success_count}/{length(symbols)} | Time: {round(duration, 1)}s"
  )
  
  if (error_count > 0) {
    logger::log_warn("Failed symbols: {paste(names(errors), collapse=', ')}")
  }
  
  # Return with metadata
  structure(
    results,
    class = c("universe_data", "list"),
    loaded_at = Sys.time(),
    symbols_requested = symbols,
    symbols_loaded = names(results),
    symbols_failed = names(errors),
    interval = interval,
    period = period
  )
}

#' Load multi-timeframe data for a single symbol
#' @param symbol Symbol ID
#' @param timeframes Named list of interval/period pairs
#' @return Named list of price_series by timeframe
load_multi_timeframe <- function(symbol, 
                                  timeframes = list(
                                    daily = list(interval = "1d", period = "6mo"),
                                    h4 = list(interval = "4h", period = "1mo"),
                                    h1 = list(interval = "1h", period = "7d")
                                  ),
                                  config = NULL) {
  
  results <- list()
  
  for (tf_name in names(timeframes)) {
    tf <- timeframes[[tf_name]]
    
    results[[tf_name]] <- safe_execute(
      get_market_data(symbol, tf$interval, tf$period, config = config),
      fallback = NULL,
      context = sprintf("%s_%s", symbol, tf_name)
    )$value
  }
  
  results
}
```

---

## 3. Data Validation Framework

### 3.1 Validation Rules

```r
# R/data/data_validation.R

#' Comprehensive price data validation
#' @param price_series price_series object
#' @return Validation result with score and issues
validate_price_data <- function(price_series) {
  
  if (is.null(price_series) || is.null(price_series$data)) {
    return(list(valid = FALSE, score = 0, issues = c("NULL data")))
  }
  
  data <- price_series$data
  issues <- character()
  scores <- numeric()
  
  # ============================================
  # RULE 1: Minimum Data Points
  # ============================================
  min_required <- 20
  if (nrow(data) < min_required) {
    issues <- c(issues, sprintf("Insufficient data: %d rows (min %d)", nrow(data), min_required))
    scores <- c(scores, max(0, nrow(data) / min_required))
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 2: Missing Values
  # ============================================
  na_count <- sum(is.na(data))
  na_pct <- na_count / (nrow(data) * ncol(data)) * 100
  
  if (na_pct > 5) {
    issues <- c(issues, sprintf("High NA rate: %.1f%%", na_pct))
    scores <- c(scores, max(0, 1 - na_pct/100))
  } else if (na_pct > 0) {
    issues <- c(issues, sprintf("Some NA values: %.1f%%", na_pct))
    scores <- c(scores, 0.95)
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 3: OHLC Consistency
  # ============================================
  ohlc_valid <- with(as.data.frame(data), {
    high_valid <- High >= Open & High >= Close & High >= Low
    low_valid <- Low <= Open & Low <= Close & Low <= High
    all(high_valid, na.rm = TRUE) & all(low_valid, na.rm = TRUE)
  })
  
  if (!ohlc_valid) {
    issues <- c(issues, "OHLC consistency violation (High < Low detected)")
    scores <- c(scores, 0.5)
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 4: Price Anomalies (>50% single-bar move)
  # ============================================
  close_prices <- as.numeric(data[, "Close"])
  returns <- diff(log(close_prices[!is.na(close_prices)]))
  extreme_moves <- sum(abs(returns) > log(1.5))
  
  if (extreme_moves > 0) {
    issues <- c(issues, sprintf("%d extreme moves (>50%%) detected", extreme_moves))
    scores <- c(scores, max(0.5, 1 - extreme_moves / length(returns)))
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 5: Zero/Negative Prices
  # ============================================
  zero_or_neg <- sum(close_prices <= 0, na.rm = TRUE)
  
  if (zero_or_neg > 0) {
    issues <- c(issues, sprintf("%d zero/negative prices", zero_or_neg))
    scores <- c(scores, 0.0)  # Critical failure
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 6: Timestamp Gaps
  # ============================================
  if (nrow(data) > 1) {
    time_diffs <- diff(index(data))
    median_diff <- median(as.numeric(time_diffs))
    max_diff <- max(as.numeric(time_diffs))
    
    if (max_diff > median_diff * 5) {
      issues <- c(issues, sprintf("Large time gap detected: %.1fx median", max_diff/median_diff))
      scores <- c(scores, 0.8)
    } else {
      scores <- c(scores, 1.0)
    }
  }
  
  # ============================================
  # RULE 7: Stale Data Check
  # ============================================
  latest_date <- max(index(data))
  staleness_days <- as.numeric(difftime(Sys.time(), latest_date, units = "days"))
  
  if (staleness_days > 3) {
    issues <- c(issues, sprintf("Stale data: %.1f days old", staleness_days))
    scores <- c(scores, max(0.5, 1 - staleness_days/30))
  } else if (staleness_days > 1) {
    scores <- c(scores, 0.95)
  } else {
    scores <- c(scores, 1.0)
  }
  
  # ============================================
  # RULE 8: Volume Sanity (if available)
  # ============================================
  if ("Volume" %in% colnames(data)) {
    volume <- as.numeric(data[, "Volume"])
    zero_volume <- sum(volume == 0, na.rm = TRUE) / length(volume) * 100
    
    if (zero_volume > 50) {
      issues <- c(issues, sprintf("High zero-volume rate: %.1f%%", zero_volume))
      scores <- c(scores, 0.7)
    } else {
      scores <- c(scores, 1.0)
    }
  }
  
  # Calculate final score
  final_score <- mean(scores) * 100
  
  list(
    valid = final_score >= 70 && !any(scores == 0),
    score = round(final_score, 1),
    issues = issues,
    rule_scores = setNames(scores, c(
      "min_data", "missing_values", "ohlc_consistency", 
      "price_anomalies", "zero_prices", "time_gaps", 
      "staleness", "volume"
    )[1:length(scores)])
  )
}

#' Validate universe data quality
#' @param universe_data Output from load_universe_data
#' @return Quality summary
validate_universe_data <- function(universe_data) {
  
  validations <- lapply(universe_data, validate_price_data)
  
  scores <- sapply(validations, function(v) v$score %||% 0)
  valid_count <- sum(sapply(validations, function(v) v$valid %||% FALSE))
  
  # Identify problem symbols
  problem_symbols <- names(validations)[sapply(validations, function(v) {
    !is.null(v$issues) && length(v$issues) > 0
  })]
  
  list(
    overall_score = round(mean(scores, na.rm = TRUE), 1),
    valid_count = valid_count,
    total_count = length(universe_data),
    valid_pct = round(valid_count / length(universe_data) * 100, 1),
    problem_symbols = problem_symbols,
    symbol_scores = scores,
    by_symbol = validations
  )
}
```

### 3.2 Data Cleaning Pipeline

```r
# R/data/data_cleaning.R

#' Clean and standardize price data
#' @param price_series price_series object
#' @param options Cleaning options
#' @return Cleaned price_series
clean_price_data <- function(price_series, 
                             options = list(
                               remove_na = TRUE,
                               fix_ohlc = TRUE,
                               remove_outliers = TRUE,
                               outlier_threshold = 3,
                               fill_gaps = FALSE,
                               standardize_tz = "UTC"
                             )) {
  
  if (is.null(price_series) || is.null(price_series$data)) {
    return(price_series)
  }
  
  data <- price_series$data
  cleaning_log <- character()
  
  # ============================================
  # STEP 1: Remove NA rows
  # ============================================
  if (options$remove_na) {
    na_rows <- which(apply(data, 1, function(x) any(is.na(x))))
    if (length(na_rows) > 0) {
      data <- data[-na_rows, ]
      cleaning_log <- c(cleaning_log, 
                        sprintf("Removed %d rows with NA", length(na_rows)))
    }
  }
  
  # ============================================
  # STEP 2: Fix OHLC inconsistencies
  # ============================================
  if (options$fix_ohlc && nrow(data) > 0) {
    df <- as.data.frame(data)
    
    # Ensure High is highest
    fixed_high <- pmax(df$High, df$Open, df$Close, df$Low, na.rm = TRUE)
    # Ensure Low is lowest
    fixed_low <- pmin(df$Low, df$Open, df$Close, df$High, na.rm = TRUE)
    
    fixes_needed <- sum(df$High != fixed_high) + sum(df$Low != fixed_low)
    if (fixes_needed > 0) {
      df$High <- fixed_high
      df$Low <- fixed_low
      data <- xts::xts(df, order.by = index(data))
      cleaning_log <- c(cleaning_log,
                        sprintf("Fixed %d OHLC inconsistencies", fixes_needed))
    }
  }
  
  # ============================================
  # STEP 3: Remove statistical outliers
  # ============================================
  if (options$remove_outliers && nrow(data) > 20) {
    close_prices <- as.numeric(data[, "Close"])
    returns <- c(0, diff(log(close_prices)))
    
    z_scores <- abs((returns - mean(returns, na.rm = TRUE)) / sd(returns, na.rm = TRUE))
    outlier_idx <- which(z_scores > options$outlier_threshold)
    
    if (length(outlier_idx) > 0 && length(outlier_idx) < nrow(data) * 0.05) {
      data <- data[-outlier_idx, ]
      cleaning_log <- c(cleaning_log,
                        sprintf("Removed %d outliers (>%d sigma)", 
                                length(outlier_idx), options$outlier_threshold))
    }
  }
  
  # ============================================
  # STEP 4: Standardize timezone
  # ============================================
  if (!is.null(options$standardize_tz)) {
    index(data) <- lubridate::with_tz(index(data), options$standardize_tz)
  }
  
  # ============================================
  # STEP 5: Ensure chronological order
  # ============================================
  if (!all(diff(index(data)) > 0)) {
    data <- data[order(index(data)), ]
    cleaning_log <- c(cleaning_log, "Reordered to chronological")
  }
  
  # Update price_series
  price_series$data <- data
  price_series$cleaning_log <- cleaning_log
  price_series$cleaned_at <- Sys.time()
  
  if (length(cleaning_log) > 0) {
    logger::log_debug("Cleaned {price_series$instrument$ticker}: {paste(cleaning_log, collapse='; ')}")
  }
  
  price_series
}
```

---

## 4. Caching System

### 4.1 Cache Architecture

```r
# R/data/cache_manager.R

#' Cache configuration
CACHE_CONFIG <- list(
  base_dir = "cache",
  max_size_mb = 500,
  default_ttl_seconds = 3600,
  
  # TTL by interval
  ttl_by_interval = list(
    "1m" = 60,
    "5m" = 300,
    "15m" = 900,
    "1h" = 1800,
    "4h" = 3600,
    "1d" = 14400,
    "1wk" = 86400,
    "1mo" = 86400
  ),
  
  # Special cache categories
  categories = list(
    market_data = "market",
    regime = "regime",
    analysis = "analysis",
    forecasts = "forecasts"
  )
)

#' Initialize cache system
init_cache <- function(config = CACHE_CONFIG) {
  
  cache_dir <- config$base_dir
  
  # Create category subdirectories
  for (category in config$categories) {
    subdir <- file.path(cache_dir, category)
    if (!dir.exists(subdir)) {
      dir.create(subdir, recursive = TRUE)
    }
  }
  
  # Create disk cache instance
  cache <- cachem::cache_disk(
    dir = file.path(cache_dir, "market"),
    max_size = config$max_size_mb * 1024^2,
    max_age = config$default_ttl_seconds,
    evict = "lru"
  )
  
  logger::log_info("Cache initialized | Dir: {cache_dir} | Max: {config$max_size_mb}MB")
  
  cache
}

# Global cache instance
.cache_instance <- NULL

get_cache <- function() {
  if (is.null(.cache_instance)) {
    .cache_instance <<- init_cache()
  }
  .cache_instance
}

#' Generate cache key
generate_cache_key <- function(symbol, interval, period, extra = NULL) {
  components <- c(symbol, interval, period, format(Sys.Date(), "%Y%m%d"))
  if (!is.null(extra)) {
    components <- c(components, extra)
  }
  digest::digest(paste(components, collapse = "_"), algo = "md5")
}

#' Get from cache
cache_get <- function(key, category = "market") {
  cache <- get_cache()
  
  result <- tryCatch(
    cache$get(key),
    error = function(e) NULL
  )
  
  if (!is.null(result)) {
    logger::log_trace("Cache HIT: {substr(key, 1, 8)}...")
  }
  
  result
}

#' Set in cache
cache_set <- function(key, value, ttl = NULL, category = "market") {
  cache <- get_cache()
  
  tryCatch({
    cache$set(key, value)
    logger::log_trace("Cache SET: {substr(key, 1, 8)}...")
    TRUE
  }, error = function(e) {
    logger::log_warn("Cache SET failed: {e$message}")
    FALSE
  })
}

#' Check if cache is still valid
is_cache_valid <- function(cached_data, interval) {
  if (is.null(cached_data) || is.null(cached_data$fetched_at)) {
    return(FALSE)
  }
  
  ttl <- CACHE_CONFIG$ttl_by_interval[[interval]] %||% 3600
  age_seconds <- as.numeric(difftime(Sys.time(), cached_data$fetched_at, units = "secs"))
  
  age_seconds < ttl
}

#' Get cache TTL for interval
get_cache_ttl <- function(interval) {
  CACHE_CONFIG$ttl_by_interval[[interval]] %||% CACHE_CONFIG$default_ttl_seconds
}

#' Cache statistics
cache_stats <- function() {
  cache <- get_cache()
  
  info <- cache$info()
  
  list(
    size_mb = round(info$current_size / 1024^2, 2),
    max_size_mb = round(info$max_size / 1024^2, 2),
    utilization_pct = round(info$current_size / info$max_size * 100, 1),
    item_count = info$n
  )
}

#' Clear cache
cache_clear <- function(category = NULL) {
  if (is.null(category)) {
    # Clear all
    cache_dir <- CACHE_CONFIG$base_dir
    if (dir.exists(cache_dir)) {
      unlink(cache_dir, recursive = TRUE)
      logger::log_info("Cache cleared completely")
    }
    .cache_instance <<- NULL
  } else {
    # Clear specific category
    subdir <- file.path(CACHE_CONFIG$base_dir, category)
    if (dir.exists(subdir)) {
      unlink(subdir, recursive = TRUE)
      dir.create(subdir)
      logger::log_info("Cache cleared: {category}")
    }
  }
}
```

---

## 5. Quality Metrics & Monitoring

### 5.1 Data Quality Dashboard

```r
# R/data/quality_metrics.R

#' Generate comprehensive data quality report
#' @param universe_data Loaded universe data
#' @return Quality report object
generate_quality_report <- function(universe_data) {
  
  validation <- validate_universe_data(universe_data)
  
  # Compute additional metrics
  metrics <- list(
    # Overall health
    overall_score = validation$overall_score,
    symbols_valid = validation$valid_count,
    symbols_total = validation$total_count,
    coverage_pct = validation$valid_pct,
    
    # By asset class
    by_asset_class = compute_quality_by_class(universe_data),
    
    # Data freshness
    freshness = compute_freshness_metrics(universe_data),
    
    # Source reliability
    source_reliability = compute_source_reliability(universe_data),
    
    # Problem summary
    problems = summarize_problems(validation),
    
    # Timestamp
    generated_at = Sys.time()
  )
  
  structure(metrics, class = c("quality_report", "list"))
}

#' Compute quality by asset class
compute_quality_by_class <- function(universe_data) {
  # Group by asset class
  results <- list()
  
  for (name in names(universe_data)) {
    data <- universe_data[[name]]
    if (!is.null(data) && !is.null(data$instrument$asset_class)) {
      class_name <- data$instrument$asset_class
      if (is.null(results[[class_name]])) {
        results[[class_name]] <- list(count = 0, valid = 0, total_score = 0)
      }
      
      validation <- validate_price_data(data)
      results[[class_name]]$count <- results[[class_name]]$count + 1
      results[[class_name]]$valid <- results[[class_name]]$valid + validation$valid
      results[[class_name]]$total_score <- results[[class_name]]$total_score + validation$score
    }
  }
  
  # Calculate averages
  lapply(results, function(r) {
    list(
      count = r$count,
      valid_pct = round(r$valid / r$count * 100, 1),
      avg_score = round(r$total_score / r$count, 1)
    )
  })
}

#' Compute freshness metrics
compute_freshness_metrics <- function(universe_data) {
  latest_dates <- sapply(universe_data, function(data) {
    if (!is.null(data) && !is.null(data$data)) {
      max(index(data$data))
    } else {
      NA
    }
  })
  
  latest_dates <- latest_dates[!is.na(latest_dates)]
  
  if (length(latest_dates) == 0) {
    return(list(avg_age_hours = NA, oldest_symbol = NA))
  }
  
  ages_hours <- as.numeric(difftime(Sys.time(), latest_dates, units = "hours"))
  
  list(
    avg_age_hours = round(mean(ages_hours), 1),
    median_age_hours = round(median(ages_hours), 1),
    max_age_hours = round(max(ages_hours), 1),
    oldest_symbol = names(which.max(ages_hours)),
    fresh_pct = round(sum(ages_hours < 24) / length(ages_hours) * 100, 1)
  )
}

#' Print quality report
print.quality_report <- function(x, ...) {
  cat("=== Data Quality Report ===\n")
  cat(sprintf("Generated: %s\n\n", format(x$generated_at, "%Y-%m-%d %H:%M:%S")))
  
  cat("Overall Health:\n")
  cat(sprintf("  Score: %.1f/100\n", x$overall_score))
  cat(sprintf("  Valid: %d/%d (%.1f%%)\n", 
              x$symbols_valid, x$symbols_total, x$coverage_pct))
  
  cat("\nBy Asset Class:\n")
  for (class_name in names(x$by_asset_class)) {
    ac <- x$by_asset_class[[class_name]]
    cat(sprintf("  %s: %d symbols, %.1f%% valid, avg score %.1f\n",
                class_name, ac$count, ac$valid_pct, ac$avg_score))
  }
  
  cat("\nFreshness:\n")
  cat(sprintf("  Avg age: %.1f hours\n", x$freshness$avg_age_hours))
  cat(sprintf("  Fresh (<24h): %.1f%%\n", x$freshness$fresh_pct))
  
  if (length(x$problems) > 0) {
    cat("\nProblems:\n")
    for (prob in x$problems[1:min(5, length(x$problems))]) {
      cat(sprintf("  - %s\n", prob))
    }
  }
  
  invisible(x)
}
```

---

## 6. Acceptance Criteria

### 6.1 Functional Tests

```r
# tests/testthat/test-data-acquisition.R

test_that("get_market_data fetches BTC successfully", {
  skip_if_offline()
  
  data <- get_market_data("BTC", interval = "1d", period = "1mo")
  
  expect_s3_class(data, "price_series")
  expect_gte(nrow(data$data), 20)
  expect_true(all(c("Open", "High", "Low", "Close") %in% colnames(data$data)))
})

test_that("multi-source failover works", {
  skip_if_offline()
  
  # This should try yahoo first, then fallback
  data <- get_market_data("SPY", interval = "1d", period = "1mo")
  
  expect_s3_class(data, "price_series")
  expect_true(!is.null(data$source))
})

test_that("batch loading handles mixed success/failure", {
  skip_if_offline()
  
  symbols <- c("BTC", "SPY", "INVALID_SYMBOL_123")
  data <- load_universe_data(symbols, progress = FALSE)
  
  expect_true("BTC" %in% names(data))
  expect_true("SPY" %in% names(data))
})

test_that("data validation catches issues", {
  # Create bad data
  bad_data <- xts::xts(
    data.frame(
      Open = c(100, 105, NA, 110),
      High = c(95, 106, 108, 115),  # High < Open (invalid)
      Low = c(98, 103, 105, 108),
      Close = c(104, 107, 109, 112)
    ),
    order.by = Sys.Date() - 3:0
  )
  
  series <- new_price_series(bad_data, list(ticker = "TEST"), "test")
  validation <- validate_price_data(series)
  
  expect_false(validation$valid)
  expect_true(length(validation$issues) > 0)
})

test_that("cache stores and retrieves correctly", {
  test_data <- list(test = 1:10)
  key <- "test_cache_key_123"
  
  cache_set(key, test_data)
  retrieved <- cache_get(key)
  
  expect_equal(retrieved$test, test_data$test)
})
```

### 6.2 Performance Benchmarks

| Metric | Target | Measurement |
|--------|--------|-------------|
| Single symbol fetch | <2s | Median across 100 calls |
| Universe load (100 symbols) | <60s | Serial processing |
| Universe load (100 symbols, parallel) | <30s | 8 cores |
| Cache hit retrieval | <10ms | After warming |
| Validation per series | <50ms | Average |
| Quality report generation | <5s | 100 symbols |

### 6.3 Quality Targets

| Metric | Target |
|--------|--------|
| Data coverage | 95% of universe successfully loaded |
| Validation score | Average >85/100 |
| Cache hit rate | >80% during operation |
| Source availability | >99% for primary sources |
| Freshness | 90% of data <24h old |

---

## 7. Deliverables Checklist

### 7.1 Code Deliverables

- [ ] `R/data/get_market_data.R` - Multi-source fetcher
- [ ] `R/data/batch_loader.R` - Universe batch loading
- [ ] `R/data/data_validation.R` - Validation framework
- [ ] `R/data/data_cleaning.R` - Cleaning pipeline
- [ ] `R/data/cache_manager.R` - Caching system
- [ ] `R/data/quality_metrics.R` - Quality monitoring
- [ ] `config/data_sources.yml` - Source configuration

### 7.2 Test Deliverables

- [ ] `tests/testthat/test-data-acquisition.R`
- [ ] `tests/testthat/test-data-validation.R`
- [ ] `tests/testthat/test-caching.R`
- [ ] `tests/testthat/test-batch-loading.R`

---

## 8. Phase Exit Criteria

| Criterion | Verification |
|-----------|--------------|
| All unit tests pass | `devtools::test()` green |
| Can fetch BTC, SPY, GOLD, all miners | Integration test |
| Data quality >85% average | Quality report |
| Cache hit rate >50% | Cache stats |
| Documentation complete | README updated |
| Performance benchmarks met | Benchmark suite |

---

*Phase 2 TRS Complete*
