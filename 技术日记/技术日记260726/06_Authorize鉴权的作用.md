这张截图展示的是 **FastAPI 自动生成的 Swagger UI（即 `/docs` 页面）中的授权（Authorization）弹窗**。

这个功能的核心作用是：**让开发者在浏览器中直接登录并测试需要身份验证（JWT Token 或 Bearer Token）的 API 接口**。

具体来说，它的作用包括以下几点：

1. **输入并保存认证凭证**：开发者可以在“Value”处填入自己的 Token（例如通过登录接口获取的 JWT 字符串）。填好后点击授权，系统会将这个 Token 安全地保存在浏览器中。
2. **自动携带 Token 请求**：一旦授权成功（如截图中的“Authorized”状态），在 Swagger UI 上点击执行其他受保护的 API 接口时，页面会自动在 HTTP 请求头（Header）中加入 `Authorization: Bearer <你的Token>`，无需每次手动复制粘贴。
3. **模拟已登录状态**：让前后端联调变得非常方便，后端开发者可以快速验证 API 在不同权限下的返回结果。
4. **登出/清除凭证**：点击“Logout”按钮可以一键清除浏览器中保存的 Token，方便测试未登录状态下的接口响应。

**在 FastAPI 后端代码中是如何实现的？**
通常在 FastAPI 代码中，你会在定义依赖项时使用 `HTTPBearer` 或 `OAuth2PasswordBearer`。例如：

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

app = FastAPI()
security = HTTPBearer()

@app.get("/protected-route")
async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    # 校验 token 的逻辑...
    return {"message": "Access granted"}
```
当你在代码中配置了这类安全依赖后，FastAPI 就会自动在 `/docs` 页面上生成你截图中的这个授权弹窗，供开发测试使用。

实践中，使用access_token进行鉴权
![[Pasted image 20260726200334.png]]
鉴权后，可以Logout取消鉴权
![[Pasted image 20260726200413.png]]