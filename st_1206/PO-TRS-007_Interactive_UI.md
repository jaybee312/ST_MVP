# Interactive UI Components
## Technical Requirements Specification

**Document ID:** PO-TRS-007  
**Version:** 1.0  
**Component:** R/portfolio/ui/

---

## 1. Overview

### 1.1 Purpose

Provide interactive Shiny UI components for portfolio optimization including allocation controls, optimization triggers, real-time metric updates, and result visualization.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Allocation control sliders | Backend optimization logic |
| Optimization buttons | Data fetching |
| Result tables and charts | Trade execution |
| Scenario visualization | Real-time market data |
| Export functionality | |

### 1.3 Module Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN APPLICATION                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐  ┌─────────────────────────────────┐  │
│  │   SIDEBAR       │  │          MAIN PANEL              │  │
│  ├─────────────────┤  ├─────────────────────────────────┤  │
│  │                 │  │                                  │  │
│  │ Allocation      │  │  ┌───────────────────────────┐  │  │
│  │ Controls        │  │  │     Results Display       │  │  │
│  │ Module          │  │  │     Module                │  │  │
│  │                 │  │  ├───────────────────────────┤  │  │
│  ├─────────────────┤  │  │ • Positions Table         │  │  │
│  │                 │  │  │ • Metrics Cards           │  │  │
│  │ Optimization    │  │  │ • Allocation Charts       │  │  │
│  │ Panel           │  │  │ • Risk Contribution       │  │  │
│  │ Module          │  │  │ • Efficient Frontier      │  │  │
│  │                 │  │  │ • Scenario Analysis       │  │  │
│  └─────────────────┘  │  └───────────────────────────┘  │  │
│                       │                                  │  │
└───────────────────────┴──────────────────────────────────┘  │
```

---

## 2. Module: Allocation Controls

### 2.1 Purpose

Allow users to adjust group exposure limits and position constraints.

### 2.2 UI Elements

| Element | Type | Range | Default |
|---------|------|-------|---------|
| Capital | numericInput | 1K - 10M | 100,000 |
| BTC Exposure | rangeSlider | 0% - 50% | [0%, 20%] |
| Miner Exposure | rangeSlider | 0% - 60% | [0%, 40%] |
| Gold/Silver Exposure | rangeSlider | 0% - 30% | [0%, 20%] |
| ETF Exposure | rangeSlider | 0% - 30% | [0%, 25%] |
| Cash Reserve | rangeSlider | 0% - 100% | [20%, 80%] |
| Max Positions | slider | 1 - 30 | 15 |
| Max Position Weight | slider | 5% - 50% | 15% |
| Max Short Weight | slider | 0% - 30% | 10% |

### 2.3 UI Specification

```
MODULE: allocation_controls

UI_ELEMENTS:
  - id: capital
    type: numericInput
    label: "Total Capital ($)"
    min: 1000
    max: 10000000
    step: 1000
    default: 100000
    
  - id: btc_exposure
    type: sliderInput (range)
    label: "BTC Exposure"
    min: 0
    max: 50
    step: 1
    default: [0, 20]
    post: "%"
    
  - id: miner_exposure
    type: sliderInput (range)
    label: "Miner Exposure"
    min: 0
    max: 60
    step: 1
    default: [0, 40]
    post: "%"
    
  - id: gold_exposure
    type: sliderInput (range)
    label: "Gold/Silver Exposure"
    min: 0
    max: 30
    step: 1
    default: [0, 20]
    post: "%"
    
  - id: etf_exposure
    type: sliderInput (range)
    label: "ETF Exposure"
    min: 0
    max: 30
    step: 1
    default: [0, 25]
    post: "%"
    
  - id: cash_range
    type: sliderInput (range)
    label: "Cash Reserve"
    min: 0
    max: 100
    step: 5
    default: [20, 80]
    post: "%"
    
  - id: max_positions
    type: sliderInput
    label: "Max Positions"
    min: 1
    max: 30
    step: 1
    default: 15
    
  - id: max_position_weight
    type: sliderInput
    label: "Max Single Position"
    min: 5
    max: 50
    step: 1
    default: 15
    post: "%"
    
  - id: max_short_weight
    type: sliderInput
    label: "Max Short Position"
    min: 0
    max: 30
    step: 1
    default: 10
    post: "%"
```

### 2.4 Server Logic

```
MODULE_SERVER: allocation_controls

REACTIVE_VALUES:
  - constraints: ConstraintManager object
  - validation_result: Validation status

OBSERVERS:

  observe(input changes):
    1. Update constraint manager:
       cm = constraints()
       
       cm = update_group_constraint(cm, "crypto",
         min = input$btc_exposure[1] / 100,
         max = input$btc_exposure[2] / 100)
       
       cm = update_group_constraint(cm, "miner",
         min = input$miner_exposure[1] / 100,
         max = input$miner_exposure[2] / 100)
       
       # ... similar for other groups
       
       cm$portfolio_constraints$max_positions = input$max_positions
       cm$box_constraints$global_max = input$max_position_weight / 100
       cm$box_constraints$short_max = input$max_short_weight / 100
       
       constraints(cm)

    2. Validate constraints:
       validation = validate_constraints(cm)
       validation_result(validation)

OUTPUTS:

  output$constraint_validation:
    IF validation_result()$valid:
      RENDER: success alert "Constraints valid"
    ELSE:
      RENDER: danger alert with error list

  output$allocation_summary:
    RENDER: Table showing group min/max and totals

RETURN: list(constraints, capital)
```

### 2.5 Validation Rules

| Rule | Condition | Message |
|------|-----------|---------|
| Min ≤ Max | min_weight ≤ max_weight for each group | "Min exceeds max for {group}" |
| Sum feasible | Sum of max weights ≥ 100% or cash allowed | "Cannot allocate 100%" |
| Min sum feasible | Sum of min weights ≤ 100% | "Min allocations exceed 100%" |
| Position count | max_positions ≥ 1 | "Need at least 1 position" |

---

## 3. Module: Optimization Panel

### 3.1 Purpose

Provide optimization controls and trigger optimization runs.

### 3.2 UI Elements

| Element | Type | Options/Range | Default |
|---------|------|---------------|---------|
| Objective | selectInput | max_sharpe, min_variance, risk_parity, max_return, min_cvar | max_sharpe |
| Risk Aversion | slider | 0.5 - 10 | 2.5 |
| Covariance Method | selectInput | sample, shrinkage, ewma | shrinkage |
| Signal Weight | slider | 0% - 100% | 50% |
| Allow Short | checkbox | TRUE/FALSE | TRUE |
| Gross Exposure | slider | 100% - 200% | 130% |
| Net Exposure | rangeSlider | -50% - 150% | [30%, 100%] |

### 3.3 UI Specification

```
MODULE: optimization_panel

UI_ELEMENTS:
  - id: objective
    type: selectInput
    label: "Optimization Objective"
    choices:
      "Maximum Sharpe Ratio": max_sharpe
      "Minimum Variance": min_variance
      "Risk Parity": risk_parity
      "Maximum Return": max_return
      "Minimum CVaR": min_cvar
      "Mean-Variance Utility": max_utility
    default: max_sharpe
    
  - id: risk_aversion
    type: sliderInput
    label: "Risk Aversion (λ)"
    min: 0.5
    max: 10
    step: 0.5
    default: 2.5
    condition: "input.objective == 'max_utility'"
    
  - id: cov_method
    type: selectInput
    label: "Covariance Method"
    choices:
      "Sample": sample
      "Shrinkage (Ledoit-Wolf)": shrinkage
      "EWMA": ewma
    default: shrinkage
    
  - id: signal_weight
    type: sliderInput
    label: "Signal Weight"
    min: 0
    max: 100
    step: 10
    default: 50
    post: "%"
    help: "Weight given to signals vs historical returns"
    
  - id: allow_short
    type: checkboxInput
    label: "Allow Short Positions"
    default: TRUE
    
  - id: gross_exposure
    type: sliderInput
    label: "Target Gross Exposure"
    min: 100
    max: 200
    step: 10
    default: 130
    post: "%"
    condition: "input.allow_short"
    
  - id: net_exposure
    type: sliderInput (range)
    label: "Net Exposure Range"
    min: -50
    max: 150
    step: 10
    default: [30, 100]
    post: "%"
    condition: "input.allow_short"

BUTTONS:
  - id: run_optimization
    label: "Optimize Portfolio"
    class: btn-primary btn-block
    icon: play
    
  - id: run_scenarios
    label: "Run Scenarios"
    class: btn-info btn-block
    icon: chart-line
    
  - id: reset_weights
    label: "Reset to Equal"
    class: btn-secondary
    icon: undo
    
  - id: apply_signal_weights
    label: "Use Signal Weights"
    class: btn-secondary
    icon: magic
```

### 3.4 Server Logic

```
MODULE_SERVER: optimization_panel

REACTIVE_VALUES:
  - opt_result: OptimizationResult
  - scenario_result: ScenarioResult
  - current_weights: Weight vector
  - is_running: Boolean

OBSERVERS:

  observeEvent(input$run_optimization):
    1. Show progress:
       is_running(TRUE)
       withProgress("Optimizing portfolio...", {
       
    2. Build config from inputs:
       config = list(
         objective = input$objective,
         cov_method = input$cov_method,
         signal_weight = input$signal_weight / 100,
         allow_short = input$allow_short,
         gross_exposure = input$gross_exposure / 100,
         net_exposure_range = input$net_exposure / 100,
         risk_aversion = input$risk_aversion
       )
       
    3. Get spec and run optimization:
       spec = update_spec_with_config(port_spec(), config, constraints())
       result = optimize_long_short(spec, config$objective)
       
    4. Store results:
       opt_result(result)
       current_weights(result$weights)
       
       })
       is_running(FALSE)

  observeEvent(input$run_scenarios):
    req(current_weights())
    
    withProgress("Running scenarios...", {
      result = run_scenario_analysis(port_spec(), current_weights())
      scenario_result(result)
    })

  observeEvent(input$reset_weights):
    n = port_spec()$n_assets
    equal_weights = rep(1/n, n)
    names(equal_weights) = port_spec()$symbols
    current_weights(equal_weights)

  observeEvent(input$apply_signal_weights):
    spec = port_spec()
    scores = spec$signal_scores
    signal_weights = scores / sum(scores)
    current_weights(signal_weights)

OUTPUTS:

  output$optimization_status:
    result = opt_result()
    IF is.null(result):
      RENDER: "Click 'Optimize' to run"
    ELSE IF result$solver_status == "optimal":
      RENDER: success "Complete ({result$solve_time_ms}ms)"
    ELSE:
      RENDER: warning "Status: {result$solver_status}"

  output$quick_metrics:
    result = opt_result()
    IF !is.null(result):
      RENDER: Metric cards grid
        - Expected Return (green)
        - Volatility (orange)
        - Sharpe Ratio (blue)
        - Max Drawdown (red)
        - Effective Positions (purple)

RETURN: list(weights, opt_result, scenario_result)
```

---

## 4. Module: Results Display

### 4.1 Purpose

Display optimization results including positions, charts, and scenarios.

### 4.2 Tabs

| Tab | Content |
|-----|---------|
| Positions | Position table with weights, investments |
| Charts | Pie chart, bar chart, risk contribution |
| Performance | Efficient frontier, return distribution |
| Scenarios | Scenario table, waterfall chart |
| Export | Order generation, CSV export |

### 4.3 Positions Tab Specification

```
TAB: Positions

COMPONENTS:

  1. Positions Table (DT):
     columns:
       - Symbol
       - Direction (Long/Short)
       - Weight (%)
       - Investment ($)
       - Signal Score
       - Expected Return (%)
       - Group
     features:
       - Sortable columns
       - Search/filter
       - Color-coded direction (green=long, red=short)
       - Score bar visualization
       - Pagination (15 per page)

  2. Summary Cards:
     - Long Exposure: X%
     - Short Exposure: X%
     - Gross Exposure: X%
     - Net Exposure: X%
     - Position Count: X long, Y short
```

### 4.4 Charts Tab Specification

```
TAB: Charts

COMPONENTS:

  1. Weight Allocation Pie (Plotly):
     - Show positions with weight > 1%
     - Interactive hover showing symbol, weight, investment
     - Colors by group or direction
     
  2. Group Allocation Bar (Plotly):
     - Horizontal bars by group
     - Show long (positive) and short (negative) separately
     - Colors: crypto=#F7931A, miner=#26A69A, gold=#FFD700, etc.
     
  3. Risk Contribution Chart (Plotly):
     - Side-by-side bars: Weight % vs Risk Contribution %
     - Highlight where risk > weight (high-risk positions)
     
  4. Correlation Heatmap (Plotly):
     - Matrix of pairwise correlations
     - Color scale: red (negative) to blue (positive)
     - Click to see pair details
```

### 4.5 Performance Tab Specification

```
TAB: Performance

COMPONENTS:

  1. Efficient Frontier (Plotly):
     - Line: Frontier curve
     - Point: Current portfolio (star marker)
     - Point: Equal weight portfolio (circle)
     - Point: Max Sharpe portfolio (diamond)
     - X-axis: Volatility (%)
     - Y-axis: Expected Return (%)
     
  2. Return Distribution (Plotly):
     - Histogram of historical portfolio returns
     - Vertical lines: VaR 95%, Mean, CVaR 95%
     - Normal distribution overlay
     
  3. Drawdown Chart (Plotly):
     - Historical drawdown over time
     - Shaded area chart
     - Max drawdown marker
```

### 4.6 Scenarios Tab Specification

```
TAB: Scenarios

COMPONENTS:

  1. Scenario Summary Cards:
     - Expected Return: X%
     - Best Case: +X% (scenario name)
     - Worst Case: -X% (scenario name)
     
  2. Scenario Table (DT):
     columns:
       - Scenario Name
       - Probability (%)
       - Portfolio Return (%)
       - Volatility (%)
       - Sharpe Ratio
     features:
       - Color-coded returns (green positive, red negative)
       - Sortable
       
  3. Scenario Waterfall (Plotly):
     - Stacked bar showing contribution by asset group
     - One bar per scenario
     - Colors by group
```

### 4.7 Export Tab Specification

```
TAB: Export

COMPONENTS:

  1. Order Table:
     columns:
       - Symbol
       - Side (BUY/SELL)
       - Quantity
       - Price
       - Order Type
       - Estimated Value
     features:
       - Based on current vs target weights
       - Only non-zero changes shown
       
  2. Export Buttons:
     - Download Positions CSV
     - Download Orders CSV
     - Download Full Report (PDF)
     - Copy to Clipboard
     
  3. Execution Summary:
     - Total Buys: $X
     - Total Sells: $X
     - Net Change: $X
     - Estimated Costs: $X
```

---

## 5. Charts Specification

### 5.1 Common Chart Settings

```yaml
chart_defaults:
  theme: dark
  background: transparent
  font_family: "system-ui"
  colors:
    primary: "#2196F3"
    success: "#4CAF50"
    warning: "#FF9800"
    danger: "#f44336"
    info: "#00BCD4"
  group_colors:
    crypto: "#F7931A"
    miner: "#26A69A"
    gold: "#FFD700"
    silver: "#C0C0C0"
    etf: "#2196F3"
    cash: "#9E9E9E"
```

### 5.2 Pie Chart: Weight Allocation

```
CHART: weights_pie

TYPE: Plotly pie

DATA:
  labels: Symbol names
  values: Weights (positive only)
  colors: By group

OPTIONS:
  hole: 0.4 (donut)
  textinfo: "label+percent"
  hovertemplate: "%{label}<br>Weight: %{value:.1%}<br>$%{customdata:,.0f}"
  showlegend: false

LAYOUT:
  margin: {t: 30, b: 30, l: 30, r: 30}
  paper_bgcolor: "transparent"
```

### 5.3 Bar Chart: Group Allocation

```
CHART: groups_bar

TYPE: Plotly bar

DATA:
  x: Group names
  y: Group weights (%)
  colors: Group-specific colors

OPTIONS:
  orientation: "v"
  text: Weight values
  textposition: "outside"
  
LAYOUT:
  xaxis: {title: ""}
  yaxis: {title: "Allocation (%)", range: [0, 100]}
  showlegend: false
```

### 5.4 Risk Contribution Chart

```
CHART: risk_contribution

TYPE: Plotly grouped bar

DATA:
  x: Symbol names (sorted by weight)
  y1: Weight (%)
  y2: Risk Contribution (%)

TRACES:
  - name: "Weight %"
    color: "#2196F3"
  - name: "Risk Contrib %"
    color: "#FF5722"

OPTIONS:
  barmode: "group"
  
LAYOUT:
  xaxis: {title: "", tickangle: -45}
  yaxis: {title: "%"}
  legend: {orientation: "h", y: 1.1}
```

### 5.5 Efficient Frontier

```
CHART: efficient_frontier

TYPE: Plotly scatter + line

DATA:
  frontier:
    x: Volatility points
    y: Return points
    mode: "lines"
    color: "#2196F3"
  current_portfolio:
    x: Current vol
    y: Current return
    mode: "markers"
    marker: {symbol: "star", size: 15, color: "#FF5722"}
  equal_weight:
    x: Equal weight vol
    y: Equal weight return
    mode: "markers"
    marker: {symbol: "circle", size: 10, color: "#9E9E9E"}

LAYOUT:
  xaxis: {title: "Volatility (%)"}
  yaxis: {title: "Expected Return (%)"}
  legend: {orientation: "h"}
```

### 5.6 Scenario Waterfall

```
CHART: scenario_waterfall

TYPE: Plotly waterfall

DATA:
  x: [scenario1, scenario2, ...]
  y: [return1, return2, ...]
  colors: Based on positive/negative

OPTIONS:
  connector: {line: {color: "gray", width: 1}}
  increasing: {marker: {color: "#4CAF50"}}
  decreasing: {marker: {color: "#f44336"}}

LAYOUT:
  xaxis: {title: "Scenario"}
  yaxis: {title: "Portfolio Return (%)"}
```

---

## 6. Styling

### 6.1 CSS Classes

```css
/* Allocation controls */
.allocation-controls {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
}

/* Metric cards */
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
}

.metric-card {
  background: white;
  border-radius: 8px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.metric-value {
  font-size: 24px;
  font-weight: bold;
}

.metric-label {
  font-size: 12px;
  color: #666;
}

/* Color variants */
.metric-green .metric-value { color: #4CAF50; }
.metric-orange .metric-value { color: #FF9800; }
.metric-blue .metric-value { color: #2196F3; }
.metric-red .metric-value { color: #f44336; }

/* Position table */
.position-long { background-color: rgba(76, 175, 80, 0.1); }
.position-short { background-color: rgba(244, 67, 54, 0.1); }

/* Buttons */
.btn-block { width: 100%; margin-bottom: 10px; }

/* Responsive */
@media (max-width: 768px) {
  .metrics-grid { grid-template-columns: repeat(2, 1fr); }
}
```

---

## 7. Data Flow

### 7.1 Reactive Dependencies

```
port_spec (reactive)
    │
    ├──▶ allocation_controls ──▶ constraints (reactive)
    │                                │
    │                                ▼
    └──▶ optimization_panel ──────────┼──▶ weights (reactive)
                                      │         │
                                      │         ▼
                                      └──▶ results_display
                                                │
                                                ├──▶ positions_table
                                                ├──▶ charts
                                                ├──▶ scenarios
                                                └──▶ export
```

### 7.2 Update Triggers

| Trigger | Updates |
|---------|---------|
| Constraint slider change | Validation, allocation summary |
| Run optimization click | Weights, metrics, all charts |
| Run scenarios click | Scenario table, waterfall |
| Reset weights click | Weights, metrics, charts |
| Tab change | Lazy render of tab content |

---

## 8. Performance Requirements

| Metric | Target |
|--------|--------|
| Initial load | < 2s |
| Slider response | < 100ms |
| Optimization button | < 10s (with progress) |
| Chart render | < 500ms each |
| Table render | < 200ms |

### 8.1 Optimization Strategies

- Lazy loading for tabs (only render when active)
- Debounce slider inputs (300ms)
- Cache chart layouts
- Use renderPlotly with partial updates
- Paginate large tables

---

## 9. Main Application Assembly

```
FUNCTION: launch_portfolio_optimizer

INPUT: snapshot, port (default 3838)

1. Build portfolio spec from snapshot:
   port_spec = build_portfolio_spec_from_snapshot(snapshot)

2. Define UI:
   ui = fluidPage(
     tags$head(
       tags$link(rel = "stylesheet", href = "portfolio-optimizer.css")
     ),
     
     titlePanel("Portfolio Optimizer"),
     
     sidebarLayout(
       sidebarPanel(
         width = 3,
         allocation_controls_ui("controls"),
         hr(),
         optimization_panel_ui("optimizer")
       ),
       mainPanel(
         width = 9,
         results_display_ui("results")
       )
     )
   )

3. Define Server:
   server = function(input, output, session) {
     
     port_spec_reactive = reactiveVal(port_spec)
     
     controls = allocation_controls_server("controls", port_spec_reactive)
     
     optimizer = optimization_panel_server(
       "optimizer",
       port_spec_reactive,
       controls$constraints,
       controls$capital
     )
     
     results_display_server(
       "results",
       port_spec_reactive,
       optimizer$weights,
       optimizer$opt_result,
       optimizer$scenario_result,
       controls$capital
     )
   }

4. Launch:
   shinyApp(ui, server, options = list(port = port))
```

---

## 10. Test Cases

### 10.1 UI Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| UI-UT-001 | Allocation sliders render | All sliders visible |
| UI-UT-002 | Constraint validation | Error shown for invalid |
| UI-UT-003 | Optimization runs | Metrics update |
| UI-UT-004 | Charts render | All charts visible |
| UI-UT-005 | Table displays | Data rows shown |
| UI-UT-006 | Export CSV | File downloads |
| UI-UT-007 | Responsive layout | Mobile-friendly |
| UI-UT-008 | Tab switching | Content changes |

### 10.2 Integration Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| UI-IT-001 | Full workflow | Slider → Optimize → View results |
| UI-IT-002 | Constraint propagation | Changes affect optimization |
| UI-IT-003 | Scenario integration | Scenarios update with weights |

---

## 11. Acceptance Criteria

- [ ] All UI modules implemented
- [ ] Sliders control constraints correctly
- [ ] Optimization triggers and completes
- [ ] Charts render interactively
- [ ] Tables sortable and filterable
- [ ] Export functionality works
- [ ] Responsive on mobile
- [ ] Performance targets met
- [ ] Accessibility compliance

---

## 12. File Structure

```
R/portfolio/ui/
├── app.R                   # Main application
├── allocation_controls.R   # Module
├── optimization_panel.R    # Module
├── results_display.R       # Module
├── charts.R                # Chart generation
├── tables.R                # Table formatting
└── helpers.R               # UI helper functions

inst/www/
├── portfolio-optimizer.css
└── custom.js

tests/testthat/
└── test-ui.R
```

---

*End of Interactive UI Components TRS*
