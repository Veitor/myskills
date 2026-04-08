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

## 依赖注入

推荐使用 [Wire](https://github.com/google/wire)