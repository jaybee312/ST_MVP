# Correlation & Diversification Constraints
## Technical Requirements Specification

**Document ID:** PO-TRS-003  
**Version:** 1.0  
**Component:** R/portfolio/correlation/

---

## 1. Overview

### 1.1 Purpose

Implement correlation-aware portfolio construction with diversification targets. Ensure portfolios don't become overly concentrated in correlated assets, maintain minimum diversification ratios, and filter out redundant assets during universe screening.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Correlation metrics calculation | Covariance estimation (TRS-002) |
| Diversification ratio targeting | Signal generation |
| Correlation constraints in optimization | Portfolio execution |
| Correlation-based universe filtering | |
| Penalty functions for optimizer | |

### 1.3 Key Metrics

| Metric | Formula | Target Range |
|--------|---------|--------------|
| Average Correlation | Mean of upper-triangular ρ | < 0.5 |
| Weighted Average Correlation | Weight-product weighted mean | < 0.6 |
| Max Pairwise Correlation | max(abs(ρ_ij)) for i≠j | < 0.8 |
| Diversification Ratio | Σw_i×σ_i / σ_portfolio | > 1.2 |
| Effective N | 1 / Σw_i² | > 5 |

---

## 2. Correlation Metrics

### 2.1 Average Pairwise Correlation

```
ALGORITHM: calculate_average_correlation

INPUT: cor_matrix (N × N), weights (optional)

1. Extract upper triangular (excluding diagonal):
   upper_tri = cor_matrix[upper.tri(cor_matrix)]

2. IF weights is NULL:
     avg_corr = mean(upper_tri)
   ELSE:
     # Weighted by position sizes
     weight_products = outer(abs(weights), abs(weights))
     weighted_upper = cor_matrix × weight_products
     weighted_upper = weighted_upper[upper.tri(weighted_upper)]
     weight_upper = weight_products[upper.tri(weight_products)]
     avg_corr = sum(weighted_upper) / sum(weight_upper)

3. RETURN avg_corr
```

### 2.2 Diversification Ratio

```
ALGORITHM: calculate_diversification_ratio

INPUT: weights, cov_matrix

1. Get individual volatilities:
   σ_i = sqrt(diag(cov_matrix))

2. Calculate weighted average volatility:
   weighted_vol = Σ|w_i| × σ_i

3. Calculate portfolio volatility:
   portfolio_vol = sqrt(w' × Σ × w)

4. Diversification ratio:
   div_ratio = weighted_vol / portfolio_vol

5. RETURN div_ratio

INTERPRETATION:
  - div_ratio = 1: No diversification benefit (perfect correlation)
  - div_ratio > 1: Diversification reduces risk
  - div_ratio = √N: Maximum (zero correlation, equal weight)
```

### 2.3 Effective Number of Positions

```
ALGORITHM: calculate_effective_n

INPUT: weights

1. Herfindahl-Hirschman Index:
   HHI = Σw_i²

2. Effective N:
   eff_n = 1 / HHI

3. RETURN eff_n

INTERPRETATION:
  - Equal weight N assets: eff_n = N
  - Single position: eff_n = 1
  - Concentrated: eff_n << N
```

### 2.4 Complete Correlation Metrics

```
ALGORITHM: calculate_correlation_metrics

INPUT: weights, cor_matrix, cov_matrix

1. Filter to active positions:
   active_idx = which(abs(weights) > 0.001)
   IF length(active_idx) < 2:
     RETURN {all metrics = NA}

2. active_weights = weights[active_idx]
   active_cor = cor_matrix[active_idx, active_idx]
   active_cov = cov_matrix[active_idx, active_idx]

3. Calculate all metrics:
   avg_correlation = calculate_average_correlation(active_cor)
   weighted_avg_correlation = calculate_average_correlation(active_cor, active_weights)
   max_correlation = max(abs(active_cor[upper.tri(active_cor)]))
   diversification_ratio = calculate_diversification_ratio(active_weights, active_cov)
   effective_n = calculate_effective_n(active_weights)
   hhi = sum(active_weights^2)

4. RETURN {
     avg_correlation,
     weighted_avg_correlation,
     max_correlation,
     diversification_ratio,
     effective_positions: effective_n,
     herfindahl_index: hhi,
     n_active_positions: length(active_idx)
   }
```

---

## 3. Correlation Constraints

### 3.1 Constraint Types

| Constraint | Description | Implementation |
|------------|-------------|----------------|
| max_avg_correlation | Upper limit on average ρ | Penalty in objective |
| max_pairwise_correlation | No pair exceeds threshold | Universe filtering |
| min_diversification_ratio | Minimum DR | Penalty in objective |
| min_effective_n | Minimum effective positions | Penalty in objective |

### 3.2 Constraint Specification Object

```yaml
CorrelationConstraints:
  type: object
  properties:
    max_avg_correlation:
      type: number
      default: 0.5
      description: Maximum average pairwise correlation
    max_weighted_correlation:
      type: number
      default: 0.6
      description: Maximum weighted average correlation
    max_pairwise_correlation:
      type: number
      default: 0.85
      description: Filter threshold for screening
    min_diversification_ratio:
      type: number
      default: 1.2
      description: Minimum diversification ratio
    min_effective_n:
      type: number
      default: 5
      description: Minimum effective positions
    enabled:
      type: boolean
      default: true
```

### 3.3 Constraint Validation

```
ALGORITHM: validate_correlation_constraints

INPUT: constraints

VALIDATIONS:
1. max_avg_correlation IN [0, 1]
2. max_pairwise_correlation IN [0, 1]
3. min_diversification_ratio >= 1.0
4. min_effective_n >= 1

RETURN: {valid: boolean, errors: []}
```

---

## 4. Penalty Functions for Optimization

### 4.1 Correlation Penalty

```
ALGORITHM: correlation_penalty

INPUT: weights, cor_matrix, cov_matrix, constraints, penalty_mult

1. metrics = calculate_correlation_metrics(weights, cor_matrix, cov_matrix)

2. penalty = 0

3. IF constraints.max_avg_correlation is set:
     IF metrics.avg_correlation > constraints.max_avg_correlation:
       excess = metrics.avg_correlation - constraints.max_avg_correlation
       penalty += penalty_mult × excess²

4. IF constraints.max_weighted_correlation is set:
     IF metrics.weighted_avg_correlation > constraints.max_weighted_correlation:
       excess = metrics.weighted_avg_correlation - constraints.max_weighted_correlation
       penalty += penalty_mult × excess²

5. IF constraints.min_diversification_ratio is set:
     IF metrics.diversification_ratio < constraints.min_diversification_ratio:
       shortfall = constraints.min_diversification_ratio - metrics.diversification_ratio
       penalty += penalty_mult × shortfall²

6. IF constraints.min_effective_n is set:
     IF metrics.effective_positions < constraints.min_effective_n:
       shortfall = constraints.min_effective_n - metrics.effective_positions
       penalty += penalty_mult × shortfall²

7. RETURN penalty
```

### 4.2 Penalty Multiplier Selection

| Constraint Importance | Penalty Multiplier |
|-----------------------|-------------------|
| Hard constraint | 1000 |
| Strong preference | 100 |
| Moderate preference | 10 |
| Soft preference | 1 |

### 4.3 Gradient-Friendly Penalty (Optional)

For gradient-based optimizers, use smooth penalty:

```
smooth_penalty(x, limit, direction) =
  IF direction == "max":
    softplus(x - limit) = log(1 + exp(β × (x - limit))) / β
  ELSE:
    softplus(limit - x) = log(1 + exp(β × (limit - x))) / β

WHERE β = 10 (steepness parameter)
```

---

## 5. Universe Filtering by Correlation

### 5.1 Correlation Filter Algorithm

```
ALGORITHM: filter_by_correlation

INPUT: candidates[], snapshot, max_correlation, scores[]

PURPOSE: Remove one asset from each highly correlated pair

1. Get returns for candidates:
   returns = get_returns_for_symbols(snapshot, candidates)

2. Calculate correlation matrix:
   cor_matrix = cor(returns, use = "pairwise.complete.obs")

3. Initialize removed = []

4. FOR i = 1 to (length(candidates) - 1):
   FOR j = (i + 1) to length(candidates):
     sym_i = candidates[i]
     sym_j = candidates[j]
     
     # Skip if either already removed
     IF sym_i IN removed OR sym_j IN removed:
       CONTINUE
     
     # Check correlation
     IF abs(cor_matrix[i, j]) > max_correlation:
       # Keep higher-scored asset, remove lower
       IF scores[sym_i] >= scores[sym_j]:
         removed.append(sym_j)
       ELSE:
         removed.append(sym_i)

5. passed = setdiff(candidates, removed)

6. RETURN {
     passed: passed,
     removed: removed,
     n_pairs_found: length(removed),
     max_remaining_correlation: max(abs(cor_matrix[passed, passed]))
   }
```

### 5.2 Correlation Clustering (Optional Enhancement)

For large universes, use hierarchical clustering:

```
ALGORITHM: correlation_clustering

INPUT: cor_matrix, max_cluster_size

1. Convert correlation to distance:
   dist_matrix = sqrt(2 × (1 - cor_matrix))

2. Hierarchical clustering:
   hclust_result = hclust(dist_matrix, method = "ward.D2")

3. Cut tree to get clusters:
   clusters = cutree(hclust_result, h = cluster_threshold)

4. FOR each cluster:
   IF cluster_size > max_cluster_size:
     # Keep top max_cluster_size by score
     cluster_assets = assets_in_cluster
     sorted_by_score = sort(cluster_assets, by = scores, decreasing = TRUE)
     keep = sorted_by_score[1:max_cluster_size]
     remove = setdiff(cluster_assets, keep)

5. RETURN clusters, removed
```

---

## 6. Diversification-Aware Optimization

### 6.1 Maximum Diversification Objective

```
ALGORITHM: optimize_max_diversification

INPUT: port_spec

OBJECTIVE: Maximize diversification ratio

1. objective_fn = function(weights):
     σ_i = sqrt(diag(port_spec.cov_matrix))
     weighted_vol = sum(abs(weights) × σ_i)
     portfolio_vol = sqrt(weights' × Σ × weights)
     div_ratio = weighted_vol / portfolio_vol
     RETURN -div_ratio  # Negate for minimization

2. Add return constraint (optional):
     target_return = port_spec.target_return
     return_constraint = function(weights):
       RETURN sum(weights × μ) - target_return

3. Optimize with constraints

4. RETURN weights
```

### 6.2 Risk Parity with Correlation Awareness

```
ALGORITHM: optimize_risk_parity

INPUT: port_spec, target_risk_budget (default = equal)

OBJECTIVE: Equalize risk contributions

1. risk_contribution = function(weights, Σ):
     portfolio_vol = sqrt(weights' × Σ × weights)
     marginal_risk = (Σ × weights) / portfolio_vol
     risk_contrib = weights × marginal_risk
     RETURN risk_contrib / sum(risk_contrib)

2. objective_fn = function(weights):
     rc = risk_contribution(weights, port_spec.cov_matrix)
     # Sum of squared deviations from target
     RETURN sum((rc - target_risk_budget)²)

3. Optimize subject to:
     - sum(weights) = 1
     - weights >= 0 (or allow short)

4. RETURN weights
```

---

## 7. Correlation Regime Detection

### 7.1 Rolling Correlation Analysis

```
ALGORITHM: detect_correlation_regime

INPUT: returns, window = 60

1. Calculate rolling average correlation:
   FOR t = window to nrow(returns):
     window_returns = returns[(t-window+1):t, ]
     cor_t = cor(window_returns)
     avg_cor[t] = mean(cor_t[upper.tri(cor_t)])

2. Calculate percentile of current correlation:
   current_cor = avg_cor[length(avg_cor)]
   percentile = rank(current_cor) / length(avg_cor)

3. Classify regime:
   IF percentile > 0.8:
     regime = "high_correlation"
   ELSE IF percentile > 0.6:
     regime = "elevated_correlation"
   ELSE IF percentile > 0.4:
     regime = "normal_correlation"
   ELSE:
     regime = "low_correlation"

4. RETURN {
     current_avg_correlation: current_cor,
     correlation_percentile: percentile,
     correlation_regime: regime,
     rolling_correlation: avg_cor
   }
```

### 7.2 Correlation Regime Implications

| Regime | Diversification Impact | Recommended Action |
|--------|------------------------|-------------------|
| high_correlation | Diversification benefit reduced | Increase cash, fewer positions |
| elevated_correlation | Moderate benefit | Normal allocation |
| normal_correlation | Good diversification | Full allocation |
| low_correlation | Maximum diversification | Increase positions |

---

## 8. Data Structures

### 8.1 CorrelationMetrics

```yaml
CorrelationMetrics:
  type: object
  properties:
    avg_correlation:
      type: number
      nullable: true
    weighted_avg_correlation:
      type: number
      nullable: true
    max_correlation:
      type: number
      nullable: true
    diversification_ratio:
      type: number
      nullable: true
    effective_positions:
      type: number
      nullable: true
    herfindahl_index:
      type: number
      nullable: true
    n_active_positions:
      type: integer
```

### 8.2 CorrelationFilterResult

```yaml
CorrelationFilterResult:
  type: object
  properties:
    passed:
      type: array
      items: {type: string}
    removed:
      type: array
      items: {type: string}
    n_pairs_found:
      type: integer
    removal_reasons:
      type: object
      additionalProperties:
        type: string
    max_remaining_correlation:
      type: number
```

---

## 9. Configuration Schema

```yaml
# config/correlation.yml

constraints:
  max_avg_correlation: 0.5
  max_weighted_correlation: 0.6
  max_pairwise_correlation: 0.85
  min_diversification_ratio: 1.2
  min_effective_n: 5
  enabled: true

penalty:
  multiplier: 100
  use_smooth_penalty: false
  smooth_beta: 10

filtering:
  correlation_threshold: 0.85
  prefer_higher_score: true
  use_clustering: false
  max_cluster_size: 3

regime_detection:
  window: 60
  high_threshold: 0.8
  elevated_threshold: 0.6
  normal_threshold: 0.4
```

---

## 10. Function Specifications

### 10.1 calculate_correlation_metrics()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Calculate all correlation and diversification metrics |
| **Input** | weights: vector, cor_matrix: matrix, cov_matrix: matrix |
| **Output** | CorrelationMetrics object |
| **Performance** | < 10ms |

### 10.2 correlation_penalty()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Calculate penalty for correlation constraint violations |
| **Input** | weights, cor_matrix, cov_matrix, constraints, penalty_mult |
| **Output** | Numeric penalty value |
| **Usage** | Added to optimization objective |

### 10.3 filter_by_correlation()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Remove redundant correlated assets from universe |
| **Input** | candidates, snapshot, max_correlation, scores |
| **Output** | CorrelationFilterResult |
| **Performance** | < 500ms for 100 candidates |

### 10.4 detect_correlation_regime()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Classify current correlation environment |
| **Input** | returns, window |
| **Output** | Correlation regime classification |

---

## 11. Test Cases

### 11.1 Unit Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| COR-UT-001 | Avg correlation of identity matrix | 0 |
| COR-UT-002 | Avg correlation of all-ones matrix | 1 |
| COR-UT-003 | Diversification ratio equal weight uncorrelated | √N |
| COR-UT-004 | Diversification ratio perfectly correlated | 1 |
| COR-UT-005 | Effective N equal weights | N |
| COR-UT-006 | Effective N single position | 1 |
| COR-UT-007 | Filter removes one of correlated pair | Lower score removed |
| COR-UT-008 | Filter preserves uncorrelated assets | All passed |
| COR-UT-009 | Penalty = 0 when constraints satisfied | penalty = 0 |
| COR-UT-010 | Penalty > 0 when constraint violated | penalty > 0 |
| COR-UT-011 | Metrics handle single position | Returns NA appropriately |
| COR-UT-012 | Metrics handle zero weights | Filters correctly |

### 11.2 Integration Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| COR-IT-001 | Filter → Optimizer | Optimizer receives uncorrelated candidates |
| COR-IT-002 | Penalty in optimization | Constraint approximately satisfied |
| COR-IT-003 | Max diversification objective | DR > 1.2 |

---

## 12. Acceptance Criteria

- [ ] All correlation metrics correctly calculated
- [ ] Diversification ratio ≥ 1.0 always
- [ ] Correlation filter removes lower-scored of pair
- [ ] Penalty function correctly penalizes violations
- [ ] Constraints configurable via YAML
- [ ] Performance: < 10ms for metric calculation
- [ ] Performance: < 500ms for universe filtering
- [ ] Unit test coverage > 85%
- [ ] Edge cases handled (single position, all zeros)

---

## 13. File Structure

```
R/portfolio/correlation/
├── metrics.R               # calculate_correlation_metrics()
├── constraints.R           # Constraint specification
├── penalty.R               # correlation_penalty()
├── filter.R                # filter_by_correlation()
├── clustering.R            # Optional clustering
├── regime.R                # detect_correlation_regime()
└── diversification.R       # optimize_max_diversification()

config/
└── correlation.yml

tests/testthat/
└── test-correlation.R
```

---

*End of Correlation & Diversification Constraints TRS*
