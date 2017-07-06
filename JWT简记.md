JWT - JSON Web Token

基于HMAC算法，紧凑而独立，安全传输信息的好方法。

认证和信息交换时使用JWT

JWT的三部分:

- Header: token的类型和算法的类型
- Payload: 包含了claim(有三种claim)
- Signature: 验证JWT的发送者以及消息是否被串改

三部分由`.`分隔，格式如同`xxxxx.yyyyy.zzzzz`

JWT不放在cookie中而是进行本地存储, 这样能很方便的解决跨域认证问题.