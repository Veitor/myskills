# 数据库设计

## 设计原则

### 1. 命名规范
- 表名：小写，下划线分隔，复数形式 `user_orders`
- 字段名：小写，下划线分隔 `created_at`
- 主键：`id` 或 `{table}_id`
- 外键：`{referenced_table}_id`

### 2. 主键设计
- 推荐使用自增整数或UUID
- 避免业务字段作为主键

### 3. 索引设计
- 主键自动创建索引
- 频繁查询的字段建立索引
- 组合索引遵循最左前缀原则
- 避免过度索引（影响写入性能）

---

## 表结构设计

### 基础字段
每张表建议包含：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | BIGINT/UUID | 主键 |
| created_at | DATETIME | 创建时间（存储UTC时间） |
| updated_at | DATETIME | 更新时间（存储UTC时间） |
| created_by | BIGINT | 创建人ID |
| updated_by | BIGINT | 更新人ID |
| is_deleted | TINYINT | 软删除标记 |

> **时间字段规范**：使用 DATETIME 类型，应用程序负责将 UTC 时间存入数据库，避免时区问题。

### 软删除
```sql
-- 查询时过滤已删除数据
SELECT * FROM users WHERE is_deleted = 0;

-- 删除时更新标记
UPDATE users SET is_deleted = 1 WHERE id = ?;
```
---

## 数据迁移

### 版本控制
- 使用迁移工具（需要根据具体开发语言来选择对应的工具，例如Java选择Flyway、Go选择goose等）
- 迁移文件不可修改
- 向后兼容的变更

### 迁移文件命名

遵循所使用的迁移工具的规范标准