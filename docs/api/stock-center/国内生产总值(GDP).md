# 国内生产总值(GDP)

> 沪深数据中心 / 商务数据 / 综合统计 / 国内生产总值(GDP)

> 本页为镜像文档，**最新接口、字段、路径以 [官网接口文档](https://ig50.com/dataset-overview.html) 为准**。

## 接口说明

| 项目 | 内容 |
|------|------|
| 数据名称 | 国内生产总值(GDP) |
| 所属市场 | 沪深数据中心 |
| 本地路径 | `数据存放目录/time/swsj/gdp` |

## 功能描述

获取国内生产总值(GDP)，按年份倒序。

## 更新机制

- **更新频率**：每天20:00更新。
- **完成耗时**：约1小时。

## 数据格式

```
[{},...]
```

## 字段说明

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| yf | string | 年份（yyyy） |
| zb | number | 国内生产总值（亿元） |

## 示例

```json
[{"yf":"2025","zb":1401879.200},{"yf":"2024","zb":1348066.200}]
```

## 官网文档

完整字段说明与示例数据：[https://ig50.com/sjzx_swsj-zhtj.html?maodian=swsj-gdp-title](https://ig50.com/sjzx_swsj-zhtj.html?maodian=swsj-gdp-title)

---

← [返回接口列表](README.md)