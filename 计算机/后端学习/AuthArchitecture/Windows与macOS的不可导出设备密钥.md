# Windows 与 macOS 的不可导出设备密钥

bob 今天关掉应用，明天再打开，还得用昨天那把私钥签名。我们希望把应用配置整个复制到另一台电脑，也带不走这份签名能力。桌面应用可以让本机硬件生成密钥，自己只记一个能找回它的名字。要签名的时候，把数据交给系统，拿回签名就行。

## Windows 上怎么做

Windows 通过 CNG 调用密钥存储提供程序。这里选 **Microsoft Platform Crypto Provider**，让 TPM 生成并保护密钥。假设这台机器支持 ECDSA P-256，服务端也接受 ES256，应用可以按下面的顺序走。

1. 用 `NCryptOpenStorageProvider` 打开 `MS_PLATFORM_CRYPTO_PROVIDER`。给当前用户的这把密钥起个名字，比如 `notes.bob.dpop.1`。应用重启后用同一个提供程序和名字调用 `NCryptOpenKey`，就能重新拿到句柄。
2. 首次登记、还没有这把密钥时，用 `NCryptCreatePersistedKey` 指定算法 `NCRYPT_ECDSA_P256_ALGORITHM` 和名字，再用 `NCryptFinalizeKey` 完成创建。私钥的导出策略保持禁止导出，不开启导出或归档标志。已经登记过的密钥如果突然打不开，先处理这个错误，别用同名新密钥覆盖它。
3. 要把公钥给服务器，用 `NCryptExportKey` 导出 `BCRYPT_ECCPUBLIC_BLOB`，从中取出公钥坐标。要签 DPoP proof，就对 JWS 待签数据做 SHA-256，再把摘要和密钥句柄交给 `NCryptSignHash`。应用配置里存密钥名字就够了。

如果 TPM 不可用，或者不支持选定的算法，这台机器就无法按上述配置登记。产品要求硬件绑定时，应把失败原因显示给用户；静默切到软件提供程序会改变“私钥只在这台设备上能用”的保证。[微软的 CNG 密钥存储提供程序](https://learn.microsoft.com/en-us/windows/win32/seccertenroll/cng-key-storage-providers) · [密钥导出策略](https://learn.microsoft.com/en-us/windows/win32/seccng/key-storage-property-identifiers#ncrypt_export_policy_property)

## macOS 上怎么做

在支持 Secure Enclave 的 Mac 上，可以用 Security.framework 来做同一件事。应用通过 Keychain 找回密钥引用，生成和签名则交给 Secure Enclave。单纯把一段已有的私钥字节存进 Keychain，跟这条生成路径有区别。

1. 调用 `SecKeyCreateRandomKey`，指定椭圆曲线类型 `kSecAttrKeyTypeECSECPrimeRandom`、长度 256 和 `kSecAttrTokenIDSecureEnclave`。在私钥属性里设置 `kSecAttrIsPermanent` 及应用自己的 `kSecAttrApplicationTag`。访问控制可以选 `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`，配上允许私钥操作的 `.privateKeyUsage`。
2. 应用重启后，用 `SecItemCopyMatching` 按密钥类型、私钥类别和刚才的 tag 查询，指定 `kSecReturnRef`，拿回 `SecKey` 引用。机器处于锁定状态时，上述访问策略会限制使用，等解锁后再试。
3. 用 `SecKeyCopyPublicKey` 取得公钥，就可以导出公钥坐标。签名时用私钥引用调用 `SecKeyCreateSignature`。如果选 `.ecdsaSignatureMessageX962SHA256`，传入 JWS 的待签原文，系统会做 SHA-256。这个 API 给的是 DER 编码的 ECDSA 签名，装入 ES256 的 JWS 前要把它转成各占 32 字节的 `R || S`。

这条路径要求在 Secure Enclave 内新建 P-256 密钥。没有相应硬件的 Mac 可以在登记时给出明确提示。[Apple 的 Secure Enclave 密钥示例](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave) · [ES256 的签名格式](https://www.rfc-editor.org/rfc/rfc7518.html#section-3.4)

## 怎么知道两端都接对了

用同一个小测试就行。先把公钥转成只有 `kty`、`crv`、`x`、`y` 的 P-256 公钥 JWK，记下它的指纹。关掉应用再打开，用原来的名字或 tag 找回密钥，签一份新的 proof，服务器应该能用原来的公钥验过。接着只把名字或 tag 复制到另一台机器，那边应该找不到能用这把公钥验过的私钥。

这样能检查客户端实现。服务端如果还需要独立确认私钥确实由硬件保护，登记时还得核验可信的密钥证明（attestation）。单看一次有效的 DPoP 签名，只能知道对方能调用这把私钥。[Windows 的 TPM 密钥证明](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/how-windows-uses-the-tpm) · [基于 DPoP 的设备绑定登录](基于DPoP的设备绑定登录.md)
