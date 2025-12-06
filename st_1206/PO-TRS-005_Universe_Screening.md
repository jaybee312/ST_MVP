# Universe Screening Pipeline
## Technical Requirements Specification

**Document ID:** PO-TRS-005  
**Version:** 1.0  
**Component:** R/portfolio/screening/

---

## 1. Overview

### 1.1 Purpose

Screen the full investment universe through multiple filter stages to produce a focused set of long and short candidates suitable for portfolio optimization. The screening pipeline reduces noise, ensures data quality, removes redundant correlated assets, and identifies the highest-conviction opportunities.

### 1.2 Scope

| In Scope | Out of Scope |
|----------|--------------|
| Multi-stage filtering | Signal generation |
| Data quality checks | Portfolio optimization |
| Liquidity filtering | Trade execution |
| Signal strength filtering | Real-time screening |
| Correlation-based deduplication | |
| Short candidate identification | |
| Ranking and top-N selection | |

### 1.3 Pipeline Overview

```
Full Universe (100+)
    │
    ├─ Stage 1: Data Quality Filter
    │     └─ Score ≥ 90, Not stale
    │
    ├─ Stage 2: Liquidity Filter
    │     └─ Volume ≥ threshold, Market cap ≥ threshold
    │
    ├─ Stage 3: Signal Strength Filter
    │     └─ Score ≥ 50, Confidence ≥ 0.4
    │
    ├─ Stage 4: Correlation Filter
    │     └─ Remove lower-scored of highly correlated pairs
    │
    ├─ Stage 5: Rank & Select Top N
    │     └─ Select top candidates by composite score
    │
    └─ Stage 6: Short Candidate Identification
          └─ Identify assets attractive for shorting
```

---

## 2. Stage 1: Data Quality Filter

### 2.1 Purpose

Remove assets with insufficient or stale data that would produce unreliable signals.

### 2.2 Filter Criteria

| Criterion | Threshold | Rationale |
|-----------|-----------|-----------|
| Data quality score | ≥ 90 | Ensures sufficient bars, low NA rate |
| Data freshness | < 48 hours | Avoids stale data |
| Minimum bars | ≥ 100 | Enough history for analysis |
| NA rate | < 10% | Data completeness |

### 2.3 Algorithm

```
ALGORITHM: filter_by_data_quality

INPUT: candidates[], snapshot, config

1. passed = []
2. removed = []
3. removal_reasons = {}

4. FOR each symbol in candidates:
     quality = get_data_quality(snapshot, symbol)
     
     reasons = []
     
     IF quality.score < config.min_score:
       reasons.append("Low quality score: {quality.score}")
     
     IF quality.age_hours > config.max_stale_hours:
       reasons.append("Stale data: {quality.age_hours}h old")
     
     IF quality.n_bars < config.min_bars:
       reasons.append("Insufficient bars: {quality.n_bars}")
     
     IF quality.na_rate > config.max_na_rate:
       reasons.append("High NA rate: {quality.na_rate}%")
     
     IF length(reasons) == 0:
       passed.append(symbol)
     ELSE:
       removed.append(symbol)
       removal_reasons[symbol] = reasons

5. RETURN {
     passed: passed,
     removed: removed,
     removal_reasons: removal_reasons,
     n_passed: length(passed),
     n_removed: length(removed)
   }
```

### 2.4 Configuration

```yaml
data_quality:
  min_score: 90
  max_stale_hours: 48
  min_bars: 100
  max_na_rate: 0.10
```

---

## 3. Stage 2: Liquidity Filter

### 3.1 Purpose

Remove illiquid assets that would be difficult to trade or have unreliable price discovery.

### 3.2 Filter Criteria

| Criterion | Threshold | Rationale |
|-----------|-----------|-----------|
| Average daily volume ($) | ≥ $100K | Tradeable size |
| Market cap | ≥ $50M | Established asset |
| Bid-ask spread | < 2% | Reasonable transaction costs |

### 3.3 Algorithm

```
ALGORITHM: filter_by_liquidity

INPUT: candidates[], snapshot, config

1. passed = []
2. removed = []
3. removal_reasons = {}

4. FOR each symbol in candidates:
     liquidity = get_liquidity_metrics(snapshot, symbol)
     
     # Liquidity may not be available for all (crypto, metals)
     IF liquidity is NULL:
       # Pass through if no liquidity data (handled elsewhere)
       passed.append(symbol)
       CONTINUE
     
     reasons = []
     
     IF liquidity.avg_volume_usd < config.min_volume:
       reasons.append("Low volume: ${liquidity.avg_volume_usd}")
     
     IF liquidity.market_cap < config.min_market_cap:
       reasons.append("Low market cap: ${liquidity.market_cap}")
     
     IF liquidity.spread_pct > config.max_spread:
       reasons.append("Wide spread: {liquidity.spread_pct}%")
     
     IF length(reasons) == 0:
       passed.append(symbol)
     ELSE:
       removed.append(symbol)
       removal_reasons[symbol] = reasons

5. RETURN FilterResult
```

### 3.4 Liquidity Estimation

```
ALGORITHM: get_liquidity_metrics

INPUT: snapshot, symbol

1. price_data = snapshot.market_data[symbol]

2. IF price_data is NULL:
     RETURN NULL

3. # Average daily dollar volume (20-day)
   avg_volume = mean(price_data.volume[last 20 days])
   avg_price = mean(price_data.close[last 20 days])
   avg_volume_usd = avg_volume × avg_price

4. # Market cap (if available)
   market_cap = snapshot.fundamentals[symbol].market_cap OR NULL

5. # Spread estimation (from high-low if not available)
   spread_pct = mean((price_data.high - price_data.low) / price_data.close) × 0.5

6. RETURN {avg_volume_usd, market_cap, spread_pct}
```

### 3.5 Configuration

```yaml
liquidity:
  min_volume: 100000      # $100K daily
  min_market_cap: 50000000  # $50M
  max_spread: 0.02        # 2%
  skip_if_unavailable: true
```

---

## 4. Stage 3: Signal Strength Filter

### 4.1 Purpose

Remove assets without strong enough signals to justify inclusion in optimization.

### 4.2 Filter Criteria

| Criterion | Threshold | Rationale |
|-----------|-----------|-----------|
| Composite score | ≥ 50 | Above-average signal |
| Confidence | ≥ 0.4 | Reasonable certainty |
| Expected return | Defined | Has forecast |

### 4.3 Algorithm

```
ALGORITHM: filter_by_signal_strength

INPUT: candidates[], snapshot, config

1. passed = []
2. removed = []
3. removal_reasons = {}

4. FOR each symbol in candidates:
     combined_signal = get_combined_signal(snapshot, symbol)
     
     IF combined_signal is NULL:
       removed.append(symbol)
       removal_reasons[symbol] = ["No signal available"]
       CONTINUE
     
     reasons = []
     
     # Score threshold
     score = get_score(snapshot, symbol)
     IF score < config.min_score:
       reasons.append("Low score: {score}")
     
     # Confidence threshold
     IF combined_signal.confidence < config.min_confidence:
       reasons.append("Low confidence: {combined_signal.confidence}")
     
     # Expected return must exist
     IF is.na(combined_signal.expected_return):
       reasons.append("No expected return")
     
     IF length(reasons) == 0:
       passed.append(symbol)
     ELSE:
       removed.append(symbol)
       removal_reasons[symbol] = reasons

5. RETURN FilterResult
```

### 4.4 Configuration

```yaml
signal:
  min_score: 50
  min_confidence: 0.4
  require_expected_return: true
  require_volatility: true
```

---

## 5. Stage 4: Correlation Filter

### 5.1 Purpose

Remove one asset from each highly correlated pair to reduce redundancy and improve diversification.

### 5.2 Algorithm

```
ALGORITHM: filter_by_correlation

INPUT: candidates[], snapshot, config

1. # Get returns for all candidates
   returns = get_returns_for_symbols(snapshot, candidates)
   
   IF ncol(returns) < 2:
     RETURN {passed: candidates, removed: []}

2. # Calculate correlation matrix
   cor_matrix = cor(returns, use = "pairwise.complete.obs")

3. # Get scores for tie-breaking
   scores = get_scores_for_symbols(snapshot, candidates)

4. removed = []
   removal_reasons = {}

5. # Check all pairs
   FOR i = 1 to (length(candidates) - 1):
     FOR j = (i + 1) to length(candidates):
       sym_i = candidates[i]
       sym_j = candidates[j]
       
       # Skip if either already removed
       IF sym_i IN removed OR sym_j IN removed:
         CONTINUE
       
       correlation = abs(cor_matrix[i, j])
       
       IF correlation > config.max_correlation:
         # Remove lower-scored asset
         IF scores[sym_i] >= scores[sym_j]:
           removed.append(sym_j)
           removal_reasons[sym_j] = 
             "Correlated ({correlation:.2f}) with {sym_i} (higher score)"
         ELSE:
           removed.append(sym_i)
           removal_reasons[sym_i] = 
             "Correlated ({correlation:.2f}) with {sym_j} (higher score)"

6. passed = setdiff(candidates, removed)

7. # Calculate max remaining correlation
   IF length(passed) >= 2:
     remaining_cor = cor_matrix[passed, passed]
     max_remaining = max(abs(remaining_cor[upper.tri(remaining_cor)]))
   ELSE:
     max_remaining = NA

8. RETURN {
     passed: passed,
     removed: removed,
     removal_reasons: removal_reasons,
     n_pairs_found: length(removed),
     max_remaining_correlation: max_remaining
   }
```

### 5.3 Configuration

```yaml
correlation:
  max_pairwise: 0.85
  prefer_higher_score: true
  use_absolute: true
```

---

## 6. Stage 5: Rank & Select Top N

### 6.1 Purpose

Rank remaining candidates and select top N for optimization.

### 6.2 Ranking Algorithm

```
ALGORITHM: rank_candidates

INPUT: candidates[], snapshot, config

1. rankings = []

2. FOR each symbol in candidates:
     combined_signal = get_combined_signal(snapshot, symbol)
     score = get_score(snapshot, symbol)
     
     # Composite ranking score
     rank_score = calculate_rank_score(combined_signal, score, config.weights)
     
     rankings.append({
       symbol: symbol,
       rank_score: rank_score,
       score: score,
       expected_return: combined_signal.expected_return,
       confidence: combined_signal.confidence,
       direction: combined_signal.expected_return > 0 ? "long" : "short"
     })

3. # Sort by rank_score descending
   rankings = sort(rankings, by = rank_score, decreasing = TRUE)

4. # Assign ranks
   FOR i, r in enumerate(rankings):
     rankings[i].rank = i + 1

5. RETURN {
     rankings: rankings,
     top_n: rankings[1:min(config.max_candidates, length(rankings))]
   }
```

### 6.3 Rank Score Calculation

```
ALGORITHM: calculate_rank_score

INPUT: combined_signal, score, weights

1. components = {
     score: score / 100,
     expected_return: sigmoid(combined_signal.expected_return × 10),
     confidence: combined_signal.confidence,
     risk_reward: min(combined_signal.risk_reward / 5, 1),
     direction_strength: abs(combined_signal.direction_prob_up - 0.5) × 2
   }

2. rank_score = weighted_sum(components, weights)

3. RETURN rank_score

DEFAULT_WEIGHTS:
  score: 0.30
  expected_return: 0.25
  confidence: 0.20
  risk_reward: 0.15
  direction_strength: 0.10
```

### 6.4 Configuration

```yaml
ranking:
  max_candidates: 30
  weights:
    score: 0.30
    expected_return: 0.25
    confidence: 0.20
    risk_reward: 0.15
    direction_strength: 0.10
```

---

## 7. Stage 6: Short Candidate Identification

### 7.1 Purpose

Identify assets that are attractive for shorting based on negative expected returns and bearish signals.

### 7.2 Algorithm

```
ALGORITHM: identify_short_candidates

INPUT: universe[], snapshot, config

1. short_signals = []

2. FOR each symbol in universe:
     combined_signal = get_combined_signal(snapshot, symbol)
     
     IF combined_signal is NULL:
       CONTINUE
     
     # Check if attractive for shorting
     short_signal = combined_signal.short_signal
     
     IF short_signal.attractive:
       short_signals.append({
         symbol: symbol,
         expected_return: combined_signal.expected_return,
         strength: short_signal.strength,
         confidence: combined_signal.confidence,
         reasons: short_signal.reasons
       })

3. # Sort by short strength descending
   short_signals = sort(short_signals, by = strength, decreasing = TRUE)

4. # Take top N
   top_shorts = short_signals[1:min(config.max_candidates, length(short_signals))]

5. RETURN {
     symbols: map(top_shorts, x -> x.symbol),
     details: top_shorts,
     n_candidates: length(top_shorts)
   }
```

### 7.3 Short Attractiveness Criteria

| Criterion | Threshold | Weight |
|-----------|-----------|--------|
| Expected return | < -5% | Required |
| Confidence | > 0.5 | Required |
| Downtrend confirmed | TRUE | +0.02 strength |
| Risk-off/stress regime | TRUE | +0.03 strength |
| Overbought (RSI > 70) | TRUE | +0.01 strength |

### 7.4 Configuration

```yaml
short:
  max_candidates: 10
  min_negative_return: -0.05
  min_confidence: 0.5
  strength_adjustments:
    downtrend: 0.02
    risk_off_regime: 0.03
    overbought: 0.01
```

---

## 8. Main Screening Pipeline

### 8.1 Algorithm

```
ALGORITHM: screen_universe

INPUT: full_universe[], snapshot, config

1. LOG "Screening {length(full_universe)} assets..."

2. candidates = full_universe
3. screening_log = {}

4. # Stage 1: Data Quality
   stage1 = filter_by_data_quality(candidates, snapshot, config.data_quality)
   candidates = stage1.passed
   screening_log.data_quality = stage1
   LOG "Stage 1 (Data Quality): {length(candidates)} passed"

5. # Stage 2: Liquidity
   stage2 = filter_by_liquidity(candidates, snapshot, config.liquidity)
   candidates = stage2.passed
   screening_log.liquidity = stage2
   LOG "Stage 2 (Liquidity): {length(candidates)} passed"

6. # Stage 3: Signal Strength
   stage3 = filter_by_signal_strength(candidates, snapshot, config.signal)
   candidates = stage3.passed
   screening_log.signal_strength = stage3
   LOG "Stage 3 (Signal Strength): {length(candidates)} passed"

7. # Stage 4: Correlation
   stage4 = filter_by_correlation(candidates, snapshot, config.correlation)
   candidates = stage4.passed
   screening_log.correlation = stage4
   LOG "Stage 4 (Correlation): {length(candidates)} passed"

8. # Stage 5: Rank and Select
   IF length(candidates) > config.ranking.max_candidates:
     ranking = rank_candidates(candidates, snapshot, config.ranking)
     candidates = ranking.top_n
     screening_log.ranking = ranking
     LOG "Stage 5 (Top N): Selected {length(candidates)}"

9. # Stage 6: Short Candidates (from original universe, not filtered)
   short_candidates = identify_short_candidates(
     full_universe, snapshot, config.short
   )
   LOG "Stage 6 (Shorts): {length(short_candidates.symbols)} identified"

10. # Merge long and short candidates
    all_candidates = unique(c(candidates, short_candidates.symbols))

11. RETURN {
      long_candidates: candidates,
      short_candidates: short_candidates.symbols,
      all_candidates: all_candidates,
      screening_log: screening_log,
      config_used: config,
      screened_at: Sys.time()
    }
```

---

## 9. Data Structures

### 9.1 FilterResult

```yaml
FilterResult:
  type: object
  properties:
    passed:
      type: array
      items: {type: string}
    removed:
      type: array
      items: {type: string}
    removal_reasons:
      type: object
      additionalProperties:
        type: array
        items: {type: string}
    n_passed:
      type: integer
    n_removed:
      type: integer
```

### 9.2 ScreeningResult

```yaml
ScreeningResult:
  type: object
  properties:
    long_candidates:
      type: array
      items: {type: string}
    short_candidates:
      type: array
      items: {type: string}
    all_candidates:
      type: array
      items: {type: string}
    screening_log:
      type: object
      properties:
        data_quality: {$ref: '#/FilterResult'}
        liquidity: {$ref: '#/FilterResult'}
        signal_strength: {$ref: '#/FilterResult'}
        correlation: {$ref: '#/FilterResult'}
        ranking: {$ref: '#/RankingResult'}
    config_used:
      type: object
    screened_at:
      type: string
      format: datetime
```

### 9.3 RankingResult

```yaml
RankingResult:
  type: object
  properties:
    rankings:
      type: array
      items:
        type: object
        properties:
          symbol: {type: string}
          rank: {type: integer}
          rank_score: {type: number}
          score: {type: number}
          expected_return: {type: number}
          confidence: {type: number}
    top_n:
      type: array
      items: {type: string}
```

---

## 10. Configuration Schema

```yaml
# config/screening.yml

data_quality:
  min_score: 90
  max_stale_hours: 48
  min_bars: 100
  max_na_rate: 0.10

liquidity:
  min_volume: 100000
  min_market_cap: 50000000
  max_spread: 0.02
  skip_if_unavailable: true

signal:
  min_score: 50
  min_confidence: 0.4
  require_expected_return: true

correlation:
  max_pairwise: 0.85
  prefer_higher_score: true

ranking:
  max_candidates: 30
  weights:
    score: 0.30
    expected_return: 0.25
    confidence: 0.20
    risk_reward: 0.15
    direction_strength: 0.10

short:
  max_candidates: 10
  min_negative_return: -0.05
  min_confidence: 0.5
```

---

## 11. Function Specifications

### 11.1 screen_universe()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Main screening pipeline |
| **Input** | full_universe, snapshot, config |
| **Output** | ScreeningResult |
| **Performance** | < 5s for 100 assets |

### 11.2 filter_by_data_quality()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Filter by data quality metrics |
| **Input** | candidates, snapshot, config |
| **Output** | FilterResult |

### 11.3 filter_by_liquidity()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Filter by liquidity metrics |
| **Input** | candidates, snapshot, config |
| **Output** | FilterResult |

### 11.4 filter_by_signal_strength()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Filter by signal quality |
| **Input** | candidates, snapshot, config |
| **Output** | FilterResult |

### 11.5 filter_by_correlation()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Remove correlated redundant assets |
| **Input** | candidates, snapshot, config |
| **Output** | FilterResult with correlation info |

### 11.6 rank_candidates()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Rank and select top candidates |
| **Input** | candidates, snapshot, config |
| **Output** | RankingResult |

### 11.7 identify_short_candidates()

| Attribute | Value |
|-----------|-------|
| **Purpose** | Find attractive short opportunities |
| **Input** | universe, snapshot, config |
| **Output** | Short candidates list |

---

## 12. Test Cases

### 12.1 Unit Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| SCR-UT-001 | Data quality filter removes low score | Removed |
| SCR-UT-002 | Data quality filter passes high score | Passed |
| SCR-UT-003 | Liquidity filter removes low volume | Removed |
| SCR-UT-004 | Liquidity filter skips if unavailable | Passed |
| SCR-UT-005 | Signal filter removes low confidence | Removed |
| SCR-UT-006 | Correlation filter removes one of pair | One removed |
| SCR-UT-007 | Correlation filter keeps higher scored | Higher kept |
| SCR-UT-008 | Ranking orders by rank_score | Correctly ordered |
| SCR-UT-009 | Top N selection limits candidates | ≤ max_candidates |
| SCR-UT-010 | Short identification finds negatives | Negatives found |
| SCR-UT-011 | Full pipeline executes | Returns valid result |
| SCR-UT-012 | Empty universe handled | Empty result |

### 12.2 Integration Tests

| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| SCR-IT-001 | Screening → Optimizer | Optimizer receives valid candidates |
| SCR-IT-002 | Screening with real snapshot | Produces reasonable filtering |
| SCR-IT-003 | Logging completeness | All stages logged |

---

## 13. Acceptance Criteria

- [ ] All filter stages implemented
- [ ] Correlation filter correctly removes redundant assets
- [ ] Short candidates correctly identified
- [ ] Ranking produces ordered results
- [ ] Configuration-driven thresholds
- [ ] Comprehensive logging
- [ ] Performance: < 5s for 100 assets
- [ ] Unit test coverage > 85%
- [ ] Edge cases handled (empty, single asset)

---

## 14. File Structure

```
R/portfolio/screening/
├── pipeline.R              # screen_universe()
├── data_quality.R          # filter_by_data_quality()
├── liquidity.R             # filter_by_liquidity()
├── signal_strength.R       # filter_by_signal_strength()
├── correlation.R           # filter_by_correlation()
├── ranking.R               # rank_candidates()
├── short_candidates.R      # identify_short_candidates()
└── utils.R                 # Helper functions

config/
└── screening.yml

tests/testthat/
└── test-screening.R
```

---

*End of Universe Screening Pipeline TRS*
