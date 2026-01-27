# Mulan Log - 日志扩展

```go
import "github.com/virzz/mulan-log/log"
```

## 功能

基于 Zap 的日志扩展，支持多输出适配器。

---

## 核心类型

```go
type Logger struct {
    *zap.Logger
    closers []io.Closer
}

type Config struct {
    Level    string   // "debug", "info", "warn", "error"
    Skip     int      // caller skip
    Adaptors []string // 适配器 DSN 列表
}
```

---

## API

```go
// 快速创建
log.New(isDev bool, name ...string) (*Logger, error)

// 从配置创建
log.NewWithConfig(cfg *Config, name ...string) (*Logger, error)

// 关闭资源
logger.Close() error
```

---

## 适配器

### 文件适配器

```
file:///path/to/log?level=info&rotate=daily&max_size=100
```

**参数：**
- `level` - 日志级别（debug/info/warn/error）
- `rotate` - 轮转策略（daily/hourly/size）
- `max_size` - 最大文件大小（MB）
- `max_age` - 最大保留天数
- `max_backups` - 最大备份数

### HTTP 适配器

```
http://host:port/api/log?level=warn
```

**参数：**
- `level` - 日志级别

---

## 典型用法

### 开发环境

```go
logger, err := log.New(true)
if err != nil {
    panic(err)
}
defer logger.Close()

zap.ReplaceGlobals(logger.Logger)
```

### 生产环境

```go
logger, err := log.NewWithConfig(&log.Config{
    Level: "info",
    Adaptors: []string{
        "file:///var/log/app/app.log?level=info&rotate=daily&max_age=30",
        "file:///var/log/app/error.log?level=error&rotate=daily&max_age=90",
    },
})
if err != nil {
    panic(err)
}
defer logger.Close()

zap.ReplaceGlobals(logger.Logger)
```

### 配置文件

```yaml
# config.yaml
log:
  level: info
  adaptors:
    - "file:///var/log/app/app.log?level=info&rotate=daily"
    - "file:///var/log/app/error.log?level=error&rotate=daily"
```

---

## 使用规范

```go
// 在 Handler 中携带 requestid
logger := zap.L().With(zap.String("requestid", requestid.Get(c)))
logger.Info("Processing request", zap.String("path", c.Request.URL.Path))

// 结构化字段
logger.Error("Failed to create user",
    zap.Error(err),
    zap.String("account", req.Account),
)

// 在 Biz 层接收 logger
func Create(ctx context.Context, logger *zap.Logger, data *CreateData) error {
    logger.Info("Creating user", zap.String("account", data.Account))
    // ...
}
```
