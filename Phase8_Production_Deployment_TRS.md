# Phase 8: Production Deployment & Monitoring
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 9-10  
**Status:** Specification Complete  
**Dependencies:** Phase 1-7 (All previous phases)

---

## 1. Executive Summary

Phase 8 implements production infrastructure for automated execution, scheduling, alerting, and system monitoring. This phase transforms the trading system from a manual tool into a reliable, automated service that runs on schedule, delivers reports, and alerts on critical conditions.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Automated scheduling | Cron-based execution | P0 |
| Alert system | Multi-channel notifications | P0 |
| Health monitoring | System uptime tracking | P0 |
| Dashboard | Real-time status view | P1 |
| Data archival | Historical snapshot storage | P1 |
| Failover handling | Automatic recovery | P1 |

---

## 2. Scheduling System

### 2.1 Schedule Configuration

```yaml
# config/schedules.yml

schedules:
  daily_snapshot:
    enabled: true
    cron: "0 6 * * 1-5"  # 6 AM Mon-Fri
    mode: "daily"
    timezone: "America/New_York"
    actions:
      - run_snapshot
      - generate_report
      - send_alerts
      - archive_snapshot
    timeout_minutes: 10
    retry:
      max_attempts: 3
      delay_seconds: 60
    notifications:
      on_success: true
      on_failure: true
      channels: ["email", "slack"]

  four_hour_snapshot:
    enabled: true
    cron: "0 */4 * * 1-5"  # Every 4 hours Mon-Fri
    mode: "four_hour"
    timezone: "America/New_York"
    market_hours_only: true
    market_open: "09:30"
    market_close: "16:00"
    actions:
      - run_snapshot
      - check_alerts
    timeout_minutes: 5
    notifications:
      on_success: false
      on_failure: true
      channels: ["slack"]

  hourly_check:
    enabled: true
    cron: "0 * * * *"  # Every hour
    mode: "hourly"
    actions:
      - quick_regime_check
      - check_price_alerts
    timeout_minutes: 2
    notifications:
      on_success: false
      on_failure: true

  weekend_maintenance:
    enabled: true
    cron: "0 2 * * 0"  # 2 AM Sunday
    actions:
      - cleanup_cache
      - archive_old_snapshots
      - run_accuracy_report
    timeout_minutes: 30
```

### 2.2 Scheduler Implementation

```r
# R/production/scheduler.R

#' Initialize scheduler
#' @param config_path Path to schedules.yml
#' @return Scheduler object
init_scheduler <- function(config_path = "config/schedules.yml") {
  
  logger::log_info("Initializing scheduler...")
  
  config <- yaml::read_yaml(config_path)
  
  scheduler <- list(
    schedules = config$schedules,
    active_jobs = list(),
    last_run = list(),
    status = "initialized"
  )
  
  class(scheduler) <- c("trading_scheduler", "list")
  
  logger::log_info("Scheduler initialized with {length(config$schedules)} schedules")
  
  scheduler
}

#' Run scheduled job
#' @param scheduler Scheduler object
#' @param job_name Name of the job to run
#' @return Job result
run_scheduled_job <- function(scheduler, job_name) {
  
  job <- scheduler$schedules[[job_name]]
  
  if (is.null(job)) {
    logger::log_error("Unknown job: {job_name}")
    return(NULL)
  }
  
  if (!job$enabled %||% TRUE) {
    logger::log_info("Job {job_name} is disabled, skipping")
    return(NULL)
  }
  
  # Check market hours if required
  if (job$market_hours_only %||% FALSE) {
    if (!is_market_hours(job$market_open, job$market_close, job$timezone)) {
      logger::log_info("Job {job_name} skipped - outside market hours")
      return(NULL)
    }
  }
  
  logger::log_info("========================================")
  logger::log_info("Starting scheduled job: {job_name}")
  logger::log_info("========================================")
  
  start_time <- Sys.time()
  result <- list(
    job_name = job_name,
    start_time = start_time,
    status = "running",
    actions = list()
  )
  
  # Execute actions with retry logic
  for (action in job$actions) {
    
    action_result <- execute_action_with_retry(
      action = action,
      mode = job$mode %||% "adhoc",
      max_attempts = job$retry$max_attempts %||% 1,
      delay_seconds = job$retry$delay_seconds %||% 30
    )
    
    result$actions[[action]] <- action_result
    
    if (!action_result$success) {
      result$status <- "failed"
      result$error <- action_result$error
      break
    }
  }
  
  if (result$status != "failed") {
    result$status <- "completed"
  }
  
  result$end_time <- Sys.time()
  result$duration_seconds <- as.numeric(difftime(result$end_time, start_time, units = "secs"))
  
  # Send notifications
  if (job$notifications$on_success && result$status == "completed") {
    send_job_notification(result, job$notifications$channels, "success")
  }
  
  if (job$notifications$on_failure && result$status == "failed") {
    send_job_notification(result, job$notifications$channels, "failure")
  }
  
  logger::log_info("Job {job_name} {result$status} in {round(result$duration_seconds, 1)}s")
  
  result
}

#' Execute action with retry logic
execute_action_with_retry <- function(action, mode, max_attempts, delay_seconds) {
  
  for (attempt in seq_len(max_attempts)) {
    
    if (attempt > 1) {
      logger::log_warn("Retry attempt {attempt}/{max_attempts} for {action}")
      Sys.sleep(delay_seconds)
    }
    
    result <- tryCatch({
      
      action_result <- switch(action,
        "run_snapshot" = run_snapshot(mode = mode),
        "generate_report" = {
          snapshot <- get_latest_snapshot()
          generate_report(snapshot)
        },
        "send_alerts" = {
          snapshot <- get_latest_snapshot()
          check_and_send_alerts(snapshot)
        },
        "archive_snapshot" = archive_current_snapshot(),
        "check_alerts" = check_price_alerts(),
        "quick_regime_check" = quick_regime_check(),
        "check_price_alerts" = check_price_alerts(),
        "cleanup_cache" = cleanup_cache(),
        "archive_old_snapshots" = archive_old_snapshots(),
        "run_accuracy_report" = generate_accuracy_report(),
        {
          logger::log_warn("Unknown action: {action}")
          NULL
        }
      )
      
      list(success = TRUE, result = action_result, attempt = attempt)
      
    }, error = function(e) {
      logger::log_error("Action {action} failed: {e$message}")
      list(success = FALSE, error = e$message, attempt = attempt)
    })
    
    if (result$success) {
      return(result)
    }
  }
  
  result
}

#' Check if currently within market hours
is_market_hours <- function(open_time, close_time, timezone) {
  
  current <- lubridate::with_tz(Sys.time(), timezone)
  current_time <- format(current, "%H:%M")
  
  current_time >= open_time && current_time <= close_time
}

#' Main scheduler loop (for daemon mode)
run_scheduler_daemon <- function(config_path = "config/schedules.yml") {
  
  scheduler <- init_scheduler(config_path)
  
  logger::log_info("Starting scheduler daemon...")
  
  while (TRUE) {
    
    current_time <- Sys.time()
    
    for (job_name in names(scheduler$schedules)) {
      job <- scheduler$schedules[[job_name]]
      
      if (!job$enabled %||% TRUE) next
      
      # Check if job should run based on cron expression
      if (should_run_now(job$cron, job$timezone, scheduler$last_run[[job_name]])) {
        
        result <- run_scheduled_job(scheduler, job_name)
        scheduler$last_run[[job_name]] <- Sys.time()
        
        # Store result
        log_job_result(result)
      }
    }
    
    # Sleep for 60 seconds before checking again
    Sys.sleep(60)
  }
}

#' Check if job should run based on cron expression
should_run_now <- function(cron_expr, timezone, last_run) {
  
  current <- lubridate::with_tz(Sys.time(), timezone)
  
  # Parse cron expression
  cron_parts <- strsplit(cron_expr, " ")[[1]]
  
  minute <- as.integer(format(current, "%M"))
  hour <- as.integer(format(current, "%H"))
  day_of_month <- as.integer(format(current, "%d"))
  month <- as.integer(format(current, "%m"))
  day_of_week <- as.integer(format(current, "%u"))  # 1=Monday
  
  # Check if current time matches cron expression
  matches <- check_cron_field(cron_parts[1], minute, 0, 59) &&
             check_cron_field(cron_parts[2], hour, 0, 23) &&
             check_cron_field(cron_parts[3], day_of_month, 1, 31) &&
             check_cron_field(cron_parts[4], month, 1, 12) &&
             check_cron_field(cron_parts[5], day_of_week, 1, 7)
  
  if (!matches) {
    return(FALSE)
  }
  
  # Check if already run this minute
  if (!is.null(last_run)) {
    time_since_last <- difftime(current, last_run, units = "secs")
    if (time_since_last < 60) {
      return(FALSE)
    }
  }
  
  TRUE
}

#' Check if value matches cron field
check_cron_field <- function(field, value, min_val, max_val) {
  
  if (field == "*") {
    return(TRUE)
  }
  
  # Handle */n syntax
  if (grepl("^\\*/", field)) {
    step <- as.integer(gsub("\\*/", "", field))
    return(value %% step == 0)
  }
  
  # Handle ranges (e.g., 1-5)
  if (grepl("-", field)) {
    range_parts <- as.integer(strsplit(field, "-")[[1]])
    return(value >= range_parts[1] && value <= range_parts[2])
  }
  
  # Handle lists (e.g., 1,3,5)
  if (grepl(",", field)) {
    values <- as.integer(strsplit(field, ",")[[1]])
    return(value %in% values)
  }
  
  # Simple value
  as.integer(field) == value
}
```

---

## 3. Alert System

### 3.1 Alert Configuration

```yaml
# config/alerts.yml

alert_rules:
  regime_change:
    enabled: true
    description: "Alert on regime transitions"
    condition: "regime != previous_regime"
    severity: "high"
    channels: ["email", "slack", "sms"]
    cooldown_minutes: 60
    
  posture_change:
    enabled: true
    description: "Alert on posture changes"
    condition: "posture != previous_posture"
    severity: "medium"
    channels: ["email", "slack"]
    cooldown_minutes: 30

  stress_regime:
    enabled: true
    description: "Immediate alert on stress regime"
    condition: "regime == 'stress'"
    severity: "critical"
    channels: ["email", "slack", "sms"]
    cooldown_minutes: 0

  risk_extreme:
    enabled: true
    description: "Alert on extreme risk levels"
    condition: "risk_score >= 70"
    severity: "high"
    channels: ["email", "slack"]
    cooldown_minutes: 120

  btc_price_alert:
    enabled: true
    description: "BTC price level alerts"
    condition: "btc_price crosses price_level"
    levels:
      - { price: 100000, direction: "above", message: "BTC broke $100K!" }
      - { price: 80000, direction: "below", message: "BTC dropped below $80K" }
    severity: "high"
    channels: ["email", "slack", "sms"]
    
  forecast_extreme:
    enabled: true
    description: "Alert on extreme forecast"
    condition: "abs(forecast_5d_return) > 10"
    severity: "medium"
    channels: ["slack"]
    cooldown_minutes: 240

channels:
  email:
    enabled: true
    smtp_host: "${SMTP_HOST}"
    smtp_port: 587
    smtp_user: "${SMTP_USER}"
    smtp_password: "${SMTP_PASSWORD}"
    from: "trading-system@example.com"
    to: ["user@example.com"]
    
  slack:
    enabled: true
    webhook_url: "${SLACK_WEBHOOK_URL}"
    channel: "#trading-alerts"
    username: "Trading Bot"
    icon_emoji: ":chart_with_upwards_trend:"
    
  sms:
    enabled: false
    provider: "twilio"
    account_sid: "${TWILIO_ACCOUNT_SID}"
    auth_token: "${TWILIO_AUTH_TOKEN}"
    from_number: "${TWILIO_FROM_NUMBER}"
    to_numbers: ["+1234567890"]
```

### 3.2 Alert Engine Implementation

```r
# R/production/alerts.R

#' Initialize alert system
#' @param config_path Path to alerts.yml
#' @return Alert system object
init_alert_system <- function(config_path = "config/alerts.yml") {
  
  config <- yaml::read_yaml(config_path)
  
  # Substitute environment variables
  config <- substitute_env_vars(config)
  
  alert_system <- list(
    rules = config$alert_rules,
    channels = config$channels,
    alert_history = list(),
    last_state = list()
  )
  
  class(alert_system) <- c("alert_system", "list")
  
  logger::log_info("Alert system initialized with {length(config$alert_rules)} rules")
  
  alert_system
}

#' Check and send alerts based on current snapshot
#' @param snapshot Current market snapshot
#' @param alert_system Alert system object (or NULL to initialize)
#' @return List of triggered alerts
check_and_send_alerts <- function(snapshot, alert_system = NULL) {
  
  if (is.null(alert_system)) {
    alert_system <- init_alert_system()
  }
  
  triggered_alerts <- list()
  
  for (rule_name in names(alert_system$rules)) {
    rule <- alert_system$rules[[rule_name]]
    
    if (!rule$enabled %||% TRUE) next
    
    # Check cooldown
    if (!check_cooldown(alert_system, rule_name, rule$cooldown_minutes %||% 0)) {
      next
    }
    
    # Evaluate condition
    alert_triggered <- evaluate_alert_condition(
      rule_name,
      rule,
      snapshot,
      alert_system$last_state
    )
    
    if (alert_triggered$triggered) {
      
      alert <- create_alert(
        rule_name = rule_name,
        rule = rule,
        snapshot = snapshot,
        details = alert_triggered$details
      )
      
      # Send to all configured channels
      for (channel in rule$channels) {
        send_alert(alert, channel, alert_system$channels[[channel]])
      }
      
      triggered_alerts[[rule_name]] <- alert
      
      # Update alert history
      alert_system$alert_history[[length(alert_system$alert_history) + 1]] <- alert
    }
  }
  
  # Update last state
  alert_system$last_state <- list(
    regime = snapshot$regime$regime,
    posture = snapshot$posture$posture,
    risk_score = snapshot$risk$total_score,
    btc_price = get_current_btc_price(snapshot),
    timestamp = Sys.time()
  )
  
  triggered_alerts
}

#' Evaluate alert condition
evaluate_alert_condition <- function(rule_name, rule, snapshot, last_state) {
  
  result <- list(triggered = FALSE, details = NULL)
  
  # Regime change
  if (rule_name == "regime_change") {
    current_regime <- snapshot$regime$regime
    previous_regime <- last_state$regime
    
    if (!is.null(previous_regime) && current_regime != previous_regime) {
      result$triggered <- TRUE
      result$details <- list(
        previous = previous_regime,
        current = current_regime
      )
    }
  }
  
  # Posture change
  else if (rule_name == "posture_change") {
    current_posture <- snapshot$posture$posture
    previous_posture <- last_state$posture
    
    if (!is.null(previous_posture) && current_posture != previous_posture) {
      result$triggered <- TRUE
      result$details <- list(
        previous = previous_posture,
        current = current_posture
      )
    }
  }
  
  # Stress regime
  else if (rule_name == "stress_regime") {
    if (snapshot$regime$regime == "stress") {
      result$triggered <- TRUE
      result$details <- list(
        confidence = snapshot$regime$confidence_score
      )
    }
  }
  
  # Risk extreme
  else if (rule_name == "risk_extreme") {
    if (snapshot$risk$total_score >= 70) {
      result$triggered <- TRUE
      result$details <- list(
        risk_score = snapshot$risk$total_score,
        risk_level = snapshot$risk$risk_level
      )
    }
  }
  
  # BTC price alerts
  else if (rule_name == "btc_price_alert") {
    current_price <- get_current_btc_price(snapshot)
    previous_price <- last_state$btc_price
    
    if (!is.null(previous_price)) {
      for (level in rule$levels) {
        crossed <- check_price_cross(
          previous_price, 
          current_price, 
          level$price, 
          level$direction
        )
        
        if (crossed) {
          result$triggered <- TRUE
          result$details <- list(
            price = current_price,
            level = level$price,
            direction = level$direction,
            message = level$message
          )
          break
        }
      }
    }
  }
  
  # Forecast extreme
  else if (rule_name == "forecast_extreme") {
    if (!is.null(snapshot$btc_forecast$ensemble$h5)) {
      current_price <- get_current_btc_price(snapshot)
      forecast_price <- snapshot$btc_forecast$ensemble$h5$point
      expected_return <- (forecast_price / current_price - 1) * 100
      
      if (abs(expected_return) > 10) {
        result$triggered <- TRUE
        result$details <- list(
          expected_return = expected_return,
          direction = if (expected_return > 0) "bullish" else "bearish"
        )
      }
    }
  }
  
  result
}

#' Create alert object
create_alert <- function(rule_name, rule, snapshot, details) {
  
  list(
    id = paste0(rule_name, "_", format(Sys.time(), "%Y%m%d%H%M%S")),
    rule_name = rule_name,
    severity = rule$severity,
    description = rule$description,
    details = details,
    snapshot_summary = list(
      regime = snapshot$regime$regime,
      posture = snapshot$posture$posture,
      risk_score = snapshot$risk$total_score
    ),
    timestamp = Sys.time()
  )
}

#' Send alert to channel
send_alert <- function(alert, channel_name, channel_config) {
  
  if (!channel_config$enabled %||% FALSE) {
    return(FALSE)
  }
  
  logger::log_info("Sending {alert$severity} alert to {channel_name}: {alert$rule_name}")
  
  result <- switch(channel_name,
    "email" = send_email_alert(alert, channel_config),
    "slack" = send_slack_alert(alert, channel_config),
    "sms" = send_sms_alert(alert, channel_config),
    {
      logger::log_warn("Unknown channel: {channel_name}")
      FALSE
    }
  )
  
  result
}

#' Send Slack alert
send_slack_alert <- function(alert, config) {
  
  # Severity emoji
  severity_emoji <- switch(alert$severity,
    "critical" = "🚨",
    "high" = "⚠️",
    "medium" = "📊",
    "low" = "ℹ️",
    "📌"
  )
  
  # Build message
  message <- sprintf(
    "%s *%s* - %s\n\n%s\n\n*Current State:*\n• Regime: %s\n• Posture: %s\n• Risk: %.0f/100",
    severity_emoji,
    toupper(alert$rule_name),
    alert$description,
    format_alert_details(alert$details),
    alert$snapshot_summary$regime,
    alert$snapshot_summary$posture,
    alert$snapshot_summary$risk_score
  )
  
  payload <- list(
    channel = config$channel,
    username = config$username,
    icon_emoji = config$icon_emoji,
    text = message
  )
  
  response <- httr2::request(config$webhook_url) |>
    httr2::req_body_json(payload) |>
    httr2::req_perform()
  
  httr2::resp_status(response) == 200
}

#' Send email alert
send_email_alert <- function(alert, config) {
  
  subject <- sprintf("[%s] Trading Alert: %s", 
                     toupper(alert$severity), 
                     alert$description)
  
  body <- sprintf("
Trading System Alert
====================

Rule: %s
Severity: %s
Time: %s

Details:
%s

Current State:
- Regime: %s
- Posture: %s
- Risk Score: %.0f/100

---
This is an automated message from your trading system.
",
    alert$rule_name,
    alert$severity,
    format(alert$timestamp, "%Y-%m-%d %H:%M:%S %Z"),
    format_alert_details(alert$details),
    alert$snapshot_summary$regime,
    alert$snapshot_summary$posture,
    alert$snapshot_summary$risk_score
  )
  
  # Use blastula or emayili for email sending
  tryCatch({
    email <- blastula::compose_email(body = blastula::md(body))
    
    blastula::smtp_send(
      email = email,
      to = config$to,
      from = config$from,
      subject = subject,
      credentials = blastula::creds(
        host = config$smtp_host,
        port = config$smtp_port,
        user = config$smtp_user
      )
    )
    
    TRUE
  }, error = function(e) {
    logger::log_error("Failed to send email: {e$message}")
    FALSE
  })
}

#' Format alert details for display
format_alert_details <- function(details) {
  
  if (is.null(details)) {
    return("No additional details")
  }
  
  lines <- sapply(names(details), function(name) {
    sprintf("• %s: %s", name, as.character(details[[name]]))
  })
  
  paste(lines, collapse = "\n")
}

#' Check price cross
check_price_cross <- function(previous, current, level, direction) {
  
  if (direction == "above") {
    previous < level && current >= level
  } else {
    previous > level && current <= level
  }
}

#' Check cooldown period
check_cooldown <- function(alert_system, rule_name, cooldown_minutes) {
  
  if (cooldown_minutes == 0) {
    return(TRUE)
  }
  
  # Find last alert for this rule
  last_alert <- NULL
  for (alert in rev(alert_system$alert_history)) {
    if (alert$rule_name == rule_name) {
      last_alert <- alert
      break
    }
  }
  
  if (is.null(last_alert)) {
    return(TRUE)
  }
  
  time_since <- difftime(Sys.time(), last_alert$timestamp, units = "mins")
  
  as.numeric(time_since) >= cooldown_minutes
}
```

---

## 4. Health Monitoring

### 4.1 System Health Checks

```r
# R/production/health.R

#' Run comprehensive health check
#' @return Health check results
run_health_check <- function() {
  
  logger::log_info("Running system health check...")
  
  checks <- list()
  
  # Check 1: Configuration
  checks$config <- check_config_health()
  
  # Check 2: Data sources
  checks$data_sources <- check_data_source_health()
  
  # Check 3: Cache
  checks$cache <- check_cache_health()
  
  # Check 4: Disk space
  checks$disk <- check_disk_health()
  
  # Check 5: Memory
  checks$memory <- check_memory_health()
  
  # Check 6: Recent execution
  checks$execution <- check_execution_health()
  
  # Calculate overall health
  statuses <- sapply(checks, `[[`, "status")
  
  overall <- if (all(statuses == "healthy")) {
    "healthy"
  } else if (any(statuses == "critical")) {
    "critical"
  } else if (any(statuses == "degraded")) {
    "degraded"
  } else {
    "unknown"
  }
  
  result <- list(
    overall_status = overall,
    checks = checks,
    timestamp = Sys.time()
  )
  
  logger::log_info("Health check complete: {overall}")
  
  result
}

#' Check configuration health
check_config_health <- function() {
  
  status <- "healthy"
  issues <- character()
  
  # Check main config exists
  if (!file.exists("config/config.yml")) {
    status <- "critical"
    issues <- c(issues, "Main config file missing")
  }
  
  # Check universe config
  if (!file.exists("config/universe.yml")) {
    status <- "degraded"
    issues <- c(issues, "Universe config missing")
  }
  
  # Check for required environment variables
  required_env <- c("TRADING_ENV")
  missing_env <- Filter(function(v) Sys.getenv(v) == "", required_env)
  
  if (length(missing_env) > 0) {
    if (status == "healthy") status <- "degraded"
    issues <- c(issues, sprintf("Missing env vars: %s", paste(missing_env, collapse = ", ")))
  }
  
  list(
    name = "Configuration",
    status = status,
    issues = issues
  )
}

#' Check data source health
check_data_source_health <- function() {
  
  status <- "healthy"
  issues <- character()
  sources_checked <- 0
  sources_available <- 0
  
  # Test Yahoo Finance
  yahoo_ok <- tryCatch({
    data <- quantmod::getSymbols("SPY", src = "yahoo", auto.assign = FALSE, 
                                  from = Sys.Date() - 5)
    !is.null(data) && nrow(data) > 0
  }, error = function(e) FALSE)
  
  sources_checked <- sources_checked + 1
  if (yahoo_ok) sources_available <- sources_available + 1
  
  if (!yahoo_ok) {
    issues <- c(issues, "Yahoo Finance unavailable")
  }
  
  # Determine status
  availability <- sources_available / sources_checked
  
  if (availability < 0.5) {
    status <- "critical"
  } else if (availability < 1) {
    status <- "degraded"
  }
  
  list(
    name = "Data Sources",
    status = status,
    sources_available = sources_available,
    sources_checked = sources_checked,
    issues = issues
  )
}

#' Check cache health
check_cache_health <- function() {
  
  status <- "healthy"
  issues <- character()
  
  cache_stats <- tryCatch({
    cache_stats()
  }, error = function(e) NULL)
  
  if (is.null(cache_stats)) {
    status <- "degraded"
    issues <- c(issues, "Cache unavailable")
  } else {
    # Check cache size
    if (cache_stats$size_mb > 400) {  # 80% of 500MB limit
      status <- "degraded"
      issues <- c(issues, sprintf("Cache near capacity: %.0fMB", cache_stats$size_mb))
    }
  }
  
  list(
    name = "Cache",
    status = status,
    stats = cache_stats,
    issues = issues
  )
}

#' Check disk health
check_disk_health <- function() {
  
  status <- "healthy"
  issues <- character()
  
  # Check output directory
  output_dir <- "output"
  
  if (!dir.exists(output_dir)) {
    dir.create(output_dir, recursive = TRUE)
  }
  
  # Get disk usage (Linux)
  disk_info <- tryCatch({
    df_output <- system("df -h .", intern = TRUE)
    # Parse output
    parts <- strsplit(df_output[2], "\\s+")[[1]]
    list(
      total = parts[2],
      used = parts[3],
      available = parts[4],
      use_pct = as.integer(gsub("%", "", parts[5]))
    )
  }, error = function(e) NULL)
  
  if (!is.null(disk_info)) {
    if (disk_info$use_pct > 90) {
      status <- "critical"
      issues <- c(issues, sprintf("Disk usage critical: %d%%", disk_info$use_pct))
    } else if (disk_info$use_pct > 80) {
      status <- "degraded"
      issues <- c(issues, sprintf("Disk usage high: %d%%", disk_info$use_pct))
    }
  }
  
  list(
    name = "Disk",
    status = status,
    disk_info = disk_info,
    issues = issues
  )
}

#' Check memory health
check_memory_health <- function() {
  
  status <- "healthy"
  issues <- character()
  
  # Get R memory usage
  mem_used <- pryr::mem_used()
  mem_used_mb <- as.numeric(mem_used) / 1024 / 1024
  
  if (mem_used_mb > 2000) {  # 2GB
    status <- "degraded"
    issues <- c(issues, sprintf("High memory usage: %.0fMB", mem_used_mb))
  }
  
  list(
    name = "Memory",
    status = status,
    used_mb = round(mem_used_mb, 1),
    issues = issues
  )
}

#' Check execution health
check_execution_health <- function() {
  
  status <- "healthy"
  issues <- character()
  
  # Check last snapshot
  last_snapshot <- get_latest_snapshot()
  
  if (is.null(last_snapshot)) {
    status <- "degraded"
    issues <- c(issues, "No recent snapshots found")
  } else {
    age_hours <- as.numeric(difftime(Sys.time(), 
                                      last_snapshot$metadata$timestamp, 
                                      units = "hours"))
    
    if (age_hours > 24) {
      status <- "degraded"
      issues <- c(issues, sprintf("Last snapshot %.1f hours old", age_hours))
    }
    
    # Check if last snapshot completed successfully
    if (is.null(last_snapshot$posture)) {
      status <- "degraded"
      issues <- c(issues, "Last snapshot incomplete")
    }
  }
  
  list(
    name = "Execution",
    status = status,
    last_snapshot_age_hours = if (!is.null(last_snapshot)) {
      round(as.numeric(difftime(Sys.time(), last_snapshot$metadata$timestamp, units = "hours")), 1)
    } else NA,
    issues = issues
  )
}

#' Health check endpoint (for monitoring systems)
health_endpoint <- function() {
  
  health <- run_health_check()
  
  # Return HTTP-style response
  list(
    status_code = if (health$overall_status == "healthy") 200 else 
                  if (health$overall_status == "degraded") 503 else 500,
    body = health
  )
}
```

---

## 5. Data Archival

### 5.1 Archive Management

```r
# R/production/archive.R

#' Archive current snapshot
#' @param snapshot Snapshot to archive (or NULL to get latest)
#' @return Archive path
archive_current_snapshot <- function(snapshot = NULL) {
  
  if (is.null(snapshot)) {
    snapshot <- get_latest_snapshot()
  }
  
  if (is.null(snapshot)) {
    logger::log_warn("No snapshot to archive")
    return(NULL)
  }
  
  # Create archive directory structure
  archive_dir <- "archive/snapshots"
  
  year_month <- format(snapshot$metadata$timestamp, "%Y/%m")
  full_dir <- file.path(archive_dir, year_month)
  
  if (!dir.exists(full_dir)) {
    dir.create(full_dir, recursive = TRUE)
  }
  
  # Generate filename
  filename <- sprintf(
    "snapshot_%s_%s.rds",
    snapshot$metadata$mode,
    format(snapshot$metadata$timestamp, "%Y%m%d_%H%M%S")
  )
  
  filepath <- file.path(full_dir, filename)
  
  # Save snapshot
  saveRDS(snapshot, filepath)
  
  # Compress
  compressed_path <- paste0(filepath, ".gz")
  R.utils::gzip(filepath, destname = compressed_path, remove = TRUE)
  
  logger::log_info("Archived snapshot to {compressed_path}")
  
  compressed_path
}

#' Archive old snapshots
#' @param days_to_keep Number of days to keep in active storage
#' @return Number of files archived
archive_old_snapshots <- function(days_to_keep = 7) {
  
  logger::log_info("Archiving snapshots older than {days_to_keep} days")
  
  cache_dir <- "cache/snapshots"
  
  if (!dir.exists(cache_dir)) {
    return(0)
  }
  
  files <- list.files(cache_dir, pattern = "\\.rds$", full.names = TRUE)
  
  cutoff_date <- Sys.time() - days_to_keep * 24 * 60 * 60
  
  archived_count <- 0
  
  for (file in files) {
    file_info <- file.info(file)
    
    if (file_info$mtime < cutoff_date) {
      snapshot <- readRDS(file)
      archive_current_snapshot(snapshot)
      file.remove(file)
      archived_count <- archived_count + 1
    }
  }
  
  logger::log_info("Archived {archived_count} old snapshots")
  
  archived_count
}

#' Load historical snapshot
#' @param date Date to load
#' @param mode Snapshot mode
#' @return Snapshot object or NULL
load_archived_snapshot <- function(date, mode = "daily") {
  
  year_month <- format(as.Date(date), "%Y/%m")
  archive_dir <- file.path("archive/snapshots", year_month)
  
  if (!dir.exists(archive_dir)) {
    return(NULL)
  }
  
  pattern <- sprintf("snapshot_%s_%s.*\\.rds\\.gz$", 
                     mode, 
                     format(as.Date(date), "%Y%m%d"))
  
  files <- list.files(archive_dir, pattern = pattern, full.names = TRUE)
  
  if (length(files) == 0) {
    return(NULL)
  }
  
  # Load most recent for that day
  file <- sort(files, decreasing = TRUE)[1]
  
  # Decompress and load
  temp_file <- tempfile(fileext = ".rds")
  R.utils::gunzip(file, destname = temp_file, remove = FALSE)
  
  snapshot <- readRDS(temp_file)
  file.remove(temp_file)
  
  snapshot
}

#' Generate accuracy report from historical snapshots
generate_accuracy_report <- function(lookback_days = 30) {
  
  logger::log_info("Generating accuracy report for last {lookback_days} days")
  
  end_date <- Sys.Date() - 5  # Need 5 days forward data
  start_date <- end_date - lookback_days
  
  dates <- seq(start_date, end_date, by = "day")
  
  results <- list()
  
  for (date in dates) {
    snapshot <- load_archived_snapshot(as.Date(date, origin = "1970-01-01"), "daily")
    
    if (is.null(snapshot)) next
    
    # Get forward returns
    forward_data <- get_forward_btc_data(date, 5)
    
    if (is.null(forward_data)) next
    
    forward_return <- (tail(forward_data, 1) / head(forward_data, 1) - 1) * 100
    
    results[[as.character(date)]] <- list(
      date = date,
      regime = snapshot$regime$regime,
      posture = snapshot$posture$posture,
      composite_score = snapshot$composite$score,
      forward_return_5d = forward_return
    )
  }
  
  # Analyze
  df <- do.call(rbind, lapply(results, as.data.frame))
  
  # Regime accuracy
  regime_accuracy <- df |>
    dplyr::group_by(regime) |>
    dplyr::summarise(
      n = dplyr::n(),
      avg_return = mean(forward_return_5d),
      pct_positive = mean(forward_return_5d > 0) * 100
    )
  
  # Posture accuracy
  posture_accuracy <- df |>
    dplyr::group_by(posture) |>
    dplyr::summarise(
      n = dplyr::n(),
      avg_return = mean(forward_return_5d),
      pct_positive = mean(forward_return_5d > 0) * 100
    )
  
  report <- list(
    period = list(start = start_date, end = end_date),
    n_observations = nrow(df),
    regime_accuracy = regime_accuracy,
    posture_accuracy = posture_accuracy,
    generated_at = Sys.time()
  )
  
  # Save report
  report_path <- sprintf("output/accuracy_report_%s.rds", 
                         format(Sys.Date(), "%Y%m%d"))
  saveRDS(report, report_path)
  
  logger::log_info("Accuracy report saved to {report_path}")
  
  report
}
```

---

## 6. Dashboard

### 6.1 Status Dashboard (Shiny)

```r
# R/production/dashboard.R

#' Launch monitoring dashboard
#' @param port Port to run on
launch_dashboard <- function(port = 3838) {
  
  ui <- shiny::fluidPage(
    shiny::titlePanel("Trading System Dashboard"),
    
    shiny::fluidRow(
      shiny::column(4,
        shiny::wellPanel(
          shiny::h3("System Health"),
          shiny::uiOutput("health_status"),
          shiny::actionButton("refresh_health", "Refresh")
        )
      ),
      shiny::column(4,
        shiny::wellPanel(
          shiny::h3("Current Posture"),
          shiny::uiOutput("posture_card")
        )
      ),
      shiny::column(4,
        shiny::wellPanel(
          shiny::h3("Recent Alerts"),
          shiny::uiOutput("recent_alerts")
        )
      )
    ),
    
    shiny::fluidRow(
      shiny::column(12,
        shiny::h3("Snapshot History"),
        DT::dataTableOutput("snapshot_history")
      )
    ),
    
    shiny::fluidRow(
      shiny::column(6,
        shiny::h3("Regime Distribution (30 days)"),
        plotly::plotlyOutput("regime_chart")
      ),
      shiny::column(6,
        shiny::h3("Risk Score Trend"),
        plotly::plotlyOutput("risk_chart")
      )
    )
  )
  
  server <- function(input, output, session) {
    
    # Auto-refresh every 60 seconds
    auto_refresh <- shiny::reactiveTimer(60000)
    
    health_data <- shiny::reactive({
      input$refresh_health
      auto_refresh()
      run_health_check()
    })
    
    output$health_status <- shiny::renderUI({
      health <- health_data()
      
      status_color <- switch(health$overall_status,
        "healthy" = "green",
        "degraded" = "orange",
        "critical" = "red",
        "gray"
      )
      
      shiny::tags$div(
        style = sprintf("background-color: %s; padding: 20px; border-radius: 10px; color: white; text-align: center;", status_color),
        shiny::tags$h2(toupper(health$overall_status)),
        shiny::tags$p(format(health$timestamp, "%Y-%m-%d %H:%M:%S"))
      )
    })
    
    output$posture_card <- shiny::renderUI({
      snapshot <- get_latest_snapshot()
      
      if (is.null(snapshot)) {
        return(shiny::tags$p("No snapshot available"))
      }
      
      posture <- snapshot$posture$posture
      confidence <- snapshot$posture$confidence
      
      posture_color <- switch(posture,
        "aggressive_long" = "#1a472a",
        "light_long" = "#2d4a3e",
        "scalp_only" = "#3d405b",
        "defensive" = "#5a3d3d",
        "wait" = "#4a3d3d",
        "#666"
      )
      
      shiny::tags$div(
        style = sprintf("background-color: %s; padding: 20px; border-radius: 10px; color: white; text-align: center;", posture_color),
        shiny::tags$h2(toupper(gsub("_", " ", posture))),
        shiny::tags$p(sprintf("Confidence: %s", confidence)),
        shiny::tags$p(sprintf("Regime: %s", snapshot$regime$regime))
      )
    })
    
    output$recent_alerts <- shiny::renderUI({
      alert_system <- init_alert_system()
      
      recent <- tail(alert_system$alert_history, 5)
      
      if (length(recent) == 0) {
        return(shiny::tags$p("No recent alerts"))
      }
      
      alert_items <- lapply(rev(recent), function(alert) {
        shiny::tags$div(
          class = "alert-item",
          style = "border-left: 3px solid orange; padding-left: 10px; margin-bottom: 10px;",
          shiny::tags$strong(alert$rule_name),
          shiny::tags$br(),
          shiny::tags$small(format(alert$timestamp, "%Y-%m-%d %H:%M"))
        )
      })
      
      shiny::tagList(alert_items)
    })
    
    output$snapshot_history <- DT::renderDataTable({
      # Load recent snapshot metadata
      cache_dir <- "cache/snapshots"
      files <- list.files(cache_dir, pattern = "\\.rds$", full.names = TRUE)
      
      if (length(files) == 0) {
        return(data.frame())
      }
      
      history <- lapply(tail(sort(files), 20), function(f) {
        snap <- readRDS(f)
        data.frame(
          Time = format(snap$metadata$timestamp, "%Y-%m-%d %H:%M"),
          Mode = snap$metadata$mode,
          Regime = snap$regime$regime,
          Posture = snap$posture$posture,
          Risk = round(snap$risk$total_score),
          stringsAsFactors = FALSE
        )
      })
      
      do.call(rbind, history)
    })
    
  }
  
  shiny::shinyApp(ui, server, options = list(port = port))
}
```

---

## 7. Deployment Configuration

### 7.1 Docker Configuration

```dockerfile
# Dockerfile

FROM rocker/r-ver:4.3.0

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libcurl4-openssl-dev \
    libssl-dev \
    libxml2-dev \
    libfontconfig1-dev \
    libfreetype6-dev \
    libpng-dev \
    libtiff5-dev \
    libjpeg-dev \
    && rm -rf /var/lib/apt/lists/*

# Install R packages
RUN R -e "install.packages(c( \
    'tidyverse', 'xts', 'quantmod', 'TTR', \
    'yaml', 'logger', 'httr2', 'cachem', \
    'forecast', 'rugarch', \
    'testthat', 'covr', \
    'quarto', 'gt', 'plotly', \
    'shiny', 'DT', \
    'blastula', 'pryr', 'R.utils' \
), repos='https://cloud.r-project.org/')"

# Set working directory
WORKDIR /app

# Copy application
COPY . /app

# Create directories
RUN mkdir -p /app/cache /app/output /app/archive /app/logs

# Set environment
ENV TRADING_ENV=production

# Expose dashboard port
EXPOSE 3838

# Default command
CMD ["Rscript", "-e", "source('R/production/scheduler.R'); run_scheduler_daemon()"]
```

### 7.2 Docker Compose

```yaml
# docker-compose.yml

version: '3.8'

services:
  trading-system:
    build: .
    container_name: trading-system
    restart: unless-stopped
    environment:
      - TRADING_ENV=production
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_USER=${SMTP_USER}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
      - SLACK_WEBHOOK_URL=${SLACK_WEBHOOK_URL}
    volumes:
      - ./config:/app/config:ro
      - ./cache:/app/cache
      - ./output:/app/output
      - ./archive:/app/archive
      - ./logs:/app/logs
    ports:
      - "3838:3838"

  dashboard:
    build: .
    container_name: trading-dashboard
    command: ["Rscript", "-e", "source('R/production/dashboard.R'); launch_dashboard()"]
    restart: unless-stopped
    environment:
      - TRADING_ENV=production
    volumes:
      - ./cache:/app/cache:ro
      - ./output:/app/output:ro
    ports:
      - "3839:3838"
```

---

## 8. Acceptance Criteria

| ID | Requirement | Test | Pass Criteria |
|----|-------------|------|---------------|
| P8-01 | Scheduler executes jobs | Run scheduled job | Completes without error |
| P8-02 | Cron parsing works | Test cron expressions | All standard formats |
| P8-03 | Alerts trigger | Simulate conditions | Alert sent to channel |
| P8-04 | Cooldown works | Rapid triggers | Second alert blocked |
| P8-05 | Health check runs | Execute health check | All components checked |
| P8-06 | Archive works | Archive snapshot | File compressed and saved |
| P8-07 | Dashboard loads | Launch dashboard | UI renders correctly |
| P8-08 | Docker builds | docker build | Image created |

---

## 9. Deliverables Checklist

- [ ] `R/production/scheduler.R`
- [ ] `R/production/alerts.R`
- [ ] `R/production/health.R`
- [ ] `R/production/archive.R`
- [ ] `R/production/dashboard.R`
- [ ] `config/schedules.yml`
- [ ] `config/alerts.yml`
- [ ] `Dockerfile`
- [ ] `docker-compose.yml`
- [ ] Deployment documentation
- [ ] Runbook for operations

---

## 10. Phase Exit Criteria

| Criterion | Verification |
|-----------|--------------|
| Scheduler runs 24 hours | Monitor logs |
| Alerts delivered | Test all channels |
| Dashboard accessible | Browser test |
| Health checks passing | Verify all green |
| Docker deployment works | docker-compose up |
| Documentation complete | Review runbook |

---

*Phase 8 TRS Complete - PRODUCTION READY*
