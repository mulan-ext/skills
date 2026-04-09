# webx-ez 项目模板

`webx-ez` 是一个面向中小型项目的 Go 微服务模板。  
它基于 Mulan 生态，把这些常见能力先搭好：

- 应用启动
- HTTP 服务
- 配置管理
- 日志初始化
- 数据库初始化
- Redis 初始化
- 统一请求绑定
- 统一响应返回
- 常见命令行扩展

适合这些场景：

- 后台管理系统
- 中小型 REST API 服务
- 需要快速起步的业务项目
- 想沿用 Mulan 生态规范的项目

---

## 目录结构

```text
webx-ez/
├── main.go
├── config/
│   ├── config.go
│   └── config_dev.yaml
├── api/
│   ├── router.go
│   └── v1/
│       └── user.go
├── internal/
│   ├── boot/
│   │   └── boot.go
│   ├── cmd/
│   │   ├── maintain.go
│   │   └── systemd.go
│   ├── common/
│   │   ├── apperr/
│   │   └── middleware/
│   ├── component/
│   │   ├── db.go
│   │   └── rdb.go
│   └── model/
│       └── user.go
└── Makefile
```

---

## 启动流程

通常启动链路是：

```text
main.go
  -> internal/boot.Start(...)
  -> 加载配置
  -> 初始化日志 / DB / Redis
  -> 挂载 HTTP 服务
  -> 启动应用
```

### 示例

```go
// main.go
package main

import (
	"github.com/virzz/mulan"
	"webx-ez/internal/boot"
)

var version = "dev"

func main() {
	boot.Start(&mulan.Meta{
		Name:    "webx-ez",
		CNName:  "示例服务",
		Version: version,
	})
}
```

```go
// internal/boot/boot.go
package boot

import (
	"context"

	"github.com/mulan-ext/web"
	"github.com/virzz/mulan"

	"webx-ez/api"
	"webx-ez/config"
	"webx-ez/internal/cmd"
	"webx-ez/internal/component"
)

func Start(meta *mulan.Meta) {
	webInfo := &web.Info{
		Name:    meta.Name,
		Version: meta.Version,
		Commit:  meta.Commit,
		BuildAt: meta.BuildAt,
	}

	webSrv := web.New(&config.Conf.Web, webInfo, api.RouterFunc)

	app := mulan.New(meta, config.Conf).
		SetPreInit(func(ctx context.Context, cfg any) error {
			if err := component.InitDB(ctx); err != nil {
				return err
			}
			if err := component.InitRDB(); err != nil {
				return err
			}
			return nil
		}).
		AddFlagSet(config.FlagSet()...).
		AddCommand(cmd.MaintainCmd, cmd.SystemdCmd).
		AddService(webSrv)

	if err := app.Execute(context.Background()); err != nil {
		panic(err)
	}
}
```

说明：

- `main.go` 只保留启动入口
- 初始化逻辑尽量放到 `boot`
- 组件初始化尽量集中在 `component`
- HTTP 服务用 `mulan-ext/web`
- 应用启动器仍使用 `github.com/virzz/mulan`

---

## 分层建议

`webx-ez` 默认是简化结构，但建议按业务复杂度演进。

### 简化版

```text
api/v1/ (Handler) -> internal/model/ (Model)
```

### 推荐版

```text
api/v1/ (Handler) -> internal/biz/ -> internal/repo/ -> internal/model/
```

建议职责：

- `Handler`：收参、校验、返回
- `Biz`：业务逻辑、事务控制
- `Repo`：数据访问
- `Model`：数据库模型与 DTO 转换

---

## Handler 模板

下面示例把导入、请求绑定、日志、密码处理、响应返回统一对齐。

```go
// api/v1/user.go
package v1

import (
	"github.com/gin-gonic/gin"
	"github.com/mulan-ext/passwd"
	"github.com/mulan-ext/req"
	"github.com/mulan-ext/rsp"
	"github.com/mulan-ext/web"
	"go.uber.org/zap"

	"webx-ez/internal/common/apperr"
	"webx-ez/internal/component"
	"webx-ez/internal/model"
)

type UserHandler struct{}

func (h *UserHandler) Register(r gin.IRouter) {
	g := r.Group("/users")
	g.GET("", h.List)
	g.GET("/:id", h.Get)
	g.POST("", h.Create)
	g.PUT("/:id", h.Update)
	g.DELETE("/:id", h.Delete)
}

type UserCreateReq struct {
	Account  string `json:"account" binding:"required,min=3"`
	Password string `json:"password" binding:"required,min=6"`
	Nickname string `json:"nickname"`
}

func (h *UserHandler) Create(c *gin.Context) {
	logger := zap.L().With(web.ZapRequestID(c))

	var _req UserCreateReq
	if err := req.Bind(c, &_req); err != nil {
		logger.Error("failed to bind UserCreateReq", zap.Error(err))
		c.AbortWithStatusJSON(400, rsp.E(rsp.ErrParamInvalid.WithError(err)))
		return
	}

	hash := passwd.Encrypt(_req.Password)
	if hash == "" {
		logger.Error("failed to encrypt password")
		c.AbortWithStatusJSON(500, rsp.M("密码加密失败"))
		return
	}

	ctx := c.Request.Context()
	user := &model.User{
		Account:  _req.Account,
		Password: hash,
		Nickname: _req.Nickname,
	}

	if err := component.DB().WithContext(ctx).Create(user).Error; err != nil {
		logger.Error("failed to create user", zap.Error(err))
		c.AbortWithStatusJSON(500, rsp.C(err))
		return
	}

	c.JSON(200, rsp.S(user.ToItem()))
}
```

### 这个模板的重点

- 用 `req.Bind(...)` 做统一绑定
- 用 `web.ZapRequestID(c)` 注入链路字段
- 用 `rsp.S(...)`、`rsp.E(...)`、`rsp.C(...)` 返回结果
- 所有 DB 操作用 `WithContext(ctx)`
- 密码处理交给 `passwd`

---

## 路由注册模板

```go
// api/router.go
package api

import (
	"github.com/gin-gonic/gin"

	v1 "webx-ez/api/v1"
)

func RouterFunc(r gin.IRouter) {
	api := r.Group("/api/v1")
	{
		new(v1.UserHandler).Register(api)
		// new(v1.ProductHandler).Register(api)
	}
}
```

说明：

- 路由统一挂到 `/api/v1`
- 每个资源由自己的 Handler 注册
- 尽量不要把所有接口都堆在一个文件里

---

## Model 模板

```go
// internal/model/user.go
package model

import (
	"time"

	"gorm.io/gorm"
)

type User struct {
	gorm.Model
	Account  string `gorm:"uniqueIndex;size:64"`
	Password string `gorm:"size:128"`
	Nickname string `gorm:"size:64"`
	State    uint8  `gorm:"default:1"`
}

func (User) TableName() string {
	return "users"
}

func (u *User) ToItem() *UserItem {
	return &UserItem{
		ID:        u.ID,
		Account:   u.Account,
		Nickname:  u.Nickname,
		State:     u.State,
		CreatedAt: u.CreatedAt,
	}
}

type UserItem struct {
	ID        uint      `json:"id"`
	Account   string    `json:"account"`
	Nickname  string    `json:"nickname"`
	State     uint8     `json:"state"`
	CreatedAt time.Time `json:"created_at"`
}
```

建议：

- `model` 负责 DB 模型
- 响应 DTO 可以先放一起，项目大了再拆
- 对外返回时不要直接把密码等敏感字段暴露出去

---

## 配置模板

建议把主要配置都挂在一个总配置结构里。

```go
// config/config.go
package config

import (
	"github.com/mulan-ext/dbx"
	"github.com/mulan-ext/log"
	"github.com/mulan-ext/rdb"
	"github.com/mulan-ext/web"
	"github.com/spf13/pflag"
)

type Config struct {
	Web web.Config `json:"web" yaml:"web"`
	DB  dbx.Config `json:"db" yaml:"db"`
	RDB rdb.Config `json:"rdb" yaml:"rdb"`
	Log log.Config `json:"log" yaml:"log"`
}

var Conf = &Config{}

func FlagSet() []*pflag.FlagSet {
	return []*pflag.FlagSet{
		web.FlagSet(8080),
		rdb.FlagSet("rdb"),
	}
}
```

### 配置文件示例

```yaml
# config/config_dev.yaml
web:
  host: "0.0.0.0"
  port: 8080
  prefix: "/"
  debug: true

db:
  dsn: "postgres://postgres:123456@127.0.0.1:5432/webxez"
  debug: true
  args:
    sslmode: disable
    TimeZone: Asia/Shanghai

rdb:
  host: "127.0.0.1"
  port: 6379
  db: 0

log:
  level: debug
  adaptors:
    - "file:///tmp/webx-ez/app.log?max-size=100m&max-backups=10&max-age=30d"
```

说明：

- 数据库优先推荐 `PostgreSQL`
- `dbx` 用 DSN 自动识别驱动
- `rdb` 单独管理 Redis 配置
- `log` 可后续扩展成文件或 HTTP 输出

---

## 组件初始化模板

### DB 初始化

```go
// internal/component/db.go
package component

import (
	"context"

	"github.com/mulan-ext/dbx"
	"gorm.io/gorm"

	"webx-ez/config"
)

var dbIns *gorm.DB

func InitDB(ctx context.Context) error {
	db, err := dbx.Auto(&config.Conf.DB)
	if err != nil {
		return err
	}
	dbIns = db.WithContext(ctx)
	return nil
}

func DB() *gorm.DB {
	return dbIns
}
```

### Redis 初始化

```go
// internal/component/rdb.go
package component

import (
	"github.com/mulan-ext/rdb"
	"github.com/redis/go-redis/v9"

	"webx-ez/config"
)

var rdbIns *redis.Client

func InitRDB() error {
	client, err := rdb.New(&config.Conf.RDB)
	if err != nil {
		return err
	}
	rdbIns = client
	return nil
}

func RDB() *redis.Client {
	return rdbIns
}
```

---

## 错误码建议

项目里建议单独维护业务错误码。

```go
// internal/common/apperr/errors.go
package apperr

import "github.com/mulan-ext/rsp"

var (
	UserNotFound = rsp.New(1, 1, 1, "用户不存在")
	UserExists   = rsp.New(1, 2, 1, "用户已存在")
)
```

使用时：

```go
c.JSON(200, rsp.E(apperr.UserNotFound))
```

建议：

- 参数校验错误优先用 `rsp.ErrParamInvalid`
- 业务错误统一在 `apperr` 定义
- 内部错误统一用 `rsp.C(err)`

---

## 认证接入建议

如果项目需要登录态，推荐直接接 `mulan-auth/session`。

### 初始化 Session

```go
import (
	"time"

	"github.com/gin-gonic/gin"
	"github.com/mulan-ext/auth/session"
)

func UseSession(r *gin.Engine) {
	store := session.NewMemStore(24 * time.Hour)
	r.Use(session.Mw("token", store))
}
```

### 登录写入会话

```go
func HandleLogin(c *gin.Context) {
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
}
```

### 路由保护

```go
auth := r.Group("/api")
auth.Use(session.AuthMW())
{
	auth.GET("/profile", HandleProfile)
}

admin := r.Group("/admin")
admin.Use(session.AuthMW(), session.RoleMW("admin"))
{
	admin.GET("/dashboard", HandleDashboard)
}
```

---

## 内置命令

`webx-ez` 通常会带两类命令：

### maintain

用于维护数据：

```bash
./webx-ez maintain migrate
./webx-ez maintain seed
```

适合做：

- 自动迁移
- 初始化基础数据
- 导入测试数据
- 修复历史数据

### systemd

用于服务管理：

```bash
./webx-ez systemd install
./webx-ez systemd uninstall
./webx-ez systemd generate
```

适合 Linux 部署场景。

---

## 推荐开发方式

### 1. 先跑通最小链路

建议先做这几个点：

- 配置加载
- 日志初始化
- HTTP 服务启动
- 一个最小接口
- 一个最小数据库表

### 2. 逐步补业务层

项目一开始可以先简化写法，后面按需拆出：

- `internal/biz`
- `internal/repo`
- `internal/data`
- `internal/service`

### 3. 所有外部依赖统一收口到 `component`

例如：

- DB
- Redis
- Logger
- 第三方 SDK

这样排查和替换都会更方便。

---

## 最佳实践

- `main.go` 只保留启动逻辑
- `boot` 负责组装应用
- `component` 负责初始化外部依赖
- Handler 层统一使用 `req.Bind(...)`
- 返回统一使用 `rsp`
- 密码统一使用 `passwd`
- Redis 统一使用 `rdb`
- HTTP 统一使用 `web`
- 所有数据库操作必须 `WithContext(ctx)`
- 日志统一带 `requestid`

---

## 常见组合

`webx-ez` 最常见的模块组合是：

- `github.com/virzz/mulan`
- `github.com/mulan-ext/web`
- `github.com/mulan-ext/req`
- `github.com/mulan-ext/rsp`
- `github.com/mulan-ext/dbx`
- `github.com/mulan-ext/rdb`
- `github.com/mulan-ext/log`
- `github.com/mulan-ext/passwd`
- `github.com/mulan-ext/auth`

---

## 小结

`webx-ez` 的定位不是“大而全框架”，而是一个已经接好基础设施的项目模板。

如果你要的是：

- 快速起步
- 结构清晰
- 保持 Mulan 生态风格一致
- 方便后续逐步扩展

那它很适合作为一个业务项目的起点。
