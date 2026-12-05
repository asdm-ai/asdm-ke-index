# 语料：逐仓明细

[English](CORPUS.md) | 简体中文

[参考线](../README_zh-cn.md)背后的全部仓库，含快照、规模与管线结论。基线 2026-12-05，run #67（`47529222394`）。

## 分层

| 分层 | 仓数 | 形态 |
|---|---|---|
| A · 业务系统 | 18 | Java 脚手架与业务系统，以及电商、办公、工具类业务系统 |
| B · 大型多模块 | 8 | 超大型多模块仓库：Apache 系中间件与 Spring 生态基石 |
| C · JPA 企业应用 | 8 | JPA 形态的系统：IAM / BPM / ERP 应用与 JPA 实现本体 |
| D · 前端工程 | 6 | 业务系统的官方前端仓库（Vue 系） |

> 全量清单见 [repos.yaml](../repos.yaml)。快照 ID 截取前 8 位（完整值见 `census/summary.json` 的 repos 区）。

## 全部仓库

| # | owner/repo | 分层 | 快照 | 源码版本 | 报告 | 对象数 | 链接数 | 文件数 | Java 文件 | 行数 | Java 行数 | 管线 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [macrozheng/mall](https://github.com/macrozheng/mall) | A | `e2894775` | `dcaa93b3` | [report](../reports/macrozheng/mall.json) | 23,892 | 74,267 | 717 | 524 | 155,807 | 85,434 | ✅ |
| 2 | [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | A | `2280df3e` | `04c442fe` | [report](../reports/macrozheng/mall-swarm.json) | 24,051 | 74,560 | 782 | 533 | 158,492 | 87,880 | ✅ |
| 3 | [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | A | `c5d95e68` | `2425b100` | [report](../reports/yangzongzhuan/RuoYi-Vue.json) | 2,655 | 10,973 | 334 | 266 | 43,622 | 34,336 | ✅ |
| 4 | [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | A | `bc184db8` | `835246eb` | [report](../reports/dromara/RuoYi-Vue-Plus.json) | 8,692 | 42,101 | 980 | 766 | 113,995 | 83,151 | ✅ |
| 5 | [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | A | `a36f6d3f` | `909c8043` | [report](../reports/jeecgboot/JeecgBoot.json) | 19,833 | 143,837 | 4,020 | 995 | 803,356 | 136,494 | ✅ |
| 6 | [lenve/vhr](https://github.com/lenve/vhr) | A | `13d84031` | `28a9f8a5` | [report](../reports/lenve/vhr.json) | 992 | 1,825 | 242 | 91 | 20,328 | 5,581 | ✅ |
| 7 | [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | A | `0915f4c7` | `cbc3ae1b` | [report](../reports/YunaiV/ruoyi-vue-pro.json) | 57,904 | 290,011 | 9,931 | 8,376 | 1,175,852 | 910,692 | ✅ |
| 8 | [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | A | `62484374` | `87313126` | [report](../reports/yangzongzhuan/RuoYi-Cloud.json) | 2,621 | 11,825 | 407 | 274 | 43,953 | 32,656 | ✅ |
| 9 | [pig-mesh/pig](https://github.com/pig-mesh/pig) | A | `4e0fb929` | `0d57d08f` | [report](../reports/pig-mesh/pig.json) | 5,344 | 21,419 | 708 | 563 | 61,689 | 49,370 | ✅ |
| 10 | [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | A | `643a2013` | `a069069b` | [report](../reports/newbee-ltd/newbee-mall.json) | 936 | 2,439 | 318 | 88 | 118,606 | 7,609 | ✅ |
| 11 | [stylefeng/Guns](https://github.com/stylefeng/Guns) | A ⚠️ | `f65ec3e2` | `2a129477` | [report](../reports/stylefeng/Guns.json) | 1,380 | 10,057 | 406 | 18 | 60,821 | 1,210 | ✅ |
| 12 | [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | A | `5242f3ba` | `75148ab5` | [report](../reports/renrenio/renren-fast.json) | 1,086 | 4,985 | 223 | 143 | 39,002 | 8,821 | ✅ |
| 13 | [thinkgem/jeesite](https://github.com/thinkgem/jeesite) | A ⚠️ | `61fec4ab` | `20164b97` | [report](../reports/thinkgem/jeesite.json) | 2,800 | 15,655 | 887 | 0 | 97,570 | 0 | ✅ |
| 14 | [o2oa/o2oa](https://github.com/o2oa/o2oa) | A | `ad024f37` | `8ef0c45b` | [report](../reports/o2oa/o2oa.json) | 77,534 | 902,088 | 27,937 | 7,828 | 2,752,717 | 774,243 | ✅ |
| 15 | [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | A | `5a70d466` | `33e9525a` | [report](../reports/chillzhuang/SpringBlade.json) | 1,781 | 6,246 | 423 | 258 | 34,530 | 17,463 | ✅ |
| 16 | [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | A ⚠️ | `546f214f` | `c0402026` | [report](../reports/dromara/dante-cloud.json) | 493 | 791 | 892 | 77 | 144,080 | 5,737 | ✅ |
| 17 | [linlinjava/litemall](https://github.com/linlinjava/litemall) | A | `6565b2df` | `a1ef964a` | [report](../reports/linlinjava/litemall.json) | 13,409 | 43,055 | 1,591 | 333 | 227,993 | 116,435 | ✅ |
| 18 | [metersphere/metersphere](https://github.com/metersphere/metersphere) | A | `583b855a` | `6d893124` | [report](../reports/metersphere/metersphere.json) | 77,052 | 323,301 | 4,724 | 2,714 | 862,087 | 374,270 | ✅ |
| 19 | [apache/dubbo](https://github.com/apache/dubbo) | B | `8a27eac3` | `4a3c652f` | [report](../reports/apache/dubbo.json) | 40,461 | 204,980 | 5,123 | 4,244 | 579,669 | 524,706 | ✅ |
| 20 | [apache/fineract](https://github.com/apache/fineract) | B | `05348e4f` | `23c0f7f3` | [report](../reports/apache/fineract.json) | 150,055 | 504,783 | 9,446 | 7,944 | 1,584,304 | 1,046,838 | ✅ |
| 21 | [apache/rocketmq](https://github.com/apache/rocketmq) | B | `260ee375` | `b58f191f` | [report](../reports/apache/rocketmq.json) | 40,826 | 174,094 | 2,813 | 2,326 | 440,396 | 405,301 | ✅ |
| 22 | [alibaba/nacos](https://github.com/alibaba/nacos) | B | `5aa52ed8` | `d58e2bf4` | [report](../reports/alibaba/nacos.json) | 69,935 | 515,239 | 7,382 | 5,442 | 1,320,668 | 849,326 | ✅ |
| 23 | [apache/shardingsphere](https://github.com/apache/shardingsphere) | B | `86a730b6` | `ac52459b` | [report](../reports/apache/shardingsphere.json) | 168,103 | 636,953 | 17,485 | 9,932 | 1,507,609 | 842,399 | ✅ |
| 24 | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | B | `823b5396` | `95d5c299` | [report](../reports/spring-projects/spring-boot.json) | 77,117 | 233,370 | 11,620 | 8,443 | 923,039 | 752,716 | ✅ |
| 25 | [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | B | `f1d8bfc2` | `36e544dc` | [report](../reports/spring-projects/spring-framework.json) | 120,610 | 597,884 | 11,405 | 9,246 | 1,596,298 | 1,431,371 | ✅ |
| 26 | [alibaba/druid](https://github.com/alibaba/druid) | B | `c4e8e997` | `fa8dc991` | [report](../reports/alibaba/druid.json) | 41,932 | 4,725,397 | 6,740 | 5,359 | 702,517 | 598,992 | ✅ |
| 27 | [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | C | `b9023bfd` | `1a87d298` | [report](../reports/spring-projects/spring-petclinic.json) | 287 | 782 | 133 | 50 | 27,756 | 4,323 | ✅ |
| 28 | [elunez/eladmin](https://github.com/elunez/eladmin) | C | `3b4efe62` | `bc16c2cf` | [report](../reports/elunez/eladmin.json) | 2,097 | 6,838 | 608 | 299 | 50,341 | 26,147 | ✅ |
| 29 | [keycloak/keycloak](https://github.com/keycloak/keycloak) | C | `55a25a33` | `c41e335a` | [report](../reports/keycloak/keycloak.json) | 98,517 | 1,007,435 | 13,575 | 8,729 | 1,862,980 | 1,312,787 | ✅ |
| 30 | [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | C | `79cff83c` | `9d05b6fe` | [report](../reports/flowable/flowable-engine.json) | 77,298 | 312,709 | 16,220 | 8,095 | 1,733,015 | 1,088,954 | ✅ |
| 31 | [Activiti/Activiti](https://github.com/Activiti/Activiti) | C | `df179190` | `dab057e0` | [report](../reports/Activiti/Activiti.json) | 24,784 | 118,845 | 5,387 | 3,095 | 476,162 | 353,568 | ✅ |
| 32 | [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | C | `3b7c4eb6` | `69205531` | [report](../reports/hibernate/hibernate-orm.json) | 249,809 | 1,479,268 | 21,570 | 19,481 | 2,521,742 | 2,349,970 | ✅ |
| 33 | [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | C | `d2115f0b` | `9d27ab22` | [report](../reports/dhis2/dhis2-core.json) | 74,417 | 529,231 | 10,331 | 6,707 | 1,636,650 | 1,304,245 | ✅ |
| 34 | [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | C | `721778bf` | `c7fad425` | [report](../reports/BroadleafCommerce/BroadleafCommerce.json) | 27,395 | 162,208 | 3,868 | 2,984 | 564,269 | 353,888 | ✅ |
| 35 | [macrozheng/mall-admin-web](https://github.com/macrozheng/mall-admin-web) | D | `2598a250` | `81fc17e5` | [report](../reports/macrozheng/mall-admin-web.json) | 1,662 | 29,228 | 358 | 0 | 36,098 | 0 | ✅ |
| 36 | [yangzongzhuan/RuoYi-Vue3](https://github.com/yangzongzhuan/RuoYi-Vue3) | D | `fa84a59b` | `3c2b70c3` | [report](../reports/yangzongzhuan/RuoYi-Vue3.json) | 1,078 | 6,243 | 281 | 0 | 26,397 | 0 | ✅ |
| 37 | [jeecgboot/jeecgboot-vue3](https://github.com/jeecgboot/jeecgboot-vue3) | D | `19accabf` | `defd8d93` | [report](../reports/jeecgboot/jeecgboot-vue3.json) | 4,755 | 25,600 | 1,424 | 0 | 173,262 | 0 | ✅ |
| 38 | [pig-mesh/pig-ui](https://github.com/pig-mesh/pig-ui) | D | `e882bdae` | `ecdb12ba` | [report](../reports/pig-mesh/pig-ui.json) | 1,974 | 11,417 | 479 | 0 | 59,233 | 0 | ✅ |
| 39 | [yudaocode/yudao-ui-admin-vue3](https://github.com/yudaocode/yudao-ui-admin-vue3) | D | `36f3e708` | `09932226` | [report](../reports/yudaocode/yudao-ui-admin-vue3.json) | 18,094 | 3,169,426 | 3,540 | 0 | 941,407 | 0 | ✅ |
| 40 | [newbee-ltd/newbee-mall-vue3-app](https://github.com/newbee-ltd/newbee-mall-vue3-app) | D | `230700ca` | `07740cba` | [report](../reports/newbee-ltd/newbee-mall-vue3-app.json) | 181 | 382 | 59 | 0 | 10,854 | 0 | ✅ |

## 语料说明

> ⚠️ **分层漂移**：3 个 A 层仓在当前 HEAD 上 `.java` 已不是最大的文件类别（stylefeng/Guns：18 个 `.java` 对 163 个 `.vue`；thinkgem/jeesite：0 个 `.java` 对 420 个 `.typescript`；dromara/dante-cloud：77 个 `.java` 对 637 个 `.sql`）。这些仓仍计入 A 层，但 Java 代码很少。

- **一处待归因的链接数**：yudaocode/yudao-ui-admin-vue3 的对象 18,094 个、链接 3,169,426 条（约每个对象 175 条，远高于其它仓）。

## 仓规模（文件数 / 行数）

仓规模在扫描的同时采集（`scan-one.sh` clone 之后、import 之前，同一工作树同一 HEAD），由 `scripts/repo-scale.py` 完成。它落在各 report 的 `report.metrics.D3.scale`，并在 `census/summary.json` 给出逐仓字段（`repos[]`）与跨仓分布（`cohort.scale`）。作为各指标的规模参照，不参与评分。

### 口径

| 字段 | 口径 |
|---|---|
| 文件数 `fileCount` | tracked 文件数，剔除分析器跳过目录（`target` / `build` / `dist` / `node_modules` 等）与符号链接等非普通文件；与分析器 `Repository.fileCount` 同口径，扫描时逐仓对照（不一致只告警不置红） |
| Java 文件 `javaFiles` | 其中 `.java` 文件数 |
| 总行数 `lineCount` | 文本文件的物理行数，含注释与空行，**不是 SLOC**；二进制文件（首 8000 字节含 NUL）不计 |
| Java 行数 `javaLines` | 其中 `.java` 文件的物理行数 |

### 全库合计

| 指标 | 全部仓合计 | 最小仓 | 最大仓 |
|---|---|---|---|
| 文件数 | 205,369 | 59 | 27,937 |
| Java 文件数 | 126,223 | 0 | 19,481 |
| 总行数 | 25,689,166 | 10,854 | 2,752,717 |
| Java 行数 | 15,976,913 | 0 | 2,349,970 |

Java 占全部计入行数的 62.2%、计入文件数的 61.5%。40 个仓在 git 中共有 206,307 个 tracked 文件（计入文本 187,333 个，判定为二进制并跳过 18,036 个）。

### 跨仓分布

| 指标 | N | 缺失 | Min | P25 | P50 | P75 | P90 | Max | 合计 | 均值 |
|---|---|---|---|---|---|---|---|---|---|---|
| 文件数 `fileCount` | 40 | 0 | 59 | 407 | 1,424 | 7,382 | 13,575 | 27,937 | 205,369 | 5,134 |
| Java 文件数 `javaFiles` | 40 | 0 | 0 | 77 | 533 | 5,442 | 8,443 | 19,481 | 126,223 | 3,156 |
| 总行数 `lineCount` | 40 | 0 | 10,854 | 50,341 | 173,262 | 941,407 | 1,636,650 | 2,752,717 | 25,689,166 | 642,229 |
| Java 行数 `javaLines` | 40 | 0 | 0 | 5,581 | 85,434 | 752,716 | 1,088,954 | 2,349,970 | 15,976,913 | 399,423 |

分位数为 `census/summary.json` 中的最近秩取值。

### 分层对照

| 分层 | 仓数 | 文件数中位 | 行数中位 | Java 行数中位 | Java 行数合计 |
|---|---|---|---|---|---|
| 业务系统 | 18 | 749 | 116,300 | 41,853 | 2,731,382 |
| 大型多模块 | 8 | 8,414 | 1,121,853 | 797,557 | 6,451,649 |
| JPA 企业应用 | 8 | 7,859 | 1,100,459 | 721,421 | 6,793,882 |
| 前端工程 | 6 | 418 | 47,665 | 0 | 0 |

### 规模最大的仓

按 Java 行数：

| 仓库 | Java 行数 | 行数 | Java 文件 | 文件数 |
|---|---|---|---|---|
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | 2,349,970 | 2,521,742 | 19,481 | 21,570 |
| [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | 1,431,371 | 1,596,298 | 9,246 | 11,405 |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | 1,312,787 | 1,862,980 | 8,729 | 13,575 |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | 1,304,245 | 1,636,650 | 6,707 | 10,331 |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | 1,088,954 | 1,733,015 | 8,095 | 16,220 |

按总行数：

| 仓库 | Java 行数 | 行数 | Java 文件 | 文件数 |
|---|---|---|---|---|
| [o2oa/o2oa](https://github.com/o2oa/o2oa) | 774,243 | 2,752,717 | 7,828 | 27,937 |
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | 2,349,970 | 2,521,742 | 19,481 | 21,570 |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | 1,312,787 | 1,862,980 | 8,729 | 13,575 |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | 1,088,954 | 1,733,015 | 8,095 | 16,220 |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | 1,304,245 | 1,636,650 | 6,707 | 10,331 |

### 分语言行数

| 语言（按扩展名） | 行数 | 占比 | 文件数 |
|---|---|---|---|
| `java` | 15,976,913 | 62.2% | 126,223 |
| `javascript` | 1,952,736 | 7.6% | 5,819 |
| `other` | 1,599,548 | 6.2% | 30,780 |
| `json` | 1,238,960 | 4.8% | 2,294 |
| `vue` | 1,070,123 | 4.2% | 5,629 |
| `xml` | 1,014,402 | 3.9% | 13,470 |
| `sql` | 433,031 | 1.7% | 4,429 |
| `typescript` | 422,919 | 1.6% | 4,226 |
| `html` | 387,847 | 1.5% | 2,016 |
| `markdown` | 316,538 | 1.2% | 2,146 |
| 其余（11 种） | 1,276,149 | 5.0% | 8,337 |

- **Java 行数是首要的规模参照。** 总行数会被非代码文件抬高：apache/fineract 的 `other` 桶（未识别扩展名）单项就有 304,536 行。
- 分语言明细（`linesByLanguage` / `filesByLanguage`）见各 report。
