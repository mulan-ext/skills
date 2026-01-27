# Mulan Heartbeat - 心跳检测

```go
import "github.com/virzz/mulan-heartbeat/http"
import "github.com/virzz/mulan-heartbeat/ws"
import "github.com/virzz/mulan-heartbeat/store/memory"
import "github.com/virzz/mulan-heartbeat/store/redis"
```

## 功能

提供 HTTP 和 WebSocket 两种心跳检测方式，用于客户端在线状态管理。

---

## HTTP 心跳

### API

```go
http.NewHandler(store Store, serverInfo *ServerInfo, cfg *HandlerConfig) *Handler
handler.RegisterRoutesWithPrefix(r gin.IRouter, prefix string)
```

### 接口列表

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /register | 注册客户端 |
| POST | /heartbeat | 发送心跳 |
| POST | /unregister | 注销客户端 |
| POST | /clients | 获取客户端列表 |
| POST | /server | 获取服务器信息 |
| POST | /health | 健康检查 |

### 典型用法

```go
import (
    "github.com/virzz/mulan-heartbeat/core"
    hbhttp "github.com/virzz/mulan-heartbeat/http"
    "github.com/virzz/mulan-heartbeat/store/memory"
)

func setupHeartbeat(r gin.IRouter) {
    store := memory.NewStore(&memory.Config{
        CleanupInterval: 30 * time.Second,
        ClientTimeout:   60 * time.Second,
    })

    serverInfo := &core.ServerInfo{
        ID:      "server-001",
        Name:    "my-service",
        Version: "1.0.0",
    }

    handler := hbhttp.NewHandler(store, serverInfo, nil)
    handler.RegisterRoutesWithPrefix(r, "/heartbeat")
}
```

---

## WebSocket 心跳

### API

```go
ws.NewServer(store Store, serverInfo *ServerInfo) *Server
srv.RegisterRoutes(r gin.IRouter, path string)
```

### 典型用法

```go
import (
    "github.com/virzz/mulan-heartbeat/core"
    "github.com/virzz/mulan-heartbeat/ws"
    "github.com/virzz/mulan-heartbeat/store/redis"
)

func setupWebSocket(r gin.IRouter, rdb *redis.Client) {
    store := redis.NewStore(rdb, &redis.Config{
        Prefix:        "hb:",
        ClientTimeout: 60 * time.Second,
    })

    serverInfo := &core.ServerInfo{
        ID:   "server-001",
        Name: "my-service",
    }

    srv := ws.NewServer(store, serverInfo)
    srv.RegisterRoutes(r, "/ws/heartbeat")
}
```

---

## Store 实现

### Memory Store

```go
import "github.com/virzz/mulan-heartbeat/store/memory"

store := memory.NewStore(&memory.Config{
    CleanupInterval: 30 * time.Second,  // 清理间隔
    ClientTimeout:   60 * time.Second,  // 客户端超时
})
```

### Redis Store

```go
import "github.com/virzz/mulan-heartbeat/store/redis"

store := redis.NewStore(rdb, &redis.Config{
    Prefix:        "heartbeat:",       // Key 前缀
    ClientTimeout: 60 * time.Second,   // 客户端超时
})
```

---

## 核心类型

```go
type ServerInfo struct {
    ID      string
    Name    string
    Version string
}

type ClientInfo struct {
    ID        string
    Name      string
    IP        string
    LastSeen  time.Time
    Metadata  map[string]any
}

type Store interface {
    Register(ctx context.Context, client *ClientInfo) error
    Heartbeat(ctx context.Context, clientID string) error
    Unregister(ctx context.Context, clientID string) error
    GetClients(ctx context.Context) ([]*ClientInfo, error)
    GetClient(ctx context.Context, clientID string) (*ClientInfo, error)
}
```
