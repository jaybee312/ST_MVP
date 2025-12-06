# Signal Stacking Engine
## Technical Requirements Specification

**Document ID:** PO-TRS-001  
**Version:** 1.0  
**Component:** R/portfolio/signal_stacking/

---

## 1. Overview

### 1.1 Purpose

The Signal Stacking Engine aggregates all analytical signals from the trading system into unified expected return (μ) and volatility (σ) vectors suitable for portfolio optimization. This is the critical bridge between analysis and optimization.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Signal extraction from snapshot | Signal generation (handled by Phases 3-4) |
| Signal normalization and weighting | Portfolio optimization (separate TRS) |
| Expected return calculation | Trade execution |
| Volatility combination | Real-time streaming |
| Direction probability | Historical backtesting |
| Short signal identification | |

### 1.3 Dependencies

- Phase 3: Regime classification, cross-asset context, BTC TA, forecasting
- Phase 4: Miner rankings, beta calculations, scenario analysis
- Phase 5: Posture determination (for regime context)

---

## 2. Signal Sources

### 2.1 Available Signals Matrix

| Signal Source | Output Type | Update Frequency | Confidence Metric |
|---------------|-------------|------------------|-------------------|
| Time Series Forecast | Point + intervals | Daily/4H | dispersion, model agreement |
| GARCH Volatility | σ forecast | Daily | MAPE, confidence level (H/M/L) |
| Regime Classification | Probabilities | Daily/4H | regime_confidence (0-100) |
| Cross-Asset Context | Backdrop score | Daily/4H | signal strength |
| Miner/Asset Scores | 0-100 score | Daily | component breakdown |
| Technical Analysis | Trend + levels | Multi-timeframe | trend strength |
| Scenario Analysis | Expected values | Daily | probability weights |

### 2.2 Signal Extraction Requirements

#### REQ-SS-001: Time Series Forecast Extraction
```
INPUT: snapshot.forecasts[symbol]
OUTPUT: {
  point_return: float,      # Expected return at horizon
  lower_80: float,          # 80% CI lower bound
  upper_80: float,          # 80% CI upper bound
  confidence: enum,         # high/medium/low
  dispersion: float,        # Model disagreement (0-10 scale)
  direction_prob: {up: float, down: float}
}
CALCULATION:
  point_return = (forecast.point / current_price) - 1
  direction_prob.up = P(forecast > current_price) from distribution
```

#### REQ-SS-002: GARCH Volatility Extraction
```
INPUT: snapshot.garch_forecasts[symbol]
OUTPUT: {
  vol_forecast: float,      # Annualized volatility forecast
  vol_current: float,       # Current realized vol
  vol_trend: float,         # vol_forecast/vol_current - 1
  vol_percentile: float,    # Historical percentile (0-100)
  model_confidence: enum,   # H/M/L
  mape: float               # Model accuracy metric
}
```

#### REQ-SS-003: Regime Signal Extraction
```
INPUT: snapshot.regime
OUTPUT: {
  current_regime: enum,     # risk_on/mixed/risk_off/stress
  regime_confidence: float, # 0-1
  regime_probs: {
    risk_on: float,
    mixed: float,
    risk_off: float,
    stress: float
  },
  regime_return_adj: float, # Additive return adjustment
  regime_vol_mult: float    # Multiplicative vol adjustment
}
```

#### REQ-SS-004: Cross-Asset Signal Extraction
```
INPUT: snapshot.cross_asset
OUTPUT: {
  backdrop: enum,           # supportive/neutral/fighting
  backdrop_score: float,    # 0-1 (0.7=supportive, 0.5=neutral, 0.3=fighting)
  btc_spy_corr: float,
  btc_gold_corr: float,
  correlation_regime: enum  # high_corr/normal/decorrelated
}
```

#### REQ-SS-005: Score Signal Extraction
```
INPUT: snapshot.miner_rankings[symbol] OR snapshot.asset_scores[symbol]
OUTPUT: {
  total_score: float,       # 0-100
  normalized_score: float,  # 0-1
  risk_reward: float,       # R/R ratio
  expected_value: float,    # Expected return from scenarios
  beta: float,
  attractiveness: enum      # highly_attractive/attractive/neutral/unattractive
}
```

#### REQ-SS-006: Technical Signal Extraction
```
INPUT: snapshot.technical[symbol]
OUTPUT: {
  trend: enum,              # uptrend/downtrend/sideways
  trend_score: float,       # 0-1 (0.7=up, 0.3=down, 0.5=sideways)
  rsi: float,
  rsi_signal: float,        # 0-1 (oversold=0.7, overbought=0.3)
  vs_sma20: float,          # % distance from SMA20
  momentum_5d: float        # 5-day return %
}
```

---

## 3. Regime Sensitivity Matrix

### 3.1 Asset Class Detection

| Symbol Pattern | Asset Class |
|----------------|-------------|
| BTC*, ETH* | crypto |
| MARA, RIOT, CLSK, MSTR, COIN, etc. | miner |
| GLD, IAU, GOLD | gold |
| SLV, SILVER | silver |
| GDX, GDXJ | gold_miner |
| SPY, QQQ, XL* | etf |
| Default | other |

### 3.2 Return Adjustments by Regime

| Asset Class | Risk-On | Mixed | Risk-Off | Stress |
|-------------|---------|-------|----------|--------|
| crypto | +15% | +2% | -10% | -25% |
| miner | +25% | +3% | -18% | -35% |
| gold | -2% | +2% | +8% | +12% |
| silver | +3% | +1% | +5% | +8% |
| gold_miner | +5% | +2% | +10% | +15% |
| etf | +8% | +2% | -5% | -15% |
| other | +5% | +1% | -3% | -10% |

### 3.3 Volatility Multipliers by Regime

| Regime | Multiplier | Rationale |
|--------|------------|-----------|
| risk_on | 0.9 | Lower realized vol in bull markets |
| mixed | 1.0 | Baseline |
| risk_off | 1.3 | Elevated uncertainty |
| stress | 2.0 | Crisis vol expansion |

---

## 4. Signal Combination Algorithm

### 4.1 Expected Return Combination

#### 4.1.1 Component Weights (Default)

| Component | Weight | Adjustment Logic |
|-----------|--------|------------------|
| ts_forecast | 0.30 | Reduce by dispersion: w × (1 - dispersion/10) |
| score_ev | 0.25 | From miner/asset expected value |
| technical | 0.20 | Momentum-based contribution |
| cross_asset | 0.15 | Backdrop adjustment |
| regime_base | 0.10 | Base regime return |

#### 4.1.2 Combination Formula

```
ALGORITHM: combine_expected_returns

1. Initialize components = {}, weights = {}

2. FOR each signal source:
   IF signal exists AND is valid:
     components[source] = extract_return_component(signal)
     weights[source] = base_weight × confidence_adjustment

3. Normalize weights: weights = weights / sum(weights)

4. base_return = weighted_sum(components, weights)

5. regime_adjusted_return = base_return + regime_return_adjustment

6. RETURN regime_adjusted_return
```

#### 4.1.3 Component Extraction

| Source | Return Component Calculation |
|--------|------------------------------|
| ts_forecast | point_return directly |
| score_ev | expected_value / 100 |
| technical | momentum_5d / 100 × 4 (annualize) |
| cross_asset | (backdrop_score - 0.5) × 0.10 |

### 4.2 Volatility Combination

#### 4.2.1 Priority Order

```
1. GARCH forecast (if confidence H or M)
2. GARCH forecast blended with current (if confidence L)
3. Beta × market_vol proxy (fallback)
4. Historical volatility (last resort)
```

#### 4.2.2 Combination Logic

```
ALGORITHM: combine_volatility

1. IF garch.vol_forecast exists AND garch.confidence != 'L':
     vol = garch.vol_forecast
   ELSE IF garch exists AND garch.confidence == 'L':
     vol = 0.7 × garch.vol_forecast + 0.3 × garch.vol_current
   ELSE IF beta exists:
     vol = beta × MARKET_VOL_ASSUMPTION (0.20)
   ELSE:
     vol = historical_vol(returns, window=60)

2. Apply regime multiplier:
     vol = vol × regime_vol_multiplier

3. RETURN vol
```

### 4.3 Direction Probability

```
ALGORITHM: calculate_direction_probability

1. base_prob = ts_forecast.direction_prob.up (default 0.5)

2. IF technical.trend_score exists:
     prob = 0.7 × base_prob + 0.3 × technical.trend_score

3. Clamp to [0.05, 0.95]

4. RETURN {up: prob, down: 1 - prob}
```

### 4.4 Short Signal Identification

```
ALGORITHM: identify_short_signal

INPUT: combined_signals

1. attractive = FALSE
2. strength = 0
3. reasons = []

4. IF expected_return < -0.05 AND confidence > 0.5:
     attractive = TRUE
     strength = abs(expected_return)

5. IF expected_return < -0.10:
     reasons.append("Strong negative expected return")

6. IF technical.trend == "downtrend":
     reasons.append("Downtrend confirmed")
     strength += 0.02

7. IF regime IN ["risk_off", "stress"]:
     reasons.append("Risk-off/stress regime")
     strength += 0.03

8. RETURN {attractive, strength, reasons}
```

---

## 5. Data Structures

### 5.1 Asset Signals Object

```yaml
AssetSignals:
  type: object
  properties:
    symbol:
      type: string
    horizon:
      type: integer
      description: Investment horizon in days
    ts_forecast:
      type: object
      nullable: true
      properties:
        point_return: {type: number}
        lower_80: {type: number}
        upper_80: {type: number}
        confidence: {type: string, enum: [high, medium, low]}
        dispersion: {type: number}
        direction_prob: {type: object}
    garch:
      type: object
      nullable: true
      properties:
        vol_forecast: {type: number}
        vol_current: {type: number}
        vol_trend: {type: number}
        vol_percentile: {type: number}
        model_confidence: {type: string, enum: [H, M, L]}
        mape: {type: number}
    regime:
      type: object
      nullable: true
      properties:
        current_regime: {type: string}
        regime_confidence: {type: number}
        regime_probs: {type: object}
        regime_return_adj: {type: number}
        regime_vol_mult: {type: number}
    cross_asset:
      type: object
      nullable: true
    score:
      type: object
      nullable: true
    technical:
      type: object
      nullable: true
    extracted_at:
      type: string
      format: datetime
```

### 5.2 Combined Signal Object

```yaml
CombinedSignal:
  type: object
  properties:
    symbol:
      type: string
    expected_return:
      type: number
      description: Annualized expected return
    volatility:
      type: number
      description: Annualized volatility forecast
    direction_prob_up:
      type: number
      minimum: 0
      maximum: 1
    direction_prob_down:
      type: number
    confidence:
      type: number
      minimum: 0
      maximum: 1
    short_signal:
      type: object
      properties:
        attractive: {type: boolean}
        strength: {type: number}
        reasons: {type: array, items: {type: string}}
    return_components:
      type: object
      description: Breakdown of return sources
    return_weights:
      type: object
      description: Weights used for each component
    vol_source:
      type: string
      enum: [garch, beta_proxy, historical, none]
    raw_signals:
      type: object
      description: Original AssetSignals preserved
```

### 5.3 Signal Vectors Object

```yaml
SignalVectors:
  type: object
  description: Vectors ready for optimizer
  properties:
    mu:
      type: object
      additionalProperties:
        type: number
      description: Expected returns keyed by symbol
    sigma:
      type: object
      additionalProperties:
        type: number
      description: Volatilities keyed by symbol
    confidence:
      type: object
      additionalProperties:
        type: number
    short_attractive:
      type: object
      additionalProperties:
        type: boolean
    combined_signals:
      type: object
      additionalProperties:
        $ref: '#/CombinedSignal'
```

---

## 6. Configuration Schema

```yaml
# config/signal_stacking.yml

signal_weights:
  ts_forecast: 0.30
  score: 0.25
  technical: 0.20
  cross_asset: 0.15
  garch: 0.10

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
  # ... other asset classes

regime_vol_multipliers:
  risk_on: 0.9
  mixed: 1.0
  risk_off: 1.3
  stress: 2.0

short_signal:
  min_negative_return: -0.05
  min_confidence: 0.5
  strong_negative_threshold: -0.10

defaults:
  market_vol_assumption: 0.20
  historical_vol_window: 60
  direction_prob_clamp: [0.05, 0.95]
```

---

## 7. Function Specifications

### 7.1 extract_asset_signals()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Extract all available signals for a single asset |
| **Input** | symbol: string, snapshot: MarketSnapshot, horizon_days: integer (default 20) |
| **Output** | AssetSignals object |
| **Errors** | Returns partial object if some signals missing |
| **Performance** | < 50ms per asset |

### 7.2 combine_signals()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Combine extracted signals into unified expected return and volatility |
| **Input** | asset_signals: AssetSignals, weights: SignalWeights (optional) |
| **Output** | CombinedSignal object |
| **Errors** | Returns NA values if insufficient signals |
| **Performance** | < 10ms per asset |

### 7.3 build_signal_vectors()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Build μ and σ vectors for entire universe |
| **Input** | symbols: vector<string>, snapshot: MarketSnapshot, horizon_days: integer |
| **Output** | SignalVectors object |
| **Errors** | Logs warnings for failed symbols, continues processing |
| **Performance** | < 2s for 50 symbols |

### 7.4 get_regime_sensitivity()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Look up regime-based return and vol adjustments |
| **Input** | symbol: string, regime: string |
| **Output** | {return_adjustment: float, vol_multiplier: float} |
| **Errors** | Returns {0, 1} for unknown combinations |

---

## 8. Validation Rules

### 8.1 Input Validation

| Field | Validation |
|-------|------------|
| expected_return | Must be in [-1.0, 2.0] range (annualized) |
| volatility | Must be in [0.01, 3.0] range |
| confidence | Must be in [0, 1] |
| direction_prob | Must sum to 1.0 |

### 8.2 Output Validation

```
VALIDATION: validate_combined_signal

1. ASSERT expected_return IN [-1.0, 2.0]
2. ASSERT volatility IN [0.01, 3.0]
3. ASSERT confidence IN [0, 1]
4. ASSERT direction_prob_up + direction_prob_down ≈ 1.0
5. IF any assertion fails:
     log_warning("Signal validation failed for {symbol}")
     RETURN signal with NA values for invalid fields
```

---

## 9. Test Cases

### 9.1 Unit Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| SS-UT-001 | Extract signals with all sources present | All fields populated |
| SS-UT-002 | Extract signals with missing GARCH | vol_source = "beta_proxy" |
| SS-UT-003 | Extract signals with missing TS forecast | ts_forecast = NULL, other signals used |
| SS-UT-004 | Combine signals in risk_on regime | Positive regime adjustment applied |
| SS-UT-005 | Combine signals in stress regime | Negative return adj, 2x vol mult |
| SS-UT-006 | Short signal for negative expected return | attractive = TRUE |
| SS-UT-007 | Short signal for positive expected return | attractive = FALSE |
| SS-UT-008 | Build vectors for 50 symbols | Returns in < 2s, all symbols have values |
| SS-UT-009 | Weight normalization | Weights sum to 1.0 |
| SS-UT-010 | Direction probability clamping | Values in [0.05, 0.95] |

### 9.2 Integration Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| SS-IT-001 | Full snapshot → signal vectors | Valid μ, σ vectors for optimizer |
| SS-IT-002 | Signal vectors → optimizer | Optimizer accepts vectors without error |
| SS-IT-003 | Missing regime in snapshot | Falls back to "mixed" regime |
| SS-IT-004 | Empty miner rankings | Uses available signals only |

---

## 10. Acceptance Criteria

- [ ] All signal sources correctly extracted from snapshot
- [ ] Weight normalization produces weights summing to 1.0
- [ ] Regime adjustments correctly applied based on asset class
- [ ] GARCH volatility prioritized over fallbacks
- [ ] Short signals correctly identified for negative expected returns
- [ ] Performance: < 2s for 50-symbol universe
- [ ] All validation rules enforced
- [ ] Graceful degradation when signals missing
- [ ] Configuration-driven weights and thresholds
- [ ] Unit test coverage > 85%

---

## 11. File Structure

```
R/portfolio/signal_stacking/
├── extract_signals.R       # extract_asset_signals()
├── combine_signals.R       # combine_signals()
├── build_vectors.R         # build_signal_vectors()
├── regime_sensitivity.R    # get_regime_sensitivity(), asset class detection
└── config.R                # Load signal_stacking.yml

config/
└── signal_stacking.yml     # Configuration

tests/testthat/
└── test-signal-stacking.R  # All unit tests
```

---

*End of Signal Stacking Engine TRS*
