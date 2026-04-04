# DDI Payment Service (ddi-payment-svc.ddxq.mobi) 学习文档

## 项目概述

DDI Payment Service 是一个基于 Java Spring Boot 构建的支付微服务，负责整合多个第三方支付渠道（支付宝、微信支付、银联、Checkout、抖音支付、UOB），提供统一的支付、退款、合约管理能力。服务采用分库分表架构，支持高并发和分布式事务处理。

---

## 技术栈

| 类别 | 技术 |
|------|------|
| 语言 / 框架 | Java、Spring Boot 2.1.18.RELEASE |
| 构建工具 | Gradle |
| 微服务 | Spring Cloud（Zookeeper 注册中心、OpenFeign 远程调用） |
| 配置中心 | Ctrip Apollo |
| 数据库 | MySQL + Sharding-JDBC 4.0.0-RC2（分库分表） |
| ORM | MyBatis 3.4.6 |
| 搜索引擎 | Elasticsearch 7.5.0 |
| 消息队列 | Apache RocketMQ 4.9.8、Spring Kafka |
| 缓存 | Redis（CSOSS 客户端） |
| 任务调度 | XXL-Job |
| 支付宝 SDK | alipay-sdk-java 4.39.123 |
| 微信支付 | 原生集成 |
| 银联 / 云闪付 | SDK 集成 |
| 国际支付 | Checkout SDK Java 6.3.6 |
| 抖音支付 | 自定义 SDK |
| UOB PayNow | 新加坡支付平台 |
| 安全 | JWT (JJWT 0.11.5)、BouncyCastle 加解密 |
| 监控 | Alibaba Metrics Core API 2.0.1、CAT |
| 二维码 | ZXing 3.5.3 |
| 代码简化 | Lombok + MapStruct |

---

## 项目模块结构

```
ddi-payment-svc.ddxq.mobi/
├── ddi-payment-entity/       # 共享实体层：DTO、Request、Response 对象
├── ddi-payment-client/       # 对外暴露的 Feign 客户端 SDK
├── ddi-payment-service/      # 核心服务实现
│   └── src/main/java/
│       ├── controller/       # HTTP 接口层
│       ├── service/          # 业务逻辑层
│       ├── dao/              # 数据访问层
│       ├── model/            # 模型层
│       ├── message/          # 消息队列生产者/消费者
│       ├── config/           # 配置类
│       ├── constants/        # 常量 / 枚举 / 错误码
│       ├── converter/        # DTO ↔ Model 转换（MapStruct）
│       ├── exception/        # 自定义异常
│       ├── integration/      # 外部服务集成
│       └── utils/            # 工具类
├── doc/                      # JWT/SSL 证书文档、错误码说明
├── version/                  # SQL 版本迁移脚本
├── migrate/                  # 数据迁移工具
└── bootstrap.yml             # Spring Boot 启动配置
```

---

## 核心业务功能

### 1. 支付处理（PayServiceImpl）
- 创建多渠道支付订单
- 查询支付状态
- 处理支付回调通知
- 支持支付宝、微信、银联、Checkout、抖音、UOB 等渠道

### 2. 退款管理（RefundServiceImpl）
- 申请退款（全额 / 部分退款）
- 批量退款处理
- 退款回调与状态查询
- 重复支付退款处理

### 3. 合约/订阅管理
- 支付合约（用于订阅/周期性代扣）
- 免密支付功能
- 合约状态追踪

### 4. 支付卡管理
- 用户银行卡绑定、解绑、列表查询
- 卡信息获取与验证

### 5. 支付方式管理（PaymentTypeService）
- 查询用户/应用可用支付方式
- 支付方式配置与可用性判断

### 6. 批量订单处理
- 批量支付订单（pay_batch_order）
- 批量退款订单（refund_batch_order）
- 订单明细管理

---

## 支付流程

```
1. 创建支付 → 写入 pay_batch_order
          ↓
2. 对接平台 → 调用第三方支付 SDK
          ↓
3. 回调处理 → 接收并处理支付通知
          ↓
4. 状态同步 → 同步至 Elasticsearch
          ↓
5. 商户通知 → 通过 RocketMQ 通知业务系统
          ↓
6. 退款处理 → 异步退款（RocketMQ 队列）
```

---

## API 接口

### 对外 Gateway 接口（/payment/*）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/payment/type` | 查询可用支付方式 |
| GET | `/payment/card` | 获取用户支付卡 |
| POST | `/payment/user/card` | 查询用户支付卡 |
| POST | `/payment/user/card/del` | 删除用户支付卡 |
| POST | `/payment/card/del` | 删除支付卡 |
| POST | `/payment/card/detail` | 获取卡详情 |

### 内部 Gateway 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `gateway.php` | 内部请求路由入口（商户请求路由） |

### 管理接口（/manage/*）

| 路径 | 说明 |
|------|------|
| `/manage/check/db` `/es` `/redis` `/mq` `/id` | 各组件健康检查 |
| `/manage/sync/es/start` | ES 数据同步 |
| `/manage/migrate/start/pay` `/refund` | 数据迁移 |
| `/manage/tools/db/create` `/delete` `/clean` `/count` | 表管理工具 |
| `/manage/task/status` `/pause` `/stop` `/clear` | 任务生命周期管理 |
| `/manage/tools/es/clean` | ES 清理 |

### Controller 分类

| 目录 | 说明 |
|------|------|
| `controller/gateway/` | 外部支付渠道回调（支付宝、微信、银联等） |
| `controller/admin/` | 管理后台操作（订单、退款、合约等） |
| `controller/manage/` | 内部运维管理 |
| `controller/index/` | 特殊端点（支付类型、签名支付等） |

---

## 数据模型与数据库

### 分库分表策略

- **分片数量**: 4 个数据库（payment0-3）
- **分片键**: `order_id`、`appid`
- **分片表**: `pay_log`、`pay_batch_order`、`refund_apply`、`refund_batch_order`
- **DAO 类型**:
  - `payment`（常规 CRUD，含分片）
  - `payment2`（强制路由，用于全表扫描）
  - `pay`（遗留数据）
  - `single`（不分片，合约数据）
  - `es`（Elasticsearch 操作）

### 核心数据表

| 表名 | 说明 |
|------|------|
| `pay_batch_order` | 支付订单（分片） |
| `pay_batch_order_detail` | 订单明细 |
| `refund_batch_order` | 退款订单（分片） |
| `refund_apply` | 退款申请 |
| `pay_log` | 支付流水日志 |
| `pay_contract` | 支付合约 |
| `pay_contract_order` | 合约订单记录 |

### 支付状态枚举（PaymentPayStatus）

| 值 | 说明 |
|----|------|
| 10 | NOT_PAY（未支付） |
| 12 | PAID（支付成功） |
| 13 | FINISH（交易结束） |
| 14 | CLOSE（交易已关闭） |
| 15 | REFUND（交易存在退款） |

---

## 服务层模块

### 业务服务（service/payment/）

| 类 | 职责 |
|----|------|
| `PayServiceImpl` | 支付创建与管理 |
| `RefundServiceImpl` | 退款处理与状态追踪 |
| `PaymentTypeService` | 支付类型配置与可用性 |
| `PayCardUserService` | 用户支付卡管理 |
| `PaymentDmlService` | 统一 DML 操作，事务协调 |
| `GatewayService` | 网关请求路由 |
| `SDKServiceImpl` | SDK 方式支付处理 |
| `RosettaServiceImpl` | 国际支付（Rosetta 集成） |

### 支付平台服务（service/platform/）

| 平台 | 实现类 | 支持方式 |
|------|--------|---------|
| 支付宝 | `AliPlatformService` | Web、App、服务窗 |
| 微信支付 | `WxPlatformService` | App、小程序、公众号 |
| 银联云闪付 | `UnionPayPlatformService` | 云闪付 |
| Checkout | `CheckoutPlatformService` | 银行卡、Apple Pay |
| 抖音支付 | `DyPlatformService` | 字节跳动支付 |
| UOB PayNow | `UobPlatformService` | 新加坡 PayNow |
| Mock | `MockPlatformService` | 测试 / 开发环境 |

**公共基类**: `AbstractPlatformService`（统一支付流程逻辑）

**统一接口**: `PlatformService`（所有平台实现必须遵守的合约）

---

## 消息队列

### RocketMQ 生产者

| 生产者类 | 职责 |
|---------|------|
| `PayQueryProducer` | 支付状态查询 |
| `RefundProducer` | 退款请求 |
| `PayNotifyMcProducer` | 支付通知（通知业务方） |
| `RefundNotifyMcProducer` | 退款通知 |
| `RepeatPayRefundProducer` | 重复支付处理 |
| `WxContractAutoPayQueryProducer` | 微信代扣状态查询 |
| `FinishAutoPayProducer` | 代扣完成 |

---

## 部署与配置

### 服务信息

| 项目 | 值 |
|------|-----|
| 端口 | 10030 |
| ContextPath | `/payment-service` |
| 服务名 | `ddi-payment-service` |
| 注册中心 | Apache Zookeeper |
| Swagger | `http://localhost:10030/payment-service/swagger-ui.html` |

### 环境配置（Apollo）

| 环境 | Meta Server |
|------|------------|
| DEV | `http://apollocfgv2pay.te.test.srv.mc.dd/` |
| FAT | `http://apollocfgv2pay.te.test.srv.mc.dd/` |
| PRO | `http://apollo1java.srv.mc.dd:8080` |

### 本地开发 JVM 参数

```bash
-Denv=DEV -Dapollo.cluster=cluster1 -Dspring.profiles.active=default
```

---

## 开发规范

### 数据库操作
- 所有 CRUD 必须包含分片键（`order_id`、`appid`）
- 禁止跨分片事务
- 使用 `PaymentDmlService` 进行事务协调
- 强制路由 DAO2 操作必须使用 try-catch 确保资源释放

### 缓存使用
- 缓存对象必须定义 `serialVersionUID`
- 考虑多数据中心部署兼容性

### 日志规范
- 必须记录关键 ID（pay_id、order_id、refund_id）
- 按 topic 分类日志输出

### 消息消费
- 使用统一消息模板，包含唯一流水号
- 消费者必须重新查询 DB 验证状态变更
- 禁止直接消费消息内容

### 错误码格式
- 格式：9 位 = `SERVICE_PREFIX(3)` + `CUSTOM_CODE(6)`
- 本服务 Service ID：`100`
- 示例：`100XXXXXX`

---

## 监控与可观测性

| 项目 | 地址 / 说明 |
|------|------------|
| Metrics 监控面板 | https://paas.ddmc-inc.com/panel/dashboard/detail/476 |
| 服务健康检查 | `/manage/check/*` 多组件检查端点 |
| 结构化日志 | CAT（DDMC 内部监控框架） |
| 指标收集 | Alibaba Metrics Core API |

---

## 版本与近期动态

- **当前版本**: 1.0.0-SNAPSHOT
- **Client 库版本**: 1.0.7-RELEASE
- **Entity 模块版本**: 1.0.7-RELEASE
- **近期重点**: UOB PayNow 新加坡支付平台集成、非数字交易流程修复、通知 API 签名验证优化
