# Go 编码规范

> 参考 [Effective Go](https://go.dev/doc/effective_go)

## 格式化

使用 `gofmt` 或 `go fmt` 统一代码风格，无需手动格式化。

## 注释规范

```go
// Package user provides user management functionality.
package user

// User represents a registered user in the system.
type User struct { ... }

// FindByID returns the user with the given ID.
func (r *Repository) FindByID(ctx context.Context, id int64) (*User, error)
```

- 包注释在 `package` 语句前
- 导出标识符必须有注释，以标识符名称开头
- 注释是完整句子，首字母大写

## 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 包名 | 小写单词，无下划线 | `user` ✓, `user_service` ✗ |
| 接口 | 单方法用 `-er` 后缀 | `Reader`, `Writer`, `Stringer` |
| Getter | 不用 `Get` 前缀 | `Name()` ✓, `GetName()` ✗ |
| Setter | 使用 `Set` 前缀 | `SetName()` ✓ |
| 变量 | 驼峰，缩写全大写/全小写 | `userID`, `httpServer` 或 `HTTPServer` |
| 常量 | 驼峰 | `StatusActive`, `MaxRetryCount` |

```go
// ✅ 接口命名
type Reader interface { Read(p []byte) (n int, err error) }
type UserRepository interface {
    FindByID(ctx context.Context, id int64) (*User, error)
    Save(ctx context.Context, user *User) error
}

// ❌ 避免
type UserRepoInterface interface { ... }  // 无需 Interface 后缀
type IReader interface { ... }             // 无需 I 前缀
```

## 方法接收者

**原则**：同一类型的所有方法使用同一种接收者类型。

| 场景 | 选择 |
|------|------|
| 需要修改接收者 | 指针接收者 |
| 接收者是大结构体 | 指针接收者（避免复制） |
| 小结构体且不修改 | 可用值接收者 |

```go
// ✅ 统一使用指针接收者
func (u *User) Name() string { return u.name }
func (u *User) SetName(name string) { u.name = name }
```

## defer 使用

```go
// ✅ 资源清理
f, err := os.Open(path)
if err != nil { return nil, err }
defer f.Close()

// ✅ 解锁
m.mu.Lock()
defer m.mu.Unlock()
```

**注意**：defer 参数在声明时求值，而非执行时。

## 错误处理

```go
// 错误作为最后返回值
func GetUser(id int64) (*User, error)

// 包装错误保留链
return fmt.Errorf("failed to find order %d: %w", id, err)

// 判断错误类型
if errors.Is(err, ErrNotFound) { ... }
if errors.As(err, &customErr) { ... }

// ❌ 不忽略错误
data, _ := os.ReadFile("config.json")  // ✗
```

## Context 规范

```go
// ✅ 作为第一个参数
func (s *Service) GetUser(ctx context.Context, id int64) (*User, error)

// ❌ 不存储在结构体中
type Service struct { ctx context.Context }  // ✗
```

## 代码组织顺序

```go
package user

import (
    "context"
    "fmt"
)

const ( ... )
var ( ... )
type User struct { ... }

func init() { }        // 可选
func NewUser() { }     // 构造函数
func (u *User) Method()
func (u *User) private()
```

## 避免嵌套过深

```go
// ✅ 提前返回/continue
func Process(data *Data) error {
    if data == nil { return errors.New("nil") }
    if data.Items == nil { return nil }
    for _, item := range data.Items {
        if !item.Valid { continue }
        // ...
    }
    return nil
}
```

## 并发注意

```go
// ✅ 参数传递避免闭包问题
for _, item := range items {
    go func(i Item) {
        process(i)
    }(item)
}

// ✅ 发送方关闭 channel
close(ch)

// ✅ 检查关闭状态
x, ok := <-ch
```
