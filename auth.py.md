
### 原代码 

```
# backend/api/v1/auth.py
# 登录认证接口：/login（签发 Token）与 /me（验证鉴权）

import asyncio
from datetime import datetime, timedelta, timezone
from fastapi import APIRouter, HTTPException, status, Depends
from pydantic import BaseModel, Field
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import text
from jose import jwt
from passlib.context import CryptContext

from backend.config import get_settings
from backend.dependencies import get_db, get_current_user
from backend.core.logger import get_logger

# ── 兼容性补丁：passlib 1.7.4 要读 bcrypt.__about__.__version__，而 bcrypt>=4 删了它 ──
import bcrypt as _bcrypt_mod, types as _types
if not hasattr(_bcrypt_mod, "__about__"):
    _about = _types.SimpleNamespace(__version__=getattr(_bcrypt_mod, "__version__", "4.x"))
    _bcrypt_mod.__about__ = _about   # 注入假的 __about__，让 passlib 能探测到版本

router = APIRouter()                                          # 本模块的路由集合
logger = get_logger(__name__)
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")  # 密码哈希上下文


class LoginRequest(BaseModel):
    """登录请求体。"""
    username: str = Field(..., description="用户名或邮箱")
    password: str = Field(..., description="密码")


class TokenResponse(BaseModel):
    """登录成功的响应体。"""
    access_token: str                 # JWT 令牌
    token_type:   str = "bearer"      # 令牌类型，固定 bearer
    expires_in:   int                 # 有效期（秒）
    role:         str                 # 用户角色
    user_id:      str                 # 用户ID


def _create_access_token(data: dict, expires_minutes: int) -> str:
    """把身份信息 + 过期时间打包，用密钥签名成 JWT 字符串。"""
    settings = get_settings()
    payload = data.copy()                                            # 拷一份，避免改到原字典
    expire = datetime.now(timezone.utc) + timedelta(minutes=expires_minutes)
    payload["exp"] = expire                                          # exp 是 JWT 标准的过期字段
    return jwt.encode(payload, settings.jwt_secret_key, algorithm=settings.jwt_algorithm)


@router.post("/login", response_model=TokenResponse)
async def login(
    req: LoginRequest,                            # 请求体自动解析为 LoginRequest
    db: AsyncSession = Depends(get_db),           # 注入数据库会话
):
    """用户登录，返回 JWT Access Token（支持用户名或邮箱登录）。"""
    settings = get_settings()

    # 查用户：用户名或邮箱都行（:val 同时匹配两列），参数化查询防注入（回顾 2.6）
    result = await db.execute(
        text(
            "SELECT id, password_hash, role, tenant_id, is_active "
            "FROM users WHERE username = :val OR email = :val LIMIT 1"
        ),
        {"val": req.username},
    )
    row = result.fetchone()

    if not row:                                   # 用户不存在
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="用户名或密码错误")

    if not row.is_active:                         # 账号被禁用
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="账号已被禁用，请联系管理员")

    # 密码校验是 CPU 密集型（~100ms），用线程池避免阻塞事件循环（回顾 2.1.4）
    loop = asyncio.get_running_loop()
    password_ok = await loop.run_in_executor(
        None, pwd_context.verify, req.password, row.password_hash
    )
    if not password_ok:                           # 密码不对
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="用户名或密码错误")

    # 校验通过，签发 Token（把用户身份装进去）
    token = _create_access_token(
        data={"sub": str(row.id), "role": row.role, "tenant_id": row.tenant_id},
        expires_minutes=settings.jwt_access_token_expire_minutes,
    )
    logger.info("auth.login_success", user_id=str(row.id), role=row.role)

    return TokenResponse(
        access_token=token,
        expires_in=settings.jwt_access_token_expire_minutes * 60,   # 分钟转秒 # 10080秒，即7天
        role=row.role,
        user_id=str(row.id),
    )


@router.get("/me")
async def get_me(
    current_user: dict = Depends(get_current_user),   # 注入当前用户（顺带完成鉴权）
):
    """获取当前登录用户信息（用于验证 Token 是否有效）。"""
    return current_user


# ── 模块自测：验证密码哈希与 Token 编解码（不依赖数据库）──────────────
if __name__ == "__main__":
    # ① 密码哈希 + 校验
    h = pwd_context.hash("Student@123456")
    print("正确密码校验:", pwd_context.verify("Student@123456", h))
    print("错误密码校验:", pwd_context.verify("wrong", h))

    # ② Token 签发 + 解码
    from jose import jwt as _jwt
    s = get_settings()
    tk = _create_access_token({"sub": "u-1", "role": "student", "tenant_id": "tenant_default"}, 10)
    decoded = _jwt.decode(tk, s.jwt_secret_key, algorithms=[s.jwt_algorithm])
    print("解码出 sub:", decoded["sub"], "| role:", decoded["role"])

```
### 代码总结

这是一个基于 **FastAPI** 的用户认证模块，提供登录和身份验证功能，主要包含两个接口：

1. **`/login`（POST）**  
   - 接受用户名/邮箱和密码，支持两种方式登录。  
   - 使用 **SQLAlchemy 异步**查询数据库，校验用户是否存在、账号是否激活。  
   - 密码校验采用 **bcrypt**（通过 `passlib` 封装），为避免阻塞事件循环，将耗时操作交给线程池执行（`run_in_executor`）。  
   - 校验通过后，使用 **JWT** 签发访问令牌，令牌中携带用户 ID、角色（role）和租户 ID（tenant_id），并设置过期时间（由配置决定）。  
   - 返回令牌、有效期（秒）、角色和用户 ID。

2. **`/me`（GET）**  
   - 依赖 `get_current_user` 依赖项，该依赖项会解析请求头中的 JWT，验证签名和有效期，并返回当前用户信息。  
   - 用于客户端验证令牌是否有效或获取当前登录用户信息。

---

### 关键技术点

- **密码哈希**：`passlib` + `bcrypt`，并做了兼容性补丁以适配 bcrypt ≥ 4.x 版本。  
- **JWT**：使用 `python-jose` 生成和验证令牌，密钥和算法从配置（`get_settings()`）获取。  
- **异步数据库**：`AsyncSession` + 原生 SQL（`text()`），参数化查询防 SQL 注入。  
- **依赖注入**：通过 `Depends` 注入数据库会话和当前用户对象，模块化清晰。  
- **日志记录**：使用自定义日志器记录登录成功事件。  
- **异常处理**：统一抛出 `HTTPException`，返回适当的 HTTP 状态码（401/403）。

---

### 安全措施

- 密码错误和用户不存在均返回 **401**，避免枚举用户。  
- 账号禁用时返回 **403**。  
- JWT 过期时间由配置控制，防止令牌永久有效。  
- 密码验证使用线程池，避免阻塞异步事件循环。

---

### 自测代码

模块底部包含一个 `if __name__ == "__main__"` 块，用于独立测试密码哈希和 JWT 编解码功能，不依赖数据库，方便开发阶段快速验证。

---

### 依赖关系

- 外部依赖：`FastAPI`, `SQLAlchemy`, `python-jose`, `passlib`, `bcrypt`。  
- 内部依赖：配置模块（`config`）、数据库依赖（`dependencies`）、日志模块（`logger`）。

整体设计简洁，符合 RESTful 风格，并兼顾了安全性和异步性能。