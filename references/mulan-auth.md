# Mulan Auth - 认证扩展

`mulan-auth` 提供两类常用认证能力：

- `apikey`：简单 API Key 鉴权
- `session`：会话认证，支持内存、文件、Redis 存储

适合用在：

- 内部服务接口鉴权
- 管理后台登录态
- 基于 Cookie / Header 的登录认证
- 需要角色判断的接口保护

---

## 导入

### API Key

```go
import "github.com/mulan-ext/auth/apikey"
```

### Session

```go
import "github.com/mulan-ext/auth/session"
```

---

## 目录

1. `apikey` - API Key 鉴权
2. `session` - 会话认证

---

## apikey

`apikey` 适合简单场景。  
它会从请求头、Cookie、`Authorization: Bearer xxx` 中取值并校验。

### 配置

```go
type Config struct {
	Name   string   `json:"name" yaml:"name"`
	Value  string   `json:"value" yaml:"value"`
	Values []string `json:"values" yaml:"values"`
}
```

### 字段说明

| 字段     | 说明                    |
| -------- | ----------------------- |
| `Name`   | Key 名称，默认 `apikey` |
| `Value`  | 单个 Key                |
| `Values` | 多个可用 Key            |

### API

```go
func FlagSet() *pflag.FlagSet
func (c *Config) FlagSet() *pflag.FlagSet
func Mw(cfg *Config) gin.HandlerFunc
```

### 行为说明

中间件会按下面顺序取值：

1. Header：`{Name}`
2. Cookie：`{Name}`
3. Header：`Authorization: Bearer xxx`

如果命中任意一个合法 Key，则放行；否则返回 `401`。

### 最小示例

```go
r.Use(apikey.Mw(&apikey.Config{
	Name:   "X-Api-Key",
	Values: []string{"key1", "key2"},
}))
```

### 配置参数

`FlagSet()` 会生成：

```text
apikey.name
apikey.value
apikey.values
```

---

## session

`session` 提供完整的会话认证能力。

支持：

- 自动创建 / 读取会话
- 从 Header / Cookie 提取 token
- 把用户信息写入当前请求上下文
- 登录态校验
- 角色校验
- 多种存储驱动

---

## 核心常量

```go
const (
	DefaultKey = "github.com/mulan-ext/auth"
	TokenKey   = "github.com/mulan-ext/auth/session"

	CtxKeyID      = "id"
	CtxKeyAccount = "account"
	CtxKeyState   = "state"
	CtxKeyRoles   = "roles"
	CtxKeyIsAdmin = "is_admin"
	RoleAdmin     = "admin"
)
```

常见用途：

- `session.Default(c)` 取当前 Session
- 从 `gin.Context` 读取用户 ID、账号、角色
- 判断管理员角色

---

## Session 对象

### 主要方法

```go
func Default(c *gin.Context) *Session
func NewSession(ctx context.Context, store Store, data Data, maxAge ...int) *Session
```

### `Session` 常用操作

```go
sess.Token() string

sess.SetMaxAge(v int)
sess.SetSecure(v bool)
sess.SetHttpOnly(v bool)

sess.ID() uint64
sess.Account() string
sess.State() uint16
sess.Roles() []string
sess.HasRole(role string) bool

sess.Get(key string) any
sess.Set(key string, val any)
sess.SetID(val uint64)
sess.SetAccount(val string)
sess.SetState(val uint16)
sess.SetRoles(roles []string)
sess.SetValues(key string, val any)

sess.Save(lifetime ...time.Duration) error
sess.Delete(key string) error
sess.Clear() error
```

### 说明

- `Save(...)`：保存当前会话
- `Clear()`：清空旧会话并生成新 token
- `Delete(key)`：删除指定扩展字段
- `SetID / SetAccount / SetRoles`：设置用户身份信息
- `Token()`：拿当前 token
- 请求结束后，中间件会自动把 token 写回：
  - Header：`X-Token`
  - Cookie：`{name}`

---

## Store 接口

会话存储由 `Store` 抽象出来。

```go
type Store interface {
	Clear(ctx context.Context, token string) error
	Get(ctx context.Context, token string) (Data, error)
	Save(ctx context.Context, data Data, lifetime ...time.Duration) error
}
```

---

## Data 接口

会话数据对象需要实现 `Data`。

```go
type Data interface {
	Token() string
	SetToken(string) Data

	ID() uint64
	SetID(uint64) Data

	Account() string
	SetAccount(string) Data

	State() uint16
	SetState(uint16) Data

	Roles() []string
	SetRoles([]string) Data

	Items() DataMap
	Get(key string) any
	Set(key string, value any) Data
	SetValues(key string, value any) Data
	Delete(key string) Data
	Clear() Data
	New() string
}
```

通常默认实现就够用，不需要自己手写。

---

## 中间件初始化

### 方式一：直接创建中间件

```go
func Mw(name string, store Store, data ...Data) gin.HandlerFunc
```

适合你自己决定存储实现。

### 方式二：按配置初始化

```go
func Init(cfg *Config) (gin.HandlerFunc, error)
```

它会根据 `cfg.Driver` 自动创建对应 Store。

已支持：

- `mem` / 默认：内存
- `fs`：文件系统
- `rdb`：Redis

---

## 登录态与角色校验

常用中间件与工具函数：

```go
session.AuthMW() gin.HandlerFunc
session.RoleMW(roles ...string) gin.HandlerFunc

session.HasRole(c *gin.Context, role string) bool
session.HasRoles(c *gin.Context, roles ...string) bool
```

用途：

- `AuthMW()`：要求已登录
- `RoleMW("admin")`：要求具备指定角色
- `HasRole(...)`：代码里做角色判断

---

## 存储实现

### 1. 内存存储

适合：

- 单机开发
- 本地调试
- 无状态要求不高的服务

常见创建方式：

```go
store := session.NewMemStore()
```

或带 TTL：

```go
store := session.NewMemStore(24 * time.Hour)
```

---

### 2. 文件存储

适合：

- 本地开发
- 简单持久化场景

```go
store, err := session.NewFsStore("./data/session", 24*time.Hour)
if err != nil {
	panic(err)
}
```

---

### 3. Redis 存储

适合：

- 多实例部署
- 分布式会话
- 共享登录态

```go
import (
	"github.com/mulan-ext/auth/session"
	"github.com/mulan-ext/rdb"
)

client, err := rdb.New(&rdb.Config{
	Host: "127.0.0.1",
	Port: 6379,
	DB:   0,
})
if err != nil {
	panic(err)
}

store, err := session.NewRedisStore(client, 24*time.Hour)
if err != nil {
	panic(err)
}
```

---

## 推荐用法

### 1. 初始化 Session 中间件

```go
store := session.NewMemStore()

r.Use(session.Mw("token", store))
```

或使用配置方式：

```go
mw, err := session.Init(&session.Config{
	Name:   "token",
	Driver: "rdb",
	TTL:    24 * time.Hour,
	RDB: rdb.Config{
		Host: "127.0.0.1",
		Port: 6379,
		DB:   0,
	},
})
if err != nil {
	panic(err)
}

r.Use(mw)
```

---

### 2. 登录时写入会话

```go
func handleLogin(c *gin.Context) {
	sess := session.Default(c)

	sess.SetID(user.ID)
	sess.SetAccount(user.Account)
	sess.SetState(user.State)
	sess.SetRoles([]string{"user"})

	if err := sess.Save(24 * time.Hour); err != nil {
		c.JSON(500, rsp.C(err))
		return
	}

	c.JSON(200, rsp.S(gin.H{
		"token": sess.Token(),
	}))
}
```

---

### 3. 退出登录

```go
func handleLogout(c *gin.Context) {
	sess := session.Default(c)
	if err := sess.Clear(); err != nil {
		c.JSON(500, rsp.C(err))
		return
	}
	c.JSON(200, rsp.OK())
}
```

---

### 4. 读取当前登录用户

```go
func handleProfile(c *gin.Context) {
	sess := session.Default(c)

	c.JSON(200, rsp.S(gin.H{
		"id":      sess.ID(),
		"account": sess.Account(),
		"state":   sess.State(),
		"roles":   sess.Roles(),
	}))
}
```

---

### 5. 保护路由

```go
auth := r.Group("/api")
auth.Use(session.AuthMW())
{
	auth.GET("/profile", handleProfile)
	auth.POST("/logout", handleLogout)
}
```

管理员路由：

```go
admin := r.Group("/admin")
admin.Use(session.AuthMW(), session.RoleMW("admin"))
{
	admin.GET("/users", handleUserList)
}
```

---

## 完整示例

```go
package main

import (
	"time"

	"github.com/gin-gonic/gin"
	"github.com/mulan-ext/auth/session"
	"github.com/mulan-ext/rsp"
)

func main() {
	r := gin.Default()

	store := session.NewMemStore(24 * time.Hour)
	r.Use(session.Mw("token", store))

	r.POST("/login", func(c *gin.Context) {
		sess := session.Default(c)
		sess.SetID(1001)
		sess.SetAccount("admin")
		sess.SetRoles([]string{"admin"})

		if err := sess.Save(24 * time.Hour); err != nil {
			c.JSON(500, rsp.C(err))
			return
		}

		c.JSON(200, rsp.S(gin.H{
			"token": sess.Token(),
		}))
	})

	auth := r.Group("/api")
	auth.Use(session.AuthMW())
	{
		auth.GET("/profile", func(c *gin.Context) {
			sess := session.Default(c)
			c.JSON(200, rsp.S(gin.H{
				"id":      sess.ID(),
				"account": sess.Account(),
				"roles":   sess.Roles(),
			}))
		})
	}

	admin := r.Group("/admin")
	admin.Use(session.AuthMW(), session.RoleMW("admin"))
	{
		admin.GET("/dashboard", func(c *gin.Context) {
			c.JSON(200, rsp.OK())
		})
	}

	_ = r.Run(":8080")
}
```

---

## 最佳实践

- 简单服务间鉴权优先用 `apikey`
- 用户登录态优先用 `session`
- 单机开发可用内存存储
- 生产环境优先 Redis 存储
- Handler 层只做会话读取和返回
- 业务层不要依赖 `gin.Context`
- 角色名统一管理，避免到处写死
- 登出时调用 `sess.Clear()`
- 需要安全性时开启：
  - `sess.SetSecure(true)`
  - `sess.SetHttpOnly(true)`

---

## 常见组合

`mulan-auth` 常和这些模块一起用：

- `mulan-web`：HTTP 服务
- `mulan-req`：请求绑定
- `mulan-rsp`：统一响应
- `mulan-rdb`：Redis 客户端
- `mulan-passwd`：密码加密与验证

例如登录流程通常是：

1. `req.Bind(...)` 绑定登录参数
2. `passwd.Verify(...)` 校验密码
3. `session.Default(c)` 获取会话
4. `sess.SetID(...) / SetRoles(...)`
5. `sess.Save(...)`
6. `rsp.S(...)` 返回结果

---

## 小结

`mulan-auth` 的定位很清楚：

- `apikey`：轻量鉴权
- `session`：完整登录态管理

如果你在做 Mulan 生态下的 HTTP 服务：

- 外部或内部接口简单鉴权，用 `apikey`
- 用户登录、权限控制、角色校验，用 `session`
