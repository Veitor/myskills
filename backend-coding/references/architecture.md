# 项目架构设计

> **说明**：本文档仅描述逻辑分层设计，不涉及具体的物理目录结构。不同编程语言有不同的项目布局习惯和主流方案，具体的目录结构请参考对应开发语言的 skill 或该语言社区的主流实践。

## 架构选择指南

根据项目规模和复杂度选择合适的架构：

| 项目规模 | 特征 | 推荐架构 |
|----------|------|----------|
| 小型/简单 | 业务逻辑简单、团队规模小、快速迭代 | 简洁分层架构 |
| 中型/中等 | 业务有一定复杂度、需要长期维护 | 简洁分层 + 部分DDD概念 |
| 大型/复杂 | 业务复杂、多团队协作、长期演进 | 完整DDD架构 |

**判断标准：**
- 业务逻辑复杂度：领域概念是否丰富？业务规则是否复杂？
- 团队规模：是否需要清晰的边界划分？
- 项目生命周期：短期项目还是长期维护？
- 变化频率：业务规则是否频繁变化？

---

## 简洁分层架构

参考了传统的三层架构，适用于小型项目或快速迭代阶段，减少抽象层次，提高开发效率。

### 分层结构

```
├── api/              # 协议层：外部交互协议定义与实现
├── service/          # 服务层：业务逻辑处理
├── dao/              # 数据访问层：存储操作
└── common/           # 公共组件
```

### 各层职责

| 层级 | 职责 | 说明 |
|------|------|------|
| api | 协议适配 | 处理HTTP/RPC请求，参数校验，响应格式化 |
| service | 业务逻辑 | 处理业务流程，调用 DAO 层，事务管理 |
| dao | 数据访问 | 封装数据库、缓存等存储操作 |
| common | 公共组件 | 工具函数、常量、错误码 |

### 依赖方向

```
API层 → Service层 → DAO层
```

简单的单向依赖，易于理解和开发。

---

## 完整DDD架构

适用于中大型复杂项目，强调领域模型的独立性，便于长期维护和演进。

### 分层结构

```
├── api/              # 协议层：外部交互协议定义与实现
├── application/      # 应用层：协调领域对象完成业务用例
├── domain/           # 领域层：按业务领域划分（如 user/、order/、product/）
├── infrastructure/   # 基础设施层：技术实现（DAO、存储、外部服务）
└── common/           # 公共组件
```

> **注意**：各层内部应按**业务概念**划分目录，而非技术概念。例如 domain 层按业务领域（user、order、product）组织，每个领域内部包含该领域的 entity、valueobject、repository、service 等。

### 各层职责

| 层级 | 职责 | 说明 |
|------|------|------|
| api | 协议适配 | 定义与外部系统的交互协议（HTTP/RPC/消息队列），实现协议适配，将外部请求转换为内部调用 |
| application | 应用服务 | 协调领域对象完成业务用例，负责事务管理、权限校验，不包含业务规则 |
| domain | 领域核心 | 定义业务实体（Entity）、值对象（Value Object）、聚合（Aggregate）、Repository接口、领域规则 |
| infrastructure | 基础设施 | 实现 Domain 层定义的 Repository 接口、数据库操作、缓存、消息队列、外部API调用 |

### 依赖方向

遵循依赖倒置原则：

```
    API层
      ↓
  Application层
      ↓
    Domain层 ←── Infrastructure层（实现Domain的接口）
```

- 上层依赖下层：API → Application → Domain
- 依赖倒置：Infrastructure 实现 Domain 定义的接口
- Domain 层是核心，不依赖任何外层

### 调用关系示例

以"用户注册"为例展示各层调用：

```java
// ========== Domain层 ==========
// 领域实体
class User {
    private String id;
    private String email;
    private String password;

    // 业务规则在实体内部
    public void changePassword(String newPassword) {
        if (newPassword.length() < 8) {
            throw new BusinessException("密码长度不足");
        }
        this.password = encrypt(newPassword);
    }
}

// 仓库接口（定义在Domain层）
interface UserRepository {
    User findById(String id);
    void save(User user);
    boolean existsByEmail(String email);
}

// ========== Infrastructure层 ==========
// 实现Domain层定义的接口
class UserRepositoryImpl implements UserRepository {
    private DatabaseClient db;

    @Override
    public User findById(String id) {
        return db.query("SELECT * FROM users WHERE id = ?", id);
    }

    @Override
    public void save(User user) {
        db.insert("users", user);
    }

    @Override
    public boolean existsByEmail(String email) {
        return db.query("SELECT 1 FROM users WHERE email = ?", email) != null;
    }
}

// ========== Application层 ==========
class UserApplicationService {
    private UserRepository userRepository;  // 依赖接口，不依赖实现

    public void registerUser(String email, String password) {
        // 应用层职责：编排流程、事务管理
        if (userRepository.existsByEmail(email)) {
            throw new BusinessException("邮箱已存在");
        }

        User user = new User(email, password);
        userRepository.save(user);
    }
}

// ========== API层 ==========
class UserController {
    private UserApplicationService userAppService;

    public Response register(Request request) {
        String email = request.getParam("email");
        String password = request.getParam("password");

        userAppService.registerUser(email, password);

        return Response.success("注册成功");
    }
}
```

**调用链路：**

```
HTTP请求 → UserController(API) → UserApplicationService(Application)
         → UserRepository接口(Domain) → UserRepositoryImpl(Infrastructure) → 数据库
```

**关键原则：**

| 原则 | 体现 |
|------|------|
| 依赖倒置 | Application 层依赖 `UserRepository` 接口（Domain层定义），而非 `UserRepositoryImpl`（Infrastructure层实现） |
| 业务规则位置 | 在 Domain 层的实体内部（如 `changePassword` 方法） |
| 应用层职责 | 编排流程、事务管理，不包含业务规则 |