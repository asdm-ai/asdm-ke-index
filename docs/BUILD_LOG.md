# Build log

English | [简体中文](BUILD_LOG_zh-cn.md)

Which of the 40 systems behind the [reference lines](../README.md) were scanned with compiled classes and which fell back to a scan from source alone. Current baseline: run #67 (`47529222394`).

A system listed in `build.yaml` is compiled before the import. When the compiled classes are present, the analyzer reads call links from the bytecode and recovers methods the source does not spell out (generated getters, setters, builders): that is bytecode mode. A failed build is not a pipeline failure. The system is scanned from source alone instead, and the fallback is marked here, in its report and in its pipeline status.

| Repository | Tool | JDK | Mode | Latest compile | Class files (main / test) | Methods derived from bytecode | Reason |
|---|---|---|---|---|---|---|---|
| [macrozheng/mall](https://github.com/macrozheng/mall) | maven | 17 | bytecode | ok | 758 / 4 | 10,570 | compiled |
| [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | maven | 17 | bytecode | ok | 763 / 6 | 10,377 | compiled |
| [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | maven | 17 | bytecode | ok | 285 / 0 | 433 | compiled |
| [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | maven | 21 | bytecode | ok | 896 / 114 | 4,402 | compiled |
| [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | maven | 17 | bytecode | ok | 995 / 56 | 5,090 | compiled |
| [lenve/vhr](https://github.com/lenve/vhr) | maven | 21 | bytecode | ok | 88 / 3 | 164 | compiled |
| [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | maven | 8 | bytecode | ok | 1,150 / 187 | 14,673 | compiled |
| [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | maven | 17 | bytecode | ok | 292 / 0 | 445 | compiled |
| [pig-mesh/pig](https://github.com/pig-mesh/pig) | maven | 17 | bytecode | ok | 593 / 27 | 2,994 | compiled |
| [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | maven | 8 | bytecode | ok | 89 / 0 | 155 | compiled |
| [stylefeng/Guns](https://github.com/stylefeng/Guns) | maven | 17 | bytecode | ok | 18 / 0 | 3 | compiled |
| [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | maven | 8 | bytecode | ok | 144 / 4 | 373 | compiled |
| [o2oa/o2oa](https://github.com/o2oa/o2oa) | maven | 11 | bytecode | ok, tests not compiled | 13,287 / 4 | 6,553 | compiled |
| [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | maven | 21 | bytecode | ok | 253 / 5 | 867 | compiled |
| [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | maven | 25 | bytecode | ok | 87 / 1 | 20 | compiled |
| [linlinjava/litemall](https://github.com/linlinjava/litemall) | maven | 8 | bytecode | ok | 590 / 0 | 797 | compiled |
| [metersphere/metersphere](https://github.com/metersphere/metersphere) | maven | 21 | bytecode | ok | 3,259 / 516 | 36,058 | compiled |
| [apache/dubbo](https://github.com/apache/dubbo) | maven | 8 | bytecode | ok | 3,331 / 2,436 | 6,515 | compiled |
| [apache/fineract](https://github.com/apache/fineract) | gradle | 25 | bytecode | ok | 12,968 / 2,507 | 92,491 | compiled |
| [apache/rocketmq](https://github.com/apache/rocketmq) | maven | 8 | bytecode | ok | 2,779 / 1,051 | 14,535 | compiled |
| [alibaba/nacos](https://github.com/alibaba/nacos) | maven | 17 | bytecode | ok | 4,601 / 3,389 | 13,764 | compiled |
| [apache/shardingsphere](https://github.com/apache/shardingsphere) | maven | 21 | bytecode | ok | 13,056 / 3,101 | 104,994 | compiled |
| [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | gradle | 25 | bytecode | ok | 7,649 / 7,745 | 11,703 | compiled |
| [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | gradle | 17 | bytecode | ok | 7,799 / 12,434 | 18,090 | compiled |
| [alibaba/druid](https://github.com/alibaba/druid) | maven | 17 | bytecode | ok | 2,102 / 3,997 | 4,230 | compiled |
| [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | gradle | 17 | bytecode | ok | 25 / 28 | 11 | compiled |
| [elunez/eladmin](https://github.com/elunez/eladmin) | maven | 8 | source (fell back) | failed (exit 1) | 0 / 0 | 230 | compile-failed |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | maven | 21 | bytecode | ok | 7,033 / 699 | 10,230 | compiled |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | maven | 17 | bytecode | ok | 4,326 / 1,910 | 10,878 | compiled |
| [Activiti/Activiti](https://github.com/Activiti/Activiti) | maven | 25 | bytecode | ok | 2,365 / 1,141 | 3,425 | compiled |
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | gradle | 25 | bytecode | ok | 49,778 / 0 | 61,494 | compiled |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | maven | 17 | bytecode | ok | 5,411 / 2,139 | 14,634 | compiled |
| [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | maven | 17 | bytecode | ok | 3,325 / 519 | 6,614 | compiled |

- **Bytecode mode**: 32 of 40 systems.
- **Fell back to source only**: 1 (a build was configured but did not succeed).
- **Source only, no build configured**: 7 systems; 7 of them were last scanned before the build step existed and carry no build record.

## How to read a row

- **Mode**: `bytecode` means the snapshot was built with the compiled classes; `source (fell back)` means the build was configured but did not succeed, so the snapshot comes from source alone.
- **Latest compile**: the outcome of the build in the last scan of that system. "failed this time, previous build kept" means the build failed on a later rescan and the earlier compiled snapshot was kept (the import was deduplicated).
- **Methods derived from bytecode**: methods in the snapshot that exist only through the bytecode path. A bytecode-mode row with `0` here means the analyzer fell back silently; the documentation generator refuses to publish in that case.
- **Class files**: compiled files found in the tree, main sources / test sources.
- **Reason**: why the row has its mode (codes in the table below). The suffix "(HTTP repositories unblocked on retry)" marks a Maven build that the built-in blocker for plain-HTTP repositories stopped and that was then run once more with that blocker overridden, because the POM declares such a repository.

| Reason | Meaning |
|---|---|
| `compiled` | main sources compiled and class files were present |
| `compile-failed` | the build command exited non-zero; everything it produced was removed before the import |
| `compile-timeout` | the build command exceeded its time limit |
| `no-class-files` | the build succeeded but produced no class files |
| `jdk-not-found` | the JDK named in `build.yaml` is not installed on the runner |
| `wrapper-not-found` | the repository has no Gradle wrapper |
| `invalid-config` | the entry in `build.yaml` is not valid |

## Where the details are

Per repository: `build/{owner}/{repo}.json` (command, exit codes, durations, the last 60 lines of compiler output). Per-system values and the bytecode cross-check: the `build` block of `reports/{owner}/{repo}.json`. The scan run: [this baseline](https://github.com/asdm-ai/asdm-ke-index/actions/runs/47529222394).
