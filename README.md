<div align="center">

# ASDM KE Index

**Let AI understand the systems a company has run for ten years, and take over every iteration of them**

The public benchmark of KE, the Legacy System Cognition Engine

English | [简体中文](README_zh-cn.md)

![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square) ![Baseline: 2026-11-29](https://img.shields.io/badge/Baseline-2026--11--29-green?style=flat-square) ![Systems: 41](https://img.shields.io/badge/Systems-41-blue?style=flat-square) ![Lines of code: 25.5M](https://img.shields.io/badge/Lines%20of%20code-25.5M-blue?style=flat-square) ![Objects: 1.61M](https://img.shields.io/badge/Objects-1.61M-blue?style=flat-square) ![Reference lines: 6](https://img.shields.io/badge/Reference%20lines-6-blue?style=flat-square)

</div>

---

[Reference lines](#reference-lines) · [Data scale and coverage](#data-scale-and-coverage) · [How to use it](#how-to-use-it) · [Where the data comes from](#where-the-data-comes-from) · [Scope and limits](#scope-and-limits)

| Systems | Lines of code | Reference lines | Baseline |
|---|---|---|---|
| **41 open-source systems** | **25.5M lines** | **6** | **2026-11-29** |

## The problem

AI writes code quickly now, but understanding a system that has been maintained for ten years is still slow. Before AI can safely take over changes to such a system, three questions need answers: how tangled is its structure, what does one change touch, and how healthy is the code?

KE answers the first two with a knowledge graph and impact analysis. KE Index answers the third: it runs 41 well-known open-source Java systems through the same engine and turns the results into a public, checkable yardstick. Once your own system is on board, its measurements have something to be compared against.

It is written for architecture teams modernising a core system, engineering organisations adopting AI coding tools at scale, and technical leads who need to report on system health.

## What KE measures

| Capability | Question it answers | Reference lines |
|---|---|---|
| Read the structure | How tangled are the dependencies between modules | circular dependency density, package dependency density |
| See code quality | How hard is the code to change, and how much of it is tested | giant-class share, cyclomatic complexity (P90), test-method share, giant-method share |

All 6 published reference lines cover back-end Java code. Definitions and raw numbers: [docs/METRICS.md](docs/METRICS.md).

## Reference lines

> Sample: 33 of the 41 systems (the other 8 are 7 frontend projects and 1 without a Java package structure). Baseline: 2026-11-29. How the numbers are checked: [Where the data comes from](#where-the-data-comes-from).

| Reference line | What it measures | Direction | P25 | Median (P50) | P75 |
|---|---|---|---|---|---|
| Circular dependency density | Share of all packages that sit in a dependency cycle (two or more packages that can reach each other) | Lower is better | 9.1% | 21.3% | 42.2% |
| Package dependency density | Dependency edges between packages divided by the number of packages | Range | 2.3617 | 4.3008 | 7.5628 |
| Giant-class share | Share of all classes with more than 500 lines | Lower is better | 0.42% | 2.2% | 3.3% |
| Cyclomatic complexity (P90) | The cyclomatic complexity that 90% of methods stay within (90th percentile over methods that carry a complexity value) | Lower is better | 2 | 3 | 3 |
| Test-method share (all methods) | Test methods as a share of every method in the graph, including generated methods (getters, setters, builders) that only the compiled classes reveal | Higher is better | 0.40% | 2.0% | 13.2% |
| Test-method share (methods with a source body) | Test methods as a share of the methods that have a source body (a recorded line count above zero) | Higher is better | 0.46% | 4.3% | 17.9% |
| Giant-method share | Share of methods with more than 80 lines, among methods with a recorded line count | Lower is better | 0.14% | 0.30% | 0.72% |
**Two denominators for one line.** Test-method share is listed twice. *All methods* counts every method in the graph, including the generated ones (getters, setters, builders) that only the compiled classes reveal. *Methods with a source body* counts only the methods you can locate in the source, so it does not change when a system is scanned with or without compiled classes. Only the all-methods line has an independent cross-check; the source-body line is computed from the same data and is not cross-checked separately yet. 33 of the 41 systems were scanned with compiled classes, so the all-methods line is not comparable across systems; use the source-body line to compare one system with another.


The median splits the sample in half; P25 to P75 covers the middle half of the systems. On a "lower is better" line, a value above P75 means the system is worse than three quarters of the sample. A range-type line has no good or bad direction: a value between P25 and P75 is common.

## Data scale and coverage

Every system below was scanned by the KE engine itself; nothing is copied from a third-party statistic. Objects and links are the nodes and relationships of the knowledge graph KE built from the system. Files and lines are counted on the source tree of the scanned commit (physical lines, comments and blank lines included).

All 41 systems in the order of [repos.yaml](repos.yaml).

| # | Repository | Type | Objects | Links | Files | Java files | Lines | Java lines |
|---|---|---|---|---|---|---|---|---|
| 1 | [macrozheng/mall](https://github.com/macrozheng/mall) | Business systems | 23,892 | 74,267 | 717 | 524 | 155,807 | 85,434 |
| 2 | [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | Business systems | 24,051 | 74,560 | 782 | 533 | 158,492 | 87,880 |
| 3 | [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | Business systems | 2,655 | 10,965 | 334 | 266 | 43,618 | 34,332 |
| 4 | [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | Business systems | 8,692 | 42,101 | 980 | 766 | 113,995 | 83,151 |
| 5 | [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | Business systems | 19,833 | 143,837 | 4,020 | 995 | 803,350 | 136,494 |
| 6 | [lenve/vhr](https://github.com/lenve/vhr) | Business systems | 992 | 1,825 | 242 | 91 | 20,328 | 5,581 |
| 7 | [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | Business systems | 56,647 | 282,802 | 9,875 | 8,330 | 1,108,839 | 881,751 |
| 8 | [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | Business systems | 2,621 | 11,817 | 407 | 274 | 43,949 | 32,652 |
| 9 | [pig-mesh/pig](https://github.com/pig-mesh/pig) | Business systems | 5,344 | 21,419 | 708 | 563 | 61,689 | 49,370 |
| 10 | [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | Business systems | 936 | 2,439 | 318 | 88 | 118,606 | 7,609 |
| 11 | [stylefeng/Guns](https://github.com/stylefeng/Guns) | Business systems | 1,380 | 10,057 | 406 | 18 | 60,821 | 1,210 |
| 12 | [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | Business systems | 1,086 | 4,985 | 223 | 143 | 39,002 | 8,821 |
| 13 | [thinkgem/jeesite](https://github.com/thinkgem/jeesite) | Business systems | 2,800 | 15,655 | 887 | 0 | 97,570 | 0 |
| 14 | [o2oa/o2oa](https://github.com/o2oa/o2oa) | Business systems | 77,534 | 902,088 | 27,937 | 7,828 | 2,752,717 | 774,243 |
| 15 | [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | Business systems | 1,783 | 6,255 | 423 | 258 | 34,554 | 17,484 |
| 16 | [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | Business systems | 493 | 791 | 892 | 77 | 144,080 | 5,737 |
| 17 | [linlinjava/litemall](https://github.com/linlinjava/litemall) | Business systems | 13,409 | 43,055 | 1,591 | 333 | 227,993 | 116,435 |
| 18 | [metersphere/metersphere](https://github.com/metersphere/metersphere) | Business systems | 76,947 | 321,858 | 4,716 | 2,706 | 860,678 | 372,881 |
| 19 | [apache/dubbo](https://github.com/apache/dubbo) | Large multi-module | 40,409 | 204,788 | 5,121 | 4,242 | 579,069 | 524,116 |
| 20 | [apache/fineract](https://github.com/apache/fineract) | Large multi-module | 147,900 | 492,020 | 9,220 | 7,742 | 1,551,678 | 1,017,785 |
| 21 | [apache/rocketmq](https://github.com/apache/rocketmq) | Large multi-module | 40,814 | 173,990 | 2,812 | 2,325 | 440,140 | 405,045 |
| 22 | [alibaba/nacos](https://github.com/alibaba/nacos) | Large multi-module | 69,924 | 515,190 | 7,382 | 5,442 | 1,320,342 | 849,146 |
| 23 | [apache/shardingsphere](https://github.com/apache/shardingsphere) | Large multi-module | 167,828 | 635,003 | 17,471 | 9,919 | 1,503,066 | 838,128 |
| 24 | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | Large multi-module | 77,098 | 233,307 | 11,620 | 8,443 | 922,852 | 752,539 |
| 25 | [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | Large multi-module | 120,555 | 597,646 | 11,402 | 9,244 | 1,595,744 | 1,430,870 |
| 26 | [alibaba/druid](https://github.com/alibaba/druid) | Large multi-module | 41,932 | 4,725,397 | 6,740 | 5,359 | 702,517 | 598,992 |
| 27 | [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | JPA applications | 285 | 780 | 133 | 50 | 27,735 | 4,304 |
| 28 | [elunez/eladmin](https://github.com/elunez/eladmin) | JPA applications | 2,330 | 8,177 | 305 | 274 | 26,578 | 23,267 |
| 29 | [keycloak/keycloak](https://github.com/keycloak/keycloak) | JPA applications | 98,268 | 1,007,218 | 13,545 | 8,724 | 1,856,388 | 1,313,444 |
| 30 | [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | JPA applications | 77,167 | 312,030 | 16,202 | 8,082 | 1,730,890 | 1,086,949 |
| 31 | [Activiti/Activiti](https://github.com/Activiti/Activiti) | JPA applications | 24,784 | 118,845 | 5,387 | 3,095 | 476,182 | 353,553 |
| 32 | [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | JPA applications | 245,608 | 1,451,316 | 21,379 | 19,292 | 2,488,703 | 2,317,204 |
| 33 | [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | JPA applications | 73,708 | 524,410 | 10,302 | 6,673 | 1,624,798 | 1,292,750 |
| 34 | [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | JPA applications | 27,373 | 162,131 | 3,866 | 2,983 | 563,954 | 353,597 |
| 35 | [macrozheng/mall-admin-web](https://github.com/macrozheng/mall-admin-web) | Frontend projects | 1,662 | 29,228 | 358 | 0 | 36,098 | 0 |
| 36 | [yangzongzhuan/RuoYi-Vue3](https://github.com/yangzongzhuan/RuoYi-Vue3) | Frontend projects | 1,078 | 6,243 | 281 | 0 | 26,397 | 0 |
| 37 | [jeecgboot/jeecgboot-vue3](https://github.com/jeecgboot/jeecgboot-vue3) | Frontend projects | 4,755 | 25,600 | 1,424 | 0 | 173,262 | 0 |
| 38 | [pig-mesh/pig-ui](https://github.com/pig-mesh/pig-ui) | Frontend projects | 1,974 | 11,417 | 479 | 0 | 59,233 | 0 |
| 39 | [yudaocode/yudao-ui-admin-vue3](https://github.com/yudaocode/yudao-ui-admin-vue3) | Frontend projects | 18,094 | 3,169,426 | 3,540 | 0 | 941,407 | 0 |
| 40 | [elunez/eladmin-web](https://github.com/elunez/eladmin-web) | Frontend projects | 538 | 1,133 | 279 | 0 | 18,332 | 0 |
| 41 | [newbee-ltd/newbee-mall-vue3-app](https://github.com/newbee-ltd/newbee-mall-vue3-app) | Frontend projects | 181 | 382 | 59 | 0 | 10,854 | 0 |
| | **Total (41)** | | **1,605,360** | **16,376,453** | **204,765** | **125,682** | **25,522,307** | **15,862,754** |

- **Business systems (18)**: Java admin scaffolds and business systems, plus e-commerce / office / tooling systems
- **Large multi-module (8)**: very large multi-module repositories: Apache middleware and cornerstone repos of the Spring ecosystem
- **JPA applications (8)**: JPA-shaped systems: IAM / BPM / ERP applications and the JPA implementation itself
- **Frontend projects (7)**: the official frontend repos of the business systems (Vue)

**Spread.** The systems run from 10,854 to 2,752,717 lines of code (median 173,262) and from 181 to 245,608 objects.

**Two scan modes.** 33 of the 41 systems were compiled before the scan (macrozheng/mall, macrozheng/mall-swarm, yangzongzhuan/RuoYi-Vue, dromara/RuoYi-Vue-Plus, jeecgboot/JeecgBoot, lenve/vhr, YunaiV/ruoyi-vue-pro, yangzongzhuan/RuoYi-Cloud, pig-mesh/pig, newbee-ltd/newbee-mall, stylefeng/Guns, renrenio/renren-fast, o2oa/o2oa, chillzhuang/SpringBlade, dromara/dante-cloud, linlinjava/litemall, metersphere/metersphere, apache/dubbo, apache/fineract, apache/rocketmq, alibaba/nacos, apache/shardingsphere, spring-projects/spring-boot, spring-projects/spring-framework, alibaba/druid, spring-projects/spring-petclinic, elunez/eladmin, keycloak/keycloak, flowable/flowable-engine, Activiti/Activiti, hibernate/hibernate-orm, dhis2/dhis2-core, BroadleafCommerce/BroadleafCommerce): their call links are read from the compiled classes, so their method and link counts are higher than a scan of the same source alone would give. The remaining 8 are scanned from source only. Per-system build results: [docs/BUILD_LOG.md](docs/BUILD_LOG.md).

**What this covers, and what it does not yet.** 41 systems are not enough to stand for the open-source community as a whole. The corpus is being extended step by step, with the goal of reaching a sample proportion that is statistically meaningful. Until then, the reference lines describe this corpus.

**One link count still to be explained.** yudaocode/yudao-ui-admin-vue3 alone accounts for about 19% of all links (3,169,426 links for 18,094 objects, about 175 links per object, far above the other systems). The cause has not been attributed yet; see [docs/CORPUS.md](docs/CORPUS.md).

Source version, snapshot and per-repository detail: [docs/CORPUS.md](docs/CORPUS.md).

## How to use it

1. Connect your system's repository on [kengine.ai](https://kengine.ai).
2. The engine builds its knowledge graph and computes the measurements.
3. Compare your values with the reference lines above to see where the system sits.

Reference lines move with each rescan, so compare against the baseline date shown here.

## Where the data comes from

- **One analyzer version.** All 41 systems are measured with the same analyzer version.
- **Every system passed the pipeline.** Scan, graph build, metric computation and the consistency step completed for 41 of 41 repositories, with 0 failed and none missing.
- **Cross-checked lines.** For giant-class share, cyclomatic complexity (P90), test-method share, giant-method share, one of the two counts behind the line was compared, system by system, with a separate filtered count from the server: 33 of 33 match on every line.
- **Lines without a cross-check yet.** circular dependency density, package dependency density are computed in one pass from the package dependency list; there is no second check for these lines yet.
- **File counts.** Compared with the server's own count for each repository: 33 of 41 match.
- **Check it yourself.** Per-repository reports, pipeline conclusions and aggregates are all in this repository (`reports/`, `pipeline-status/`, `census/`); the method is in [docs/PIPELINE.md](docs/PIPELINE.md).
- **Refreshed monthly.** On the first day of each month the baseline is refreshed: a system is rescanned when its upstream HEAD has moved, otherwise it keeps its previous measurement. [This baseline's run](https://github.com/asdm-ai/asdm-ke-index/actions/runs/46263587349): 2026-11-29, 12:41–17:21 UTC, 4h 40m 02s.

## Scope and limits

1. **A curated selection, not a random sample.** The corpus is a tiered pick of well-known Java repositories and carries self-selection bias. The reference lines are not an industry survey or an industry benchmark.
2. **Whole-corpus only.** Each reference line covers all 33 systems together. No single type has 30 or more systems yet, so there are no per-type reference lines.
3. **Back-end Java only.** Frontend projects take part in the scale statistics only.
4. **Three systems carry little Java at their current version** (stylefeng/Guns, thinkgem/jeesite, dromara/dante-cloud), which limits how representative they are for the reference lines.
5. **Lines are physical lines**, comments and blank lines included, not SLOC. The definition is in [docs/CORPUS.md](docs/CORPUS.md).
6. **A single point in time.** The baseline is a cross-section that is refreshed with each rescan.

## License and citation

- License: [Apache License 2.0](LICENSE).
- Cite as: ASDM KE Index, baseline run #63 (`46263587349`), 2026-11-29.
- Corpus: every system is an open-source project owned by its respective authors. This repository publishes counts and metric values only and contains no source code of the corpus.
- Feedback: [Issues](https://github.com/asdm-ai/asdm-ke-index/issues).
