这是对该 SQL 控制台内容的整理。原始内容是一个 **PostgreSQL 入门实操脚本**，按学习阶段组织。以下是清晰梳理：

---

## PostgreSQL 实操练习脚本整理

### 一、环境准备

```sql
-- 重置 public schema（清空所有表和数据）
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

-- 查看所有数据库
SELECT datname FROM pg_database WHERE datistemplate = false ORDER BY datname;

-- 查看当前库的所有表
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public' ORDER BY table_name;
```

---

### 二、基础 CRUD（建表 → 增删改查 → 删表）

以 `demo_basic` 表为例，串联完整流程：

| 操作 | 说明 |
|------|------|
| `CREATE TABLE` | 建表，`SERIAL` 是 PG 的自增主键，等价于 MySQL 的 `AUTO_INCREMENT` |
| `INSERT INTO` | 插入多条数据 |
| `UPDATE ... SET ... WHERE` | **务必带 WHERE**，否则全表更新 |
| `DELETE FROM ... WHERE` | **务必带 WHERE**，否则全表删除 |
| `DROP TABLE` | 删除整张表 |

---

### 三、多用户表 CRUD 练习

创建更真实的 `users` 表，包含 `tenant_id`（租户隔离）、`role`（角色）、`is_active`（状态）、时间戳等字段，进行增删改查练习：

```sql
-- 建表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    tenant_id VARCHAR(50) NOT NULL,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL,
    password_hash VARCHAR(100) NOT NULL,
    role VARCHAR(20) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- 查：按角色过滤，限制返回条数
SELECT id, username FROM users WHERE role = 'student' LIMIT 5;

-- 增
INSERT INTO users (tenant_id, username, email, password_hash, role)
VALUES ('tenant_default', 'demo03', 'demo03@x.com', 'hash...', 'student');

-- 改
UPDATE users SET is_active = false WHERE username = 'demo01';

-- 删
DELETE FROM users WHERE username = 'demo01';
```

---

### 四、PostgreSQL 专属特性实操（重点）

创建 `demo_members` 练习表，集中展示以下 PG 特性：

| 特性 | 说明 |
|------|------|
| **UUID 主键** | `uuid_generate_v4()` 自动生成，需先启用 `uuid-ossp` 扩展 |
| **JSONB** | 原生 JSON 存储，支持 `->>` 取值、`->` 取对象，可按内部字段过滤 |
| **CHECK 约束** | 限制字段取值范围，如 `role IN ('student','teacher','admin')` |
| **TIMESTAMPTZ** | 带时区的时间戳类型 |
| **触发器（Trigger）** | 自动更新 `updated_at` 字段 |
| **RETURNING** | INSERT/UPDATE 后直接返回指定字段，无需再查 |
| **UPSERT** | `ON CONFLICT ... DO UPDATE`，存在则更新，不存在则插入 |

关键代码片段：

```sql
-- 启用 UUID 扩展
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- JSONB 查询：按城市过滤
SELECT username, profile ->> 'city' AS city
FROM demo_members WHERE profile ->> 'city' = '上海';

-- UPSERT：冲突时更新角色
INSERT INTO demo_members (username, role)
VALUES ('alice', 'teacher')
ON CONFLICT (username) DO UPDATE SET role = EXCLUDED.role
RETURNING username, role;

-- 触发器：更新时自动刷新 updated_at
CREATE OR REPLACE FUNCTION demo_touch_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

### 总结

整个脚本按照 **"重置环境 → 基础 CRUD → 真实表练习 → PG 高级特性"** 的路线设计，涵盖了：

1. **通用 SQL**：建表、增删改查、条件过滤、排序
2. **PG 特有类型**：`UUID`、`JSONB`、`TIMESTAMPTZ`、`BOOLEAN`、`SERIAL`
3. **PG 高级机制**：触发器、UPSERT、CHECK 约束、RETURNING 子句

结构清晰，适合作为 PostgreSQL 入门的快速上手指南。