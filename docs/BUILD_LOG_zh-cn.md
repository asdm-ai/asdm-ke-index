# 编译日志

[English](BUILD_LOG.md) | 简体中文

[参考线](../README_zh-cn.md)背后的 40 个系统里，哪些是带着编译产物扫描的、哪些回退成了只扫源码。当前基线：run #67（`47529222394`）。

`build.yaml` 里列出的系统会在导入前先编译。仓内有编译产物时，分析器从字节码读调用链接，并补出源码里没有显式写出的方法（生成的 getter、setter、builder）——这是 bytecode 模式。编译失败不算管线失败：该系统改为只扫源码，回退在本页、它的 report 与 pipeline-status 里都有标注。

| 仓库 | 工具 | JDK | 模式 | 最近一次编译 | class 文件（主 / 测试） | 字节码补全的方法数 | 原因 |
|---|---|---|---|---|---|---|---|
| [macrozheng/mall](https://github.com/macrozheng/mall) | maven | 17 | bytecode | 成功 | 758 / 4 | 10,570 | compiled |
| [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) | maven | 17 | bytecode | 成功 | 763 / 6 | 10,377 | compiled |
| [yangzongzhuan/RuoYi-Vue](https://github.com/yangzongzhuan/RuoYi-Vue) | maven | 17 | bytecode | 成功 | 285 / 0 | 433 | compiled |
| [dromara/RuoYi-Vue-Plus](https://github.com/dromara/RuoYi-Vue-Plus) | maven | 21 | bytecode | 成功 | 896 / 114 | 4,402 | compiled |
| [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) | maven | 17 | bytecode | 成功 | 995 / 56 | 5,090 | compiled |
| [lenve/vhr](https://github.com/lenve/vhr) | maven | 21 | bytecode | 成功 | 88 / 3 | 164 | compiled |
| [YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro) | maven | 8 | bytecode | 成功 | 1,150 / 187 | 14,673 | compiled |
| [yangzongzhuan/RuoYi-Cloud](https://github.com/yangzongzhuan/RuoYi-Cloud) | maven | 17 | bytecode | 成功 | 292 / 0 | 445 | compiled |
| [pig-mesh/pig](https://github.com/pig-mesh/pig) | maven | 17 | bytecode | 成功 | 593 / 27 | 2,994 | compiled |
| [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | maven | 8 | bytecode | 成功 | 89 / 0 | 155 | compiled |
| [stylefeng/Guns](https://github.com/stylefeng/Guns) | maven | 17 | bytecode | 成功 | 18 / 0 | 3 | compiled |
| [renrenio/renren-fast](https://github.com/renrenio/renren-fast) | maven | 8 | bytecode | 成功 | 144 / 4 | 373 | compiled |
| [o2oa/o2oa](https://github.com/o2oa/o2oa) | maven | 11 | bytecode | 成功，测试未编译 | 13,287 / 4 | 6,553 | compiled |
| [chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade) | maven | 21 | bytecode | 成功 | 253 / 5 | 867 | compiled |
| [dromara/dante-cloud](https://github.com/dromara/dante-cloud) | maven | 25 | bytecode | 成功 | 87 / 1 | 20 | compiled |
| [linlinjava/litemall](https://github.com/linlinjava/litemall) | maven | 8 | bytecode | 成功 | 590 / 0 | 797 | compiled |
| [metersphere/metersphere](https://github.com/metersphere/metersphere) | maven | 21 | bytecode | 成功 | 3,259 / 516 | 36,058 | compiled |
| [apache/dubbo](https://github.com/apache/dubbo) | maven | 8 | bytecode | 成功 | 3,331 / 2,436 | 6,515 | compiled |
| [apache/fineract](https://github.com/apache/fineract) | gradle | 25 | bytecode | 成功 | 12,968 / 2,507 | 92,491 | compiled |
| [apache/rocketmq](https://github.com/apache/rocketmq) | maven | 8 | bytecode | 成功 | 2,779 / 1,051 | 14,535 | compiled |
| [alibaba/nacos](https://github.com/alibaba/nacos) | maven | 17 | bytecode | 成功 | 4,601 / 3,389 | 13,764 | compiled |
| [apache/shardingsphere](https://github.com/apache/shardingsphere) | maven | 21 | bytecode | 成功 | 13,056 / 3,101 | 104,994 | compiled |
| [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | gradle | 25 | bytecode | 成功 | 7,649 / 7,745 | 11,703 | compiled |
| [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) | gradle | 17 | bytecode | 成功 | 7,799 / 12,434 | 18,090 | compiled |
| [alibaba/druid](https://github.com/alibaba/druid) | maven | 17 | bytecode | 成功 | 2,102 / 3,997 | 4,230 | compiled |
| [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) | gradle | 17 | bytecode | 成功 | 25 / 28 | 11 | compiled |
| [elunez/eladmin](https://github.com/elunez/eladmin) | maven | 8 | source（已回退） | 失败（exit 1） | 0 / 0 | 230 | compile-failed |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | maven | 21 | bytecode | 成功 | 7,033 / 699 | 10,230 | compiled |
| [flowable/flowable-engine](https://github.com/flowable/flowable-engine) | maven | 17 | bytecode | 成功 | 4,326 / 1,910 | 10,878 | compiled |
| [Activiti/Activiti](https://github.com/Activiti/Activiti) | maven | 25 | bytecode | 成功 | 2,365 / 1,141 | 3,425 | compiled |
| [hibernate/hibernate-orm](https://github.com/hibernate/hibernate-orm) | gradle | 25 | bytecode | 成功 | 49,778 / 0 | 61,494 | compiled |
| [dhis2/dhis2-core](https://github.com/dhis2/dhis2-core) | maven | 17 | bytecode | 成功 | 5,411 / 2,139 | 14,634 | compiled |
| [BroadleafCommerce/BroadleafCommerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | maven | 17 | bytecode | 成功 | 3,325 / 519 | 6,614 | compiled |

- **bytecode 模式**：40 个系统中的 32 个。
- **回退为只扫源码**：1 个（配置了构建但没有编译成功）。
- **只扫源码、未配置构建**：7 个系统；其中 7 个是编译子步上线前扫的，没有编译记录。

## 怎么读一行

- **模式**：`bytecode` 表示快照是带着编译产物构建的；`source（已回退）` 表示配置了构建但没有成功，快照只来自源码。
- **最近一次编译**：该系统上一次扫描时构建的结果。"本轮失败，沿用之前的编译版快照" 表示后来的一次重扫编译失败、保留了早先的编译版快照（导入被去重）。
- **字节码补全的方法数**：快照里只经字节码路径才存在的方法。bytecode 模式的一行这里是 `0`，说明分析器静默回退了——文档生成器遇到这种情况拒绝发布。
- **class 文件**：源码树里找到的编译文件数，主源码 / 测试源码。
- **原因**：这一行为什么是这个模式（代码见下表）。带"（重试时放开了明文 HTTP 仓库）"表示 Maven 构建被内置的明文仓库拦截器挡下、随后放开该拦截重试了一次——因为 pom 声明了明文 HTTP 仓库。

| 原因 | 含义 |
|---|---|
| `compiled` | 主源码编译成功且有 class 文件 |
| `compile-failed` | 构建命令非零退出；它产出的一切在导入前已清除 |
| `compile-timeout` | 构建命令超过时限 |
| `no-class-files` | 构建成功但没有产出 class 文件 |
| `jdk-not-found` | `build.yaml` 指定的 JDK 在 runner 上没有安装 |
| `wrapper-not-found` | 仓库没有 Gradle wrapper |
| `invalid-config` | `build.yaml` 的条目不合法 |

## 明细在哪

逐仓：`build/{owner}/{repo}.json`（命令、退出码、耗时、编译输出末 60 行）。逐仓数值与字节码交叉核对：`reports/{owner}/{repo}.json` 的 `build` 块。扫描记录：[本次基线](https://github.com/asdm-ai/asdm-ke-index/actions/runs/47529222394)。
