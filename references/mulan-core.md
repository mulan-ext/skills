# Mulan 核心库

## 目录

1. [app - 应用框架](#app---应用框架)
2. [web - HTTP 服务](#web---http-服务)
3. [db - 数据库](#db---数据库)
4. [rdb - Redis](#rdb---redis)
5. [rsp - 统一响应](#rsp---统一响应)
6. [req - 请求绑定](#req---请求绑定)
7. [apperr - 业务错误](#apperr---业务错误)

---

## app - 应用框架

```go
import "github.com/virzz/mulan/app"
```

### 核心类型

```go
type Meta struct {
    ID, Name, CNName, Description string
    Version, Commit, BuildAt string
}

type App struct {
    *Meta
}
```

### API

```go
// 创建应用
app.New(meta *Meta, cfg any) *App

// 链式配置
app.SetPreInit(f PreInitFunc) *App    // 预初始化函数
app.SetLogger(log *zap.Logger) *App   // 自定义日志
app.AddService(srvs ...Servicer) *App // 添加服务
app.AddCommand(cmd ...*cobra.Command) *App
app.AddFlagSet(fs ...*pflag.FlagSet) *App
app.BindFlags() *App

// 执行
app.Execute(ctx context.Context, action ...ActionFunc) error

// 获取
app.RootCmd() *cobra.Command
app.Conf() any
```

### 典型用法

```go
meta := &app.Meta{
    Name:    "myapp",
    Version: "1.0.0",
}

std := app.New(meta, config.Conf).
    SetPreInit(biz.Init).
    AddFlagSet(config.FlagSet()...).
    AddService(webSrv)

return std.Execute(context.Background())
```

---

## web - HTTP 服务

```go
import "github.com/virzz/mulan/web"
```

### 核心类型

```go
type Config struct {
    Host   string
    Port   int
    Prefix string
    Debug  bool
    Pprof  bool
}

type Info struct {
    Name, Version, Commit, BuildAt string
}

type Service struct {
    // 私有字段
}
```

### API

```go
// 创建
web.New(conf *Config, info *Info, fn func(gin.IRouter)) *Service

// 构建与控制
srv.Build() *Service
srv.Serve() error
srv.Shutdown(ctx context.Context) error
srv.Close() error

// 获取实例
srv.Engine() *gin.Engine
srv.Server() *http.Server
srv.Routes() []gin.RouteInfo
```

### 内置功能

- RequestID 中间件
- Zap 日志中间件（自动跳过 /health /version /metrics）
- Recovery 中间件
- Metrics（/metrics）
- Pprof（/pprof，需配置开启）
- 健康检查（/health, /version）

### 典型用法

```go
cfg := &web.Config{Host: "0.0.0.0", Port: 8080, Debug: true}
info := &web.Info{Name: "myapp", Version: "1.0.0"}

srv := web.New(cfg, info, func(r gin.IRouter) {
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, rsp.OK())
    })
})

srv.Serve()
```

---

## db - 数据库

```go
import "github.com/virzz/mulan/db"
```

### 配置

```go
type Config struct {
    DSN   string
    Debug bool
    Conn  *ConnConfig  // Idle, Open, Lifetime
}

type ConnConfig struct {
    Idle     int           // 最大空闲连接
    Open     int           // 最大打开连接
    Lifetime time.Duration // 连接最大生命周期
}
```

### API

```go
db.New(dialector gorm.Dialector, cfg *Config, opts ...gorm.Option) (*gorm.DB, error)
db.NewLogger(isDebug bool) gLogger.Interface
db.DefaultConfig() *gorm.Config
```

### 注意

- 推荐使用 `mulan-dbx` 自动识别驱动
- 所有数据库操作必须使用 `WithContext(ctx)`

---

## rdb - Redis

```go
import "github.com/virzz/mulan/rdb"
```

### 配置

```go
type Config struct {
    Host  string
    Port  int
    Pass  string
    DB    int
    Debug bool
}
```

### API

```go
rdb.New(cfg *Config) (*redis.Client, error)
rdb.Nil  // redis.Nil 别名
```

### 典型用法

```go
cfg := &rdb.Config{Host: "localhost", Port: 6379, DB: 0}
client, err := rdb.New(cfg)
```

---

## rsp - 统一响应

```go
import "github.com/virzz/mulan/rsp"
```

### 核心类型

```go
type Rsp[T any] struct {
    *apperr.AppError `json:",inline"`
    Data             T `json:"data"`
}
```

### API

```go
// 成功响应
rsp.S[T](data T) *Rsp[T]           // 返回数据
rsp.OK() *RspNone                  // 空成功
rsp.M(msg string) *RspNone         // 自定义消息

// 错误响应
rsp.E(err *apperr.AppError) *RspNone   // 业务错误
rsp.C(err error) *RspNone              // 内部错误，自动记录日志
rsp.CWithMsg(err error, msg string) *RspNone

// 列表响应
rsp.Item[T Number](total T, items any) ItemRsp
rsp.ItemExt[T Number](total T, items any, ext any) ItemRsp
rsp.ItemNone() ItemRsp
```

### 典型用法

```go
// 返回单个对象
c.JSON(200, rsp.S(user))

// 返回列表
c.JSON(200, rsp.Item(total, users))

// 业务错误
c.JSON(400, rsp.E(apperr.ParamInvalid))

// 内部错误（自动记录日志）
c.JSON(500, rsp.C(err))
```

---

## req - 请求绑定

```go
import "github.com/virzz/mulan/req"
```

### API

```go
// 绑定请求（Path + Body + Query）
req.Bind(c *gin.Context, obj any) error

// 宽松绑定（忽略绑定错误，只验证）
req.ShouldBind(c *gin.Context, obj any) error
```

### 特性

- 自动绑定 Path 参数（uri tag）
- 自动绑定 Query 参数（form tag）
- 自动绑定请求体（json tag）
- 使用 `binding` tag 进行验证

### 典型用法

```go
type CreateReq struct {
    ID   uint64 `uri:"id" binding:"required"`
    Name string `json:"name" binding:"required,min=2"`
    Page int    `form:"page" binding:"omitempty,min=1"`
}

var _req CreateReq
if err := req.Bind(c, &_req); err != nil {
    c.AbortWithStatusJSON(400, rsp.E(apperr.ParamInvalid.WithError(err)))
    return
}
```

---

## apperr - 业务错误

```go
import "github.com/virzz/mulan/rsp/apperr"
```

### 核心类型

```go
type AppError struct {
    Code int    `json:"code"`
    Msg  string `json:"msg"`
}
```

### API

```go
// 创建错误
apperr.New(system SystemCode, biz BizCode, code int, msg string) *AppError

// 错误装饰
err.WithMsg(msg string) *AppError     // 追加消息
err.WithError(err error) *AppError   // 追加错误信息
```

### 预定义错误

```go
apperr.Success       // 成功
apperr.ParamInvalid  // 参数无效
apperr.NotFound      // 未找到
apperr.UnknownErr    // 未知错误
apperr.UnImplemented // 未实现
```

### 自定义业务错误

```go
// internal/apperr/errors.go
var (
    UserNotFound = apperr.New(apperr.SysUser, apperr.BizQuery, 1, "用户不存在")
    UserExists   = apperr.New(apperr.SysUser, apperr.BizCreate, 2, "用户已存在")
)
```
