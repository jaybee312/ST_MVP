# Covariance & Volatility Estimation
## Technical Requirements Specification

**Document ID:** PO-TRS-002  
**Version:** 1.0  
**Component:** R/portfolio/covariance/

---

## 1. Overview

### 1.1 Purpose

Estimate forward-looking covariance matrices that incorporate regime information, GARCH volatility forecasts, and correlation dynamics. The covariance matrix is critical for portfolio optimization risk calculations.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Sample covariance estimation | Signal generation |
| Shrinkage estimators (Ledoit-Wolf) | Portfolio optimization |
| EWMA covariance | Real-time updates |
| DCC-GARCH covariance | Intraday covariance |
| Regime-based adjustments | |
| Positive definiteness enforcement | |

### 1.3 Key Requirements

- Multiple estimation methods with configurable selection
- Regime-adjusted correlations (stress = higher correlation)
- Integration with GARCH volatility forecasts
- Always produce positive definite matrices
- Performance: < 500ms for 50-asset matrix

---

## 2. Estimation Methods

### 2.1 Method Comparison

| Method | Use Case | Pros | Cons |
|--------|----------|------|------|
| Sample | Baseline, sufficient data | Simple, unbiased | High variance, not PD guaranteed |
| Shrinkage | Default recommended | Lower variance, always PD | Bias toward target |
| EWMA | Recent dynamics matter | Adapts to changes | Exponential memory |
| DCC-GARCH | Time-varying correlations | Most sophisticated | Computationally expensive |
| Robust (MCD) | Outlier presence | Resistant to outliers | May discard valid data |

### 2.2 Method Selection Logic

```
ALGORITHM: select_covariance_method

INPUT: returns_matrix, regime, config

1. n_observations = nrow(returns_matrix)
2. n_assets = ncol(returns_matrix)

3. IF config.method is specified:
     RETURN config.method

4. IF regime.regime == "stress":
     RETURN "shrinkage"  # More stable in stress

5. IF n_observations < 2 × n_assets:
     RETURN "shrinkage"  # Insufficient data for sample

6. IF config.use_dcc AND n_assets <= 20:
     RETURN "dcc"  # Only for smaller universes

7. RETURN "shrinkage"  # Default
```

---

## 3. Sample Covariance

### 3.1 Specification

```
ALGORITHM: estimate_sample_covariance

INPUT: returns (T × N matrix)

1. Handle missing values:
   use = "pairwise.complete.obs"

2. Calculate:
   Σ = cov(returns, use = use)

3. Ensure positive definiteness:
   Σ = nearest_positive_definite(Σ)

4. RETURN Σ
```

### 3.2 Requirements

- REQ-COV-001: Handle NA values with pairwise deletion
- REQ-COV-002: Minimum 30 observations required
- REQ-COV-003: Return error if < 30 observations

---

## 4. Shrinkage Covariance (Ledoit-Wolf)

### 4.1 Specification

```
ALGORITHM: estimate_shrinkage_covariance

INPUT: returns (T × N matrix), target_type

1. Calculate sample covariance:
   S = cov(returns)

2. Construct shrinkage target:
   IF target_type == "constant_correlation":
     ρ_avg = mean of off-diagonal correlations
     F = constant correlation matrix with ρ_avg
     F = D × F × D  (where D = diag of std devs)
   ELSE IF target_type == "identity":
     F = mean(diag(S)) × I

3. Calculate optimal shrinkage intensity (Ledoit-Wolf formula):
   δ = ||S - F||² / ||S||²  # Simplified
   α = min(1, max(0, (1/n) × δ))

4. Shrunk estimator:
   Σ = (1 - α) × S + α × F

5. Ensure positive definiteness:
   Σ = nearest_positive_definite(Σ)

6. RETURN Σ, α (shrinkage intensity)
```

### 4.2 Shrinkage Targets

| Target | Formula | Use Case |
|--------|---------|----------|
| constant_correlation | All correlations = avg correlation | General use |
| identity | Diagonal with average variance | High noise environments |
| single_factor | Market factor model | When factor structure known |

### 4.3 Requirements

- REQ-COV-010: Default target = "constant_correlation"
- REQ-COV-011: Return shrinkage intensity for diagnostics
- REQ-COV-012: Intensity should be in [0, 1]

---

## 5. EWMA Covariance

### 5.1 Specification

```
ALGORITHM: estimate_ewma_covariance

INPUT: returns (T × N matrix), λ (decay factor, default 0.94)

1. Initialize with sample covariance of first 20 observations:
   Σ_t = cov(returns[1:20, ])

2. FOR t = 21 to T:
   r_t = returns[t, ]
   Σ_t = λ × Σ_{t-1} + (1 - λ) × r_t × r_t'

3. Ensure positive definiteness:
   Σ = nearest_positive_definite(Σ_T)

4. RETURN Σ
```

### 5.2 Lambda Selection

| λ Value | Half-Life (days) | Use Case |
|---------|------------------|----------|
| 0.94 | ~11 days | RiskMetrics standard |
| 0.97 | ~23 days | Slower adaptation |
| 0.90 | ~6 days | Fast adaptation |

### 5.3 Requirements

- REQ-COV-020: Default λ = 0.94
- REQ-COV-021: Allow configurable λ
- REQ-COV-022: Minimum 30 observations for initialization

---

## 6. DCC-GARCH Covariance

### 6.1 Specification

```
ALGORITHM: estimate_dcc_covariance

INPUT: returns (T × N matrix), forecast_horizon

DEPENDENCIES: rmgarch package

1. Specify univariate GARCH(1,1) for each asset:
   uspec = ugarchspec(
     variance.model = list(model = "sGARCH", garchOrder = c(1,1)),
     mean.model = list(armaOrder = c(0,0)),
     distribution = "std"
   )

2. Create multispec:
   mspec = multispec(replicate(N, uspec))

3. Specify DCC:
   dcc_spec = dccspec(
     uspec = mspec,
     dccOrder = c(1, 1),
     distribution = "mvt"
   )

4. Fit model:
   dcc_fit = dccfit(dcc_spec, data = returns)

5. Forecast:
   dcc_forecast = dccforecast(dcc_fit, n.ahead = forecast_horizon)

6. Extract forecasted covariance:
   Σ = rcov(dcc_forecast)[[1]][, , forecast_horizon]

7. RETURN Σ
```

### 6.2 Requirements

- REQ-COV-030: Optional dependency on rmgarch
- REQ-COV-031: Fallback to shrinkage if fitting fails
- REQ-COV-032: Maximum 30 assets for DCC (computational limit)
- REQ-COV-033: Cache fitted model for reuse

### 6.3 Fallback Behavior

```
IF dcc_fit fails:
  log_warning("DCC fitting failed, falling back to shrinkage")
  RETURN estimate_shrinkage_covariance(returns)
```

---

## 7. Robust Covariance (MCD)

### 7.1 Specification

```
ALGORITHM: estimate_robust_covariance

INPUT: returns (T × N matrix), alpha (subset proportion, default 0.75)

DEPENDENCIES: robustbase package

1. Fit Minimum Covariance Determinant:
   mcd = covMcd(returns, alpha = alpha)

2. Extract robust covariance:
   Σ = mcd$cov

3. Ensure positive definiteness:
   Σ = nearest_positive_definite(Σ)

4. RETURN Σ, mcd$raw.weights (outlier indicators)
```

### 7.2 Requirements

- REQ-COV-040: Default alpha = 0.75 (use 75% of data)
- REQ-COV-041: Return outlier weights for diagnostics
- REQ-COV-042: Fallback to shrinkage if MCD fails

---

## 8. Regime-Adjusted Covariance

### 8.1 Correlation Adjustment by Regime

| Regime | Correlation Adjustment | Rationale |
|--------|------------------------|-----------|
| risk_on | None (0) | Normal correlations |
| mixed | None (0) | Normal correlations |
| risk_off | +0.15 toward ±1 | Flight to quality, moderate stress |
| stress | +0.30 toward ±1 | Correlation spike in crisis |

### 8.2 Adjustment Algorithm

```
ALGORITHM: adjust_correlation_for_regime

INPUT: base_cor (N × N), regime, adjustment_factor

1. IF regime IN ["risk_on", "mixed"]:
     RETURN base_cor

2. adjusted_cor = base_cor.copy()

3. FOR i = 1 to N:
   FOR j = i+1 to N:
     sign = sign(base_cor[i,j])
     distance_from_one = 1 - abs(base_cor[i,j])
     adjustment = adjustment_factor × distance_from_one × sign
     adjusted_cor[i,j] = base_cor[i,j] + adjustment
     adjusted_cor[j,i] = adjusted_cor[i,j]

4. Clamp to [-1, 1]:
   adjusted_cor = pmax(pmin(adjusted_cor, 1), -1)

5. Keep diagonal = 1:
   diag(adjusted_cor) = 1

6. RETURN adjusted_cor
```

### 8.3 Volatility Adjustment by Regime

```
ALGORITHM: adjust_volatility_for_regime

INPUT: base_vols (N vector), regime

1. multiplier = regime_vol_multipliers[regime]
   # risk_on: 0.9, mixed: 1.0, risk_off: 1.3, stress: 2.0

2. adjusted_vols = base_vols × multiplier

3. RETURN adjusted_vols
```

### 8.4 Full Regime Adjustment

```
ALGORITHM: estimate_regime_covariance

INPUT: returns, regime, method

1. Estimate base covariance:
   base_cov = estimate_covariance(returns, method)

2. Extract components:
   base_vols = sqrt(diag(base_cov))
   base_cor = cov2cor(base_cov)

3. Adjust correlation:
   adj_factor = regime_correlation_adjustments[regime.regime]
   adjusted_cor = adjust_correlation_for_regime(base_cor, regime.regime, adj_factor)

4. Adjust volatility:
   adjusted_vols = adjust_volatility_for_regime(base_vols, regime.regime)

5. Reconstruct covariance:
   adjusted_cov = diag(adjusted_vols) × adjusted_cor × diag(adjusted_vols)

6. Ensure positive definiteness:
   adjusted_cov = nearest_positive_definite(adjusted_cov)

7. RETURN {
     cov_matrix: adjusted_cov,
     cor_matrix: adjusted_cor,
     volatilities: adjusted_vols,
     regime: regime.regime,
     vol_multiplier: multiplier,
     correlation_adjustment: adj_factor
   }
```

---

## 9. Positive Definiteness Enforcement

### 9.1 Algorithm

```
ALGORITHM: nearest_positive_definite

INPUT: mat (N × N matrix), tol (default 1e-8)

1. Compute eigendecomposition:
   eig = eigen(mat, symmetric = TRUE)

2. Replace negative eigenvalues:
   eig.values = pmax(eig.values, tol)

3. Reconstruct matrix:
   pd_mat = eig.vectors × diag(eig.values) × t(eig.vectors)

4. Symmetrize (handle numerical errors):
   pd_mat = (pd_mat + t(pd_mat)) / 2

5. RETURN pd_mat
```

### 9.2 Requirements

- REQ-COV-050: All returned matrices must be positive definite
- REQ-COV-051: Log warning if eigenvalue correction applied
- REQ-COV-052: Preserve matrix dimensions and row/column names

---

## 10. Integration with GARCH Volatility

### 10.1 Volatility Override

When GARCH forecasts are available, override diagonal elements:

```
ALGORITHM: apply_garch_volatilities

INPUT: cov_matrix, garch_forecasts (named vector)

1. cor_matrix = cov2cor(cov_matrix)

2. FOR each symbol in names(garch_forecasts):
   IF symbol in rownames(cov_matrix):
     idx = which(rownames(cov_matrix) == symbol)
     garch_vol = garch_forecasts[symbol]
     # Replace volatility in diagonal
     new_vols[idx] = garch_vol

3. Reconstruct covariance with new volatilities:
   new_cov = diag(new_vols) × cor_matrix × diag(new_vols)

4. RETURN new_cov
```

### 10.2 Requirements

- REQ-COV-060: GARCH vols override historical vols when available
- REQ-COV-061: Preserve correlation structure
- REQ-COV-062: Handle partial GARCH coverage (some symbols missing)

---

## 11. Data Structures

### 11.1 Covariance Result Object

```yaml
CovarianceResult:
  type: object
  properties:
    cov_matrix:
      type: matrix
      description: N × N positive definite covariance matrix
    cor_matrix:
      type: matrix
      description: N × N correlation matrix
    volatilities:
      type: array
      items: {type: number}
      description: Annualized volatilities
    method:
      type: string
      enum: [sample, shrinkage, ewma, dcc, robust]
    regime:
      type: string
      nullable: true
    vol_multiplier:
      type: number
    correlation_adjustment:
      type: number
    shrinkage_intensity:
      type: number
      nullable: true
    is_positive_definite:
      type: boolean
    eigenvalue_correction_applied:
      type: boolean
    estimation_time_ms:
      type: number
```

---

## 12. Configuration Schema

```yaml
# config/covariance.yml

default_method: shrinkage

methods:
  sample:
    min_observations: 30
    
  shrinkage:
    target: constant_correlation  # or identity
    
  ewma:
    lambda: 0.94
    initialization_window: 20
    
  dcc:
    max_assets: 30
    garch_order: [1, 1]
    dcc_order: [1, 1]
    distribution: mvt
    
  robust:
    alpha: 0.75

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

positive_definite:
  tolerance: 1.0e-8
  always_enforce: true
```

---

## 13. Function Specifications

### 13.1 estimate_covariance()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Main entry point for covariance estimation |
| **Input** | returns: matrix, method: string, config: list |
| **Output** | CovarianceResult object |
| **Performance** | < 200ms for sample/shrinkage, < 2s for DCC |

### 13.2 estimate_regime_covariance()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Estimate covariance with regime adjustments |
| **Input** | returns: matrix, regime: RegimeResult, method: string |
| **Output** | CovarianceResult with regime adjustments |
| **Performance** | < 300ms |

### 13.3 nearest_positive_definite()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Enforce positive definiteness |
| **Input** | mat: matrix, tol: number |
| **Output** | Positive definite matrix |
| **Performance** | < 50ms for 50×50 matrix |

### 13.4 apply_garch_volatilities()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Override diagonal with GARCH vol forecasts |
| **Input** | cov_matrix: matrix, garch_forecasts: named vector |
| **Output** | Updated covariance matrix |

---

## 14. Test Cases

### 14.1 Unit Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| COV-UT-001 | Sample covariance with clean data | Valid PD matrix |
| COV-UT-002 | Sample covariance with NAs | Handles pairwise deletion |
| COV-UT-003 | Shrinkage intensity in [0,1] | Valid intensity returned |
| COV-UT-004 | EWMA with λ=0.94 | Valid PD matrix |
| COV-UT-005 | DCC fitting (small universe) | Valid forecast matrix |
| COV-UT-006 | DCC fallback on failure | Returns shrinkage estimate |
| COV-UT-007 | Regime adjustment - stress | Correlations increased |
| COV-UT-008 | Regime vol multiplier - stress | Vols × 2.0 |
| COV-UT-009 | Nearest PD correction | All eigenvalues > 0 |
| COV-UT-010 | GARCH vol override | Diagonal matches GARCH |
| COV-UT-011 | Insufficient observations | Error raised |
| COV-UT-012 | Correlation matrix valid | All diagonals = 1, off-diag in [-1,1] |

### 14.2 Performance Tests

| Test ID | Description | Target |
|---------|-------------|--------|
| COV-PT-001 | Sample cov 50×50 | < 50ms |
| COV-PT-002 | Shrinkage cov 50×50 | < 100ms |
| COV-PT-003 | EWMA cov 50×50 | < 200ms |
| COV-PT-004 | DCC cov 20×20 | < 5s |
| COV-PT-005 | Nearest PD 100×100 | < 100ms |

---

## 15. Acceptance Criteria

- [ ] All five estimation methods implemented
- [ ] All returned matrices positive definite
- [ ] Regime adjustments correctly applied
- [ ] GARCH volatility integration working
- [ ] Fallback behavior on DCC failure
- [ ] Configuration-driven parameters
- [ ] Performance targets met
- [ ] Unit test coverage > 85%
- [ ] Handles edge cases (NAs, insufficient data)

---

## 16. File Structure

```
R/portfolio/covariance/
├── estimate.R              # Main estimate_covariance()
├── sample.R                # Sample covariance
├── shrinkage.R             # Ledoit-Wolf
├── ewma.R                  # EWMA
├── dcc.R                   # DCC-GARCH
├── robust.R                # MCD robust
├── regime_adjust.R         # Regime adjustments
├── positive_definite.R     # PD enforcement
├── garch_integration.R     # GARCH vol override
└── utils.R                 # cov2cor, etc.

config/
└── covariance.yml

tests/testthat/
└── test-covariance.R
```

---

*End of Covariance & Volatility Estimation TRS*
