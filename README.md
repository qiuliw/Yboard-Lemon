# Yboard-workspace

Yboard 生态顶仓：钉住面板 / 客户端版本，并跟踪实施计划。

## 仓库

| 目录 | 说明 |
|------|------|
| [Yboard](https://github.com/qiuliw/Yboard) | 面板（基于 Xboard） |
| [Lemon](https://github.com/qiuliw/Lemon) | 客户端（基于 Orange；内含 `flutter_yboard_sdk` 子模块） |

SDK 单独仓库：[flutter_yboard_sdk](https://github.com/qiuliw/flutter_yboard_sdk)（由 Lemon 跟踪，不在本仓重复钉版本）。

## 定案摘要

- 入口 / IEPL / 落地 IP **三者解耦**
- 独享由 **套餐** `link_exclusive` 驱动；开通时显式履约，不用面板全局钩子
- 分流靠 Yboard 规则；不迁软件白名单
- 客服仅空 API stub

## 计划

- [ ] 支付宝实名
- [ ] 多端登录控制
- [ ] 落地独享 IP 自动化
