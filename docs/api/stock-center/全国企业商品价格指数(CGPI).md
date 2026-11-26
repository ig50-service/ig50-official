# 全国企业商品价格指数(CGPI)

> 沪深数据中心 / 商务数据 / 综合统计 / 全国企业商品价格指数(CGPI)

> 本页为镜像文档，**最新接口、字段、路径以 [官网接口文档](https://ig50.com/dataset-overview.html) 为准**。

## 接口说明

| 项目 | 内容 |
|------|------|
| 数据名称 | 全国企业商品价格指数(CGPI) |
| 所属市场 | 沪深数据中心 |
| 本地路径 | `数据存放目录/time/swsj/cgpi` |

## 功能描述

获取全国企业商品价格指数(CGPI)，按月份倒序。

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
| yf | string | 月份（yyyy-MM） |
| zb | number | 全国企业商品价格指数 |

## 示例

```json
[{"yf":"2026-07","zb":102.200},{"yf":"2026-06","zb":103.000}]
```

## 官网文档

完整字段说明与示例数据：[https://ig50.com/sjzx_swsj-zhtj.html?maodian=swsj-cgpi-title](https://ig50.com/sjzx_swsj-zhtj.html?maodian=swsj-cgpi-title)

---

← [返回接口列表](README.md)