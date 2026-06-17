# The Accountability Gap: Coupling DRep and Delegator Incentives in Cardano Governance

An independent research project exploring a coupled reward mechanism for Cardano's on-chain governance system. The mechanism ties DRep and delegator payouts to a single eligibility gate, so that one party's failure zeroes out both parties' income, creating an accountability loop that neither standalone incentive design produces.

## What this repo contains

- **paper/** — The research paper (markdown)
- **notebooks/** — Jupyter notebooks implementing the simulation
  - `00_hello_cadcad.ipynb` — Minimal cadCAD tutorial (start here if new to cadCAD)
  - `01_data_pipeline.ipynb` — Fetches DRep, proposal, and vote data from the Koios REST API
  - `02_stage1_eligibility.ipynb` — Stage 1 & 2: deterministic eligibility filter and parameter sweep across 36 configurations
- **data/** — Cached Koios data snapshot (epoch 637)
- **results/** — Output CSVs, charts, and simulation metadata

## Key findings (Stage 1 & 2)

Using a 6-epoch window (epochs 631–636) containing 29 governance actions:

| Funnel stage | Count | % of previous |
|---|---|---|
| DReps who voted on at least one action | 323 | — |
| DReps who voted on all 29 actions | 26 | 8.0% |
| DReps with rationale on every vote | 6 | 1.9% |
| Eligible after threshold (T=10M ADA) | 3 | — |

**The rationale requirement, not the size threshold, is the binding constraint on eligibility.**

Under the reference configuration (T=10M, s=0.30, B=500K ADA, D=60 epochs, c=0.5):
- 3 eligible DReps holding 9.68M ADA combined
- Delegator APR ≈ 8.8%
- DRep annual compensation ≈ 60,833 ADA each

## How to reproduce

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Run `notebooks/01_data_pipeline.ipynb` to fetch fresh data from Koios (or use the cached snapshot in `data/`), then run `notebooks/02_stage1_eligibility.ipynb` to execute the simulation.

## Data source

All on-chain data is fetched from the [Koios REST API](https://api.koios.rest). The snapshot in this repo was taken at epoch 637. Re-running notebook 01 will pull current data; results will shift as delegation and voting patterns evolve.

## Tools

- **cadCAD 0.5.3** — complex adaptive dynamics simulation framework
- **Python 3.14** — runtime
- **Koios API** — Cardano on-chain data

## Status

- [x] Stage 1: Deterministic eligibility replication
- [x] Stage 2: Static parameter sweep (36 configurations)
- [ ] Stage 3: Behavioral dynamics (delegator redelegation, DRep compliance response)

## License

This research is published for community review and discussion. The coupled mechanism is presented as a hypothesis to be tested, not a conclusion to be adopted.
