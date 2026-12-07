# Parameters

Every run is fully defined by these parameters (plus the code version). Both implementations use the **same keys and defaults**; a run writes the complete resolved set to `parameters` in the [output](output-format.md).

Without a [run request](output-format.md#run-request) the benchmark runs every algorithm on every generated instance with the values of the settings files. A request (`--request` / the first argument of `run_benchmark`, or a knapsack-server run) changes `seed`, `instances.*`, the selection of algorithms and `<id>.*` for one run; absent fields keep the file values. To change a default, edit the file that defines it: `seed` in the benchmark configuration, `instances.*` in the instance generator's settings, `<id>.*` in the algorithm's own `kp_algo_<id>_config` (file names per implementation in [MATLAB](../implementation/matlab/README.md#run) and [Python](../implementation/python/README.md#run)).

## Instances

| Key | Default | Meaning | Used in |
|---|---|---|---|
| `seed` | `2026` | master seed: instances, and the per-instance streams of the randomised algorithms | [instances](instances.md), [qubo_octave](algorithms/qubo_octave.md#2-solver--tabu-search-mode-slack-optimal-default) |
| `instances.count` | `100` | number of generated instances $N$ | [instances](instances.md) |
| `instances.min_items` | `10` | size of the first instance | [instances](instances.md) |
| `instances.max_items` | `48` | size of the last instance | [instances](instances.md) |
| `instances.max_coefficient` | `100` | $R$: weights in $1 \dots R$ | [instances](instances.md) |
| `instances.capacity_ratio` | `0.5` | $\rho$: $C = \lfloor \rho \sum w_i \rfloor$ | [instances](instances.md) |
| `instances.capacity_items` | absent | $s$: $C = \lfloor s \sum w_i / n \rfloor$, the weight of $s$ average items of the instance, in place of `capacity_ratio` (one of the two; server runs only) | [instances](instances.md#generation-procedure) |
| `instances.correlation.families` | `["uncorrelated", "weakly_correlated", "strongly_correlated"]` | families rotated in this order (1 to 3 distinct names) | [instances](instances.md#generation-procedure) |
| `instances.correlation.weak_noise_ratio` | `0.1` | $\alpha$ in $[0, 1]$: weakly correlated noise $\pm\lfloor \alpha R \rfloor$ | [instances](instances.md#generation-procedure) |
| `instances.correlation.strong_offset_ratio` | `0.1` | $\delta$ in $[0, 1]$: strongly correlated offset $\lfloor \delta R \rfloor$ | [instances](instances.md#generation-procedure) |

The `instances` block is the instance generator's settings. A run writes it, with `seed`, as `instance_config` in the [output](output-format.md#instance_config).

### Use cases

A server run may name a use case (`use_case` in the [run request](output-format.md#run-request)). It does not change the generator: it presets the `instances` block and restricts it, and the server rejects a request whose settings break its rules (it never adjusts them). Knapview fills in the preset when a use case is picked. A run without one (old runs, uploaded files, command-line runs) is shown as Custom. Source: `knapsack-server/libs/contracts/src/use-cases.ts`.

| `use_case` | `count` | `min_items`, `max_items` | `max_coefficient` | capacity | `correlation` | preset |
|---|---|---|---|---|---|---|
| `cargo_loading` | 10 to 100 | 80 to 100 | fixed 59 | fixed `capacity_items` 50 (the ship) | families fixed `uncorrelated` | 10 instances, 80 to 100 items |
| `cutting_stock` | 20 to 100 | 6 to 30 | fixed 200 | fixed `capacity_ratio` 0.4 | families fixed `strongly_correlated`; `strong_offset_ratio` 0.05 to 0.25 | 50 instances, 6 to 30 items, offset 0.1 |

A use case that sets the item range sets it for every account type, even above the account's item cap; without one, the run limit of 200 items and the account cap hold. The account type also caps `count`: 100 for administrator and premium, 50 for pro, which may only use the computer `c7g.xlarge-spot` (source: `knapsack-server/libs/contracts/src/accounts.ts`). A use case may also list the algorithms its runs may use; none does today ([cargo loading](#cargo-loading-algorithms)).

The generator draws weights and values as integers from 1 to `max_coefficient` and sets $C = \lfloor \rho \sum w \rfloor$, or $C = \lfloor s \sum w / n \rfloor$ with `capacity_items` ([instances](instances.md)), so each use case says what one unit stands for:

- **Cargo loading** (Marc's ship, ADR 0032 amended by ADR 0035). 1 item = one 40 ft container; 1 weight unit = 100 kg, and weights run from 1 to 59 units (0.1 to 5.9 t), so the mean is 30 units = 3,000 kg, the standard container. The ship takes the weight of 50 average containers of the instance ($C = \lfloor 50 \sum w / n \rfloor$, about $50 \times 30$ units = 150 t) and each instance offers 80 to 100 containers, so some always stay behind. Uncorrelated: freight is paid per container, so value does not follow weight; the value unit has no price.
- **Cutting stock** (Léa's bar). 1 weight unit = 1 cm, so orders are 1 cm to 2 m long; 1 value unit = 2 €. The bar is 40 % of the total ordered length, about $0.4 \times 100.5\,n$ cm, so 2.4 m for 6 orders to 12 m for 30. Strongly correlated: price = length + a fixed cutting fee of 5 % to 25 % of 200 units (10 to 50 units; 20 units = 40 € at the preset), so earning most means wasting least wood. Story values not reachable: a 20 cm shortest order (the generator starts at 1) and 5 orders (6 keeps the shortest bar near 2.5 m).

#### Cargo loading algorithms

Since 2026-12-03 (ADR 0035, 80 to 100 items) cargo runs offer every algorithm. From 2026-11-29 to then, with 2,001 to 3,000 items, a weight limit of 30.5 t and a ship of 2,000 containers (ADR 0032), they offered only `dp`, `bnb`, `greedy`, `ilp` and `ga`: on one 3,000-item instance `sa` took 262 s in Octave, and `ising`, `qubo_octave`, `qubo_matlab`, `qubo_a10` and `fptas` over 400 s or failed.

Runs requested under earlier cargo loading rules (three ships by `max_items`, 1 item = 125 containers, until 2026-11-28; 2,001 to 3,000 containers, until 2026-12-03) still read: stored requests are not checked against the rules again.

Capacities are expected values: an instance's $C$ follows its drawn weights.

Fixed families must be sent in the order shown (the rotation order changes the instances). Ranges include both ends.

## Algorithms

| Key | Value | Meaning |
|---|---|---|
| `algorithms` | ids of every algorithm folder, alphabetical | written by the run, not set: every algorithm found in the algorithms folder runs, in alphabetical order of its id. An algorithm whose loader says it cannot run in this environment (e.g. `ilp` without a solver) is skipped with a warning and listed in `skipped_algorithms` of the [output](output-format.md#top-level) |

Exactly one algorithm declares itself the **reference** (`dp`); its value on an instance is the optimum $V^*$ that gaps and ratios use. A run stops with an error when no available exact algorithm, or more than one, is the reference.

## Algorithm settings

Each algorithm has its own settings block, keyed by its id, defined in the algorithm's own config file (`kp_algo_<id>_config`). Every block has `repeats`. A run writes each resolved block twice: in `parameters.<id>` and in `algorithms[].config` of the [output](output-format.md#algorithms).

### `dp`

| Key | Default | Meaning |
|---|---|---|
| `dp.repeats` | `5` | timed runs per instance |

### `bnb`

| Key | Default | Meaning |
|---|---|---|
| `bnb.max_nodes` | `5000000` | node limit; when exceeded the search stops and the result is not proven optimal ([bnb](algorithms/bnb.md)) |
| `bnb.repeats` | `1` | can be slow on strongly correlated instances |

### `ilp`

| Key | Default | Meaning |
|---|---|---|
| `ilp.time_limit_s` | `60` | seconds one solve may take (0 < t ≤ 300); when reached the solve stops, not proven optimal ([ilp](algorithms/ilp.md)) |
| `ilp.repeats` | `3` | |

### `qubo_octave`

| Key | Default | Meaning |
|---|---|---|
| `qubo_octave.penalty` | `"auto"` | $P$: `"auto"` → $\max v_i + 1$, or a number ([qubo_octave §1.4](algorithms/qubo_octave.md#14-penalty)) |
| `qubo_octave.tabu.mode` | `"slack-optimal"` | `"slack-optimal"` (flip item bits, slack set optimally) or `"all-bits"` (flip any of the $n+K$ bits) |
| `qubo_octave.tabu.restarts` | `20` | independent random starts |
| `qubo_octave.tabu.max_iter_factor` | `100` | iterations per restart $= \text{factor} \times N$ |
| `qubo_octave.tabu.stall_factor` | `20` | a restart ends after more than $\text{factor} \times N$ iterations without improving its own best |
| `qubo_octave.tabu.tenure_min` | `10` | tabu tenure $T = \text{tenure\_min} + \operatorname{round}(N/10)$ |
| `qubo_octave.repeats` | `1` | deterministic and slow |

$N$ = number of searched bits: $n$ in `slack-optimal` mode, $n + K$ in `all-bits` mode.

### `qubo_matlab`

QUBO MATLAB ([qubo_matlab](algorithms/qubo_matlab.md)): the keys and defaults of [`qubo_octave`](#qubo_octave) under `qubo_matlab.*` without `penalty` and `tabu.mode` (`qubo_matlab.tabu.restarts`, `max_iter_factor`, `stall_factor`, `tenure_min`, `qubo_matlab.repeats`). The penalty is always $\max_i v_i + 1$ and the search always `slack-optimal` (ADR 0037).

### `qubo_a10`

| Key | Default | Meaning |
|---|---|---|
| `qubo_a10.tabu.*` | as [`qubo_octave`](#qubo_octave), without `mode` | the active QUBO tabu path ([qubo_a10](algorithms/qubo_a10.md)); penalty always $\max_i v_i + 1$, search always `slack-optimal` |
| `qubo_a10.qaoa.layers` | `2` | QAOA depth $p$ (used only by the QAOA calls) |
| `qubo_a10.qaoa.shots` | `200` | samples of the final state |
| `qubo_a10.qaoa.grid` | `12` | grid points per angle |
| `qubo_a10.qaoa.refine` | `4` | coordinate-search rounds |
| `qubo_a10.qaoa.max_qubits` | `20` | largest $N = n + K$ accepted |
| `qubo_a10.repeats` | `1` | deterministic and slow |

### `qaoa`

| Key | Default | Meaning |
|---|---|---|
| `qaoa.qaoa.layers`, `shots`, `grid`, `refine`, `max_qubits` | as [`qubo_a10`](#qubo_a10) | the simulated QAOA ([qaoa](algorithms/qaoa.md)); more qubits than `max_qubits` stops the run |
| `qaoa.repeats` | `1` | deterministic and slow |

### `qaoa_a10`

The keys and defaults of [`qaoa`](#qaoa) under `qaoa_a10.*` ([qaoa_a10](algorithms/qaoa_a10.md)).

### `greedy`

| Key | Default | Meaning |
|---|---|---|
| `greedy.repeats` | `20` | timed runs per instance ([greedy](algorithms/greedy.md)) |

### `sa`

| Key | Default | Meaning |
|---|---|---|
| `sa.penalty` | `"auto"` | $P$ of the energy: `"auto"` = $\max v + 1$, or a number |
| `sa.restarts` | `10` | independent annealing runs |
| `sa.steps_factor` | `500` | proposals per restart = factor $\cdot\, n$ |
| `sa.t0_factor` | `1.0` | start temperature = factor $\cdot \max v$ |
| `sa.t_end_factor` | `0.01` | end temperature = factor $\cdot \max v$ |
| `sa.repeats` | `1` | ([sa](algorithms/sa.md)) |

### `ga`

| Key | Default | Meaning |
|---|---|---|
| `ga.pop_size` | `30` | individuals per generation (one elite kept) |
| `ga.generations` | `50` | generations after the random start |
| `ga.tournament` | `2` | individuals drawn per parent selection |
| `ga.crossover_rate` | `0.9` | probability of uniform crossover |
| `ga.mutation_factor` | `1.0` | per-bit flip probability = factor / $n$ |
| `ga.repeats` | `1` | ([ga](algorithms/ga.md)) |

### `ising`

| Key | Default | Meaning |
|---|---|---|
| `ising.penalty` | `"auto"` | $P$ of the QUBO / Ising model: `"auto"` = $\max v + 1$, or a number |
| `ising.restarts` | `5` | independent annealing runs |
| `ising.steps_factor` | `2000` | proposals per restart = factor $\cdot\, N$ ($N = n + K$ spins) |
| `ising.t0_factor` | `100` | start temperature = factor $\cdot\, P \max w$ |
| `ising.t_end_factor` | `1` | end temperature = factor $\cdot\, P \max w$ |
| `ising.repeats` | `1` | ([ising](algorithms/ising.md)) |

### `fptas`

| Key | Default | Meaning |
|---|---|---|
| `fptas.epsilon` | `0.1` | accuracy: value $\ge (1 - \varepsilon) V^*$ |
| `fptas.repeats` | `5` | ([fptas](algorithms/fptas.md)) |

## `timing`

| Key | Default | Meaning |
|---|---|---|
| `timing.trace_memory` | `false` | Python only, set in `config.py`: extra untimed run to measure peak allocations ([Python](../implementation/python/README.md#cost-measurement)) |

## Keys renamed in `schema_version` 2

`schema_version` 3 renamed no parameter; it removed the overrides and the selection of algorithms. `schema_version` 4 renamed none either; it brought back per-run values through the [run request](output-format.md#run-request).

| Version 1 | Version 2 |
|---|---|
| `bnb_max_nodes` | `bnb.max_nodes` |
| `penalty`, `tabu.*` | `qubo_octave.penalty`, `qubo_octave.tabu.*` |
| `timing.repeats_<id>` | `<id>.repeats` |
| `num_instances`, `min_items`, `max_items`, `max_coefficient`, `capacity_ratio` | `instances.count`, `instances.min_items`, `instances.max_items`, `instances.max_coefficient`, `instances.capacity_ratio` |

All repeats return the same result (every algorithm is deterministic); repeats only stabilise the time measurement ([metrics](metrics.md#execution-cost)).
