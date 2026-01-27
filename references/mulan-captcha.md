# Mulan Captcha - 验证码

```go
import "github.com/virzz/mulan-captcha/captcha"
import "github.com/virzz/mulan-captcha/equation"
import "github.com/virzz/mulan-captcha/random"
```

## 核心接口

```go
type ICaptcha interface {
    Create() (id, result string, img image.Image)
    CreateBytes() (id, result string, buf []byte, err error)
    CreateB64() (id, result, data string, err error)
    Check(id, code string) (bool, error)
}
```

## API

```go
// 创建验证码
captcha.Create() (id, result string, img image.Image)
captcha.CreateBytes() (id, result string, buf []byte, err error)
captcha.CreateB64() (id, result, data string, err error)

// 验证
captcha.Check(id, code string) (bool, error)

// 设置全局实例
captcha.SetGlobal(m ICaptcha)
```

## 内置生成器

```go
// 算术题验证码（推荐）
// difficulty: 1-3，数字越大越难
equation.NewEquation(difficulty int) ICaptcha

// 随机字符验证码
random.NewRandom() ICaptcha
```

## 典型用法

### 初始化

```go
// 在应用启动时设置
captcha.SetGlobal(equation.NewEquation(2))
```

### 生成验证码

```go
func handleCaptcha(c *gin.Context) {
    id, result, data, err := captcha.CreateB64()
    if err != nil {
        c.JSON(500, rsp.C(err))
        return
    }

    // 存储答案到 Session 或 Redis
    sess := token.Default(c)
    sess.Set("captcha_id", id)
    sess.Set("captcha_result", result)
    sess.Save()

    c.JSON(200, rsp.S(gin.H{
        "captcha_id": id,
        "image":      data, // base64 编码的图片
    }))
}
```

### 验证

```go
func handleVerify(c *gin.Context) {
    var req struct {
        CaptchaID   string `json:"captcha_id"`
        CaptchaCode string `json:"captcha_code"`
    }
    // 绑定请求...

    ok, err := captcha.Check(req.CaptchaID, req.CaptchaCode)
    if err != nil || !ok {
        c.JSON(400, rsp.E(apperr.CaptchaInvalid))
        return
    }

    // 验证通过，继续业务逻辑...
}
```

### 结合 Session 验证

```go
func handleLogin(c *gin.Context) {
    var req LoginReq
    // 绑定请求...

    // 验证验证码
    sess := token.Default(c)
    expectedResult := sess.Get("captcha_result").(string)
    if req.CaptchaCode != expectedResult {
        c.JSON(400, rsp.E(apperr.CaptchaInvalid))
        return
    }

    // 清除已使用的验证码
    sess.Delete("captcha_id")
    sess.Delete("captcha_result")

    // 继续登录逻辑...
}
```
