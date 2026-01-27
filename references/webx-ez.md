# webx-ez 项目模板

简化版微服务项目模板，适合中小型项目。

## 目录结构

```
webx-ez/
├── main.go                 # 入口
├── config/                 # 配置
│   ├── config.go
│   └── config.go
├── api/                    # REST API Handler
│   ├── router.go
│   └── v1/
│       └── user.go
├── internal/
│   ├── boot/               # 启动引导
│   │   └── boot.go
│   ├── cmd/                # 自定义命令
│   │   ├── maintain.go     # 数据库维护
│   │   └── systemd.go      # systemd 管理
│   ├── common/             # 公共组件
│   │   ├── apperr/         # 业务错误
│   │   └── middleware/     # 中间件
│   ├── component/          # 组件初始化
│   │   ├── db.go
│   │   └── rdb.go
│   └── model/              # GORM 模型
│       └── user.go
└── Makefile
```

## 启动流程

```go
// main.go
func main() {
    boot.Start(&app.Meta{
        Name:    "myapp",
        Version: version,
    })
}

// internal/boot/boot.go
func Start(meta *app.Meta) {
    std := app.New(meta, config.Conf).
        SetPreInit(Init).
        AddFlagSet(config.FlagSet()...).
        AddCommand(cmd.MaintainCmd, cmd.SystemdCmd).
        AddService(web.New(webCfg, webInfo, api.RouterFunc))

    std.Execute(context.Background())
}

func Init() error {
    // 初始化数据库
    if err := component.InitDB(); err != nil {
        return err
    }
    // 初始化 Redis
    if err := component.InitRDB(); err != nil {
        return err
    }
    return nil
}
```

## 分层架构

webx-ez 采用简化的分层结构：

```
api/v1/ (Handler) → internal/model/ (Model + 业务逻辑)
```

对于复杂业务，可以扩展为：

```
api/v1/ (Handler) → internal/biz/ → internal/repo/ → internal/model/
```

## Handler 模板

```go
// api/v1/user.go
package v1

import (
    "github.com/gin-gonic/gin"
    "github.com/virzz/mulan/req"
    "github.com/virzz/mulan/rsp"
    "go.uber.org/zap"

    "myapp/internal/common/apperr"
    "myapp/internal/component"
    "myapp/internal/model"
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
    logger := zap.L().With(zap.String("requestid", requestid.Get(c)))

    var _req UserCreateReq
    if err := req.Bind(c, &_req); err != nil {
        logger.Error("Failed to bind", zap.Error(err))
        c.AbortWithStatusJSON(400, rsp.E(apperr.ParamInvalid.WithError(err)))
        return
    }

    ctx := c.Request.Context()
    user := &model.User{
        Account:  _req.Account,
        Password: passwd.Encrypt(_req.Password),
        Nickname: _req.Nickname,
    }

    if err := component.DB().WithContext(ctx).Create(user).Error; err != nil {
        logger.Error("Failed to create user", zap.Error(err))
        c.AbortWithStatusJSON(500, rsp.C(err))
        return
    }

    c.JSON(200, rsp.S(user.ToItem()))
}
```

## Model 模板

```go
// internal/model/user.go
package model

import "gorm.io/gorm"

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

// ToItem 转换为响应 DTO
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

## 配置模板

```yaml
# config/config_dev.yaml
server:
  host: "0.0.0.0"
  port: 8080
  debug: true

db:
  dsn: "mysql://root:123456@localhost:3306/myapp?charset=utf8mb4&parseTime=True"
  debug: true

rdb:
  host: "localhost"
  port: 6379
  db: 0

log:
  level: debug
```

## 内置命令

### maintain - 数据库维护

```bash
# 自动迁移
./myapp maintain migrate

# 创建种子数据
./myapp maintain seed
```

### systemd - 服务管理

```bash
# 安装为 systemd 服务
./myapp systemd install

# 卸载服务
./myapp systemd uninstall

# 生成 service 文件
./myapp systemd generate
```

## 路由注册

```go
// api/router.go
package api

import (
    "github.com/gin-gonic/gin"

    v1 "myapp/api/v1"
)

func RouterFunc(r gin.IRouter) {
    api := r.Group("/api/v1")
    {
        new(v1.UserHandler).Register(api)
        new(v1.ProductHandler).Register(api)
    }
}
```
