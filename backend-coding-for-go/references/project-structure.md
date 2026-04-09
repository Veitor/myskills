# Go 项目结构

## 标准项目布局

遵循 [Go 项目标准布局](https://github.com/golang-standards/project-layout) 社区约定：

```
myapp/
├── cmd/                    # 主程序入口
│   └── myapp/
│       └── main.go
├── internal/               # 私有应用代码（不可被外部导入）
│   ├── handler/            # HTTP 处理器
│   ├── service/            # 业务逻辑
│   ├── repository/         # 数据访问
│   └── model/              # 数据模型
├── pkg/                    # 可被外部导入的公共库
├── api/                    # API 定义（OpenAPI/Swagger、Protocol Buffers）
├── configs/                # 配置文件模板
├── scripts/                # 构建、部署脚本
├── go.mod
├── go.sum
└── Makefile
```

## 目录说明

| 目录 | 用途 | 说明 |
|------|------|------|
| `cmd/` | 程序入口 | 每个子目录对应一个可执行程序 |
| `internal/` | 私有代码 | Go 编译器强制不可被外部导入 |
| `pkg/` | 公共代码 | 可被其他项目导入复用 |
| `api/` | 协议定义 | 接口定义、数据契约 |

## internal 目录组织

根据项目规模选择合适的组织方式，同时可以适当的与DDD的分层指导进行结合：

### 按技术分层（小型项目）

```
internal/
├── handler/        # HTTP 处理
├── service/        # 业务逻辑
├── repository/     # 数据访问
└── model/          # 数据结构
```

### 按业务领域（中大型项目）

```
internal/
├── user/
│   ├── handler.go
│   ├── service.go
│   ├── repository.go
│   └── model.go
├── order/
│   ├── handler.go
│   ├── service.go
│   └── ...
└── common/         # 共享代码
```

## 配置管理

推荐使用 [Viper](https://github.com/spf13/viper)：

```go
// config/config.go
type Config struct {
    Server ServerConfig
    DB     DBConfig
}

type ServerConfig struct {
    Port int
}

type DBConfig struct {
    Host     string
    Port     int
    User     string
    Password string
    Database string
}
```

## 统一入口与子命令

### 原则

应用的不同功能入口必须使用**统一入口文件**，采用 [Cobra](https://github.com/spf13/cobra) 命令行框架，每个功能入口作为一个子命令运行。最终构建出**单一制品**，而非为每个功能入口分别构建。

### 示例结构

```
cmd/
└── myapp/
    └── main.go          # 统一入口，初始化 Cobra root 命令
```

```go
// cmd/myapp/main.go
package main

import (
    "myapp/internal/cmd"
)

func main() {
    cmd.Execute()
}

// internal/cmd/root.go
package cmd

import (
    "github.com/spf13/cobra"
)

var rootCmd = &cobra.Command{
    Use:   "myapp",
    Short: "My application",
}

func Execute() error {
    return rootCmd.Execute()
}

func init() {
    rootCmd.AddCommand(rpcCmd)
    rootCmd.AddCommand(httpCmd)
    rootCmd.AddCommand(migrateCmd)
    rootCmd.AddCommand(consumerCmd)
}
```

### 常见子命令示例

| 子命令 | 用途 |
|--------|------|
| `rpc` | 启动 gRPC 服务 |
| `http` | 启动 HTTP 服务 |
| `migrate` | 执行数据库迁移 |
| `consumer` | 启动消息消费者 |
| `cron` | 启动定时任务 |

### 构建与运行

```bash
# 构建（单一制品）
go build -o myapp ./cmd/myapp

# 运行不同功能
./myapp rpc
./myapp http
./myapp migrate
./myapp consumer
```