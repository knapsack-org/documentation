# `qubo_matlab` — QUBO MATLAB: QUBO model + tabu search (heuristic)

Formerly `qubo_b` (renamed 2026-12-07; same code and results).

| | |
|---|---|
| Type | heuristic; `proven_optimal` is always `false` |
| Time / memory | as [`qubo_octave`](qubo_octave.md) |
| Requires | integer capacity (slack encoding) |
| Parameters | block `qubo_matlab`: `qubo_matlab.tabu.*` (as `qubo_octave`, without `mode`) and `qubo_matlab.repeats`; penalty fixed at $\max_i v_i + 1$ — see [parameters](../parameters.md#qubo_matlab) |

## 1. Method

QUBO MATLAB is **QUBO Octave's method with its defaults fixed** ([`qubo_octave`](qubo_octave.md)): the same model (§1) with the penalty $P = \max_i v_i + 1$ (no setting), only the `slack-optimal` tabu search (§2; no `all-bits` mode), the same decoding and repair (§4) and reported values (§5), with the id `qubo_matlab` and the label `QUBO MATLAB + Tabu Search`. (ADR 0037, 2026-12-04.)

It exists to host the solvers of the MATLAB *Quantum Computing* support package in the MATLAB implementation: the tabu module marks its own search as the `qubo2sack` custom implementation, followed by the commented MathWorks calls ([MATLAB implementation](../../implementation/matlab/README.md#qubo-matlab-qubo-a10-and-the-mathworks-solvers)). Until they are switched on, both implementations give variant A's results.

## 2. Stopping rule and limits

As [`qubo_octave`](qubo_octave.md#2-solver--tabu-search-mode-slack-optimal-default) (the slack-optimal search only).

## 3. Randomness

The per-instance seed $\text{seed} + 1000\,k$, as `qubo_octave`: with `qubo_octave`'s defaults (penalty `auto`, `slack-optimal`) and the same tabu settings, `qubo_matlab` returns **the same packing, energy and move counts as `qubo_octave`** on every instance.

## 4. Settings

`qubo_matlab.tabu.restarts`, `max_iter_factor`, `stall_factor`, `tenure_min` and `qubo_matlab.repeats`, as [`qubo_octave`](qubo_octave.md) ([parameters](../parameters.md#qubo_matlab)); no `penalty`, no `tabu.mode`.

## 5. Reported values

As [`qubo_octave`](qubo_octave.md#5-reported-values) (`penalty` is still reported); `algorithm` = `"QUBO MATLAB + Tabu Search"`.

## 6. Acceptance checks

| # | Check |
|---|---|
| D3 | `qubo_matlab` returns the same items, energy and move evaluations as `qubo_octave` on P01 and instances 1–12 ([acceptance tests](../acceptance-tests.md#d-correlation-settings-qubo-matlab-qubo-a10-qaoa)) |
