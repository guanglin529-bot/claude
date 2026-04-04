# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# currentDate
Today's date is 2026-04-05.

## 项目概述

本工作区是 **FoodMax APP 重构项目**的产品设计与工程规划文档库，面向东南亚（新加坡、马来西亚）餐饮商户的 B2B 食材采购平台。

**核心业务目标：** 将商家下单时长从 ≥180s 压缩至 ≤120s，通过预生成"补货清单"替代传统搜索-加购流程。

## 目录结构

- `Foodmax app 重构项目/` — 主项目文档（PRD、技术栈、落地方案、重构清单）
- `首页补货/` — 首页补货模块的需求文档与交互原型（HTML）
- `工作目录/` — 工作记录与 Claude Code 使用评估

## 关键文档

| 文档 | 用途 |
|------|------|
| `Foodmax app 重构项目/PRD_补货清单功能.md` | V1.0 完整 PRD，含业务目标、用户故事、数据流 |
| `Foodmax app 重构项目/重购需求清单/落地方案.md` | 两阶段实施路线图（Phase 1: 4/1–4/17，Phase 2: 4/18–4/28）|
| `Foodmax app 重构项目/重购需求清单/技术栈文档.md` | 后端技术栈详细说明 |
| `Foodmax app 重构项目/重购需求清单/FoodMax_APP_重构清单.md` | 完整功能重构清单 |
| `首页补货/补货需求.md` | 首页补货模块需求 |

## 技术栈（后端，代码不在本仓库）

- **框架：** Java 8 + Spring Boot 2.1.2 + Spring Cloud
- **服务发现：** Zookeeper
- **配置中心：** Apollo
- **缓存：** Redis + Redisson
- **定时任务：** XXL-Job（每日预生成补货清单）
- **RPC：** OpenFeign + OkHttp
- **数据库：** MySQL + MyBatis（多租户）
- **构建：** Gradle 4.9

## 核心业务架构

**双流程设计：**
- 绿色流程（补货清单）：预生成 → 确认 → 结账，目标替代 85% 下单场景
- 蓝色流程（购物车）：传统搜索 → 加购 → 结账，保留作为补充入口

**关键模块：**
- 智能补货清单：基于历史订单 + 菜单缺口 + 库存状态预生成
- 菜单缺口分析（缺口专区）：展示商家菜单中尚未采购的食材
- AI 多语言搜索：中文/英文/马来语文本 + 语音搜索
- 订单成功页购物车提醒：在下单后触发上次未购商品的 upsell
- 履约进度追踪：实时地图 + 通知

**北极星指标：**
1. 下单时长：≥180s → ≤120s
2. 下单品宽（SKU 覆盖率）：+15%
3. 下单转化率：+15%
4. 月复购率：+5%

## Claude Code 使用规范

本工作区允许执行 `python3`（见 `.claude/settings.local.json`）。生成交互原型时输出 HTML 文件至相关模块目录。
