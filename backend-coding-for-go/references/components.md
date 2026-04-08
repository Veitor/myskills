# Go 开源组件与框架

> 记录日常开发中使用的开源组件，按场景分类。

## Web 框架

| 组件 | 场景 | 说明 |
|------|------|------|
| [go-zero](https://github.com/zeromicro/go-zero) | HTTP/RPC 服务 | 仅使用 HTTP 和 RPC 服务能力，依赖其服务治理（熔断、降级、限流） |
| [Gin](https://github.com/gin-gonic/gin) | HTTP 服务 | 轻量级 Web 框架，适合简单服务或 API |

### go-zero 使用原则

- **使用**：HTTP 服务 (`rest`)、RPC 服务 (`rpc`)、服务治理能力（熔断、降级、限流、负载均衡）
- **不使用**：go-zero 的目录结构布局、goctl 命令行工具（避免与框架过度绑定）
- **目录结构**：遵循 [project-structure.md](project-structure.md) 中的标准布局，而非 go-zero 推荐的结构

## 数据库

| 组件 | 场景 | 说明 |
|------|------|------|
| [GORM](https://github.com/go-gorm/gorm) | ORM | Go 最流行的 ORM 库 |
| [goose](https://github.com/pressly/goose) | 数据迁移 | SQL 和 Go 两种迁移文件格式 |

## 配置管理

| 组件 | 场景 | 说明 |
|------|------|------|
| [Viper](https://github.com/spf13/viper) | 配置读取 | 支持多种配置格式（JSON/YAML/TOML）、环境变量、热加载 |

## 日志

| 组件 | 场景 | 说明 |
|------|------|------|
| [zap](https://github.com/uber-go/zap) | 日志 | 高性能结构化日志，零分配 |

## 消息队列

| 组件 | 场景 | 说明 |
|------|------|------|
| [sarama](https://github.com/IBM/sarama) | Kafka | Kafka 客户端，纯 Go 实现 |
| [nats.go](https://github.com/nats-io/nats.go) | NATS | NATS 客户端，轻量级消息系统 |

## 缓存

| 组件 | 场景 | 说明 |
|------|------|------|
| [go-redis](https://github.com/redis/go-redis) | Redis | 类型安全的 Redis 客户端 |

## 依赖注入

| 组件 | 场景 | 说明 |
|------|------|------|
| [Wire](https://github.com/google/wire) | 依赖注入 | 编译时依赖注入，生成初始化代码，无运行时开销 |

