# Reference lines: definitions and raw numbers

English | [简体中文](METRICS_zh-cn.md)

This page documents the reference lines published on the [README](../README.md), and only those. Baseline 2026-12-05, run #67 (`47529222394`).

## Overview

| Reference line | Definition | Direction | Systems (N) | P25 | P50 | P75 | P90 | Mean |
|---|---|---|---|---|---|---|---|---|
| Circular dependency density | Share of all packages that sit in a dependency cycle (two or more packages that can reach each other) | Lower is better | 33 | 0.0909 | 0.2126 | 0.4223 | 0.4979 | 0.2461 |
| Package dependency density | Dependency edges between packages divided by the number of packages | Range | 33 | 2.3617 | 4.3008 | 7.5947 | 9.1059 | 5.0894 |
| Giant-class share | Share of all classes with more than 500 lines | Lower is better | 33 | 0.0042 | 0.0223 | 0.0325 | 0.0796 | 0.0325 |
| Cyclomatic complexity (P90) | The cyclomatic complexity that 90% of methods stay within (90th percentile over methods that carry a complexity value) | Lower is better | 33 | 2 | 3 | 3 | 4 | 2.7879 |
| Test-method share (all methods) | Test methods as a share of every method in the graph, including generated methods (getters, setters, builders) that only the compiled classes reveal | Higher is better | 33 | 0.004 | 0.0353 | 0.1325 | 0.2561 | 0.087 |
| Test-method share (methods with a source body) | Test methods as a share of the methods that have a source body (a recorded line count above zero) | Higher is better | 33 | 0.0046 | 0.0681 | 0.179 | 0.3311 | 0.1221 |
| Giant-method share | Share of methods with more than 80 lines, among methods with a recorded line count | Lower is better | 33 | 0.0014 | 0.0035 | 0.0072 | 0.0141 | 0.0051 |

## How each line is computed

### Circular dependency density (`B1.backend`)

- **Definition.** Share of all packages that sit in a dependency cycle (two or more packages that can reach each other).
- **Computation.** Tarjan strongly connected components over the repository's package dependency graph. Numerator: packages in components of two or more. Denominator: all packages.
- **Direction.** Lower is better. Systems with a value: 33; without: 7.
- **Cross-check.** None yet: the line is computed in one pass from the package dependency list.

### Package dependency density (`B2`)

- **Definition.** Dependency edges between packages divided by the number of packages.
- **Computation.** Numerator: `dependsOn` edges between packages of the repository. Denominator: number of packages.
- **Direction.** Range. Systems with a value: 33; without: 7.
- **Cross-check.** None yet: the line is computed in one pass from the package dependency list.

### Giant-class share (`B3`)

- **Definition.** Share of all classes with more than 500 lines.
- **Computation.** Numerator: classes with `lineCount > 500`. Denominator: all classes.
- **Direction.** Lower is better. Systems with a value: 33; without: 7.
- **Cross-check.** One of the two counts behind the line was compared, per repository, with a separate filtered count from the server: 33 of 33 match.

### Cyclomatic complexity (P90) (`C2`)

- **Definition.** The cyclomatic complexity that 90% of methods stay within (90th percentile over methods that carry a complexity value).
- **Computation.** Nearest-rank 90th percentile of per-method cyclomatic complexity. Denominator: methods with a complexity value.
- **Direction.** Lower is better. Systems with a value: 33; without: 7.
- **Cross-check.** One of the two counts behind the line was compared, per repository, with a separate filtered count from the server: 33 of 33 match.

### Test-method share (`C3`)

- **Definition.** Test methods as a share of all methods.
- **Computation.** Numerator: methods flagged as tests. Denominator: all methods.
- **Direction.** Higher is better. Systems with a value: 33; without: 7.
- **Cross-check.** One of the two counts behind the line was compared, per repository, with a separate filtered count from the server: 33 of 33 match.
- **Two denominators.** *All methods*: test methods as a share of every method in the graph, including generated methods (getters, setters, builders) that only the compiled classes reveal; systems with a value: 33. *Methods with a source body*: test methods as a share of the methods that have a source body (a recorded line count above zero); systems with a value: 33. The source-body line has no separate cross-check yet: the cross-check above covers the all-methods numerator.

### Giant-method share (`C4`)

- **Definition.** Share of methods with more than 80 lines, among methods with a recorded line count.
- **Computation.** Numerator: methods with `lineCount > 80`. Denominator: methods with a recorded line count (zero or missing line counts are excluded).
- **Direction.** Lower is better. Systems with a value: 33; without: 7.
- **Cross-check.** One of the two counts behind the line was compared, per repository, with a separate filtered count from the server: 33 of 33 match.

## Rules

- **Publishing.** A reference line is published when at least 30 systems carry a value.
- **Percentiles.** Nearest-rank, computed over the systems that carry a value for the line.
- **Scope.** All lines are computed over the whole corpus; per-type reference lines come once a type reaches the threshold.
- **Source.** `census/summary.json` in this repository; per-repository values in `reports/`. [Baseline scan run](https://github.com/asdm-ai/asdm-ke-index/actions/runs/47529222394).
