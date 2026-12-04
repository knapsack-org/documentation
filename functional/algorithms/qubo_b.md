# `qubo_b` — QUBO variant B: QUBO model + tabu search (heuristic)

| | |
|---|---|
| Type | heuristic; `proven_optimal` is always `false` |
| Time / memory | as [`qubo`](qubo.md) |
| Requires | integer capacity (slack encoding) |
| Parameters | block `qubo_b`: `qubo_b.tabu.*` (as `qubo`, without `mode`) and `qubo_b.repeats`; penalty fixed at $\max_i v_i + 1$ — see [parameters](../parameters.md#qubo_b) |

## 1. Method

Variant B is **variant A's method with its defaults fixed** ([`qubo`](qubo.md)): the same model (§1) with the penalty $P = \max_i v_i + 1$ (no setting), only the `slack-optimal` tabu search (§2; no `all-bits` mode), the same decoding and repair (§4) and reported values (§5), with the id `qubo_b` and the label `QUBO B + Tabu Search`. (ADR 0037, 2026-12-04.)

It exists to host the solvers of the MATLAB *Quantum Computing* support package in the MATLAB implementation: the tabu module marks its own search as the `qubo2sack` custom implementation, followed by the commented MathWorks calls ([MATLAB implementation](../../implementation/matlab/README.md#qubo-variant-b-qc-and-the-mathworks-solvers)). Until they are switched on, both implementations give variant A's results.

## 2. Stopping rule and limits

As [`qubo`](qubo.md#2-solver--tabu-search-mode-slack-optimal-default) (the slack-optimal search only).

## 3. Randomness

The per-instance seed $\text{seed} + 1000\,k$, as `qubo`: with `qubo`'s defaults (penalty `auto`, `slack-optimal`) and the same tabu settings, `qubo_b` returns **the same packing, energy and move counts as `qubo`** on every instance.

## 4. Settings

`qubo_b.tabu.restarts`, `max_iter_factor`, `stall_factor`, `tenure_min` and `qubo_b.repeats`, as [`qubo`](qubo.md) ([parameters](../parameters.md#qubo_b)); no `penalty`, no `tabu.mode`.

## 5. Reported values

As [`qubo`](qubo.md#5-reported-values) (`penalty` is still reported); `algorithm` = `"QUBO B + Tabu Search"`.

## 6. Acceptance checks

| # | Check |
|---|---|
| D3 | `qubo_b` returns the same items, energy and move evaluations as `qubo` on P01 and instances 1–12 ([acceptance tests](../acceptance-tests.md#d-correlation-settings-qubo-variant-b-qc)) |
