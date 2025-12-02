# Phase 6: Reporting & Visualization
## Technical Requirements Specification (TRS)

**Document Version:** 1.0  
**Phase Duration:** Weeks 7-8  
**Status:** Specification Complete  
**Dependencies:** Phase 1-5 (All previous phases)

---

## 1. Executive Summary

Phase 6 implements the reporting and visualization layer that transforms snapshot data into actionable, professional reports. This phase creates Quarto-based reports with interactive charts, formatted tables, and clear trading guidance optimized for both desktop and mobile consumption.

### 1.1 Phase Objectives

| Objective | Success Metric | Priority |
|-----------|----------------|----------|
| Quarto report template | Renders in <10s | P0 |
| Executive summary card | All key metrics visible | P0 |
| Interactive BTC chart | Plotly with levels | P0 |
| Miner comparison tables | Sortable, color-coded | P1 |
| PDF export | Professional quality | P1 |
| Mobile-responsive design | Readable on phone | P2 |

---

## 2. Report Architecture

### 2.1 Report Template Structure

```yaml
# report/snapshot_report.qmd header

---
title: "Market Snapshot"
subtitle: "Trading System Analysis Report"
author: "Automated Trading System"
date: today
format:
  html:
    theme: darkly
    toc: true
    toc-depth: 3
    toc-location: left
    code-fold: true
    code-summary: "Show code"
    fig-width: 10
    fig-height: 6
    self-contained: true
  pdf:
    documentclass: report
    toc: true
    colorlinks: true
params:
  mode: "daily"
  snapshot_path: NULL
execute:
  echo: false
  warning: false
  message: false
---
```

### 2.2 Report Sections Specification

```r
# R/report/report_sections.R

#' Report section definitions
REPORT_SECTIONS <- list(
  
  executive_summary = list(
    order = 1,
    title = "Executive Summary",
    required = TRUE,
    components = c("posture_card", "key_metrics", "action_items"),
    description = "High-level posture and immediate actions"
  ),
  
  regime_analysis = list(
    order = 2,
    title = "Regime Analysis",
    required = TRUE,
    components = c("regime_status", "regime_metrics", "regime_history"),
    description = "Current market regime and confidence"
  ),
  
  cross_asset_flows = list(
    order = 3,
    title = "Cross-Asset Context",
    required = TRUE,
    components = c("asset_signals_table", "correlation_matrix", "backdrop_summary"),
    description = "Multi-asset analysis and signals"
  ),
  
  btc_analysis = list(
    order = 4,
    title = "BTC Technical Analysis",
    required = TRUE,
    components = c("btc_chart", "key_levels", "ta_summary", "forecast"),
    description = "Bitcoin multi-timeframe analysis"
  ),
  
  miner_analysis = list(
    order = 5,
    title = "Miner Analysis",
    required = FALSE,  # Only in daily mode
    components = c("miner_rankings", "beta_chart", "scenario_table"),
    description = "Miner rankings and scenarios"
  ),
  
  risk_assessment = list(
    order = 6,
    title = "Risk Assessment",
    required = TRUE,
    components = c("risk_gauge", "risk_breakdown", "risk_adjustments"),
    description = "Portfolio risk analysis"
  ),
  
  economic_calendar = list(
    order = 7,
    title = "Economic Calendar",
    required = FALSE,
    components = c("upcoming_events", "event_impact"),
    description = "Upcoming market-moving events"
  ),
  
  recommendations = list(
    order = 8,
    title = "Trading Recommendations",
    required = TRUE,
    components = c("posture_guidance", "position_sizing", "specific_trades"),
    description = "Actionable trading guidance"
  )
)
```

---

## 3. Visualization Components

### 3.1 Posture Card

```r
# R/report/visualizations.R

#' Create posture status card
#' @param posture Posture decision object
#' @return HTML div with styled posture card
create_posture_card <- function(posture) {
  
  # Color mapping
  colors <- list(
    aggressive_long = list(bg = "#1a472a", border = "#2d6a4f", icon = "📈"),
    light_long = list(bg = "#2d4a3e", border = "#52796f", icon = "↗️"),
    scalp_only = list(bg = "#3d405b", border = "#5c5f7a", icon = "⚡"),
    defensive = list(bg = "#5a3d3d", border = "#8b5a5a", icon = "🛡️"),
    wait = list(bg = "#4a3d3d", border = "#6b4d4d", icon = "⏸️")
  )
  
  style <- colors[[posture$posture]] %||% colors$wait
  
  # Confidence badge color
  conf_color <- switch(posture$confidence,
    "high" = "#2d6a4f",
    "medium" = "#e9c46a",
    "low" = "#e76f51",
    "very_low" = "#9b2226",
    "#6c757d"
  )
  
  html <- sprintf('
<div style="
  background: %s;
  border: 2px solid %s;
  border-radius: 12px;
  padding: 24px;
  margin: 20px 0;
  text-align: center;
">
  <div style="font-size: 48px; margin-bottom: 10px;">%s</div>
  <div style="font-size: 28px; font-weight: bold; color: #ffffff; margin-bottom: 8px;">
    %s
  </div>
  <div style="
    display: inline-block;
    background: %s;
    color: #ffffff;
    padding: 4px 16px;
    border-radius: 20px;
    font-size: 14px;
    margin-top: 8px;
  ">
    %s confidence (%.0f%%)
  </div>
  <div style="color: #adb5bd; margin-top: 16px; font-size: 14px;">
    %s
  </div>
</div>',
    style$bg,
    style$border,
    style$icon,
    toupper(gsub("_", " ", posture$posture)),
    conf_color,
    posture$confidence,
    posture$confidence_score,
    format(posture$timestamp, "%Y-%m-%d %H:%M %Z")
  )
  
  htmltools::HTML(html)
}

#' Create key metrics panel
#' @param snapshot Market snapshot object
#' @return GT table with key metrics
create_key_metrics_panel <- function(snapshot) {
  
  metrics <- data.frame(
    Metric = c(
      "Regime",
      "Backdrop",
      "BTC Trend",
      "Risk Score",
      "Composite Score"
    ),
    Value = c(
      toupper(snapshot$regime$regime),
      toupper(snapshot$cross_asset$overall),
      toupper(snapshot$btc_ta$daily$trend %||% "UNKNOWN"),
      sprintf("%.0f/100", snapshot$risk$total_score),
      sprintf("%.0f/100", snapshot$composite$score)
    ),
    Signal = c(
      snapshot$regime$confidence,
      "—",
      snapshot$btc_ta$h4$structure %||% "—",
      snapshot$risk$risk_level,
      snapshot$composite$signal
    )
  )
  
  gt::gt(metrics) |>
    gt::tab_header(
      title = "Key Metrics"
    ) |>
    gt::cols_align(align = "center") |>
    gt::tab_style(
      style = gt::cell_fill(color = "#2d6a4f"),
      locations = gt::cells_body(
        columns = Signal,
        rows = Signal %in% c("high", "supportive", "uptrend", "low", "strong_bullish")
      )
    ) |>
    gt::tab_style(
      style = gt::cell_fill(color = "#9b2226"),
      locations = gt::cells_body(
        columns = Signal,
        rows = Signal %in% c("extreme", "high", "fighting", "downtrend", "strong_bearish")
      )
    ) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff"
    )
}
```

### 3.2 BTC Chart with Levels

```r
# R/report/btc_chart.R

#' Create interactive BTC price chart
#' @param btc_data BTC price series
#' @param ta_results Technical analysis results
#' @return Plotly chart object
create_btc_chart <- function(btc_data, ta_results) {
  
  if (is.null(btc_data) || is.null(btc_data$data)) {
    return(NULL)
  }
  
  df <- data.frame(
    date = index(btc_data$data),
    open = as.numeric(btc_data$data[, "Open"]),
    high = as.numeric(btc_data$data[, "High"]),
    low = as.numeric(btc_data$data[, "Low"]),
    close = as.numeric(btc_data$data[, "Close"])
  )
  
  # Take last 90 days
  df <- tail(df, 90)
  
  # Create candlestick chart
  fig <- plotly::plot_ly(
    data = df,
    type = "candlestick",
    x = ~date,
    open = ~open,
    high = ~high,
    low = ~low,
    close = ~close,
    name = "BTC",
    increasing = list(line = list(color = "#26a69a")),
    decreasing = list(line = list(color = "#ef5350"))
  )
  
  # Add support/resistance lines
  if (!is.null(ta_results$key_levels)) {
    levels <- ta_results$key_levels
    
    # Support lines
    if (!is.null(levels$support)) {
      for (i in seq_along(levels$support)) {
        fig <- fig |>
          plotly::add_lines(
            y = rep(levels$support[i], nrow(df)),
            x = df$date,
            line = list(color = "#26a69a", dash = "dash", width = 1),
            name = sprintf("Support $%.0f", levels$support[i]),
            showlegend = (i == 1)
          )
      }
    }
    
    # Resistance lines
    if (!is.null(levels$resistance)) {
      for (i in seq_along(levels$resistance)) {
        fig <- fig |>
          plotly::add_lines(
            y = rep(levels$resistance[i], nrow(df)),
            x = df$date,
            line = list(color = "#ef5350", dash = "dash", width = 1),
            name = sprintf("Resistance $%.0f", levels$resistance[i]),
            showlegend = (i == 1)
          )
      }
    }
  }
  
  # Add moving averages
  if (nrow(df) >= 20) {
    df$sma20 <- TTR::SMA(df$close, n = 20)
    fig <- fig |>
      plotly::add_lines(
        data = df,
        x = ~date,
        y = ~sma20,
        line = list(color = "#ffd54f", width = 1),
        name = "SMA 20"
      )
  }
  
  if (nrow(df) >= 50) {
    df$sma50 <- TTR::SMA(df$close, n = 50)
    fig <- fig |>
      plotly::add_lines(
        data = df,
        x = ~date,
        y = ~sma50,
        line = list(color = "#29b6f6", width = 1),
        name = "SMA 50"
      )
  }
  
  # Layout
  fig <- fig |>
    plotly::layout(
      title = list(
        text = "BTC/USD Daily",
        font = list(color = "#ffffff")
      ),
      xaxis = list(
        title = "",
        rangeslider = list(visible = FALSE),
        color = "#adb5bd",
        gridcolor = "#2d2d44"
      ),
      yaxis = list(
        title = "Price (USD)",
        color = "#adb5bd",
        gridcolor = "#2d2d44",
        tickformat = "$,.0f"
      ),
      plot_bgcolor = "#1a1a2e",
      paper_bgcolor = "#1a1a2e",
      font = list(color = "#ffffff"),
      legend = list(
        orientation = "h",
        yanchor = "bottom",
        y = 1.02,
        xanchor = "right",
        x = 1,
        font = list(color = "#ffffff")
      )
    )
  
  fig
}

#' Create price forecast chart
#' @param forecast Forecast object
#' @return Plotly chart
create_forecast_chart <- function(forecast) {
  
  if (is.null(forecast) || is.null(forecast$ensemble)) {
    return(NULL)
  }
  
  current <- forecast$current_price
  horizons <- c(1, 5, 10, 20)
  
  df <- data.frame(
    horizon = horizons,
    point = sapply(horizons, function(h) {
      forecast$ensemble[[paste0("h", h)]]$point %||% NA
    }),
    lower_80 = sapply(horizons, function(h) {
      fc <- forecast$ensemble[[paste0("h", h)]]
      if (!is.null(fc$lower) && length(fc$lower) >= 2) fc$lower[2] else NA
    }),
    upper_80 = sapply(horizons, function(h) {
      fc <- forecast$ensemble[[paste0("h", h)]]
      if (!is.null(fc$upper) && length(fc$upper) >= 2) fc$upper[2] else NA
    })
  )
  
  # Add current as horizon 0
  df <- rbind(
    data.frame(horizon = 0, point = current, lower_80 = current, upper_80 = current),
    df
  )
  
  plotly::plot_ly(df, x = ~horizon) |>
    plotly::add_ribbons(
      ymin = ~lower_80,
      ymax = ~upper_80,
      fillcolor = "rgba(38, 166, 154, 0.2)",
      line = list(color = "transparent"),
      name = "80% CI"
    ) |>
    plotly::add_lines(
      y = ~point,
      line = list(color = "#26a69a", width = 2),
      name = "Forecast"
    ) |>
    plotly::add_markers(
      y = ~point,
      marker = list(color = "#26a69a", size = 8),
      name = "Point"
    ) |>
    plotly::layout(
      title = "BTC Price Forecast",
      xaxis = list(
        title = "Days Ahead",
        color = "#adb5bd"
      ),
      yaxis = list(
        title = "Price (USD)",
        tickformat = "$,.0f",
        color = "#adb5bd"
      ),
      plot_bgcolor = "#1a1a2e",
      paper_bgcolor = "#1a1a2e",
      font = list(color = "#ffffff")
    )
}
```

### 3.3 Cross-Asset Table

```r
# R/report/cross_asset_table.R

#' Create cross-asset signals table
#' @param cross_asset Cross-asset context
#' @return GT table
create_cross_asset_table <- function(cross_asset) {
  
  assets <- list(
    list(name = "SPY", data = cross_asset$spy),
    list(name = "VIX", data = cross_asset$vix),
    list(name = "DXY", data = cross_asset$dxy),
    list(name = "US10Y", data = cross_asset$us10y),
    list(name = "GOLD", data = cross_asset$gold),
    list(name = "SILVER", data = cross_asset$silver)
  )
  
  df <- do.call(rbind, lapply(assets, function(a) {
    if (is.null(a$data) || !a$data$available %||% FALSE) {
      return(data.frame(
        Asset = a$name,
        Current = NA,
        Trend = "N/A",
        vs_SMA20 = NA,
        `5D Mom` = NA,
        Signal = "unknown",
        stringsAsFactors = FALSE
      ))
    }
    
    data.frame(
      Asset = a$name,
      Current = round(a$data$current %||% NA, 2),
      Trend = a$data$trend %||% "N/A",
      vs_SMA20 = sprintf("%+.1f%%", a$data$vs_sma20 %||% 0),
      `5D Mom` = sprintf("%+.1f%%", a$data$momentum_5d %||% 0),
      Signal = a$data$signal %||% "neutral",
      stringsAsFactors = FALSE
    )
  }))
  
  gt::gt(df) |>
    gt::tab_header(
      title = "Cross-Asset Analysis",
      subtitle = sprintf("Backdrop: %s", toupper(cross_asset$overall))
    ) |>
    gt::cols_align(align = "center") |>
    gt::tab_style(
      style = list(
        gt::cell_fill(color = "#1a472a"),
        gt::cell_text(color = "#ffffff")
      ),
      locations = gt::cells_body(
        columns = Signal,
        rows = Signal == "supportive"
      )
    ) |>
    gt::tab_style(
      style = list(
        gt::cell_fill(color = "#5a3d3d"),
        gt::cell_text(color = "#ffffff")
      ),
      locations = gt::cells_body(
        columns = Signal,
        rows = Signal == "fighting"
      )
    ) |>
    gt::tab_style(
      style = list(
        gt::cell_fill(color = "#3d405b"),
        gt::cell_text(color = "#ffffff")
      ),
      locations = gt::cells_body(
        columns = Signal,
        rows = Signal == "neutral"
      )
    ) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff",
      column_labels.background.color = "#2d2d44"
    )
}
```

### 3.4 Miner Rankings Table

```r
# R/report/miner_table.R

#' Create miner rankings table
#' @param miner_rankings Miner rankings object
#' @param top_n Number of miners to show
#' @return GT table
create_miner_rankings_table <- function(miner_rankings, top_n = 10) {
  
  if (is.null(miner_rankings) || length(miner_rankings$rankings) == 0) {
    return(NULL)
  }
  
  df <- do.call(rbind, lapply(head(miner_rankings$rankings, top_n), function(m) {
    data.frame(
      Rank = m$rank,
      Ticker = m$ticker,
      Score = round(m$total_score, 1),
      `R/R Ratio` = round(m$risk_reward_ratio, 2),
      `EV%` = sprintf("%+.1f%%", m$expected_value_pct),
      Beta = round(m$beta, 2),
      Category = m$category,
      Rating = m$attractiveness,
      stringsAsFactors = FALSE
    )
  }))
  
  gt::gt(df) |>
    gt::tab_header(
      title = "Miner Rankings",
      subtitle = sprintf("Optimized for %s regime", miner_rankings$regime)
    ) |>
    gt::cols_align(align = "center") |>
    gt::tab_style(
      style = list(
        gt::cell_fill(color = "#1a472a"),
        gt::cell_text(weight = "bold")
      ),
      locations = gt::cells_body(
        rows = Rank <= 3
      )
    ) |>
    gt::tab_style(
      style = gt::cell_fill(color = "#2d6a4f"),
      locations = gt::cells_body(
        columns = Rating,
        rows = Rating == "highly_attractive"
      )
    ) |>
    gt::tab_style(
      style = gt::cell_fill(color = "#52796f"),
      locations = gt::cells_body(
        columns = Rating,
        rows = Rating == "attractive"
      )
    ) |>
    gt::tab_style(
      style = gt::cell_fill(color = "#9b2226"),
      locations = gt::cells_body(
        columns = Rating,
        rows = Rating == "unattractive"
      )
    ) |>
    gt::data_color(
      columns = Beta,
      colors = scales::col_numeric(
        palette = c("#2d6a4f", "#ffd54f", "#e76f51"),
        domain = c(0.5, 3)
      )
    ) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff",
      column_labels.background.color = "#2d2d44"
    )
}
```

### 3.5 Risk Gauge

```r
# R/report/risk_gauge.R

#' Create risk assessment gauge
#' @param risk Risk assessment object
#' @return Plotly gauge chart
create_risk_gauge <- function(risk) {
  
  score <- risk$total_score
  level <- risk$risk_level
  
  # Color based on level
  gauge_color <- switch(level,
    "minimal" = "#2d6a4f",
    "low" = "#52796f",
    "moderate" = "#e9c46a",
    "high" = "#e76f51",
    "extreme" = "#9b2226",
    "#6c757d"
  )
  
  plotly::plot_ly(
    type = "indicator",
    mode = "gauge+number+delta",
    value = score,
    title = list(
      text = sprintf("Risk Score<br><span style='font-size:14px'>%s</span>", 
                     toupper(level)),
      font = list(color = "#ffffff")
    ),
    gauge = list(
      axis = list(
        range = c(0, 100),
        tickcolor = "#adb5bd",
        tickfont = list(color = "#adb5bd")
      ),
      bar = list(color = gauge_color),
      bgcolor = "#2d2d44",
      bordercolor = "#3d3d5c",
      steps = list(
        list(range = c(0, 15), color = "#1a472a"),
        list(range = c(15, 30), color = "#2d6a4f"),
        list(range = c(30, 50), color = "#e9c46a"),
        list(range = c(50, 70), color = "#e76f51"),
        list(range = c(70, 100), color = "#9b2226")
      ),
      threshold = list(
        line = list(color = "#ffffff", width = 2),
        thickness = 0.75,
        value = score
      )
    ),
    number = list(
      suffix = "/100",
      font = list(color = "#ffffff")
    )
  ) |>
    plotly::layout(
      paper_bgcolor = "#1a1a2e",
      font = list(color = "#ffffff"),
      margin = list(l = 30, r = 30, t = 60, b = 30)
    )
}

#' Create risk breakdown chart
#' @param risk Risk assessment object
#' @return Plotly bar chart
create_risk_breakdown <- function(risk) {
  
  components <- risk$components
  
  df <- data.frame(
    Component = c("Macro Risk", "Concentration Risk", "Event Risk"),
    Score = c(
      components$macro$score,
      components$concentration$score,
      components$events$score
    ),
    MaxScore = c(40, 30, 30)
  )
  
  plotly::plot_ly(
    df,
    x = ~Score,
    y = ~Component,
    type = "bar",
    orientation = "h",
    marker = list(
      color = c("#e76f51", "#f4a261", "#e9c46a")
    ),
    text = ~sprintf("%.0f / %.0f", Score, MaxScore),
    textposition = "outside"
  ) |>
    plotly::layout(
      title = "Risk Breakdown",
      xaxis = list(
        title = "Risk Points",
        range = c(0, 50),
        color = "#adb5bd"
      ),
      yaxis = list(
        title = "",
        color = "#adb5bd"
      ),
      plot_bgcolor = "#1a1a2e",
      paper_bgcolor = "#1a1a2e",
      font = list(color = "#ffffff")
    )
}
```

---

## 4. Report Generation

### 4.1 Main Report Template

```r
# report/snapshot_report.qmd (Quarto template)

# Content below would be in the .qmd file

```

```{r setup}
#| include: false

library(tidyverse)
library(gt)
library(plotly)
library(htmltools)

# Load snapshot
if (!is.null(params$snapshot_path) && file.exists(params$snapshot_path)) {
  snapshot <- readRDS(params$snapshot_path)
} else {
  snapshot <- run_snapshot(mode = params$mode)
}

# Source visualization functions
source("../R/report/visualizations.R")
source("../R/report/btc_chart.R")
source("../R/report/cross_asset_table.R")
source("../R/report/miner_table.R")
source("../R/report/risk_gauge.R")
```

## Executive Summary {#executive-summary}

```{r posture-card}
create_posture_card(snapshot$posture)
```

### Key Metrics

```{r key-metrics}
create_key_metrics_panel(snapshot)
```

### Immediate Action Items

```{r action-items}
#| results: asis

cat("**Recommended Actions:**\n\n")
for (reason in head(snapshot$posture$reasons, 5)) {
  cat(sprintf("- %s\n", reason))
}

if (length(snapshot$posture$adjustments) > 0) {
  cat("\n**Adjustments:**\n\n")
  for (adj in snapshot$posture$adjustments) {
    cat(sprintf("- ⚠️ %s\n", adj))
  }
}
```

## Regime Analysis {#regime}

```{r regime-status}
regime <- snapshot$regime

cat(sprintf("**Current Regime:** %s\n\n", toupper(regime$regime)))
cat(sprintf("**Confidence:** %s (%.1f%%)\n\n", regime$confidence, regime$confidence_score))
```

### Regime Factor Contributions

```{r regime-factors}
if (!is.null(regime$factor_scores)) {
  factors_df <- do.call(rbind, lapply(names(regime$factor_scores), function(f) {
    data.frame(
      Factor = f,
      Score = regime$factor_scores[[f]]$score,
      Weight = regime$factor_scores[[f]]$weight * 100,
      Signals = paste(regime$factor_scores[[f]]$signals, collapse = ", ")
    )
  }))
  
  gt::gt(factors_df) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff"
    )
}
```

## Cross-Asset Context {#cross-asset}

### Asset Signals

```{r cross-asset-table}
create_cross_asset_table(snapshot$cross_asset)
```

### Correlations

```{r correlations}
if (!is.null(snapshot$cross_asset$correlations) && 
    snapshot$cross_asset$correlations$available) {
  
  cat(sprintf("**Correlation Regime:** %s\n\n", 
              snapshot$cross_asset$correlations$correlation_regime))
  
  key_corrs <- snapshot$cross_asset$correlations$key_correlations
  if (length(key_corrs) > 0) {
    corr_df <- do.call(rbind, lapply(names(key_corrs), function(pair) {
      c <- key_corrs[[pair]]
      data.frame(
        Pair = pair,
        Correlation = c$correlation,
        Strength = c$strength,
        Direction = c$direction
      )
    }))
    
    gt::gt(corr_df) |>
      gt::tab_options(
        table.background.color = "#1a1a2e",
        table.font.color = "#ffffff"
      )
  }
}
```

## BTC Technical Analysis {#btc-ta}

### Price Chart

```{r btc-chart}
#| fig-height: 8

create_btc_chart(snapshot$core_data$btc_daily, snapshot$btc_ta)
```

### Key Levels

```{r key-levels}
if (!is.null(snapshot$btc_ta$key_levels)) {
  levels <- snapshot$btc_ta$key_levels
  
  levels_df <- data.frame(
    Level = c("Daily Support", "Daily Resistance", "4H Support", "4H Resistance"),
    Price = c(
      sprintf("$%.0f", levels$daily_support %||% NA),
      sprintf("$%.0f", levels$daily_resistance %||% NA),
      sprintf("$%.0f", levels$h4_support %||% NA),
      sprintf("$%.0f", levels$h4_resistance %||% NA)
    )
  )
  
  gt::gt(levels_df) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff"
    )
}
```

### Forecast

```{r forecast-chart}
create_forecast_chart(snapshot$btc_forecast)
```

## Miner Analysis {#miners}

```{r miner-section}
#| eval: !expr "!is.null(snapshot$miner_rankings)"

cat("### Top Miner Picks\n\n")
```

```{r miner-rankings}
#| eval: !expr "!is.null(snapshot$miner_rankings)"

create_miner_rankings_table(snapshot$miner_rankings)
```

## Risk Assessment {#risk}

### Risk Score

```{r risk-gauge}
create_risk_gauge(snapshot$risk)
```

### Risk Breakdown

```{r risk-breakdown}
create_risk_breakdown(snapshot$risk)
```

### Risk Adjustments

```{r risk-adjustments}
#| results: asis

if (!is.null(snapshot$risk$adjustments)) {
  cat("**Recommended Adjustments:**\n\n")
  for (name in names(snapshot$risk$adjustments)) {
    cat(sprintf("- **%s:** %s\n", name, snapshot$risk$adjustments[[name]]))
  }
}
```

## Economic Calendar {#calendar}

```{r calendar}
#| eval: !expr "!is.null(snapshot$calendar) && length(snapshot$calendar$events) > 0"

events <- snapshot$calendar$events

if (length(events) > 0) {
  events_df <- do.call(rbind, lapply(events, function(e) {
    data.frame(
      Event = e$name,
      DateTime = format(e$datetime, "%Y-%m-%d %H:%M"),
      Impact = e$impact,
      stringsAsFactors = FALSE
    )
  }))
  
  gt::gt(events_df) |>
    gt::tab_style(
      style = gt::cell_fill(color = "#9b2226"),
      locations = gt::cells_body(
        columns = Impact,
        rows = Impact == "high"
      )
    ) |>
    gt::tab_options(
      table.background.color = "#1a1a2e",
      table.font.color = "#ffffff"
    )
}
```

## Trading Recommendations {#recommendations}

### Position Sizing

```{r sizing}
sizing <- snapshot$posture$sizing

cat(sprintf("**Posture:** %s | **Confidence:** %s\n\n", 
            toupper(snapshot$posture$posture), snapshot$posture$confidence))

cat("**Allocation:**\n\n")
cat(sprintf("- BTC Exposure: %.0f%% ($%.0f)\n", 
            sizing$allocation$percentages$btc_exposure * 100,
            sizing$allocation$dollars$btc_exposure))
cat(sprintf("- Miner Exposure: %.0f%% ($%.0f)\n",
            sizing$allocation$percentages$miner_exposure * 100,
            sizing$allocation$dollars$miner_exposure))
cat(sprintf("- Cash: %.0f%% ($%.0f)\n",
            sizing$allocation$percentages$cash * 100,
            sizing$allocation$dollars$cash))
```

### Position Limits

```{r limits}
cat(sprintf("- Max Positions: %d\n", sizing$position_limits$max_positions))
cat(sprintf("- Max Per Position: %.0f%% ($%.0f)\n", 
            sizing$position_limits$max_per_position_pct,
            sizing$position_limits$max_per_position_dollars))
cat(sprintf("- Risk Per Trade: %.1f%% ($%.0f)\n",
            sizing$risk_parameters$max_risk_per_trade_pct,
            sizing$risk_parameters$max_risk_per_trade_dollars))
```

### Guidance

```{r guidance}
#| results: asis

guidance <- sizing$guidance

cat(sprintf("**Summary:** %s\n\n", guidance$summary))
cat(sprintf("**Entry:** %s\n\n", guidance$entry))
cat(sprintf("**Stops:** %s\n\n", guidance$stops))
cat(sprintf("**Targets:** %s\n\n", guidance$targets))

if (!is.null(guidance$warning)) {
  cat(sprintf("\n⚠️ **Warning:** %s\n", guidance$warning))
}
```

---

*Report generated at `r format(Sys.time(), "%Y-%m-%d %H:%M:%S %Z")`*
```

### 4.2 Report Generation Function

```r
# R/report/generate_report.R

#' Generate snapshot report
#' @param snapshot Market snapshot object
#' @param output_format "html", "pdf", or "both"
#' @param output_dir Output directory
#' @return Path(s) to generated report(s)
generate_report <- function(snapshot,
                            output_format = "html",
                            output_dir = "output") {
  
  logger::log_info("Generating {output_format} report...")
  
  # Ensure output directory exists
  if (!dir.exists(output_dir)) {
    dir.create(output_dir, recursive = TRUE)
  }
  
  # Save snapshot for report
  snapshot_path <- tempfile(fileext = ".rds")
  saveRDS(snapshot, snapshot_path)
  
  # Generate timestamp for filename
  timestamp <- format(snapshot$metadata$timestamp, "%Y%m%d_%H%M")
  mode <- snapshot$metadata$mode
  
  # Render report
  outputs <- character()
  
  if (output_format %in% c("html", "both")) {
    html_output <- file.path(output_dir, sprintf("snapshot_%s_%s.html", mode, timestamp))
    
    quarto::quarto_render(
      input = "report/snapshot_report.qmd",
      output_file = basename(html_output),
      execute_params = list(
        mode = mode,
        snapshot_path = snapshot_path
      )
    )
    
    # Move to output directory
    file.rename(
      file.path(dirname("report/snapshot_report.qmd"), basename(html_output)),
      html_output
    )
    
    outputs <- c(outputs, html_output)
    logger::log_info("HTML report generated: {html_output}")
  }
  
  if (output_format %in% c("pdf", "both")) {
    pdf_output <- file.path(output_dir, sprintf("snapshot_%s_%s.pdf", mode, timestamp))
    
    quarto::quarto_render(
      input = "report/snapshot_report.qmd",
      output_format = "pdf",
      output_file = basename(pdf_output),
      execute_params = list(
        mode = mode,
        snapshot_path = snapshot_path
      )
    )
    
    file.rename(
      file.path(dirname("report/snapshot_report.qmd"), basename(pdf_output)),
      pdf_output
    )
    
    outputs <- c(outputs, pdf_output)
    logger::log_info("PDF report generated: {pdf_output}")
  }
  
  # Cleanup
  file.remove(snapshot_path)
  
  outputs
}
```

---

## 5. Acceptance Criteria

| ID | Requirement | Test | Pass Criteria |
|----|-------------|------|---------------|
| R6-01 | HTML report renders | Generate with snapshot | No errors |
| R6-02 | All sections present | Check HTML structure | 8 sections |
| R6-03 | Charts interactive | Click/zoom on Plotly | Responds |
| R6-04 | Tables formatted | Check GT styling | Colors applied |
| R6-05 | Render time | Measure generation | <10 seconds |
| R6-06 | PDF export | Generate PDF | Opens correctly |
| R6-07 | Mobile responsive | View on phone size | Readable |

---

## 6. Deliverables Checklist

- [ ] `R/report/visualizations.R`
- [ ] `R/report/btc_chart.R`
- [ ] `R/report/cross_asset_table.R`
- [ ] `R/report/miner_table.R`
- [ ] `R/report/risk_gauge.R`
- [ ] `R/report/generate_report.R`
- [ ] `report/snapshot_report.qmd`
- [ ] CSS styling file
- [ ] Unit tests

---

*Phase 6 TRS Complete*
