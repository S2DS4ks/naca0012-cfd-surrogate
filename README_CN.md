# NACA 0012 参数化、CFD 与代理优化

[English](README.md)

采用 Hicks–Henne 扰动和拉丁超立方采样进行气动计算与代理优化探索。

**技术栈** · Python, ANSYS Fluent, Gaussian processes, neural-network surrogates

## 系统架构

```mermaid
flowchart LR
    A["Hicks–Henne / LHS geometry"]
    B["CFD coefficients"]
    C["GP and BP surrogates"]
    D["Pareto search and validation record"]
    A --> B --> C --> D
```

## 参数化、代理模型与验证门槛

Hicks–Henne 形函数用于扰动基准几何。拉丁超立方生成样本，CFD 输出气动系数，随后由高斯过程或神经网络代理开展 Pareto 探索。每次模型结果都对应特定数据版本。

$$
y(x)=y_0(x)+\sum_k a_k b_k(x),\quad \min(-C_l,C_d)
$$

## 历史结果与验证边界

已核对的优化摘要显示 OASPL 缺失、交叉验证门槛未通过、无发布。现有证据支撑升阻探索，尚不足以证明声学指标或性能增益。

## 运行方式

本页提供公开技术说明。实际运行依赖相应项目的完整输入、软件环境及授权。

## 证据与来源

来源：几何版本、Fluent 批处理和代理模型摘要。未发表的 CFD 数据、毕设材料及源码保存在本地。
