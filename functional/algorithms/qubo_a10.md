# `qubo_a10` — QUBO A10: QUBO + tabu search, with QAOA and greedy modules (heuristic)

Formerly `qc` (renamed 2026-12-07; same code and results).

| | |
|---|---|
| Type | heuristic; `proven_optimal` is always `false` |
| Time / memory | active path: as [`qubo_octave`](qubo_octave.md); QAOA module: $O(\text{evaluations}\cdot p \cdot N\,2^N)$ time, $O(N\,2^N)$ memory |
| Requires | integer capacity (slack encoding); QAOA: $N = n + K \le$ `qubo_a10.qaoa.max_qubits` |
| Parameters | block `qubo_a10`: `qubo_a10.tabu.*` (as [`qubo_octave`](../parameters.md#qubo_octave), without `mode`), `qubo_a10.qaoa.*`, `qubo_a10.repeats`; penalty fixed at $\max_i v_i + 1$ — see [parameters](../parameters.md#qubo_a10) |

## 1. Method

The algorithm meant for quantum-computing experiments. Its **active path is the code of [QUBO MATLAB](qubo_matlab.md)** (so, today, of [`qubo_octave`](qubo_octave.md)): build the QUBO, minimise it with the multi-start tabu search, decode and repair. Penalty $\max_i v_i + 1$ and the `slack-optimal` search only, as variant B. Its modules also hold two other solvers. In the MATLAB implementation the tabu module marks its own search as the `qubo2sack` custom implementation and is followed by **commented** MathWorks calls: `solve` with `tabuSearch` or `qaoa`, and the greedy through `kb_qubo_a10_greedy` (MATLAB has no native greedy knapsack). Each sets the item bits, the iterations and the restarts; the module then returns the same outputs:

| Solver | Input | Output |
|---|---|---|
| QUBO tabu search (active) | the QUBO $(Q, c, d)$ | best vector, its energy, search statistics |
| QAOA (§1.1) | the QUBO $(Q, c, d)$ | best sampled vector, its energy, angles |
| Greedy | the knapsack $(v, w, C)$, no QUBO | the packing of [`greedy`](greedy.md) |

### 1.1 QAOA (simulated)

The Quantum Approximate Optimisation Algorithm, simulated exactly on a state vector of $2^N$ complex amplitudes, $N = n + K$ qubits (bit $j$ of basis state $z$ is $x_j$):

1. energies $E(z) = z^\top Q z + c^\top z + d$ of every basis state, scaled to $\tilde E = (E - E_{\min}) / (E_{\max} - E_{\min}) \in [0, 1]$ (span 1 if all equal);
2. start state $|+\rangle^{\otimes N}$ (all amplitudes $2^{-N/2}$);
3. layer $\ell = 1 \dots p$: cost phase $\psi_z \leftarrow e^{-i\gamma_\ell \tilde E(z)}\psi_z$, then the mixer $e^{-i\beta_\ell X}$ on every qubit: for each pair $(a_0, a_1)$ of amplitudes that differ in that qubit, $(a_0, a_1) \leftarrow (\cos\beta\,a_0 - i\sin\beta\,a_1,\ -i\sin\beta\,a_0 + \cos\beta\,a_1)$;
4. objective $F(\gamma, \beta) = \sum_z |\psi_z|^2\,\tilde E(z)$, minimised by a **deterministic** search (both implementations take the same steps):
   - layer by layer, with the earlier layers fixed, every point of a $G \times G$ grid $\gamma = 2\pi(i - \tfrac12)/G$, $\beta = \pi(j - \tfrac12)/G$, $i, j = 1 \dots G$, in that order;
   - then `refine` rounds: for every layer, $\gamma_\ell + h_\gamma$, $\gamma_\ell - h_\gamma$, $\beta_\ell + h_\beta$, $\beta_\ell - h_\beta$ in that order, starting from $h = (2\pi/G, \pi/G)$, halved after each round;
   - a point replaces the best one only if $F$ is lower by more than $10^{-12}$;
5. `shots` samples $z$ from $|\psi_z|^2$ with the [benchmark generator](../instances.md#portable-random-generator) (seeded with the per-instance seed): sample $s$ is the first $z$ whose cumulative probability is $\ge u_s \cdot$ total; the result is the sample of lowest $E$ (first one on ties). It is then decoded and repaired as in [`qubo_octave` §4](qubo_octave.md#4-decoding-and-repair).

More qubits than `qubo_a10.qaoa.max_qubits` is an error (the default 20 needs ≈ 16 MB of amplitudes). Most benchmark instances ($n$ = 10–48, $K \approx 8$–11) are above it: QAOA is for small instances.

## 2. Stopping rule and limits

Active path: as [`qubo_octave`](qubo_octave.md) (slack-optimal). QAOA module: fixed number of evaluations, $p\,G^2 + 4\,p\cdot\text{refine}$.

## 3. Randomness

The per-instance seed $\text{seed} + 1000\,k$: the tabu starts (as `qubo_octave`), or the QAOA samples. With `qubo_octave`'s defaults and the same tabu settings the active path returns **the same packing, energy and move counts as `qubo_octave`**.

## 4. Settings

| Key | Default | Meaning |
|---|---|---|
| `qubo_a10.tabu.*` | as `qubo_octave` (no `mode`) | [`qubo_octave` settings](../parameters.md#qubo_octave); penalty fixed at $\max_i v_i + 1$ |
| `qubo_a10.qaoa.layers` | `2` | depth $p$ |
| `qubo_a10.qaoa.shots` | `200` | samples of the final state |
| `qubo_a10.qaoa.grid` | `12` | $G$, grid points per angle |
| `qubo_a10.qaoa.refine` | `4` | coordinate-search rounds |
| `qubo_a10.qaoa.max_qubits` | `20` | largest $N$ accepted |
| `qubo_a10.repeats` | `1` | deterministic and slow |

The `qaoa` block is only used by the QAOA calls (the simulated module, or the commented MathWorks `qaoa(NumLayers=layers, NumShots=shots)`).

## 5. Reported values

Active path: as [`qubo_octave`](qubo_octave.md#5-reported-values); `algorithm` = `"QUBO A10 + Tabu Search (slack-optimal)"`. QAOA statistics (once active): evaluations (`iterations` = `move_evaluations`), the chosen $\gamma$, $\beta$ and $F$.

## 6. Acceptance checks

| # | Check |
|---|---|
| D3 | `qubo_a10` returns the same items, energy and move evaluations as `qubo_octave` on P01 and instances 1–12 |
| D4 | the greedy module returns the same packing and info as [`greedy`](greedy.md) |
| D5 | QAOA on the MathWorks example ($v = (5, 2, 8, 4, 3)$, $w = (9, 8, 4, 5, 2)$, $M = 17$, $P = 9$, seed 1, defaults): $x = (0,0,1,1,1,0,1,1,0,0)$, energy $-15$, $\gamma \approx (3.468842, 7.003134)$, $\beta \approx (2.814343, 3.010693)$, $F \approx 0.02329397$, 320 evaluations; decoded items $\{3, 4, 5\}$, value 15 |
| D6 | QAOA with `max_qubits` 17 on P01 (18 qubits) is refused |
