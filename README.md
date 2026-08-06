# Quantum Portfolio Co-Pilot — WISER × Vanguard Challenge 2026

A quantum–classical prototype for **Multi-Asset Portfolio Construction**. We
formulate asset selection as a QUBO, solve it with three QAOA variants
(CVaR-QAOA, warm-start QAOA, and standard QAOA), and benchmark every result
against a **verified exact optimum** and classical baselines. An interactive
"portfolio co-pilot" exposes tunable investment goals and explains why each
recommended allocation satisfies its constraints.

> **Data note.** All data is synthetic and randomly generated. No Vanguard,
> proprietary, or personally identifiable data is used, per the challenge rules.

---

## Deliverable checklist (Portfolio track)

| # | Vanguard deliverable | Where it lives |
|---|----------------------|----------------|
| 1 | Mathematical formulation (binary vars, linear constraints, quadratic objective) | §2, Cell 4 |
| 2 | Derive a quantum-compatible cost function (QUBO) | §2, Cells 4 & 6 |
| 3 | Synthetic asset data: return, volatility, correlation, cost | §3, Cell 3 |
| 4 | Baseline mean-variance optimizer + constraints + penalties | §2 & §4, Cells 4–5 |
| 5 | Expose tunable goals (growth / risk / cost sensitivity) | §4, Cells 4 & 8 |
| 6 | Compare outputs: risk, return, cost, breaches, explainability | §4, Cell 7 |
| 7 | Validate with a classical optimization routine | §4, Cell 5 (brute force + simulated annealing) |
| 8 | Presentation + working prototype demo | slides + Cell 9 |
| 9 | Portfolio co-pilot: allocation, trade-offs, why constraints hold | §5, Cell 9 |
| 10 | Best risk-adjusted outcome with **zero hard-constraint breaches** | §4, `constraint_ok` column |

---

## 1. Problem

Select a subset of `N` assets that balances **expected return** against
**risk (variance)** while respecting a hard **cardinality constraint** (hold
exactly `K` assets). This is a combinatorial problem: the number of candidate
portfolios grows as `2^N`, which motivates a quantum-optimization formulation.

## 2. Mathematical formulation (the core deliverable)

Binary decision variable `x_i ∈ {0,1}` = "include asset *i*". We minimize:

```
C(x) = q · xᵀ Σ x   −   μᵀ x   +   P · ( Σ_i x_i − K )²
        (risk)          (return)      (cardinality penalty)
```

- `μ` — expected returns (vector)
- `Σ` — covariance matrix (risk)
- `q` — risk-aversion weight (**tunable goal**: low `q` chases return, high `q` cuts risk)
- `P` — penalty weight enforcing "pick exactly `K`"; must exceed the largest
  achievable return gain so no solution ever profits from breaching the constraint.

### Reduction to a QUBO

Using `x_i² = x_i` for binaries, expand the penalty:

```
(Σ x_i − K)² = Σ_i x_i  +  2 Σ_{i<j} x_i x_j  −  2K Σ_i x_i  +  K²
```

Collecting terms gives a symmetric QUBO matrix `Q` with constant `offset`:

```
Q_ii  = q·Σ_ii  −  μ_i  +  P·(1 − 2K)          (diagonal / linear terms)
Q_ij  = q·Σ_ij  +  P            (i ≠ j)        (off-diagonal / quadratic terms)
offset = P·K²
```

so that `C(x) = xᵀ Q x + offset`. This QUBO is directly mappable to an Ising
Hamiltonian for QAOA.

## 3. Data

Synthetic, seeded for reproducibility (`seed=42`):
`N = 6` assets · expected returns `μ` · covariance `Σ` (PSD by construction,
`Σ = AᵀA / N`) · per-asset transaction `cost`.

## 4. Methods & benchmarking

**Classical (ground truth + validation)**
- **Brute force** — evaluates all `2^N` portfolios; exact optimum used to verify every quantum result.
- **Simulated annealing** — classical metaheuristic baseline (satisfies "validate with a classical routine").

**Quantum**
- **CVaR-QAOA** — QAOA with CVaR aggregation (α); optimizes over the best
  α-fraction of samples, improving convergence to the optimum (Barkoutsos et al., 2020).
- **Warm-start QAOA** — biases the initial state using the continuous relaxation
  solved by a SciPy pre-solver (Egger et al., 2021).

**Comparison metrics** (Cell 7): expected return, risk (variance), cost,
constraint satisfaction (`constraint_ok`), and match to the exact optimum.

**Tunable frontier** (Cell 8): sweeping `q` traces the risk–return efficient frontier.

## 5. Portfolio co-pilot

Interactive widget (Cell 9): sliders for risk-aversion `q` and target count `K`;
returns the recommended assets, its return/risk/cost, and an explicit statement
of **why** the cardinality constraint is satisfied.

## 6. Scaling & resource analysis

Qubit count scales **linearly** with the number of assets (`N` qubits).
QAOA circuit depth scales with `reps × (N + #quadratic terms)`. Classical
brute-force cost grows as `2^N` (Cell 10) — the motivation for quantum methods
at scale.

## 7. Results

_Fill in from your run (Cell 7 table + Cell 6 / W2 output):_

- Exact optimum: `[fill in]`, selected assets `[fill in]`
- CVaR-QAOA matched exact optimum: `[True/False]`
- Warm-start QAOA matched exact optimum: `[True/False]`
- Hard-constraint breaches across all solvers: **0**

## 8. Limitations & honest scope

- Simulator only; `N ≈ 6–8` so that exact verification is tractable.
- QAOA "matching brute force" is meaningful **because** the instance is small;
  this is a correctness demonstration, not a claim of quantum advantage.
- Statevector simulation cost is exponential; real-hardware runs would face
  noise and limited circuit depth at these `reps`.
- Turnover / sector-exposure constraints are not modeled in the base version
  (see Future work).

## 9. Future work

- Add turnover penalty (rebalance from a current holding) and sector-exposure limits.
- Constraint-preserving mixers (XY / Dicke-state) to remove the penalty term.
- Noise-model experiments; hardware run at small `N`.

## 10. How to run

1. Open `portfolio_qaoa.ipynb` in Google Colab.
2. Run **Cell 1** (install), then all cells top to bottom.
3. **Runtime → Restart and run all** to confirm clean reproducibility.

**Dependencies:** `qiskit`, `qiskit-aer`, `qiskit-optimization`,
`qiskit-algorithms`, `scipy`, `numpy`, `pandas`, `matplotlib`, `ipywidgets`.

## References

- P. Barkoutsos et al., *Improving Variational Quantum Optimization using CVaR*, Quantum 4, 256 (2020).
- D. J. Egger, J. Marecek, S. Woerner, *Warm-starting quantum optimization*, arXiv:2009.10095 (2021).

## Contributors

_List each member and their specific contribution (required by the challenge)._
