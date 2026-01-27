# Mulan Auth - 认证扩展

```go
import "github.com/virzz/mulan-auth/apikey"
import "github.com/virzz/mulan-auth/token"
```

## 目录

1. [apikey - API Key 认证](#apikey---api-key-认证)
2. [token - Session 认证](#token---session-认证)

---

## apikey - API Key 认证

简单的 API Key 验证中间件。

### 配置

```go
type Config struct {
    Name    string   `json:"name" yaml:"name"`      // Header 名称
    Secret  string   `json:"secret" yaml:"secret"`  // 单个密钥
    Secrets []string `json:"secrets" yaml:"secrets"` // 多个密钥
}
```

### API

```go
apikey.Mw(cfg *Config, skipPaths ...string) gin.HandlerFunc
```

### 典型用法

```go
r.Use(apikey.Mw(&apikey.Config{
    Name:    "X-Api-Key",
    Secrets: []string{"key1", "key2"},
}, "/health", "/version"))
```

---

## token - Session 认证

完整的会话管理系统，支持多种存储后端。

### 核心接口

```go
// Store 存储接口
type Store interface {
    Clear(ctx context.Context, token string) error
    Get(ctx context.Context, token string) (Data, error)
    Save(ctx context.Context, data Data, lifetime ...time.Duration) error
}

// Data 会话数据接口
type Data interface {
    Token() string
    ID() uint64
    Account() string
    State() uint16
    Roles() []string
    Items() DataMap
    Get(key string) any
    Set(key string, value any) Data
    SetID(uint64) Data
    SetAccount(string) Data
    SetState(uint16) Data
    SetRoles([]string) Data
    SetValues(key string, value any) Data
    Delete(key string) Data
    Clear() Data
    New() string
}
```

### 中间件 API

```go
// 初始化 Session
token.Init(name string, store Store, data ...Data) gin.HandlerFunc

// 获取当前 Session
token.Default(c *gin.Context) *Session

// 认证中间件
token.AuthMW() gin.HandlerFunc           // 要求登录
token.RoleMW(roles ...string) gin.HandlerFunc  // 要求角色

// 角色检查
token.HasRole(c *gin.Context, role string) bool
token.HasRoles(c *gin.Context, roles ...string) bool
```

### Session 操作

```go
sess := token.Default(c)

// 设置数据
sess.SetID(user.ID)
sess.SetAccount(user.Account)
sess.SetState(user.State)
sess.SetRoles([]string{"user", "admin"})
sess.Set("custom_key", "value")

// 保存（可选过期时间）
sess.Save()
sess.Save(24 * time.Hour)

// 获取数据
id := sess.ID()
account := sess.Account()
roles := sess.Roles()
value := sess.Get("custom_key")

// 清除会话（登出）
sess.Clear()
```

### 内置 Store 实现

```go
// 内存存储（单机）
token.NewMemStore() Store

// 分片内存存储（高并发）
token.NewShardedMemStore(shards int) Store

// Redis 存储（分布式）
token.NewRedisStore(rdb *redis.Client, prefix string) Store

// 文件存储
token.NewFileStore(dir string) Store
```

### Context 常量

```go
token.CtxKeyID       // "id"
token.CtxKeyAccount  // "account"
token.CtxKeyState    // "state"
token.CtxKeyRoles    // "roles"
token.CtxKeyIsAdmin  // "is_admin"
token.RoleAdmin      // "admin"
```

### 完整示例

```go
func SetupRouter(r *gin.Engine) {
    // 初始化 Session（所有路由）
    store := token.NewRedisStore(rdb, "sess:")
    r.Use(token.Init("session", store))

    // 公开路由
    r.POST("/login", handleLogin)
    r.POST("/register", handleRegister)

    // 需要登录
    auth := r.Group("/api")
    auth.Use(token.AuthMW())
    {
        auth.GET("/profile", handleProfile)
        auth.POST("/logout", handleLogout)
    }

    // 需要管理员角色
    admin := r.Group("/admin")
    admin.Use(token.AuthMW(), token.RoleMW("admin"))
    {
        admin.GET("/users", handleListUsers)
    }
}

func handleLogin(c *gin.Context) {
    // 验证用户...

    sess := token.Default(c)
    sess.SetID(user.ID)
    sess.SetAccount(user.Account)
    sess.SetRoles(user.Roles)
    sess.Save(24 * time.Hour)

    c.JSON(200, rsp.S(gin.H{"token": sess.Token()}))
}

func handleLogout(c *gin.Context) {
    sess := token.Default(c)
    sess.Clear()
    c.JSON(200, rsp.OK())
}

func handleProfile(c *gin.Context) {
    sess := token.Default(c)
    c.JSON(200, rsp.S(gin.H{
        "id":      sess.ID(),
        "account": sess.Account(),
        "roles":   sess.Roles(),
    }))
}
```
