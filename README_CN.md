# NACA 0012 参数化、CFD 与代理优化

[English](README.md)

## 项目简介

采用 Hicks–Henne 扰动和拉丁超立方采样进行气动计算与代理优化探索。

## 系统架构

```mermaid
flowchart LR
    A["Hicks–Henne / LHS geometry"]
    B["CFD coefficients"]
    C["GP and BP surrogates"]
    D["Pareto search and validation record"]
    A --> B --> C --> D
```


## 数学模型

$$
y(x)=y_0(x)+\sum_i a_i b_i(x),\qquad \min(-C_l,C_d)
$$

## 算法与实现

几何样本进入 Fluent 求解及系数处理。GP、BP 代理模型按数据版本保存，用于升阻 Pareto 探索。

## 实验或仿真结果

所查 real_surrogate_v3 摘要记录 OASPL_available=false、CV_thresholds_passed=false、release=false，仅支撑 CFD 和代理模型探索。



## 仓库结构

本仓库提供中英文技术说明。原始支撑资料及可用的复现产物收录在配套本地资料包。

## 环境与用法

Python 依赖见本地历史环境清单。CFD 需要对应 Fluent 环境及授权。本轮未重跑求解或训练。

## 证据来源与署名

原始几何脚本、CFD 批处理目录及 real_surrogate_v3 优化摘要。

未发表的毕设资料、CFD 数据、脚本和图表需科研授权。厂商运行库及软件授权文件排除。

原始资产的再分发须获得相应权利人的许可。
