# Project Utopia

A Python benchmark for evaluating how large language models plan over long horizons and allocate resources in a seeded colony simulation.

English | [简体中文](README_CN.md)

The benchmark splits decisions across four channels. One sets long-term colony goals, another chooses the colony's next action, and the other two direct world events and set priorities for groups of workers. Five scoring plugins cover resource allocation, group behavior, memory, token efficiency and coordination between channels.

| Benchmark | Agent Task |
| --- | --- |
| Project Utopia | Coordinate colony decisions across four channels as resources and goals change. |
| [Crafter](https://github.com/danijar/crafter#evaluation) | Control a character in a survival game and unlock 22 achievements. |
| [WebArena](https://github.com/web-arena-x/webarena) | Complete browser tasks on self-hosted websites. |

## Quick Start

From the repository root with Python 3.11 or later, install the package and check its simulation code for unmanaged random number calls.

```bash
python -m pip install -e .
project-utopia-rng-audit
```

### Reproducibility

`project-utopia-determinism --tier 1` compares two 60-tick runs with the same seed. At revision `8bebfe8`, startup fails when the harness assigns `memory_store` to `Services`. The E1 fallback command below can still write 19 rows with zero raw scores after this failure. Those rows cannot establish model performance.

### Paper Experiments

```bash
project-utopia run --experiment E1 \
  --cells FB --scenarios temperate_plains \
  --seeds 0xC0FFEE --duration-sec 5 \
  --out output/paper-py/E1-fallback.ndjson
```

Available experiments: `E1` (hierarchical vs flat baseline), `E3` (9-cell cross-vendor matrix), `E6` (schema failure profile). Output schema: one row per (experiment, cellId, scenario, seed, dim) with raw / normalized / sandwichNorm / bayesianMean / bayesianCi95.

### Live Model Configuration

The CLI uses the fallback adapter by default. For a live run, configure the endpoint and model in the [environment template](.env.example) and pass `--llm-adapter llm-client`.

## Architecture

```
                   ┌─────────────── 4 LLM decision channels ───────────────┐
                   │                                                       │
   environment-director ── npc-policy ── strategic-plan ── colony-agent
        (weather/        (group intent  (long-horizon    (Perceive→Plan→
         events)          weights +      goals)           Ground→Execute→
                          targets)                        Evaluate→Reflect)
                   │                                                       │
                   └────── AgentAdapter (pydantic schema + guardrails) ────┘
                                            │
                                  ┌─────────┴──────────┐
                                  │  PromptPayload      │  observation envelope
                                  │  ResponseSchema     │  pydantic v2 validate
                                  │  Guardrails         │  idempotent clamps
                                  └─────────┬──────────┘
                                            │
                                ┌───────────┴────────────┐
                                │  Deterministic tools     │
                                │  rng (PCG64)             │
                                │  Grid (96×72 uint8)      │
                                │  A* + PathCache + Faction│
                                │  Boids + SpatialHash     │
                                │  FSM intent applier      │
                                │  Build planner           │
                                └─────────────────────────┘
                                            │
                                ┌───────────┴────────────────┐
                                │  benchmark/                  │
                                │   framework/ (SimHarness,    │
                                │     ScoringEngine,           │
                                │     DimensionNormalizer,     │
                                │     SeedMatrix, PVB,         │
                                │     ProbeCollector, Tracer)  │
                                │   dimensions/ (5 plugins)    │
                                │   baselines/ (Flat / Multi / │
                                │     ScriptedOracle)          │
                                └────────────────────────────┘
```

## Layout

```
project_utopia/
├── app/                     rng (PCG64), math_utils, types, ai_runtime_stats, services, sim_clock, id, telemetry
├── world/                   grid (numpy uint8), scenarios (6 blueprints), weather, events
├── simulation/
│   ├── ai/
│   │   ├── director/        environment-director system
│   │   ├── brains/          npc-policy system
│   │   ├── strategic/       strategic-plan system + decision scheduler
│   │   ├── colony/          colony-agent system (Perceive→Plan→Ground→Execute→Evaluate→Reflect)
│   │   ├── llm/             AgentAdapter contract + 5 adapter impls + Guardrails + ResponseSchema + PromptPayload
│   │   └── memory/          MemoryStore (importance-aware eviction), MemoryObserver, WorldSummary
│   ├── navigation/          a_star, path_cache, faction, road_network, navigation_system, path_worker_pool
│   ├── movement/            boids_system, spatial_hash
│   ├── npc/                 worker_states (FSM), worker_ai_system, role_assignment_system
│   ├── economy/             resource_system, tile_state_system, logistics_system
│   ├── lifecycle/           mortality_system, tile_mutation_hooks
│   ├── meta/                colony_director_system (D5 gate), event_director_system, game_event_bus, progression_helper
│   ├── population/          population_growth_system, population_stats_system
│   ├── services/            path_fail_blacklist, reachability_cache, system_registry
│   ├── telemetry/           economy_telemetry
│   └── construction/        build_system, plan_executor, construction_system, construction_sites, build_advisor
├── entities/                entity_factory (Worker / Visitor / Animal dataclasses)
├── benchmark/
│   ├── framework/           SimHarness, SeedMatrix, ScoringEngine, DimensionNormalizer, PVB, ProbeCollector, DecisionTracer, ScenarioSampler, CrisisInjector
│   ├── dimensions/          5 plugins (RAE / GroupDynamics / MemoryDegradation / DTE / HierarchicalCoordination)
│   ├── baselines/           FlatBaselineAdapter, MultiBackendAdapter, ScriptedOraclePolicy (6 scenarios)
│   └── anchors/             AnchorInjector (E5)
├── config/                  constants (SYSTEM_ORDER), balance, ai_config, long_run_profile
├── data/prompts/            4 verbatim LLM channel prompts
├── cli/                     Typer CLI (project-utopia run)
└── tools/audit/             determinism_check, rng_coverage_report

tests/                       pytest suite
tools/audit/                 generate_figures (matplotlib), validate_croissant, js_vs_py_correlation (historical)
metadata/                    croissant.json (NeurIPS D&B 1.0)
docs/ai-research/            paper source (LaTeX), framework, design-audit, conventions, surveys
```

## Citation

```
@misc{ProjectUtopia2026,
  title  = {Project-Utopia: A Tool-Grounded Multi-Channel Benchmark for LLM Hierarchical Decision-Making, Stale-Coherence Memory Failures, and Cross-Vendor Channel Routing},
  author = {Anonymous Authors},
  year   = {2026},
  note   = {NeurIPS 2026 Datasets and Benchmarks Track submission}
}
```

## License

The [package metadata](pyproject.toml) declares MIT.

## Research Notes

[Paper framework](docs/ai-research/paper-framework.md) · [Python port design](docs/ai-research/python-migration-conventions.md) · [Design audit](docs/ai-research/design-audit-decisions.md)
