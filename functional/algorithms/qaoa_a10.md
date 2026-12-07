# `qaoa_a10` — QAOA A10: QUBO + simulated QAOA (heuristic)

| | |
|---|---|
| Type | heuristic; `proven_optimal` is always `false` |
| Pipeline | **build** the QUBO → **solve** it with the simulated QAOA → **decode** (and repair) the packing |
| Time / memory | $O(\text{evaluations}\cdot p \cdot N\,2^N)$ time, $O(N\,2^N)$ memory, $N = n + K$ |
| Requires | integer capacity (slack encoding); $N = n + K \le$ `qaoa_a10.qaoa.max_qubits` |
| Parameters | block `qaoa_a10`: `qaoa_a10.qaoa.*`, `qaoa_a10.repeats`; penalty fixed at $\max_i v_i + 1$ — see [parameters](../parameters.md#qaoa_a10) |

## 1. Method

The QUBO of [`qubo_octave` §1](qubo_octave.md#1-model) with $P = \max_i v_i + 1$, minimised by the simulated QAOA of [`qubo_a10` §1.1](qubo_a10.md#11-qaoa-simulated) (same steps, same settings, same results), then decoded and repaired as `qubo_octave`.

`qaoa_a10` is **the code of [`qaoa`](qaoa.md)** with its own QUBO module, `knapsack2qubo_a10` (the same model as `qubo_matlab`). That module holds a commented call to its copy of the [`greedy`](greedy.md) packing (`kb_qaoa_a10_greedy` in MATLAB, `modules/greedy.py` in Python).

The MATLAB solve module also holds, commented out, the native call of the MATLAB *Quantum Computing* support package: `knapsack2qubo(v, w, C, Penalty=P)` then `solve(qprob, Algorithm=qaoa(NumLayers=layers, NumShots=shots))`.

## 2. Limits

More qubits than `qaoa_a10.qaoa.max_qubits` is an **error that stops the run**. Most benchmark instances ($n$ = 10–48, $K pprox 8$–11) are above the default 20, so a run with `qaoa_a10` fits small instances only. knapsack-server does not offer it.

## 3. Randomness

The per-instance seed $\text{seed} + 1000\,k$ draws the QAOA samples; the angle search is deterministic.

## 4. Settings

| Key | Default | Meaning |
|---|---|---|
| `qaoa_a10.qaoa.layers` | `2` | depth $p$ |
| `qaoa_a10.qaoa.shots` | `200` | samples of the final state |
| `qaoa_a10.qaoa.grid` | `12` | $G$, grid points per angle |
| `qaoa_a10.qaoa.refine` | `4` | coordinate-search rounds |
| `qaoa_a10.qaoa.max_qubits` | `20` | largest $N$ accepted |
| `qaoa_a10.repeats` | `1` | deterministic and slow |

## 5. Reported values

As [`qubo_octave`](qubo_octave.md#5-reported-values) (same `details` keys); `algorithm` = `"QAOA A10 (Simulated)"`; `iterations` and `operations` count the evaluations of $F$, with `operations_unit` = `energy evaluations`.

## 6. Acceptance checks

| # | Check |
|---|---|
| D7 | `qaoa` and `qaoa_a10` on the MathWorks example (as [`qubo_a10` D5](qubo_a10.md#6-acceptance-checks), seed 1): items $\{3, 4, 5\}$, energy $-15$, 320 evaluations, identical outputs |
| D8 | `qaoa` with `max_qubits` 17 on P01 (18 qubits) stops with an error |
