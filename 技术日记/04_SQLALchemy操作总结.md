## [dm_5_sqlalchemy.py](dm_5_sqlalchemy.py) — SQLAlchemy 异步操作总结

### 一、核心架构：三步走

| 步骤           | 代码                                                 | 作用                                       |
| :------------- | :--------------------------------------------------- | :----------------------------------------- |
| ① 创建异步引擎 | `create_async_engine("sqlite+aiosqlite:///demo.db")` | 管理数据库连接池，是整个异步 DB 操作的入口 |
| ② 创建会话工厂 | `async_sessionmaker(engine, expire_on_commit=False)` | 每次数据库操作都从它产出一个异步会话       |
| ③ 使用会话     | `async with AsyncSessionLocal() as session:`         | 通过上下文管理器获取会话，自动关闭         |

### 二、关键知识点

#### 1. 数据库 URL 格式

```
dialect+driver://user:password@host:port/dbname
```



- **本 demo**：`sqlite+aiosqlite:///demo.db`（零配置，适合演示）
- **生产环境（PostgreSQL）**：`postgresql+asyncpg://用户:密码@主机:端口/库名`
- 切换数据库只需改这一行 URL，其余代码不变。

#### 2. `async_sessionmaker` 参数 —— `expire_on_commit=False`

- 提交事务后**不使会话中的对象过期**，避免在 `commit()` 之后再访问对象属性时触发额外的延时加载（lazy load）。
- 异步场景下尤其重要：因为延时加载会隐式发起新的异步 IO，若未在合适的上下文中执行会报错。

#### 3. 原生 SQL + 参数化查询 —— `text()` + 命名参数

```python
text("SELECT id, username FROM users WHERE role = :r")
```



- 使用 `:参数名` 占位符，防止 SQL 注入。
- 参数传入方式：
  - **单条**：`{"r": "student"}`
  - **批量**：`[{"u": "a", "r": "x"}, {"u": "b", "r": "y"}]`（`executemany` 风格）

#### 4. CRUD 四操作

| 操作            | SQL                                                | 示例                                                      |
| :-------------- | :------------------------------------------------- | :-------------------------------------------------------- |
| **增 (INSERT)** | `INSERT INTO users (col1, col2) VALUES (:p1, :p2)` | 单条字典 / 多条字典列表                                   |
| **查 (SELECT)** | `SELECT col1, col2 FROM users WHERE col = :p`      | `result.fetchone()` / `.fetchall()` / `.mappings().all()` |
| **改 (UPDATE)** | `UPDATE users SET col = :p WHERE cond`             | 参数化字典                                                |
| **删 (DELETE)** | `DELETE FROM users WHERE col = :p`                 | 参数化字典                                                |

#### 5. 结果集获取的三种方式

```python
result = await session.execute(text("SELECT ..."))

# 方式一：逐行取（Row 对象，按索引/属性访问）
row = result.fetchone()
print(row.id, row.username, row.role)

# 方式二：映射为字典（方便序列化）
rows = result.mappings().all()       # 返回 list[dict-like]
dict_rows = [dict(r) for r in rows]  # 转为真正的 list[dict]

# 方式三：fetchall 取全部 Row 对象
all_rows = result.fetchall()
```



**注意**：`result` 是消耗型迭代器，只能消费一次——代码中特意展示了两次独立的 `await session.execute(...)` 来说明这点。

#### 6. 事务管理 —— 显式 `commit()`

```python
await session.execute(...)   # 增删改操作进入缓冲区
await session.commit()       # 一次性提交所有未决变更
```



- SQLAlchemy 异步会话默认不自动提交。
- 若需回滚，在 `async with` 块内抛异常时会自动回滚（上下文管理器特性）。

#### 7. Alembic 迁移 → 项目真实工作流

- 文件注释指出：**建表在生产项目中由 `init_db.sql` 或 Alembic 迁移脚本完成**，demo 中的 `CREATE TABLE` 仅为演示便利。

------

### 三、项目实战要点

1. **依赖包对照**：`aiosqlite`（SQLite 异步驱动）↔ `asyncpg`（PostgreSQL 异步驱动）。
2. **连接池**：`create_async_engine` 默认内置连接池（`pool_size=5`, `max_overflow=10`），生产环境可按需调参。
3. **ORM 模式**：本 demo 使用 **Core 模式**（原生 SQL），若用 ORM 模式，需继承 `DeclarativeBase` + 异步 `select()`（`from sqlalchemy import select`），底层原理相同。

------

### 四、一句话总结

> SQLAlchemy 异步操作的核心流程：**引擎 → 会话工厂 → 会话 → `text()` 构建参数化 SQL → `execute()` → `commit()`**，切换数据库只需改动连接 URL 的 `dialect+driver` 部分。 