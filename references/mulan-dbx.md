# Mulan DBX - 多驱动数据库

```go
import "github.com/virzz/mulan-dbx/dbx"
```

## 功能

自动识别 DSN 并创建对应的 GORM 实例，支持多种数据库驱动。

## API

```go
dbx.New(cfg *db.Config) (*gorm.DB, error)
```

## 支持的驱动

| 前缀 | 数据库 |
|------|--------|
| `mysql://` | MySQL |
| `postgres://` | PostgreSQL |
| `sqlite://` | SQLite |
| `sqlite3://` | SQLite |

## 配置

使用 mulan 核心库的 `db.Config`：

```go
type Config struct {
    DSN   string
    Debug bool
    Conn  *ConnConfig
}
```

## 典型用法

```go
import (
    "github.com/virzz/mulan/db"
    "github.com/virzz/mulan-dbx/dbx"
)

// MySQL
cfg := &db.Config{
    DSN:   "mysql://user:pass@localhost:3306/dbname?charset=utf8mb4&parseTime=True",
    Debug: true,
}
db, err := dbx.New(cfg)

// PostgreSQL
cfg := &db.Config{
    DSN: "postgres://user:pass@localhost:5432/dbname?sslmode=disable",
}
db, err := dbx.New(cfg)

// SQLite
cfg := &db.Config{
    DSN: "sqlite:///path/to/database.db",
}
db, err := dbx.New(cfg)
```

## 配置文件示例

```yaml
# config.yaml
db:
  dsn: "mysql://root:123456@localhost:3306/myapp?charset=utf8mb4&parseTime=True"
  debug: true
  conn:
    idle: 10
    open: 100
    lifetime: 3600
```

## 注意事项

- 所有数据库操作必须使用 `WithContext(ctx)`
- 推荐在 Repo 层统一使用错误包装：`errors.WithStack(err)`
