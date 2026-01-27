# Mulan Passwd - 密码工具

```go
import "github.com/virzz/mulan-passwd/passwd"
```

## 功能

- 密码加密与验证（bcrypt）
- 密码强度检查
- 密码生成

---

## API

### 加密与验证

```go
// 加密密码
passwd.Encrypt(password string) string

// 验证密码
passwd.Verify(hash, password string) bool
```

### 强度检查

```go
// 检查密码强度
passwd.Check(password string) (Strength, Combination)
```

### 密码生成

```go
// 生成指定长度和类型的密码
passwd.Generate(length int, c Combination) string
```

---

## 类型定义

### Strength - 密码强度

```go
type Strength int

const (
    Weak   Strength = iota // 弱
    Low                     // 低
    Medium                  // 中
    High                    // 高
)
```

### Combination - 字符组合

```go
type Combination int

const (
    Lowercase Combination = 1 << iota  // 小写字母
    Uppercase                           // 大写字母
    Number                              // 数字
    Special                             // 特殊字符

    Alpha = Lowercase | Uppercase           // 字母
    Word  = Alpha | Number                  // 字母+数字
    All   = Word | Special                  // 全部
)
```

---

## 典型用法

### 用户注册

```go
func handleRegister(c *gin.Context) {
    var req RegisterReq
    // 绑定请求...

    // 检查密码强度
    strength, _ := passwd.Check(req.Password)
    if strength < passwd.Medium {
        c.JSON(400, rsp.E(apperr.PasswordTooWeak))
        return
    }

    // 加密密码
    hash := passwd.Encrypt(req.Password)

    // 保存用户
    user := &model.User{
        Account:  req.Account,
        Password: hash,
    }
    // ...
}
```

### 用户登录

```go
func handleLogin(c *gin.Context) {
    var req LoginReq
    // 绑定请求...

    // 查询用户
    user, err := repo.GetByAccount(ctx, req.Account)
    if err != nil {
        c.JSON(400, rsp.E(apperr.UserNotFound))
        return
    }

    // 验证密码
    if !passwd.Verify(user.Password, req.Password) {
        c.JSON(400, rsp.E(apperr.PasswordIncorrect))
        return
    }

    // 登录成功...
}
```

### 重置密码

```go
func handleResetPassword(c *gin.Context) {
    // 生成临时密码
    tempPassword := passwd.Generate(12, passwd.Word)

    // 加密并保存
    hash := passwd.Encrypt(tempPassword)
    // 更新数据库...

    // 返回临时密码（或通过邮件发送）
    c.JSON(200, rsp.S(gin.H{"temp_password": tempPassword}))
}
```

### 生成强密码

```go
// 16位包含特殊字符的密码
pwd := passwd.Generate(16, passwd.All)
// 例如: "aB3$kL9@mN2#pQ5!"

// 12位字母数字密码
pwd := passwd.Generate(12, passwd.Word)
// 例如: "aB3kL9mN2pQ5"

// 8位纯数字密码
pwd := passwd.Generate(8, passwd.Number)
// 例如: "38291756"
```
