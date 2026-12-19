# Fundamental alpha and machine learning for US equities

Can five estimators improve on a fixed blend of fundamental changes and residual momentum? On 13,928 stock-date observations across 35 expanding-window evaluations, **no model passed the promotion rule**. XGBoost led the blend by 0.0119 in average rank IC. The paired 95% interval ran from −0.0398 to +0.0636.

![Model comparison](reports/ml_study/comparison.png)

## Research sequence

1. [Point-in-time coverage](reports/equity_v14/coverage/) and [v14 data gate](reports/equity_v14/REPORT.md). Missing historical membership and borrow data block the strategy backtest.
2. [Signal study](reports/predictability_b/) compares the inputs and fixed blend on previously inspected development data.
3. [Model study](reports/ml_study/) reports paired HAC uncertainty, Holm adjustment, turnover assumptions and annual stability. Each refit uses outcomes ending strictly before prediction.

## Reproduce the public results

Use Python 3.12. The tests and plots run from public aggregates. Full refits require licensed security mappings and price histories as described in the [model study](reports/ml_study/). The 2022–2024 observations are development evidence. No live orders are enabled.

```bash
python -m pip install -e '.[dev,data]' matplotlib
python -m pytest
python -m scripts.plot_predictability_b
python -m scripts.plot_ml_study
```

[Feature construction](features/fundamental_surprise_v14.py) · [Model code](scripts/ml_study.py) · [Original study protocol](docs/ML_C.md)

## Provenance

Extracted from [portfolio-statistical-arbitrage at e1ce9925a9](https://github.com/Joannahenrydi/portfolio-statistical-arbitrage/tree/e1ce9925a9795c0778a535e4f42b8a1f2d26ba5e). The original commit history and study dates remain there. This standalone release republishes that work.
