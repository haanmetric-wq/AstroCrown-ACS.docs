---
title: AI_CONTINUE
version: 1.0.0
date: 2025-09-03
summary: One-page onboarding for any AI to continue the AstroCrown ACS Monte Carlo work without prior chat history.
links:
  config_dir: https://github.com/haanmetric-wq/astroCrown-ACS.data/tree/main/config
  results_dir: https://github.com/haanmetric-wq/astroCrown-ACS.results
  governance_dir: https://github.com/haanmetric-wq/astroCrown-ACS.governance
  core_dir: https://github.com/haanmetric-wq/astroCrown-ACS.core
  docs_dir: https://github.com/haanmetric-wq/astroCrown-ACS.docs/tree/main/docs
keywords: [AstroCrown, ACROWN, ACS, Monte Carlo, Space Empire, anti-crash, reserve, floor, roof, corridor, tax, seigniorage, BTC, ETH, PAXG, USDC, dry market]
---

# AI_CONTINUE

## Mission and scope
- **Purpose:** Discover (not assume) the optimal Anti-Crash System (ACS) parameters that keep crash risk low, floor growth steady, and liquidity healthy while funding Space Empire projects, UBI, and operations.
- **Tokens:** AstroCrown (ACROWN, multi-asset) and four mirrored single-asset systems:
  - AstroCrownBTC (reserve in BTC)
  - AstroCrownETH (reserve in ETH)
  - AstroCrownGOLD (reserve in PAXG)
  - AstroCrownUSD (reserve in USDC)
- **Floor:** Sum of reserve values / circulating supply; **Roof:** Floor × (1 + X), with X fixed as a % margin.

## Invariants (non-negotiable)
- **Release guards:** P_release ≥ F/α_rebuy and Floor×(1+δ_min) ≤ P_release ≤ Floor×(1+X); also P_release > market at release time.
- **Corridor feasibility:** M ≥ (1 − A)/A.
- **LCR:** At floor, reserves can instantly rebuy 100% of tokens at/under floor.
- **Tax flow:** Tax collected in native token, resold for reserve asset, 100% to rebuy wallet (no new supply).

## Discoverable parameters (estimated via Monte Carlo)
- **Crash threshold band** C; **Corridor margin** X; **Allocation split** (α_rebuy, α_project, α_admin); **Tax rate** τ + elasticity model; **Min release margin** δ_min; **Dry-market thresholds** (depth/spread/volume/TVL + confirm time); **Governance guardrails** (gain caps/step limits); **Reserve yield/costs** per asset (ETH staking, USDC carry, PAXG storage, depeg/slashing risks).

## Models and scenarios
- **Stochastic models:** Jump-Diffusion, GARCH(1,1), Regime-Switching.
- **Scenarios:** Baseline, black swans, asset-specific shocks, oracle anomalies, adversarial trading, dry-market liquidity droughts.

## Outputs and selection
- **Gate on safety:** Crash probability upper 95% bound ≤ ε; LCR non-violation; no governance oscillation; no reserve-drain breach.
- **Score survivors:** Growth (0.6), Resilience (0.4). Publish full surfaces, not just winners.
- **Selection rule (choose one, preregister):** Robust satisfaction across crash band; Minimax regret; Bayesian model averaging.

## Where to continue
- **Read first:** docs/preface_v1.0.0.md
- **Then:** docs/methodology/ (if present) → data/config/ (select a broad sweep) → core/ (run pipeline) → results/ (publish run manifest, seeds, surfaces).
- **If missing:** create data/config/baseline.yaml and link it in docs/preface_v1.0.0.meta.json (field: related_configs).

## Next suggested actions
- Confirm the selection rule to preregister.
- Commit baseline config ranges (crash band, X, α, τ, δ_min, liquidity thresholds).
- Prepare first coarse sweep manifest (paths per config, horizons, models).
