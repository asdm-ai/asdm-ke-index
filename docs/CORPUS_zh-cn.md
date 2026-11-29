# 语料：逐仓明细

[English](CORPUS.md) | 简体中文

[参考线](../README_zh-cn.md)背后的全部仓库，含快照、规模与管线结论。基线 2026-11-29，run #63（`46263587349`）。

## 分层

| 分层 | 仓数 | 形态 |
|---|---|---|
| A · 业务系统 | 18 | Java 脚手架与业务系统，以及电商、办公、工具类业务系统 |
| B · 大型多模块 | 8 | 超大型多模块仓库：Apache 系中间件与 Spring 生态基石 |
| C · JPA 企业应用 | 8 | JPA 形态的系统：IAM / BPM / ERP 应用与 JPA 实现本体 |
| D · 前端工程 | 7 | 业务系统的官方前端仓库（Vue 系） |

> 全量清单见 [repos.yaml](../repos.yaml)。快照 ID 截取前 8 位（完整值见 `census/summary.json` 的 repos 区）。

## 全部仓库

| # | owner/repo | 分层 | 快照 | 源码版本 | 报告 | 对象数 | 链接数 | 文件数 | Java 文件 | 行数 | Java 行数 | 管线 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [macrozheng/mall](https://github.com/macrozheng/mall) | A | `104877ef` | `dcaa93b3` | [report](../reports/macrozheng/mall.json) | 23,892 | 74,267 | 717 | 524 | 155,807 | 85,434 | ✅ |
| 2 | [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | A | `867c82e8` | `04c442fe` | [report](../reports/macrozheng/mall-swarm.json) | 24,051 | 74,560 | 782 | 533 | 158,492 | 87,880 | ✅ |
| 3 | [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | A | `756caa24` | `c61d958a` | [report](../reports/yangzongzhuan/RuoYi-Vue.json) | 2,655 | 10,965 | 334 | 266 | 43,618 | 34,332 | ✅ |
| 4 | [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | A | `a3e8b577` | `835246eb` | [report](../reports/dromara/RuoYi-Vue-Plus.json) | 8,692 | 42,101 | 980 | 766 | 113,995 | 83,151 | ✅ |
| 5 | [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | A | `3f1b932d` | `6184e244` | [report](../reports/jeecgboot/JeecgBoot.json) | 19,833 | 143,837 | 4,020 | 995 | 803,350 | 136,494 | ✅ |
| 6 | [lenve/vhr](https://github.com/lenve/vhr) | A | `a359e4fa` | `28a9f8a5` | [report](../reports/lenve/vhr.json) | 992 | 1,825 | 242 | 91 | 20,328 | 5,581 | ✅ |
| 7 | [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | A | `129fe355` | `b83aa632` | [report](../reports/YunaiV/ruoyi-vue-pro.json) | 56,647 | 282,802 | 9,875 | 8,330 | 1,108,839 | 881,751 | ✅ |
| 8 | [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | A | `e7f1c4d0` | `5db048bb` | [report](../reports/yangzongzhuan/RuoYi-Cloud.json) | 2,621 | 11,817 | 407 | 274 | 43,949 | 32,652 | ✅ |
| 9 | [pig-mesh/pig](https://github.com/pig-mesh/pig) | A | `3d9872f0` | `0d57d08f` | [report](../reports/pig-mesh/pig.json) | 5,344 | 21,419 | 708 | 563 | 61,689 | 49,370 | ✅ |
| 10 | [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | A | `fad84fb5` | `a069069b` | [report](../reports/newbee-ltd/newbee-mall.json) | 936 | 2,439 | 318 | 88 | 118,606 | 7,609 | ✅ |
| 11 | [stylefeng/Guns](https://github.com/stylefeng/Guns) | A ⚠️ | `9dda3f5a` | `2a129477` | [report](../reports/stylefeng/Guns.json) | 1,380 | 10,057 | 406 | 18 | 60,821 | 1,210 | ✅ |
| 12 | [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | A | `41ba483e` | `75148ab5` | [report](../reports/renrenio/renren-fast.json) | 1,086 | 4,985 | 223 | 143 | 39,002 | 8,821 | ✅ |
| 13 | [thinkgem/jeesite](https://github.com/thinkgem/jeesite) | A ⚠️ | `5cc243fe` | `20164b97` | [report](../reports/thinkgem/jeesite.json) | 2,800 | 15,655 | 887 | 0 | 97,570 | 0 | ✅ |
| 14 | [o2oa/o2oa](https://github.com/o2oa/o2oa) | A | `0218e148` | `8ef0c45b` | [report](../reports/o2oa/o2oa.json) | 77,534 | 902,088 | 27,937 | 7,828 | 2,752,717 | 774,243 | ✅ |
| 15 | [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | A | `779fd2e5` | `4995ddb7` | [report](../reports/chillzhuang/SpringBlade.json) | 1,783 | 6,255 | 423 | 258 | 34,554 | 17,484 | ✅ |
| 16 | [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | A ⚠️ | `2cdd68f7` | `c0402026` | [report](../reports/dromara/dante-cloud.json) | 493 | 791 | 892 | 77 | 144,080 | 5,737 | ✅ |
| 17 | [linlinjava/litemall](https://github.com/linlinjava/litemall) | A | `4de8e93f` | `a1ef964a` | [report](../reports/linlinjava/litemall.json) | 13,409 | 43,055 | 1,591 | 333 | 227,993 | 116,435 | ✅ |
| 18 | [metersphere/metersphere](https://github.com/metersphere/metersphere) | A | `a5733632` | `f1565d99` | [report](../reports/metersphere/metersphere.json) | 76,947 | 321,858 | 4,716 | 2,706 | 860,678 | 372,881 | ✅ |
| 19 | [apache/dubbo](https://github.com/apache/dubbo) | B | `d090734f` | `c8506d47` | [report](../reports/apache/dubbo.json) | 40,409 | 204,788 | 5,121 | 4,242 | 579,069 | 524,116 | ✅ |
| 20 | [apache/fineract](https://github.com/apache/fineract) | B | `91fd0b23` | `a051dc14` | [report](../reports/apache/fineract.json) | 147,900 | 492,020 | 9,220 | 7,742 | 1,551,678 | 1,017,785 | ✅ |
| 21 | [apache/rocketmq](https://github.com/apache/rocketmq) | B | `3ac732a2` | `19352a24` | [report](../reports/apache/rocketmq.json) | 40,814 | 173,990 | 2,812 | 2,325 | 440,140 | 405,045 | ✅ |
| 22 | [alibaba/nacos](https://github.com/alibaba/nacos) | B | `97e4fdbb` | `a82b95ac` | [report](../reports/alibaba/nacos.json) | 69,924 | 515,190 | 7,382 | 5,442 | 1,320,342 | 849,146 | ✅ |
| 23 | [apache/shardingsphere](https://github.com/apache/shardingsphere) | B | `9ad0f062` | `ed912d80` | [report](../reports/apache/shardingsphere.json) | 167,828 | 635,003 | 17,471 | 9,919 | 1,503,066 | 838,128 | ✅ |
| 24 | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | B | `3dd6e91e` | `bdad4a35` | [report](../reports/spring-projects/spring-boot.json) | 77,098 | 233,307 | 11,620 | 8,443 | 922,852 | 752,539 | ✅ |
| 25 | [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | B | `66d8aa89` | `fe4f1859` | [report](../reports/spring-projects/spring-framework.json) | 120,555 | 597,646 | 11,402 | 9,244 | 1,595,744 | 1,430,870 | ✅ |
| 26 | [alibaba/druid](https://github.com/alibaba/druid) | B | `fe51de02` | `fa8dc991` | [report](../reports/alibaba/druid.json) | 41,932 | 4,725,397 | 6,740 | 5,359 | 702,517 | 598,992 | ✅ |
| 27 | [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | C | `4a540109` | `6b2ad3e4` | [report](../reports/spring-projects/spring-petclinic.json) | 285 | 780 | 133 | 50 | 27,735 | 4,304 | ✅ |
| 28 | [elunez/eladmin](https://github.com/elunez/eladmin) | C | `8389435e` | `646c58c3` | [report](../reports/elunez/eladmin.json) | 2,330 | 8,177 | 305 | 274 | 26,578 | 23,267 | ✅ |
| 29 | [keycloak/keycloak](https://github.com/keycloak/keycloak) | C | `9513ea89` | `94ec569e` | [report](../reports/keycloak/keycloak.json) | 98,268 | 1,007,218 | 13,545 | 8,724 | 1,856,388 | 1,313,444 | ✅ |
| 30 | [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | C | `19d2bc30` | `18735ec8` | [report](../reports/flowable/flowable-engine.json) | 77,167 | 312,030 | 16,202 | 8,082 | 1,730,890 | 1,086,949 | ✅ |
| 31 | [Activiti/Activiti](https://github.com/Activiti/Activiti) | C | `a714c327` | `c06c5c68` | [report](../reports/Activiti/Activiti.json) | 24,784 | 118,845 | 5,387 | 3,095 | 476,182 | 353,553 | ✅ |
| 32 | [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | C | `e23cc11f` | `c394605c` | [report](../reports/hibernate/hibernate-orm.json) | 245,608 | 1,451,316 | 21,379 | 19,292 | 2,488,703 | 2,317,204 | ✅ |
| 33 | [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | C | `58a2f1c0` | `4a5d867e` | [report](../reports/dhis2/dhis2-core.json) | 73,708 | 524,410 | 10,302 | 6,673 | 1,624,798 | 1,292,750 | ✅ |
| 34 | [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | C | `42c6eff8` | `0ffc1de7` | [report](../reports/BroadleafCommerce/BroadleafCommerce.json) | 27,373 | 162,131 | 3,866 | 2,983 | 563,954 | 353,597 | ✅ |
| 35 | [macrozheng/mall-admin-web](https://github.com/macrozheng/mall-admin-web) | D | `a9ea2b99` | `81fc17e5` | [report](../reports/macrozheng/mall-admin-web.json) | 1,662 | 29,228 | 358 | 0 | 36,098 | 0 | ✅ |
| 36 | [yangzongzhuan/RuoYi-Vue3](https://github.com/yangzongzhuan/RuoYi-Vue3) | D | `f98278f7` | `3c2b70c3` | [report](../reports/yangzongzhuan/RuoYi-Vue3.json) | 1,078 | 6,243 | 281 | 0 | 26,397 | 0 | ✅ |
| 37 | [jeecgboot/jeecgboot-vue3](https://github.com/jeecgboot/jeecgboot-vue3) | D | `5802e1ef` | `defd8d93` | [report](../reports/jeecgboot/jeecgboot-vue3.json) | 4,755 | 25,600 | 1,424 | 0 | 173,262 | 0 | ✅ |
| 38 | [pig-mesh/pig-ui](https://github.com/pig-mesh/pig-ui) | D | `11e95353` | `ecdb12ba` | [report](../reports/pig-mesh/pig-ui.json) | 1,974 | 11,417 | 479 | 0 | 59,233 | 0 | ✅ |
| 39 | [yudaocode/yudao-ui-admin-vue3](https://github.com/yudaocode/yudao-ui-admin-vue3) | D | `0cc051e4` | `09932226` | [report](../reports/yudaocode/yudao-ui-admin-vue3.json) | 18,094 | 3,169,426 | 3,540 | 0 | 941,407 | 0 | ✅ |
| 40 | [elunez/eladmin-web](https://github.com/elunez/eladmin-web) | D | `52df4d82` | `6e20207b` | [report](../reports/elunez/eladmin-web.json) | 538 | 1,133 | 279 | 0 | 18,332 | 0 | ✅ |
| 41 | [newbee-ltd/newbee-mall-vue3-app](https://github.com/newbee-ltd/newbee-mall-vue3-app) | D | `c406ff31` | `07740cba` | [report](../reports/newbee-ltd/newbee-mall-vue3-app.json) | 181 | 382 | 59 | 0 | 10,854 | 0 | ✅ |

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
| 文件数 | 204,765 | 59 | 27,937 |
| Java 文件数 | 125,682 | 0 | 19,292 |
| 总行数 | 25,522,307 | 10,854 | 2,752,717 |
| Java 行数 | 15,862,754 | 0 | 2,317,204 |

Java 占全部计入行数的 62.2%、计入文件数的 61.4%。41 个仓在 git 中共有 205,706 个 tracked 文件（计入文本 186,722 个，判定为二进制并跳过 18,043 个）。

### 跨仓分布

| 指标 | N | 缺失 | Min | P25 | P50 | P75 | P90 | Max | 合计 | 均值 |
|---|---|---|---|---|---|---|---|---|---|---|
| 文件数 `fileCount` | 41 | 0 | 59 | 406 | 1,424 | 7,382 | 13,545 | 27,937 | 204,765 | 4,994 |
| Java 文件数 `javaFiles` | 41 | 0 | 0 | 77 | 533 | 5,442 | 8,443 | 19,292 | 125,682 | 3,065 |
| 总行数 `lineCount` | 41 | 0 | 10,854 | 43,949 | 173,262 | 941,407 | 1,624,798 | 2,752,717 | 25,522,307 | 622,495 |
| Java 行数 `javaLines` | 41 | 0 | 0 | 5,581 | 85,434 | 752,539 | 1,086,949 | 2,317,204 | 15,862,754 | 386,896 |

分位数为 `census/summary.json` 中的最近秩取值。

### 分层对照

| 分层 | 仓数 | 文件数中位 | 行数中位 | Java 行数中位 | Java 行数合计 |
|---|---|---|---|---|---|
| 业务系统 | 18 | 749 | 116,300 | 41,851 | 2,701,065 |
| 大型多模块 | 8 | 8,301 | 1,121,597 | 795,333 | 6,416,621 |
| JPA 企业应用 | 8 | 7,844 | 1,094,376 | 720,273 | 6,745,068 |
| 前端工程 | 7 | 358 | 36,098 | 0 | 0 |

### 规模最大的仓

按 Java 行数：

| 仓库 | Java 行数 | 行数 | Java 文件 | 文件数 |
|---|---|---|---|---|
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | 2,317,204 | 2,488,703 | 19,292 | 21,379 |
| [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | 1,430,870 | 1,595,744 | 9,244 | 11,402 |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | 1,313,444 | 1,856,388 | 8,724 | 13,545 |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | 1,292,750 | 1,624,798 | 6,673 | 10,302 |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | 1,086,949 | 1,730,890 | 8,082 | 16,202 |

按总行数：

| 仓库 | Java 行数 | 行数 | Java 文件 | 文件数 |
|---|---|---|---|---|
| [o2oa/o2oa](https://github.com/o2oa/o2oa) | 774,243 | 2,752,717 | 7,828 | 27,937 |
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | 2,317,204 | 2,488,703 | 19,292 | 21,379 |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | 1,313,444 | 1,856,388 | 8,724 | 13,545 |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | 1,086,949 | 1,730,890 | 8,082 | 16,202 |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | 1,292,750 | 1,624,798 | 6,673 | 10,302 |

### 分语言行数

| 语言（按扩展名） | 行数 | 占比 | 文件数 |
|---|---|---|---|
| `java` | 15,862,754 | 62.2% | 125,682 |
| `javascript` | 1,952,601 | 7.7% | 5,818 |
| `other` | 1,595,407 | 6.3% | 30,815 |
| `json` | 1,228,464 | 4.8% | 2,283 |
| `vue` | 1,068,553 | 4.2% | 5,629 |
| `xml` | 1,013,622 | 4.0% | 13,462 |
| `typescript` | 421,964 | 1.7% | 4,205 |
| `sql` | 405,310 | 1.6% | 4,429 |
| `html` | 387,848 | 1.5% | 2,016 |
| `markdown` | 315,580 | 1.2% | 2,141 |
| 其余（11 种） | 1,270,204 | 5.0% | 8,285 |

- **Java 行数是首要的规模参照。** 总行数会被非代码文件抬高：apache/fineract 的 `other` 桶（未识别扩展名）单项就有 301,729 行。
- 分语言明细（`linesByLanguage` / `filesByLanguage`）见各 report。
