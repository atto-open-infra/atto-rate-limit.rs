# atto-rate-limit.rs

Distributed admission control and quotas. Public reusable component of [Atto Open Infra](https://github.com/atto-open-infra). Initial design; capabilities are planned, not verified.

## Architecture and interfaces

Define token buckets, quota keys, burst limits, local versus coordinated accounting and overload responses. Specify clock and partition behavior.

Expose typed Rust APIs, explicit errors, versioned formats, bounded resources and cancellation/deadline propagation where applicable. Add Atto-native interfaces and stable C ABI where justified.

## Proposed dependencies

- [atto-clock.rs](https://github.com/atto-open-infra/atto-clock.rs)

No private Atto Infra dependencies. Product control planes and billing are out of scope.

## Correctness and qualification

Bound overshoot under the advertised consistency model; test concurrent admission and clock rollback. Specify failure assumptions, safety, liveness and resource bounds. Add deterministic simulation, negative tests, concurrency tests and formal models where applicable. Publish executable conformance evidence; distinguish unexecuted from passing tests.

## Security and resource management

Validate untrusted inputs, enforce authority at mutation boundaries, protect tenant data and bound memory, queues and retries. Define cleanup on cancellation and failure.

## Language policy

Rust first; progressively adopt Atto as compiler and runtime support mature. Atto guest code must be fully AOT compiled and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Roadmap

1. Specify interfaces, state transitions and invariants.
2. Implement Rust reference and deterministic tests.
3. Qualify crash recovery, resource bounds and interoperability.
4. Add Atto implementations or bindings and compare conformance.
5. Publish versioned releases and reproducible benchmarks.

## Contributing

Build instructions will be published when code exists. Use pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Do not claim production readiness without evidence.
