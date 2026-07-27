`HTTPBearer` 是一种基于**令牌 (Token)** 的 HTTP 身份验证方案。它允许持有有效令牌（即 `bearer token`）的客户端访问受保护的资源。这个名字可以理解为“**让持有此令牌的人 (bearer) 获得访问权限**”。

### 工作原理

`HTTPBearer` 认证的核心是在客户端发送的 HTTP 请求的 `Authorization` 头部中，携带一个令牌。

1.  **获取令牌**：客户端（如浏览器、移动应用）首先通过登录等流程，向认证服务器验证身份。验证成功后，服务器会生成一个令牌（如 JWT）并返回给客户端。
2.  **发送请求**：客户端在后续访问受保护资源时，需要在 HTTP 请求的 `Authorization` 头部中，使用 `Bearer` 方案附带该令牌。
3.  **验证令牌**：资源服务器收到请求后，会从 `Authorization` 头部提取令牌并验证其有效性（如签名、过期时间等）。验证通过，则处理请求并返回资源。

### 请求示例

一个标准的 `HTTPBearer` 认证请求头格式如下：

```
Authorization: Bearer <你的令牌>
```

例如，一个包含令牌的完整请求可能是：

```
GET /resource HTTP/1.1
Host: server.example.com
Authorization: Bearer mF_9.B5f-4.lJqM
```

### 与 Basic 认证的区别

`HTTPBearer` 与另一种常见的 **Basic** 认证有明显区别。

| 特性 | **Bearer 认证** | **Basic 认证** |
| :--- | :--- | :--- |
| **凭证** | 一个令牌（Token） | 用户名和密码的组合 |
| **传输方式** | 在 `Authorization` 头中以明文（但必须通过 HTTPS 传输） | 在 `Authorization` 头中以 **Base64 编码**（非加密）传输 |
| **安全性** | 更高。即使令牌被截获，通常也有有效期，可以失效或撤销 | 较低。编码不等于加密，非常容易破解 |
| **主要用途** | 现代 RESTful API、移动应用、单页应用 (SPA) | 简单或内部应用、遗留系统 |
| **标准** | 定义在 [RFC 6750](https://tools.ietf.org/html/rfc6750) | 定义在 [RFC 7617](https://tools.ietf.org/html/rfc7617) |

### 安全注意事项

- **必须使用 HTTPS**：`Bearer` 令牌本身是明文传输的，**必须**配合 HTTPS 使用，以防止令牌在传输过程中被窃听或拦截。
- **令牌有效期**：为降低令牌泄露的风险，令牌通常设置较短的有效期。
- **存储安全**：客户端需要安全地存储令牌，以防止跨站脚本攻击 (XSS) 等安全威胁。

### 常见应用场景

- **OAuth 2.0 授权框架**：`Bearer` 认证是 OAuth 2.0 中资源服务器验证访问令牌（Access Token）的主要方式。
- **RESTful API**：绝大多数现代 Web API 都采用这种方式进行身份验证。
- **JSON Web Token (JWT)**：JWT 是一种非常流行的令牌格式，经常作为 `Bearer` 令牌使用。

### 在 OpenAPI (Swagger) 中描述

在 OpenAPI 规范（如 3.0 版本）中，可以通过以下方式定义一个 `Bearer` 认证方案：

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT  # 可选，用于提示令牌格式，如 JWT
```

### 总结

`HTTPBearer` 是一种现代、安全且无状态的 HTTP 身份验证方案，通过令牌在 `Authorization` 头中传递凭证，广泛应用于 OAuth 2.0 和各类 RESTful API 中。