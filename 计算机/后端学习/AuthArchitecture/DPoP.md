# DPoP

假设 bob 在笔记本上登录了一个桌面应用，拿到一枚 access token。要是把它复制到另一台电脑，那台电脑也能读 bob 的资料吗？如果 API 接受普通的 Bearer token，只要令牌还有效、权限也够，就能读。

DPoP（Demonstrating Proof of Possession）给 [OAuth](OAuth.md) 加了一步。客户端先生成一对密钥，授权服务器把发给它的令牌绑到这把公钥上。以后每次用令牌，客户端都要用对应的私钥给这次请求签一份证明，叫作 DPoP proof。我们跟着 bob 走两次请求就明白了。

## 第一次请求，用授权码换令牌

bob 在浏览器里完成登录后，桌面应用拿授权码去换令牌。下面只看跟 DPoP 有关的请求头，授权码和 PKCE 的 `code_verifier` 照常放在请求体里。

```http
POST /token HTTP/1.1
Host: auth.example.com
DPoP: <桌面应用为这次 POST 签的 proof>
```

把 proof 这个 JWT 拆开看，头部的 `typ` 是 `dpop+jwt`，`alg` 是签名算法（比如 ES256），`jwk` 放客户端的公钥。载荷里有四项跟请求有关的信息。

| 字段 | bob 这次填什么 |
| --- | --- |
| `htm` | HTTP 方法，这里是 `POST` |
| `htu` | 目标地址，这里是 `https://auth.example.com/token`，不带查询串和片段 |
| `iat` | 签这份 proof 的时间，用 Unix 时间戳表示 |
| `jti` | 给这份 proof 新生成的唯一编号 |

授权服务器照常检查授权码和 PKCE，也用 `jwk` 验签，核对算法、请求信息和时间。通过后，它给客户端返回 `token_type: DPoP` 和 access token。如果 access token 是 JWT，可以在里面看到 `cnf.jkt`，值是这把公钥的 JWK 指纹。如果是个不透明的随机串，API 可以向授权服务器查询令牌，在查询结果里拿到同样的指纹。[RFC 9449 第 4～6 节](https://www.rfc-editor.org/rfc/rfc9449.html#section-4)

## 第二次请求，拿令牌读 bob 的资料

```http
GET /me HTTP/1.1
Host: api.example.com
Authorization: DPoP <access token>
DPoP: <桌面应用为这次 GET 新签的 proof>
```

这次的 `htm` 变成 `GET`，`htu` 变成 `https://api.example.com/me`，还要多签一个 `ath`。它是对上面那枚 access token 的原始文本做 SHA-256，再做不带填充的 Base64url 编码。这样 API 就能核对，这份 proof 配的是哪一枚令牌。

API 先检查令牌本身是否有效、是不是发给自己的，以及 bob 有没有读资料的权限。接着检查 proof 的类型、允许的签名算法、签名、方法、地址、时间和 `ath`。最后还有一个容易漏的比较：把 proof 里的公钥算一遍指纹，看它是否等于令牌的 `cnf.jkt`。另一台电脑拿自己的私钥也能签出一份签名正确的 proof，但它的公钥指纹在这里对不上。[RFC 9449 第 7 节](https://www.rfc-editor.org/rfc/rfc9449.html#section-7)

## 如果连 proof 也被复制了呢

假如同一份 proof 在几秒内被用来请求同一个地址，两次的签名和时间都可能有效。API 可以在允许的时间窗口内记住已经用过的公钥指纹和 `jti` 组合，第二次见到就拒绝。API 有多个实例时，它们也要能识别彼此已经见过的编号。如果服务端要求使用 nonce，客户端就取响应头里的 `DPoP-Nonce`，放进新 proof 的 `nonce` 再签一次。请求仍然走 HTTPS。[RFC 9449 第 8～9 节](https://www.rfc-editor.org/rfc/rfc9449.html#section-8) · [第 11.1 节](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.1)

还有个实际问题：要是连私钥也能跟着配置文件搬走，另一台电脑就真的能签了。[Windows 与 macOS 怎么保存不可导出的设备密钥](Windows与macOS的不可导出设备密钥.md)
