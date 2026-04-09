# Mulan Captcha - 验证码

`mulan-captcha` 提供验证码生成与校验能力。  
当前默认使用**算式验证码**，也支持随机字符验证码。

## 安装

```bash
go get github.com/mulan-ext/captcha
```

## 导入

常用导入方式：

```go
import "github.com/mulan-ext/captcha"
import "github.com/mulan-ext/captcha/core"
import "github.com/mulan-ext/captcha/equation"
import "github.com/mulan-ext/captcha/random"
```

## 模块说明

- `captcha`：对外统一入口
- `core`：核心接口定义
- `equation`：算式验证码
- `random`：随机字符验证码

---

## 核心接口

### `core.ICaptcha`

```go
type ICaptcha interface {
	Draw() (id string, data *Data, img image.Image)
	Create() (id, result string, img image.Image)
	CreateBytes() (id, result string, buf []byte, err error)
	CreateB64() (id, result, data string, err error)
	Check(id, code string) (bool, error)
}
```

说明：

- `Create()`：返回图片对象
- `CreateBytes()`：返回 PNG 二进制
- `CreateB64()`：返回 base64 图片字符串
- `Check()`：校验验证码

---

## 对外 API

### 设置全局验证码实例

```go
captcha.SetGlobal(m core.ICaptcha)
```

默认全局实例是：

```go
equation.NewEquation(2)
```

也就是默认使用**难度 2 的算式验证码**。

---

### 生成验证码

```go
captcha.Create() (id, result string, img image.Image)
captcha.CreateBytes() (id, result string, buf []byte, err error)
captcha.CreateB64() (id, result, data string, err error)
```

说明：

- `id`：验证码 ID
- `result`：正确答案
- `img` / `buf` / `data`：图片内容

---

### 校验验证码

```go
captcha.Check(id, code string) (bool, error)
```

---

## 内置实现

## 1. 算式验证码

```go
equation.NewEquation(difficulty int) core.ICaptcha
```

说明：

- `difficulty` 越大，题目通常越复杂
- 适合登录、注册、人机校验场景

示例：

```go
captcha.SetGlobal(equation.NewEquation(2))
```

---

## 2. 随机字符验证码

```go
random.NewRandom() core.ICaptcha
```

示例：

```go
captcha.SetGlobal(random.NewRandom())
```

---

## 快速开始

## 1. 使用默认全局实例

```go
package main

import (
	"fmt"

	"github.com/mulan-ext/captcha"
)

func main() {
	id, result, data, err := captcha.CreateB64()
	if err != nil {
		panic(err)
	}

	fmt.Println("id:", id)
	fmt.Println("result:", result)
	fmt.Println("image:", data[:32])
}
```

---

## 2. 在启动时切换为随机字符验证码

```go
package main

import (
	"github.com/mulan-ext/captcha"
	"github.com/mulan-ext/captcha/random"
)

func main() {
	captcha.SetGlobal(random.NewRandom())
}
```

---

## 3. 校验验证码

```go
ok, err := captcha.Check(id, userInput)
if err != nil {
	// 处理错误
}
if !ok {
	// 验证失败
}
```

---

## 在 Gin 接口中使用

### 生成验证码接口

```go
func HandleCaptcha(c *gin.Context) {
	id, result, data, err := captcha.CreateB64()
	if err != nil {
		c.JSON(500, rsp.C(err))
		return
	}

	// 这里需要你自己保存答案
	// 可放到 session、redis 或临时缓存中
	_ = result

	c.JSON(200, rsp.S(gin.H{
		"captcha_id": id,
		"image":      data,
	}))
}
```

---

### 验证验证码接口

```go
type VerifyReq struct {
	CaptchaID string `json:"captcha_id" binding:"required"`
	Code      string `json:"code" binding:"required"`
}

func HandleVerify(c *gin.Context) {
	var _req VerifyReq
	if err := req.Bind(c, &_req); err != nil {
		c.JSON(400, rsp.E(rsp.ErrParamInvalid.WithError(err)))
		return
	}

	ok, err := captcha.Check(_req.CaptchaID, _req.Code)
	if err != nil {
		c.JSON(500, rsp.C(err))
		return
	}
	if !ok {
		c.JSON(400, rsp.M("验证码错误"))
		return
	}

	c.JSON(200, rsp.OK())
}
```

---

## 与 Session / Redis 搭配

验证码答案通常需要自己保存。常见方式：

- Session
- Redis
- 本地临时缓存

例如用 Session：

```go
func HandleCaptcha(c *gin.Context) {
	id, result, data, err := captcha.CreateB64()
	if err != nil {
		c.JSON(500, rsp.C(err))
		return
	}

	sess := session.Default(c)
	sess.Set("captcha_id", id)
	sess.Set("captcha_result", result)
	if err := sess.Save(); err != nil {
		c.JSON(500, rsp.C(err))
		return
	}

	c.JSON(200, rsp.S(gin.H{
		"captcha_id": id,
		"image":      data,
	}))
}
```

校验时：

```go
func HandleLogin(c *gin.Context) {
	var _req struct {
		Code string `json:"code" binding:"required"`
	}

	if err := req.Bind(c, &_req); err != nil {
		c.JSON(400, rsp.E(rsp.ErrParamInvalid.WithError(err)))
		return
	}

	sess := session.Default(c)
	expected, _ := sess.Get("captcha_result").(string)
	if expected == "" || expected != _req.Code {
		c.JSON(400, rsp.M("验证码错误"))
		return
	}

	sess.Delete("captcha_id")
	sess.Delete("captcha_result")

	c.JSON(200, rsp.OK())
}
```

---

## 返回格式建议

在 Mulan 项目里建议这样返回：

- 成功：`rsp.S(...)`、`rsp.OK()`
- 参数错误：`rsp.E(rsp.ErrParamInvalid.WithError(err))`
- 内部错误：`rsp.C(err)`

---

## 使用建议

- 默认优先用算式验证码
- 验证成功后及时清理验证码答案
- 不要把正确答案直接返回前端
- 验证码有效期建议交给 Session 或 Redis 控制
- 登录、注册、找回密码等接口可按需启用

---

## 小结

如果你要在 Mulan 生态里接入验证码，常见流程是：

1. 启动时设置验证码实现
2. 调用 `captcha.CreateB64()` 生成验证码图片
3. 把 `result` 保存到 Session / Redis
4. 用户提交时调用 `captcha.Check(...)`，或与自己保存的答案比对
5. 验证成功后清理验证码数据

常用包：

- `github.com/mulan-ext/captcha`
- `github.com/mulan-ext/captcha/core`
- `github.com/mulan-ext/captcha/equation`
- `github.com/mulan-ext/captcha/random`
