---
name: mulan-skill
description: Mulan Go 微服务框架 API 文档与最佳实践。当需要基于 webx-ez/webx-template 进行 Go 微服务开发时使用此技能。涵盖：(1) mulan 核心库（app、web、db、rdb、rsp、req）(2) mulan-auth 认证扩展（ApiKey、Session、Token）(3) mulan-captcha 验证码 (4) mulan-dbx 多驱动数据库 (5) mulan-heartbeat 心跳检测 (6) mulan-log 日志扩展 (7) mulan-passwd 密码工具。优先使用框架提供的功能，避免重复实现。
---

# Mulan 微服务框架

Go 语言微服务开发生态系统，采用 monorepo 结构。

## 核心原则

1. **优先使用框架功能** - 检查 mulan 及扩展库是否已提供所需功能
2. **遵循分层架构** - Handler → Biz → Repo → Model
3. **统一响应格式** - 使用 `rsp` 包返回标准响应
4. **结构化日志** - 使用 zap，携带 requestid

## 快速参考

### 响应格式
```go
import "github.com/virzz/mulan/rsp"

c.JSON(200, rsp.S(data))           // 成功返回数据
c.JSON(200, rsp.OK())              // 空成功
c.JSON(200, rsp.Item(total, list)) // 列表响应
c.JSON(400, rsp.E(apperr.ParamErr))// 业务错误
c.JSON(500, rsp.C(err))            // 内部错误（自动记录日志）
```

### 请求绑定
```go
import "github.com/virzz/mulan/req"

var _req CreateReq
if err := req.Bind(c, &_req); err != nil {
    c.AbortWithStatusJSON(400, rsp.E(apperr.ParamInvalid.WithError(err)))
    return
}
```

### 认证（Session）
```go
import "github.com/virzz/mulan-auth/token"

// 初始化
r.Use(token.Init("session", token.NewMemStore()))

// 登录时设置
sess := token.Default(c)
sess.SetID(user.ID).SetAccount(user.Account).SetRoles(roles)
sess.Save()

// 保护路由
r.Use(token.AuthMW())
r.Use(token.RoleMW("admin"))
```

### 密码处理
```go
import "github.com/virzz/mulan-passwd/passwd"

hash := passwd.Encrypt(password)     // 加密
ok := passwd.Verify(hash, password)  // 验证
```

## 模块详细文档

根据需要加载对应模块的详细 API 文档：

- **核心库** (app/web/db/rdb/rsp/req): 见 [references/mulan-core.md](references/mulan-core.md)
- **认证扩展** (apikey/token/session): 见 [references/mulan-auth.md](references/mulan-auth.md)
- **验证码**: 见 [references/mulan-captcha.md](references/mulan-captcha.md)
- **多驱动数据库**: 见 [references/mulan-dbx.md](references/mulan-dbx.md)
- **心跳检测**: 见 [references/mulan-heartbeat.md](references/mulan-heartbeat.md)
- **日志扩展**: 见 [references/mulan-log.md](references/mulan-log.md)
- **密码工具**: 见 [references/mulan-passwd.md](references/mulan-passwd.md)
- **项目模板**: 见 [references/webx-ez.md](references/webx-ez.md)

## Handler 模板

```go
func (h *Handler) HandleCreate(c *gin.Context) {
    logger := zap.L().With(zap.String("requestid", requestid.Get(c)))

    var _req CreateReq
    if err := req.Bind(c, &_req); err != nil {
        logger.Error("Failed to bind", zap.Error(err))
        c.AbortWithStatusJSON(400, rsp.E(apperr.ParamInvalid.WithError(err)))
        return
    }

    ctx := c.Request.Context()
    result, err := biz.Create(ctx, logger, _req.To())
    if err != nil {
        c.AbortWithStatusJSON(500, rsp.E(err))
        return
    }

    c.JSON(200, rsp.S(result))
}
```

## 错误处理分层

| 层级 | 处理方式 | 示例 |
|------|---------|------|
| Repo | `errors.WithStack(err)` | 保留调用栈，不记录日志 |
| Biz | 记录日志 + 返回 `apperr.*` | `return apperr.NotFound` |
| Handler | `rsp.E(err)` | 统一格式返回 |

## 命名约定

- 请求 DTO：`{Entity}{Action}Req`（如 `UserCreateReq`）
- 响应 DTO：`{Entity}Item`（如 `UserItem`）
- Data 层：提供 `From(model)` 和 `To() model` 转换方法
