<div align="center">

# ASDM KE Index

**让 AI 读懂企业十年旧系统，接手它的每一次迭代**

KE（存量系统认知引擎）的公开基准

[English](README.md) | 简体中文

![许可证: Apache 2.0](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-Apache%202.0-blue?style=flat-square) ![基线: 2026-11-29](https://img.shields.io/badge/%E5%9F%BA%E7%BA%BF-2026--11--29-green?style=flat-square) ![系统: 41](https://img.shields.io/badge/%E7%B3%BB%E7%BB%9F-41-blue?style=flat-square) ![代码行数: 2,552 万](https://img.shields.io/badge/%E4%BB%A3%E7%A0%81%E8%A1%8C%E6%95%B0-2%2C552%20%E4%B8%87-blue?style=flat-square) ![对象: 161 万](https://img.shields.io/badge/%E5%AF%B9%E8%B1%A1-161%20%E4%B8%87-blue?style=flat-square) ![参考线: 6 条](https://img.shields.io/badge/%E5%8F%82%E8%80%83%E7%BA%BF-6%20%E6%9D%A1-blue?style=flat-square)

</div>

---

[参考线](#参考线) · [数据规模与覆盖](#数据规模与覆盖) · [怎么用](#怎么用) · [复核方式](#数据怎么来的怎么复核) · [适用范围](#适用范围)

| 系统 | 代码行数 | 参考线 | 基线 |
|---|---|---|---|
| **41 个开源系统** | **2,552 万行** | **6 条** | **2026-11-29** |

## 它解决什么问题

AI 写代码已经很快，读懂一个维护了十年的系统却依然很慢。要让 AI 安全地接手旧系统的迭代，需要先回答三个问题：这个系统的结构有多纠缠？一处改动会波及哪里？它的质量处在什么水平？

KE 用知识图谱和影响面分析回答前两个问题。KE Index 回答第三个：它让 41 个知名开源 Java 系统跑过同一套引擎，把结果做成一把公开、可复核的尺子。你的系统接入之后，量出来的位置就有了参照。

读者是负责核心系统现代化的架构团队、正在大规模引入 AI 编码工具的研发组织，以及需要向管理层说明系统健康度的技术负责人。

## KE 能测什么

| 能力 | 回答的问题 | 参考线 |
|---|---|---|
| 读懂结构 | 模块之间的依赖有多纠缠 | 循环依赖密度、包依赖密度 |
| 看清质量 | 代码有多难改、测试有多少 | 巨型类占比、圈复杂度 P90、测试方法占比、巨型方法占比 |

当前发布的 6 条参考线全部针对后端 Java 代码。口径与原始数值见 [docs/METRICS_zh-cn.md](docs/METRICS_zh-cn.md)。

## 参考线

> 样本：41 个系统中的 33 个（其余 8 个为 7 个前端工程和 1 个没有 Java 包结构的仓）。基线：2026-11-29。复核方式见[数据怎么来的](#数据怎么来的怎么复核)。

| 指标 | 衡量什么 | 方向 | P25 | 中位数（P50） | P75 |
|---|---|---|---|---|---|
| 循环依赖密度 | 处在循环依赖中的包占全部包的比例（两个及以上的包互相可达即为成环） | 越低越好 | 9.1% | 21.3% | 42.2% |
| 包依赖密度 | 包与包之间的依赖边数除以包数 | 区间型 | 2.3617 | 4.3008 | 7.5628 |
| 巨型类占比 | 超过 500 行的类占全部类的比例 | 越低越好 | 0.42% | 2.2% | 3.3% |
| 圈复杂度 P90 | 90% 的方法圈复杂度不超过该值（在有圈复杂度取值的方法上取第 90 百分位） | 越低越好 | 2 | 3 | 3 |
| 测试方法占比（全部方法） | 测试方法占图谱中全部方法的比例，含只在编译产物里才出现的生成方法（getter、setter、builder） | 越高越好 | 0.40% | 2.0% | 13.2% |
| 测试方法占比（有源码方法体） | 测试方法占有源码方法体（行数大于 0）的方法的比例 | 越高越好 | 0.46% | 4.3% | 17.9% |
| 巨型方法占比 | 超过 80 行的方法占有行数记录的方法的比例 | 越低越好 | 0.14% | 0.30% | 0.72% |
**同一指标，两种分母。**测试方法占比列了两行。“全部方法”把图谱里的每个方法都算进去，包括只在编译产物里才出现的生成方法（getter、setter、builder）；“有源码方法体”只算能在源码里定位到的方法，因此不随一个系统是否带着编译产物扫描而变。只有“全部方法”一行有独立复核；“有源码方法体”一行由同一批数据算出，暂未单独复核。 当前 41 个系统中有 33 个是带着编译产物扫描的，“全部方法”一行在系统之间不可比；跨系统比较请看“有源码方法体”一行。


中位数把样本分成两半，P25 到 P75 覆盖中间一半的系统。"越低越好"的指标，你的值高于 P75，说明比四分之三的样本更严重。区间型指标不设优劣方向，落在 P25 到 P75 之间属于常见范围。

## 数据规模与覆盖

下表每个系统都由 KE 引擎实际扫描，没有任何数字取自第三方统计。对象与链接是 KE 为该系统构建的知识图谱中的节点与关系；文件数与行数取自所扫描提交上的源码树（行数为物理行，含注释与空行）。

41 个系统按 [repos.yaml](repos.yaml) 的顺序列出。

| # | 仓库 | 类型 | 对象 | 链接 | 文件数 | Java 文件 | 行数 | Java 行数 |
|---|---|---|---|---|---|---|---|---|
| 1 | [macrozheng/mall](https://github.com/macrozheng/mall) | 业务系统 | 23,892 | 74,267 | 717 | 524 | 155,807 | 85,434 |
| 2 | [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | 业务系统 | 24,051 | 74,560 | 782 | 533 | 158,492 | 87,880 |
| 3 | [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | 业务系统 | 2,655 | 10,965 | 334 | 266 | 43,618 | 34,332 |
| 4 | [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | 业务系统 | 8,692 | 42,101 | 980 | 766 | 113,995 | 83,151 |
| 5 | [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | 业务系统 | 19,833 | 143,837 | 4,020 | 995 | 803,350 | 136,494 |
| 6 | [lenve/vhr](https://github.com/lenve/vhr) | 业务系统 | 992 | 1,825 | 242 | 91 | 20,328 | 5,581 |
| 7 | [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | 业务系统 | 56,647 | 282,802 | 9,875 | 8,330 | 1,108,839 | 881,751 |
| 8 | [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | 业务系统 | 2,621 | 11,817 | 407 | 274 | 43,949 | 32,652 |
| 9 | [pig-mesh/pig](https://github.com/pig-mesh/pig) | 业务系统 | 5,344 | 21,419 | 708 | 563 | 61,689 | 49,370 |
| 10 | [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | 业务系统 | 936 | 2,439 | 318 | 88 | 118,606 | 7,609 |
| 11 | [stylefeng/Guns](https://github.com/stylefeng/Guns) | 业务系统 | 1,380 | 10,057 | 406 | 18 | 60,821 | 1,210 |
| 12 | [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | 业务系统 | 1,086 | 4,985 | 223 | 143 | 39,002 | 8,821 |
| 13 | [thinkgem/jeesite](https://github.com/thinkgem/jeesite) | 业务系统 | 2,800 | 15,655 | 887 | 0 | 97,570 | 0 |
| 14 | [o2oa/o2oa](https://github.com/o2oa/o2oa) | 业务系统 | 77,534 | 902,088 | 27,937 | 7,828 | 2,752,717 | 774,243 |
| 15 | [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | 业务系统 | 1,783 | 6,255 | 423 | 258 | 34,554 | 17,484 |
| 16 | [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | 业务系统 | 493 | 791 | 892 | 77 | 144,080 | 5,737 |
| 17 | [linlinjava/litemall](https://github.com/linlinjava/litemall) | 业务系统 | 13,409 | 43,055 | 1,591 | 333 | 227,993 | 116,435 |
| 18 | [metersphere/metersphere](https://github.com/metersphere/metersphere) | 业务系统 | 76,947 | 321,858 | 4,716 | 2,706 | 860,678 | 372,881 |
| 19 | [apache/dubbo](https://github.com/apache/dubbo) | 大型多模块 | 40,409 | 204,788 | 5,121 | 4,242 | 579,069 | 524,116 |
| 20 | [apache/fineract](https://github.com/apache/fineract) | 大型多模块 | 147,900 | 492,020 | 9,220 | 7,742 | 1,551,678 | 1,017,785 |
| 21 | [apache/rocketmq](https://github.com/apache/rocketmq) | 大型多模块 | 40,814 | 173,990 | 2,812 | 2,325 | 440,140 | 405,045 |
| 22 | [alibaba/nacos](https://github.com/alibaba/nacos) | 大型多模块 | 69,924 | 515,190 | 7,382 | 5,442 | 1,320,342 | 849,146 |
| 23 | [apache/shardingsphere](https://github.com/apache/shardingsphere) | 大型多模块 | 167,828 | 635,003 | 17,471 | 9,919 | 1,503,066 | 838,128 |
| 24 | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | 大型多模块 | 77,098 | 233,307 | 11,620 | 8,443 | 922,852 | 752,539 |
| 25 | [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | 大型多模块 | 120,555 | 597,646 | 11,402 | 9,244 | 1,595,744 | 1,430,870 |
| 26 | [alibaba/druid](https://github.com/alibaba/druid) | 大型多模块 | 41,932 | 4,725,397 | 6,740 | 5,359 | 702,517 | 598,992 |
| 27 | [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | JPA 企业应用 | 285 | 780 | 133 | 50 | 27,735 | 4,304 |
| 28 | [elunez/eladmin](https://github.com/elunez/eladmin) | JPA 企业应用 | 2,330 | 8,177 | 305 | 274 | 26,578 | 23,267 |
| 29 | [keycloak/keycloak](https://github.com/keycloak/keycloak) | JPA 企业应用 | 98,268 | 1,007,218 | 13,545 | 8,724 | 1,856,388 | 1,313,444 |
| 30 | [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | JPA 企业应用 | 77,167 | 312,030 | 16,202 | 8,082 | 1,730,890 | 1,086,949 |
| 31 | [Activiti/Activiti](https://github.com/Activiti/Activiti) | JPA 企业应用 | 24,784 | 118,845 | 5,387 | 3,095 | 476,182 | 353,553 |
| 32 | [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | JPA 企业应用 | 245,608 | 1,451,316 | 21,379 | 19,292 | 2,488,703 | 2,317,204 |
| 33 | [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | JPA 企业应用 | 73,708 | 524,410 | 10,302 | 6,673 | 1,624,798 | 1,292,750 |
| 34 | [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | JPA 企业应用 | 27,373 | 162,131 | 3,866 | 2,983 | 563,954 | 353,597 |
| 35 | [macrozheng/mall-admin-web](https://github.com/macrozheng/mall-admin-web) | 前端工程 | 1,662 | 29,228 | 358 | 0 | 36,098 | 0 |
| 36 | [yangzongzhuan/RuoYi-Vue3](https://github.com/yangzongzhuan/RuoYi-Vue3) | 前端工程 | 1,078 | 6,243 | 281 | 0 | 26,397 | 0 |
| 37 | [jeecgboot/jeecgboot-vue3](https://github.com/jeecgboot/jeecgboot-vue3) | 前端工程 | 4,755 | 25,600 | 1,424 | 0 | 173,262 | 0 |
| 38 | [pig-mesh/pig-ui](https://github.com/pig-mesh/pig-ui) | 前端工程 | 1,974 | 11,417 | 479 | 0 | 59,233 | 0 |
| 39 | [yudaocode/yudao-ui-admin-vue3](https://github.com/yudaocode/yudao-ui-admin-vue3) | 前端工程 | 18,094 | 3,169,426 | 3,540 | 0 | 941,407 | 0 |
| 40 | [elunez/eladmin-web](https://github.com/elunez/eladmin-web) | 前端工程 | 538 | 1,133 | 279 | 0 | 18,332 | 0 |
| 41 | [newbee-ltd/newbee-mall-vue3-app](https://github.com/newbee-ltd/newbee-mall-vue3-app) | 前端工程 | 181 | 382 | 59 | 0 | 10,854 | 0 |
| | **合计（41 个）** | | **1,605,360** | **16,376,453** | **204,765** | **125,682** | **25,522,307** | **15,862,754** |

- **业务系统（18）**：Java 脚手架与业务系统，以及电商、办公、工具类业务系统
- **大型多模块（8）**：超大型多模块仓库：Apache 系中间件与 Spring 生态基石
- **JPA 企业应用（8）**：JPA 形态的系统：IAM / BPM / ERP 应用与 JPA 实现本体
- **前端工程（7）**：业务系统的官方前端仓库（Vue 系）

**跨度。** 这些系统的代码规模从 10,854 行到 2,752,717 行（中位数 173,262 行），图谱对象从 181 个到 245,608 个。

**两种扫描模式。**41 个系统里有 33 个在扫描前先做了编译（macrozheng/mall、macrozheng/mall-swarm、yangzongzhuan/RuoYi-Vue、dromara/RuoYi-Vue-Plus、jeecgboot/JeecgBoot、lenve/vhr、YunaiV/ruoyi-vue-pro、yangzongzhuan/RuoYi-Cloud、pig-mesh/pig、newbee-ltd/newbee-mall、stylefeng/Guns、renrenio/renren-fast、o2oa/o2oa、chillzhuang/SpringBlade、dromara/dante-cloud、linlinjava/litemall、metersphere/metersphere、apache/dubbo、apache/fineract、apache/rocketmq、alibaba/nacos、apache/shardingsphere、spring-projects/spring-boot、spring-projects/spring-framework、alibaba/druid、spring-projects/spring-petclinic、elunez/eladmin、keycloak/keycloak、flowable/flowable-engine、Activiti/Activiti、hibernate/hibernate-orm、dhis2/dhis2-core、BroadleafCommerce/BroadleafCommerce）：调用链接取自编译后的 class 文件，它们的方法数与链接数会高于同一份源码只扫源码的结果。其余 8 个只扫源码。逐仓编译结论见 [docs/BUILD_LOG_zh-cn.md](docs/BUILD_LOG_zh-cn.md)。

**现在的覆盖范围与目标。** 41 个系统的规模还不足以代表整个开源社区的状态。语料在逐步扩展，目标是达到具备统计学价值的样本比例。在此之前，参考线反映的是这批语料的状况。

**有一处链接数尚未查明原因。**yudaocode/yudao-ui-admin-vue3 一个系统就占全部链接的约 19%（对象 18,094 个、链接 3,169,426 条，约每个对象 175 条，远高于其它系统）。原因尚未查明，见 [docs/CORPUS_zh-cn.md](docs/CORPUS_zh-cn.md)。

源码版本、快照与逐仓明细见 [docs/CORPUS_zh-cn.md](docs/CORPUS_zh-cn.md)。

## 怎么用

1. 在 [kengine.ai](https://kengine.ai) 接入你的系统仓库。
2. 引擎构建知识图谱并计算指标。
3. 把你的数值对照上面的参考线，看它处在什么位置。

参考线随每次重扫更新，对照时请以本页标注的基线日期为准。

## 数据怎么来的、怎么复核

- **同一版本的分析器。** 41 个系统全部由同一版本的分析器度量。
- **全部通过管线。** 扫描、图谱构建、指标计算、一致性比对四个环节 41/41 通过，失败 0 个，无缺失。
- **已复核的参考线。**巨型类占比、圈复杂度 P90、测试方法占比、巨型方法占比：分子或分母逐仓与服务端按条件另查一次的结果比对，每条都是 33/33 一致。
- **尚无独立复核的参考线。**循环依赖密度、包依赖密度由包依赖清单一次算出，目前没有第二道核对。
- **文件数。** 逐仓与服务端的文件数比对，33/41 一致。
- **可以自己核对。** 逐仓报告、管线结论和聚合数据都在本仓库（`reports/`、`pipeline-status/`、`census/`），方法见 [docs/PIPELINE_zh-cn.md](docs/PIPELINE_zh-cn.md)。
- **每月刷新。** 每月 1 日刷新基线：上游有新提交的系统重新扫描，其余保持上一次的测量结果。[本次基线的运行记录](https://github.com/asdm-ai/asdm-ke-index/actions/runs/46263587349)：2026-11-29 12:41–17:21 UTC，用时 4h 40m 02s。

## 适用范围

1. **是精选样本，不是随机抽样。** 语料是知名 Java 仓库的分层选取，存在自选择偏差。参考线不是行业普查，也不是行业基准。
2. **只覆盖全库整体。** 每条参考线覆盖全部 33 个系统；目前没有任何一个类型达到 30 个系统，所以没有分类型的参考线。
3. **只覆盖后端 Java。** 前端工程只参与规模统计。
4. **有 3 个系统在当前版本上 Java 代码很少**（stylefeng/Guns、thinkgem/jeesite、dromara/dante-cloud），对参考线的代表性有限。
5. **行数是物理行**，含注释与空行，不是 SLOC。口径见 [docs/CORPUS_zh-cn.md](docs/CORPUS_zh-cn.md)。
6. **单一时间点。** 基线是一个横截面，随每次刷新更新。

## 许可与引用

- 许可证：[Apache License 2.0](LICENSE)。
- 引用格式：ASDM KE Index，基线 run #63（`46263587349`），2026-11-29。
- 语料：全部系统都是开源项目，版权归各自作者。本仓库只发布计数与指标数值，不含语料的源代码。
- 反馈：[Issues](https://github.com/asdm-ai/asdm-ke-index/issues)。
