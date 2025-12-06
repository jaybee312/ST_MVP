# Long/Short Portfolio Optimizer
## Technical Requirements Specification

**Document ID:** PO-TRS-004  
**Version:** 1.0  
**Component:** R/portfolio/optimizer/

---

## 1. Overview

### 1.1 Purpose

Implement a portfolio optimizer that supports long and short positions with comprehensive constraints on gross exposure, net exposure, position limits, groups, and correlations.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Long/short position sizing | Trade execution |
| Multiple optimization objectives | Real-time rebalancing |
| Gross/net exposure constraints | Margin calculations |
| Group constraints | Borrowing costs |
| Position limits | Short availability |
| Turnover constraints | |
| Transaction cost modeling | |

### 1.3 Key Capabilities

| Capability | Description |
|------------|-------------|
| Long positions | 0 to +max_long per position |
| Short positions | -max_short to 0 per position |
| Gross exposure | Sum of absolute weights (can exceed 100%) |
| Net exposure | Sum of signed weights (net long/short bias) |
| Dollar neutrality | Net exposure = 0 (optional) |

---

## 2. Exposure Concepts

### 2.1 Exposure Definitions

```
GIVEN: weights w = [w_1, w_2, ..., w_N]

Long weights:    w_long = max(w, 0)
Short weights:   w_short = min(w, 0)

Long exposure:   L = Σw_long
Short exposure:  S = Σ|w_short|
Gross exposure:  G = L + S = Σ|w_i|
Net exposure:    N = L - S = Σw_i

EXAMPLE:
  weights = [0.4, 0.3, -0.2, -0.1]
  Long exposure = 0.7 (70%)
  Short exposure = 0.3 (30%)
  Gross exposure = 1.0 (100%)
  Net exposure = 0.4 (40% net long)
```

### 2.2 Common Configurations

| Strategy | Gross | Net Range | Description |
|----------|-------|-----------|-------------|
| Long only | 100% | 100% | Traditional |
| 130/30 | 160% | 100% | 130% long, 30% short |
| 150/50 | 200% | 100% | 150% long, 50% short |
| Market neutral | 200% | [-10%, 10%] | Equal long/short |
| Variable net | 130% | [30%, 100%] | Flexible net exposure |

---

## 3. Long/Short Portfolio Specification

### 3.1 Data Structure

```yaml
LongShortSpec:
  type: object
  properties:
    symbols:
      type: array
      items: {type: string}
    n_assets:
      type: integer
    returns:
      type: matrix
      description: Historical returns (T × N)
    expected_returns:
      type: object
      description: μ vector from signal stacking
    volatilities:
      type: object
      description: σ vector from signal stacking
    confidence:
      type: object
      description: Confidence per asset
    short_attractive:
      type: object
      description: Boolean flags for short candidates
    cov_matrix:
      type: matrix
    groups:
      type: object
      description: Asset to group mapping
    
    # Long/Short specific
    long_short:
      type: object
      properties:
        enabled:
          type: boolean
          default: true
        gross_exposure:
          type: number
          default: 1.3
          description: Target gross exposure (130%)
        net_exposure_min:
          type: number
          default: 0.3
          description: Minimum net exposure
        net_exposure_max:
          type: number
          default: 1.0
          description: Maximum net exposure
        max_long:
          type: number
          default: 0.15
          description: Max weight per long position
        max_short:
          type: number
          default: 0.10
          description: Max absolute weight per short position
    
    group_constraints:
      type: object
    correlation_constraints:
      type: object
```

### 3.2 Creating Long/Short Spec

```
ALGORITHM: new_long_short_spec

INPUT:
  symbols, returns, signal_vectors, 
  gross_exposure, net_exposure_range,
  max_long, max_short, group_assignments

1. Validate inputs:
   ASSERT length(symbols) == ncol(returns)
   ASSERT length(symbols) == length(signal_vectors.mu)
   ASSERT gross_exposure >= max(net_exposure_range)

2. Create spec:
   spec = {
     symbols: symbols,
     n_assets: length(symbols),
     returns: returns,
     expected_returns: signal_vectors.mu,
     volatilities: signal_vectors.sigma,
     confidence: signal_vectors.confidence,
     short_attractive: signal_vectors.short_attractive,
     cov_matrix: NULL,  # Estimated later
     groups: group_assignments,
     long_short: {
       enabled: TRUE,
       gross_exposure: gross_exposure,
       net_exposure_min: net_exposure_range[1],
       net_exposure_max: net_exposure_range[2],
       max_long: max_long,
       max_short: max_short
     },
     group_constraints: {},
     correlation_constraints: {}
   }

3. RETURN spec with class "long_short_spec"
```

---

## 4. Optimization Objectives

### 4.1 Available Objectives

| Objective | Formula | Use Case |
|-----------|---------|----------|
| max_sharpe | (μ_p - r_f) / σ_p | Risk-adjusted return |
| min_variance | σ_p² | Minimum risk |
| max_return | μ_p | Maximum expected return |
| max_info_ratio | (μ_p - μ_b) / TE | Active management |
| min_cvar | CVaR_α | Tail risk control |
| max_utility | μ_p - (λ/2)×σ_p² | Mean-variance utility |
| risk_parity | Σ(RC_i - RC_target)² | Equal risk contribution |

### 4.2 Objective Function Specifications

#### 4.2.1 Maximum Sharpe Ratio

```
ALGORITHM: objective_max_sharpe

INPUT: weights, μ, Σ, r_f = 0.05

1. port_return = Σ w_i × μ_i
2. port_var = w' × Σ × w
3. port_vol = sqrt(port_var)
4. sharpe = (port_return - r_f) / port_vol

RETURN: -sharpe  # Negate for minimization
```

#### 4.2.2 Minimum Variance

```
ALGORITHM: objective_min_variance

INPUT: weights, Σ

1. port_var = w' × Σ × w

RETURN: port_var
```

#### 4.2.3 Maximum Information Ratio

```
ALGORITHM: objective_max_info_ratio

INPUT: weights, μ, Σ, benchmark_weights

1. active_weights = weights - benchmark_weights
2. active_return = Σ active_w_i × μ_i
3. tracking_var = active_w' × Σ × active_w
4. tracking_error = sqrt(tracking_var)
5. info_ratio = active_return / tracking_error

RETURN: -info_ratio
```

#### 4.2.4 Minimum CVaR

```
ALGORITHM: objective_min_cvar

INPUT: weights, μ, Σ, α = 0.05

1. port_return = Σ w_i × μ_i
2. port_vol = sqrt(w' × Σ × w)

# Parametric CVaR for normal distribution
3. z_α = qnorm(α)  # ≈ -1.645 for α=0.05
4. φ_z = dnorm(z_α)
5. cvar = -(port_return + port_vol × φ_z / α)

RETURN: cvar

ALTERNATIVE (Historical):
1. portfolio_returns = returns × weights
2. sorted_returns = sort(portfolio_returns)
3. cutoff = floor(α × length(sorted_returns))
4. cvar = -mean(sorted_returns[1:cutoff])
```

#### 4.2.5 Risk Parity

```
ALGORITHM: objective_risk_parity

INPUT: weights, Σ, target_risk_budget = equal

1. port_vol = sqrt(w' × Σ × w)
2. marginal_risk = (Σ × w) / port_vol
3. risk_contribution = w × marginal_risk
4. risk_pct = risk_contribution / sum(abs(risk_contribution))

5. IF target_risk_budget is NULL:
     target = rep(1/n, n)  # Equal risk
   ELSE:
     target = target_risk_budget

6. objective = Σ(risk_pct - target)²

RETURN: objective
```

---

## 5. Constraints

### 5.1 Constraint Types

| Type | Implementation | Description |
|------|----------------|-------------|
| Box | Lower/upper bounds | Position limits |
| Gross exposure | Inequality | Σ|w| ≤ gross_target |
| Net exposure | Inequality | net_min ≤ Σw ≤ net_max |
| Group | Inequality | Group weight limits |
| Turnover | Inequality | Σ|w - w_current| ≤ max_turnover |
| Correlation | Penalty | Added to objective |

### 5.2 Constraint Function

```
ALGORITHM: long_short_constraints

INPUT: weights, spec

1. long_weights = pmax(weights, 0)
2. short_weights = pmin(weights, 0)
3. gross = sum(abs(weights))
4. net = sum(weights)

5. constraints = [
     # Gross exposure: gross ≤ target
     gross - spec.long_short.gross_exposure,
     
     # Net exposure lower: net ≥ min
     spec.long_short.net_exposure_min - net,
     
     # Net exposure upper: net ≤ max
     net - spec.long_short.net_exposure_max
   ]

6. # Group constraints
   FOR each group in spec.group_constraints:
     IF group.enabled:
       group_weight = sum(weights[spec.groups == group.name])
       constraints.append(group.min_weight - group_weight)  # min
       constraints.append(group_weight - group.max_weight)  # max

7. RETURN constraints  # All should be ≤ 0 for feasibility
```

### 5.3 Box Constraints

```
ALGORITHM: get_box_constraints

INPUT: spec

1. n = spec.n_assets
2. lower = rep(-spec.long_short.max_short, n)
3. upper = rep(spec.long_short.max_long, n)

4. # Optional: Restrict non-short-attractive to long-only
   FOR i in 1:n:
     IF NOT spec.short_attractive[i]:
       lower[i] = 0  # Cannot short

5. RETURN {lower, upper}
```

---

## 6. Optimization Algorithm

### 6.1 Main Optimization Function

```
ALGORITHM: optimize_long_short

INPUT: ls_spec, objective, benchmark_weights = NULL

1. Validate specification:
   validate_long_short_spec(ls_spec)

2. Ensure covariance estimated:
   IF ls_spec.cov_matrix is NULL:
     ls_spec.cov_matrix = estimate_covariance(ls_spec.returns)

3. Get objective function:
   obj_fn = get_objective_function(objective, ls_spec, benchmark_weights)

4. Add correlation penalty if enabled:
   IF ls_spec.correlation_constraints.enabled:
     base_obj = obj_fn
     obj_fn = function(w):
       RETURN base_obj(w) + correlation_penalty(w, ...)

5. Get box constraints:
   {lower, upper} = get_box_constraints(ls_spec)

6. Get inequality constraints:
   ineq_fn = function(w): long_short_constraints(w, ls_spec)

7. Initialize:
   x0 = rep(1/n, n)  # Equal weight start

8. Optimize:
   result = nloptr(
     x0 = x0,
     eval_f = obj_fn,
     lb = lower,
     ub = upper,
     eval_g_ineq = ineq_fn,
     opts = {
       algorithm = "NLOPT_LN_COBYLA",
       maxeval = 3000,
       xtol_rel = 1e-6
     }
   )

9. Extract and process result:
   weights = result.par
   names(weights) = ls_spec.symbols

10. Calculate metrics:
    metrics = calculate_long_short_metrics(weights, ls_spec)

11. RETURN optimization_result object
```

### 6.2 Alternative: Augmented Lagrangian

For tighter constraint satisfaction:

```
ALGORITHM: optimize_auglag

INPUT: ls_spec, objective

1. Use augmented Lagrangian:
   result = auglag(
     x0 = rep(1/n, n),
     fn = obj_fn,
     hin = ineq_fn,  # g(x) ≤ 0
     lower = lower,
     upper = upper,
     localsolver = "LBFGS"
   )

2. Process as above
```

### 6.3 Solver Selection

| Solver | Use Case | Pros | Cons |
|--------|----------|------|------|
| COBYLA | Default | Handles constraints | Slow for large N |
| SLSQP | Gradient available | Fast convergence | Needs gradients |
| DEoptim | Non-convex | Global search | Very slow |
| ROI/quadprog | Quadratic objective | Very fast | Limited objectives |

---

## 7. Long/Short Metrics

### 7.1 Metrics Calculation

```
ALGORITHM: calculate_long_short_metrics

INPUT: weights, ls_spec

1. Expected return:
   μ_p = sum(weights × ls_spec.expected_returns)

2. Volatility:
   σ_p = sqrt(weights' × ls_spec.cov_matrix × weights)

3. Sharpe ratio:
   sharpe = (μ_p - 0.05) / σ_p

4. Exposures:
   long_weights = pmax(weights, 0)
   short_weights = pmin(weights, 0)
   long_exposure = sum(long_weights)
   short_exposure = sum(abs(short_weights))
   gross_exposure = sum(abs(weights))
   net_exposure = sum(weights)

5. Position counts:
   n_long = sum(weights > 0.001)
   n_short = sum(weights < -0.001)

6. Correlation metrics:
   corr_metrics = calculate_correlation_metrics(weights, ...)

7. Historical metrics (from returns):
   port_returns = ls_spec.returns %*% weights
   max_dd = calculate_max_drawdown(port_returns)
   var_95 = quantile(port_returns, 0.05)
   cvar_95 = mean(port_returns[port_returns <= var_95])

8. RETURN {
     expected_return: μ_p × 100,
     volatility: σ_p × 100,
     sharpe_ratio: sharpe,
     long_exposure: long_exposure × 100,
     short_exposure: short_exposure × 100,
     gross_exposure: gross_exposure × 100,
     net_exposure: net_exposure × 100,
     n_long: n_long,
     n_short: n_short,
     max_drawdown: max_dd × 100,
     var_95: var_95 × 100,
     cvar_95: cvar_95 × 100,
     ...corr_metrics
   }
```

### 7.2 Separate Long/Short Positions

```
ALGORITHM: separate_long_short

INPUT: weights

1. long_positions = {}
   short_positions = {}
   neutral = {}

2. FOR each symbol, weight in weights:
     IF weight > 0.001:
       long_positions[symbol] = weight
     ELSE IF weight < -0.001:
       short_positions[symbol] = abs(weight)
     ELSE:
       neutral.append(symbol)

3. RETURN {
     long: {
       symbols: names(long_positions),
       weights: long_positions,
       total: sum(long_positions)
     },
     short: {
       symbols: names(short_positions),
       weights: short_positions,
       total: sum(short_positions)
     },
     neutral: {symbols: neutral}
   }
```

---

## 8. Turnover & Transaction Costs

### 8.1 Turnover Constraint

```
ALGORITHM: apply_turnover_constraint

INPUT: current_weights, target_weights, max_turnover

1. turnover = sum(abs(target_weights - current_weights)) / 2

2. IF turnover <= max_turnover:
     RETURN target_weights

3. # Scale change to meet constraint
   scale = max_turnover / turnover
   adjusted = current_weights + scale × (target_weights - current_weights)

4. # Renormalize to maintain net exposure
   current_net = sum(current_weights)
   adjusted = adjusted × (current_net / sum(adjusted))

5. RETURN adjusted
```

### 8.2 Transaction Cost Estimation

```
ALGORITHM: estimate_transaction_costs

INPUT: current_weights, target_weights, capital, costs

1. changes = target_weights - current_weights
2. dollar_changes = changes × capital

3. buys = pmax(dollar_changes, 0)
4. sells = abs(pmin(dollar_changes, 0))

5. buy_cost = sum(buys) × costs.buy_rate
6. sell_cost = sum(sells) × costs.sell_rate

7. # Short borrow cost (if increasing short)
   short_increase = pmax(-target_weights, 0) - pmax(-current_weights, 0)
   borrow_cost = sum(pmax(short_increase, 0)) × capital × costs.borrow_rate

8. total_cost = buy_cost + sell_cost + borrow_cost

9. RETURN {
     buy_costs: buy_cost,
     sell_costs: sell_cost,
     borrow_costs: borrow_cost,
     total_cost: total_cost,
     cost_pct: total_cost / capital × 100,
     turnover: sum(abs(changes)) / 2
   }
```

---

## 9. Data Structures

### 9.1 OptimizationResult

```yaml
OptimizationResult:
  type: object
  properties:
    weights:
      type: object
      additionalProperties: {type: number}
    objective_value:
      type: number
    objective_type:
      type: string
      enum: [max_sharpe, min_variance, max_return, 
             max_info_ratio, min_cvar, max_utility, risk_parity]
    constraints_satisfied:
      type: boolean
    solver_status:
      type: string
      enum: [optimal, suboptimal, failed]
    metrics:
      $ref: '#/LongShortMetrics'
    solve_time_ms:
      type: number
    timestamp:
      type: string
      format: datetime
```

### 9.2 LongShortMetrics

```yaml
LongShortMetrics:
  type: object
  properties:
    expected_return: {type: number}
    volatility: {type: number}
    sharpe_ratio: {type: number}
    sortino_ratio: {type: number}
    long_exposure: {type: number}
    short_exposure: {type: number}
    gross_exposure: {type: number}
    net_exposure: {type: number}
    n_long: {type: integer}
    n_short: {type: integer}
    max_drawdown: {type: number}
    var_95: {type: number}
    cvar_95: {type: number}
    avg_correlation: {type: number}
    diversification_ratio: {type: number}
    effective_positions: {type: number}
```

---

## 10. Configuration Schema

```yaml
# config/optimizer.yml

defaults:
  objective: max_sharpe
  risk_free_rate: 0.05
  cvar_alpha: 0.05
  risk_aversion: 2.0

long_short:
  enabled: true
  gross_exposure: 1.3
  net_exposure_min: 0.3
  net_exposure_max: 1.0
  max_long: 0.15
  max_short: 0.10
  allow_short_non_attractive: false

constraints:
  max_positions: 20
  max_turnover: 0.5

transaction_costs:
  buy_rate: 0.001
  sell_rate: 0.001
  borrow_rate: 0.02  # Annual borrow rate for shorts

solver:
  algorithm: COBYLA
  max_iterations: 3000
  tolerance: 1.0e-6
  use_auglag: false
```

---

## 11. Function Specifications

### 11.1 new_long_short_spec()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Create long/short portfolio specification |
| **Input** | symbols, returns, signal_vectors, exposure config |
| **Output** | LongShortSpec object |

### 11.2 optimize_long_short()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Run portfolio optimization |
| **Input** | ls_spec: LongShortSpec, objective: string |
| **Output** | OptimizationResult |
| **Performance** | < 5s for 30 assets |

### 11.3 calculate_long_short_metrics()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Calculate comprehensive portfolio metrics |
| **Input** | weights, ls_spec |
| **Output** | LongShortMetrics |

### 11.4 separate_long_short()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Split weights into long/short portfolios |
| **Input** | weights vector |
| **Output** | Long/short separation object |

---

## 12. Test Cases

### 12.1 Unit Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| OPT-UT-001 | Long-only optimization | All weights ≥ 0 |
| OPT-UT-002 | Long/short optimization | Some weights < 0 |
| OPT-UT-003 | Gross exposure constraint | Σ|w| ≤ target |
| OPT-UT-004 | Net exposure constraint | min ≤ Σw ≤ max |
| OPT-UT-005 | Position limits respected | -max_short ≤ w ≤ max_long |
| OPT-UT-006 | Max Sharpe objective | Sharpe ≥ equal weight Sharpe |
| OPT-UT-007 | Min variance objective | Variance minimized |
| OPT-UT-008 | Risk parity objective | Risk contributions ≈ equal |
| OPT-UT-009 | Group constraints | Group weights in bounds |
| OPT-UT-010 | Turnover constraint | Turnover ≤ max |
| OPT-UT-011 | Non-attractive shorts blocked | No short if short_attractive=FALSE |
| OPT-UT-012 | Transaction cost calculation | Costs calculated correctly |

### 12.2 Performance Tests

| Test ID | Description | Target |
|---------|-------------|--------|
| OPT-PT-001 | 30 assets, max_sharpe | < 3s |
| OPT-PT-002 | 50 assets, min_variance | < 5s |
| OPT-PT-003 | 20 assets, risk_parity | < 10s |
| OPT-PT-004 | Metrics calculation | < 100ms |

---

## 13. Acceptance Criteria

- [ ] All optimization objectives implemented
- [ ] Long/short positions correctly handled
- [ ] Gross/net exposure constraints satisfied
- [ ] Group constraints satisfied
- [ ] Position limits respected
- [ ] Correlation penalty integrated
- [ ] Turnover constraints implemented
- [ ] Transaction costs estimated
- [ ] Comprehensive metrics calculated
- [ ] Configuration-driven parameters
- [ ] Performance targets met
- [ ] Unit test coverage > 85%

---

## 14. File Structure

```
R/portfolio/optimizer/
├── spec.R                  # new_long_short_spec()
├── objectives.R            # Objective functions
├── constraints.R           # Constraint functions
├── optimize.R              # optimize_long_short()
├── metrics.R               # calculate_long_short_metrics()
├── turnover.R              # Turnover handling
├── transaction_costs.R     # Cost estimation
└── utils.R                 # separate_long_short(), etc.

config/
└── optimizer.yml

tests/testthat/
└── test-optimizer.R
```

---

*End of Long/Short Portfolio Optimizer TRS*
