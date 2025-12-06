# Configuration Schema
## Technical Requirements Specification

**Document ID:** PO-TRS-008  
**Version:** 1.0  
**Component:** config/

---

## 1. Overview

### 1.1 Purpose

Define all configuration schemas for the portfolio optimization system. Configuration is hierarchical, supporting defaults with environment-specific overrides and runtime parameter injection.

### 1.2 Configuration Hierarchy

```
defaults (built-in)
    ↓ override
config/*.yml (file-based)
    ↓ override
environment variables
    ↓ override
runtime parameters
```

### 1.3 Configuration Files

| File | Purpose |
|------|---------|
| `config/pipeline.yml` | Main pipeline orchestration |
| `config/signal_stacking.yml` | Signal weights and regime sensitivity |
| `config/covariance.yml` | Covariance estimation methods |
| `config/correlation.yml` | Correlation constraints |
| `config/screening.yml` | Universe screening thresholds |
| `config/optimizer.yml` | Optimization settings |
| `config/scenarios.yml` | Scenario definitions |
| `config/ui.yml` | UI defaults and styling |

---

## 2. Pipeline Configuration

### 2.1 Full Schema

```yaml
# config/pipeline.yml

# Metadata
pipeline:
  name: string              # Pipeline identifier
  version: string           # Config version
  description: string       # Optional description

# Capital and Time
capital:
  type: number
  default: 100000
  min: 1000
  max: 100000000
  description: "Total capital to allocate"

horizon_days:
  type: integer
  default: 20
  min: 1
  max: 252
  description: "Investment horizon for return calculations"

# References to other config files
include:
  - signal_stacking.yml
  - covariance.yml
  - correlation.yml
  - screening.yml
  - optimizer.yml
  - scenarios.yml

# Execution settings
execution:
  log_level:
    type: string
    enum: [debug, info, warn, error]
    default: info
  
  save_intermediate:
    type: boolean
    default: true
    description: "Save intermediate results for debugging"
  
  output_dir:
    type: string
    default: "output/optimization"
  
  parallel:
    enabled:
      type: boolean
      default: false
    n_cores:
      type: integer
      default: 4
```

### 2.2 Example

```yaml
pipeline:
  name: "production"
  version: "1.0"

capital: 100000
horizon_days: 20

execution:
  log_level: info
  save_intermediate: true
  output_dir: "output/optimization"
```

---

## 3. Signal Stacking Configuration

### 3.1 Full Schema

```yaml
# config/signal_stacking.yml

# Component weights for expected return
signal_weights:
  ts_forecast:
    type: number
    default: 0.30
    min: 0
    max: 1
    description: "Weight for time series forecast"
  
  score:
    type: number
    default: 0.25
    min: 0
    max: 1
    description: "Weight for miner/asset score"
  
  technical:
    type: number
    default: 0.20
    min: 0
    max: 1
    description: "Weight for technical signals"
  
  cross_asset:
    type: number
    default: 0.15
    min: 0
    max: 1
    description: "Weight for cross-asset context"
  
  garch:
    type: number
    default: 0.10
    min: 0
    max: 1
    description: "Weight for GARCH-implied return"

# Regime sensitivity by asset class
regime_sensitivity:
  crypto:
    risk_on: 0.15
    mixed: 0.02
    risk_off: -0.10
    stress: -0.25
  
  miner:
    risk_on: 0.25
    mixed: 0.03
    risk_off: -0.18
    stress: -0.35
  
  gold:
    risk_on: -0.02
    mixed: 0.02
    risk_off: 0.08
    stress: 0.12
  
  silver:
    risk_on: 0.03
    mixed: 0.01
    risk_off: 0.05
    stress: 0.08
  
  gold_miner:
    risk_on: 0.05
    mixed: 0.02
    risk_off: 0.10
    stress: 0.15
  
  etf:
    risk_on: 0.08
    mixed: 0.02
    risk_off: -0.05
    stress: -0.15
  
  other:
    risk_on: 0.05
    mixed: 0.01
    risk_off: -0.03
    stress: -0.10

# Volatility multipliers by regime
regime_vol_multipliers:
  risk_on: 0.9
  mixed: 1.0
  risk_off: 1.3
  stress: 2.0

# Short signal detection
short_signal:
  min_negative_return:
    type: number
    default: -0.05
    description: "Minimum negative expected return for short"
  
  min_confidence:
    type: number
    default: 0.5
    min: 0
    max: 1
  
  strong_negative_threshold:
    type: number
    default: -0.10

# Fallback values
defaults:
  market_vol_assumption: 0.20
  historical_vol_window: 60
  direction_prob_clamp: [0.05, 0.95]
  confidence_discount_rate: 0.5
```

### 3.2 Asset Class Detection Rules

```yaml
# Asset class pattern matching
asset_class_patterns:
  crypto:
    - "^BTC"
    - "^ETH"
    - "^SOL"
  
  miner:
    - "^MARA$"
    - "^RIOT$"
    - "^CLSK$"
    - "^MSTR$"
    - "^COIN$"
    - "^BITF$"
    - "^HIVE$"
    - "^HUT$"
    - "^BTBT$"
    - "^CIFR$"
  
  gold:
    - "^GLD$"
    - "^IAU$"
    - "^GOLD$"
  
  silver:
    - "^SLV$"
    - "^SILVER$"
  
  gold_miner:
    - "^GDX$"
    - "^GDXJ$"
  
  etf:
    - "^SPY$"
    - "^QQQ$"
    - "^XL"
```

---

## 4. Covariance Configuration

### 4.1 Full Schema

```yaml
# config/covariance.yml

# Method selection
default_method:
  type: string
  enum: [sample, shrinkage, ewma, dcc, robust]
  default: shrinkage

# Method-specific settings
methods:
  sample:
    min_observations:
      type: integer
      default: 30
    
    use_pairwise:
      type: boolean
      default: true
      description: "Use pairwise complete obs for NAs"
  
  shrinkage:
    target:
      type: string
      enum: [constant_correlation, identity, single_factor]
      default: constant_correlation
    
    auto_intensity:
      type: boolean
      default: true
      description: "Auto-calculate optimal shrinkage"
  
  ewma:
    lambda:
      type: number
      default: 0.94
      min: 0.8
      max: 0.99
    
    initialization_window:
      type: integer
      default: 20
  
  dcc:
    max_assets:
      type: integer
      default: 30
      description: "Max assets for DCC (computational limit)"
    
    garch_order: [1, 1]
    dcc_order: [1, 1]
    
    distribution:
      type: string
      enum: [norm, std, mvt]
      default: mvt
    
    fallback_on_failure:
      type: string
      default: shrinkage
  
  robust:
    alpha:
      type: number
      default: 0.75
      min: 0.5
      max: 0.99
      description: "Proportion of data for MCD"

# Regime adjustments
regime_adjustments:
  correlation:
    risk_on: 0.0
    mixed: 0.0
    risk_off: 0.15
    stress: 0.30
  
  volatility:
    risk_on: 0.9
    mixed: 1.0
    risk_off: 1.3
    stress: 2.0

# Positive definiteness
positive_definite:
  tolerance:
    type: number
    default: 1.0e-8
  
  always_enforce:
    type: boolean
    default: true
  
  log_corrections:
    type: boolean
    default: true
```

---

## 5. Correlation Configuration

### 5.1 Full Schema

```yaml
# config/correlation.yml

# Constraint thresholds
constraints:
  max_avg_correlation:
    type: number
    default: 0.5
    min: 0
    max: 1
    description: "Max average pairwise correlation"
  
  max_weighted_correlation:
    type: number
    default: 0.6
    min: 0
    max: 1
  
  max_pairwise_correlation:
    type: number
    default: 0.85
    min: 0
    max: 1
    description: "For screening filter"
  
  min_diversification_ratio:
    type: number
    default: 1.2
    min: 1.0
    description: "Minimum diversification ratio"
  
  min_effective_n:
    type: number
    default: 5
    min: 1
  
  enabled:
    type: boolean
    default: true

# Penalty function settings
penalty:
  multiplier:
    type: number
    default: 100
    description: "Penalty multiplier for violations"
  
  use_smooth_penalty:
    type: boolean
    default: false
  
  smooth_beta:
    type: number
    default: 10

# Filtering settings
filtering:
  correlation_threshold:
    type: number
    default: 0.85
  
  prefer_higher_score:
    type: boolean
    default: true
  
  use_clustering:
    type: boolean
    default: false
  
  max_cluster_size:
    type: integer
    default: 3

# Regime detection
regime_detection:
  enabled:
    type: boolean
    default: true
  
  window:
    type: integer
    default: 60
  
  thresholds:
    high: 0.8
    elevated: 0.6
    normal: 0.4
```

---

## 6. Screening Configuration

### 6.1 Full Schema

```yaml
# config/screening.yml

# Stage 1: Data Quality
data_quality:
  enabled:
    type: boolean
    default: true
  
  min_score:
    type: number
    default: 90
    min: 0
    max: 100
  
  max_stale_hours:
    type: integer
    default: 48
  
  min_bars:
    type: integer
    default: 100
  
  max_na_rate:
    type: number
    default: 0.10
    max: 1

# Stage 2: Liquidity
liquidity:
  enabled:
    type: boolean
    default: true
  
  min_volume:
    type: number
    default: 100000
    description: "Minimum daily dollar volume"
  
  min_market_cap:
    type: number
    default: 50000000
  
  max_spread:
    type: number
    default: 0.02
  
  skip_if_unavailable:
    type: boolean
    default: true
    description: "Pass through if liquidity data unavailable"

# Stage 3: Signal Strength
signal:
  enabled:
    type: boolean
    default: true
  
  min_score:
    type: number
    default: 50
    min: 0
    max: 100
  
  min_confidence:
    type: number
    default: 0.4
    min: 0
    max: 1
  
  require_expected_return:
    type: boolean
    default: true
  
  require_volatility:
    type: boolean
    default: true

# Stage 4: Correlation
correlation:
  enabled:
    type: boolean
    default: true
  
  max_pairwise:
    type: number
    default: 0.85
  
  prefer_higher_score:
    type: boolean
    default: true

# Stage 5: Ranking
ranking:
  max_candidates:
    type: integer
    default: 30
    min: 5
    max: 100
  
  weights:
    score: 0.30
    expected_return: 0.25
    confidence: 0.20
    risk_reward: 0.15
    direction_strength: 0.10

# Stage 6: Short Candidates
short:
  enabled:
    type: boolean
    default: true
  
  max_candidates:
    type: integer
    default: 10
  
  min_negative_return:
    type: number
    default: -0.05
  
  min_confidence:
    type: number
    default: 0.5
  
  strength_adjustments:
    downtrend: 0.02
    risk_off_regime: 0.03
    overbought: 0.01
```

---

## 7. Optimizer Configuration

### 7.1 Full Schema

```yaml
# config/optimizer.yml

# Objective settings
defaults:
  objective:
    type: string
    enum: [max_sharpe, min_variance, risk_parity, max_return, min_cvar, max_utility]
    default: max_sharpe
  
  risk_free_rate:
    type: number
    default: 0.05
  
  cvar_alpha:
    type: number
    default: 0.05
    description: "Alpha for CVaR (5% = 95% confidence)"
  
  risk_aversion:
    type: number
    default: 2.0
    description: "Lambda for mean-variance utility"

# Long/Short settings
long_short:
  enabled:
    type: boolean
    default: true
  
  gross_exposure:
    type: number
    default: 1.3
    min: 1.0
    max: 3.0
    description: "Target gross exposure (1.3 = 130%)"
  
  net_exposure_min:
    type: number
    default: 0.3
  
  net_exposure_max:
    type: number
    default: 1.0
  
  max_long:
    type: number
    default: 0.15
    description: "Maximum long position weight"
  
  max_short:
    type: number
    default: 0.10
    description: "Maximum short position weight"
  
  allow_short_non_attractive:
    type: boolean
    default: false
    description: "Allow shorting even without short signal"

# Position constraints
constraints:
  max_positions:
    type: integer
    default: 20
    min: 1
    max: 100
  
  min_position_weight:
    type: number
    default: 0.01
    description: "Minimum weight to include position"
  
  max_turnover:
    type: number
    default: 0.5
    description: "Maximum turnover constraint"

# Group constraints template
group_constraints:
  crypto:
    min_weight: 0.0
    max_weight: 0.25
    enabled: true
  
  miner:
    min_weight: 0.0
    max_weight: 0.40
    enabled: true
  
  gold:
    min_weight: 0.0
    max_weight: 0.20
    enabled: true
  
  etf:
    min_weight: 0.0
    max_weight: 0.25
    enabled: true
  
  cash:
    min_weight: 0.0
    max_weight: 0.50
    enabled: false

# Transaction costs
transaction_costs:
  buy_rate:
    type: number
    default: 0.001
    description: "Buy transaction cost (0.1%)"
  
  sell_rate:
    type: number
    default: 0.001
  
  borrow_rate:
    type: number
    default: 0.02
    description: "Annual borrow rate for shorts"

# Solver settings
solver:
  algorithm:
    type: string
    enum: [COBYLA, SLSQP, AUGLAG, DEoptim]
    default: COBYLA
  
  max_iterations:
    type: integer
    default: 3000
  
  tolerance:
    type: number
    default: 1.0e-6
  
  use_auglag:
    type: boolean
    default: false
    description: "Use augmented Lagrangian wrapper"
  
  multiple_starts:
    type: integer
    default: 1
    description: "Number of random starts"
```

---

## 8. Scenarios Configuration

### 8.1 Full Schema

```yaml
# config/scenarios.yml

# Scenario definitions
scenarios:
  btc_crash:
    name: "BTC Crash"
    probability: 0.10
    description: "Sharp crypto correction"
    shocks:
      crypto: -0.30
      miner: -0.45
      gold: 0.05
      silver: 0.03
      etf: -0.05
  
  btc_rally:
    name: "BTC Rally"
    probability: 0.25
    description: "Crypto breakout"
    shocks:
      crypto: 0.20
      miner: 0.35
      gold: -0.02
      silver: 0.01
      etf: 0.03
  
  base_case:
    name: "Base Case"
    probability: 0.40
    description: "Normal market conditions"
    shocks:
      crypto: 0.02
      miner: 0.03
      gold: 0.01
      silver: 0.01
      etf: 0.02
  
  stagflation:
    name: "Stagflation"
    probability: 0.15
    description: "High inflation, low growth"
    shocks:
      crypto: -0.15
      miner: -0.20
      gold: 0.15
      silver: 0.10
      etf: -0.10
  
  liquidity_crisis:
    name: "Liquidity Crisis"
    probability: 0.10
    description: "Market stress event"
    shocks:
      crypto: -0.40
      miner: -0.50
      gold: 0.10
      silver: 0.05
      etf: -0.20

# Default shock for undefined groups
default_shock: 0.0

# Scenario analysis settings
settings:
  use_vol_scaling:
    type: boolean
    default: true
    description: "Scale shocks by volatility"
  
  correlation_stress:
    type: number
    default: 0.3
    description: "Additional correlation in stress scenarios"
```

---

## 9. UI Configuration

### 9.1 Full Schema

```yaml
# config/ui.yml

# Default values for UI controls
defaults:
  capital: 100000
  objective: max_sharpe
  allow_short: true
  gross_exposure: 130
  net_exposure: [30, 100]
  max_positions: 15
  max_position_weight: 15
  max_short_weight: 10

# Slider ranges
slider_ranges:
  capital:
    min: 1000
    max: 10000000
    step: 1000
  
  exposure:
    min: 0
    max: 100
    step: 1
  
  gross_exposure:
    min: 100
    max: 200
    step: 10
  
  positions:
    min: 1
    max: 30
    step: 1

# Color scheme
colors:
  primary: "#2196F3"
  success: "#4CAF50"
  warning: "#FF9800"
  danger: "#f44336"
  info: "#00BCD4"
  
  groups:
    crypto: "#F7931A"
    miner: "#26A69A"
    gold: "#FFD700"
    silver: "#C0C0C0"
    etf: "#2196F3"
    cash: "#9E9E9E"

# Chart settings
charts:
  theme: dark
  background: transparent
  font_family: "system-ui"
  
  pie:
    hole: 0.4
    min_weight_to_show: 0.01
  
  bar:
    orientation: vertical
  
  efficient_frontier:
    n_points: 50

# Table settings
tables:
  page_length: 15
  dom: "Bfrtip"
  
# Performance
performance:
  debounce_ms: 300
  chart_lazy_load: true
```

---

## 10. Configuration Profiles

### 10.1 Profile Templates

```yaml
# config/profiles/conservative.yml
capital: 100000
long_short:
  enabled: false
  gross_exposure: 1.0
constraints:
  max_positions: 10
  max_long: 0.15
group_constraints:
  cash:
    min_weight: 0.20
    max_weight: 0.50
    enabled: true
correlation:
  max_avg_correlation: 0.4
  min_diversification_ratio: 1.4
```

```yaml
# config/profiles/aggressive.yml
capital: 100000
long_short:
  enabled: true
  gross_exposure: 1.5
  net_exposure_min: 0.5
  net_exposure_max: 1.2
constraints:
  max_positions: 25
  max_long: 0.20
  max_short: 0.15
group_constraints:
  crypto:
    max_weight: 0.35
  miner:
    max_weight: 0.50
```

```yaml
# config/profiles/market_neutral.yml
capital: 100000
long_short:
  enabled: true
  gross_exposure: 2.0
  net_exposure_min: -0.1
  net_exposure_max: 0.1
constraints:
  max_long: 0.10
  max_short: 0.10
```

---

## 11. Configuration Loading

### 11.1 Load Algorithm

```
ALGORITHM: load_config

INPUT: config_path, profile = NULL

1. Load default config (built-in)
   config = get_default_config()

2. Load file-based config
   IF file.exists(config_path):
     file_config = yaml::read_yaml(config_path)
     config = merge_config(config, file_config)

3. Apply profile if specified
   IF profile is not NULL:
     profile_path = "config/profiles/{profile}.yml"
     IF file.exists(profile_path):
       profile_config = yaml::read_yaml(profile_path)
       config = merge_config(config, profile_config)

4. Apply environment overrides
   env_config = load_env_config()
   config = merge_config(config, env_config)

5. Validate config
   validation = validate_config(config)
   IF !validation$valid:
     STOP with errors

6. RETURN config
```

### 11.2 Environment Variables

| Variable | Overrides |
|----------|-----------|
| `PO_CAPITAL` | capital |
| `PO_OBJECTIVE` | defaults.objective |
| `PO_LOG_LEVEL` | execution.log_level |
| `PO_OUTPUT_DIR` | execution.output_dir |

---

## 12. Validation Rules

| Config Path | Rule |
|-------------|------|
| signal_weights.* | Sum ≈ 1.0 |
| constraints.max_long | > constraints.min_position_weight |
| long_short.net_exposure_min | < net_exposure_max |
| long_short.gross_exposure | ≥ max(net_exposure_range) |
| group_constraints.*.min_weight | < max_weight |
| scenarios.*.probability | Sum = 1.0 |

---

## 13. File Structure

```
config/
├── pipeline.yml            # Main config
├── signal_stacking.yml
├── covariance.yml
├── correlation.yml
├── screening.yml
├── optimizer.yml
├── scenarios.yml
├── ui.yml
└── profiles/
    ├── conservative.yml
    ├── moderate.yml
    ├── aggressive.yml
    └── market_neutral.yml

R/portfolio/config/
├── load.R                  # load_config()
├── validate.R              # validate_config()
├── defaults.R              # get_default_config()
└── merge.R                 # merge_config()
```

---

*End of Configuration Schema TRS*
