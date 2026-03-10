# OneBox 标准行为规范

**文件编号：** OB-SPEC-001
**版本：** 1.0.0
**发布日期：** 2026-03-10
**状态：**  草稿

---

## 前言

本规范规定了 OneBox 客户端与服务端之间远程配置文件交互的标准行为，旨在确保互操作性与数据安全性。

本文件中，关键词"**必须**"、"**不得**"、"**应当**"、"**不应**"、"**建议**"、"**不建议**"、"**可以**"的含义与 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) 中的定义一致。

---

## 1. 范围

本规范适用于所有实现 OneBox 协议的客户端与服务端。OneBox **应当** 兼容 sing-box 官方客户端的订阅链接格式，并在其基础上附加本规范所定义的扩展要求。

---

## 2. 术语与定义

### 2.1 远程配置文件（Remote Configuration File）

市场上通常称为"订阅链接"的资源，其本质为托管于远程服务器上的配置文件。本规范统一采用**远程配置文件**这一术语。

### 2.2 远程配置链接（Remote Configuration URL）

用于获取远程配置文件的 URL。

### 2.3 元信息（Metadata）

服务端通过 HTTP 响应头向客户端传递的附加信息。

### 2.4 客户端（Client）

实现 OneBox 协议的终端应用程序。

### 2.5 服务端（Server）

提供远程配置文件及相关元信息的 HTTP 服务提供方。

---

## 3. 远程配置链接规范

### 3.1 传输安全

远程配置链接**必须**以 `https://` 为前缀，以确保数据传输过程中的机密性与完整性。使用非加密协议（如 `http://`）的链接**不得**被客户端信任或使用。

### 3.2 HEAD 请求支持

服务端**应当**支持对远程配置链接的 `HEAD` 请求，以允许客户端在不下载配置文件主体的前提下获取元信息。

---

## 4. 元信息规范（HTTP 响应头）

元信息通过 HTTP 响应头返回，适用于 `HEAD` 请求及 `GET` 请求的响应。

### 4.1 `subscription-userinfo`（必填）

服务端**必须**在响应头中包含 `subscription-userinfo` 字段，用于传递用户的流量使用情况及订阅有效期。

**格式：**

```
subscription-userinfo: upload=<bytes>; download=<bytes>; total=<bytes>; expire=<unix-timestamp>
```

**示例：**

```
subscription-userinfo: upload=0; download=58808587680; total=1099511627776; expire=4889654302
```

**字段定义：**

| 字段 | 数据类型 | 必填 | 说明 |
|------|----------|------|------|
| `upload` | 非负整数（字节） | 必填 | 当前计费周期内的已上传流量 |
| `download` | 非负整数（字节） | 必填 | 当前计费周期内的已下载流量 |
| `total` | 正整数（字节） | 必填 | 当前计费周期内的总流量配额 |
| `expire` | 整数（Unix 时间戳，秒，无小数部分） | 必填 | 订阅到期的 Unix 时间戳 |

---

### 4.2 `official-website`（可选）

服务端**可以**在响应头中包含 `official-website` 字段，用于向客户端传递服务商的官方网站地址。

若该字段缺失，客户端**应当**使用默认值 `https://sing-box.net`。

**格式：**

```
official-website: <url>
```

**示例：**

```
official-website: https://example.com
```

---

### 4.3 `tun-rules-url`（可选）

服务端**可以**在响应头中包含 `tun-rules-url` 字段，用于向客户端提供 TUN 模式的规则配置文件链接。

**格式：**

```
tun-rules-url: <url>
```

**示例：**

```
tun-rules-url: https://cdn.jsdelivr.net/gh/OneOhCloud/conf-template@dev/conf/{SingBoxVersion}/zh-cn/tun-rules.jsonc
```

**约束条件：**

- 该字段的值**必须**以 `https://` 为前缀。
- 服务端**必须**根据客户端请求 UA 中的 `SingBoxVersion` 字段，提供与该内核版本相匹配的规则配置模版文件。
- 该链接**无需（NOT REQUIRED）**支持 `HEAD` 请求。

---

### 4.4 `mixed-rules-url`（可选）

服务端**可以**在响应头中包含 `mixed-rules-url` 字段，用于向客户端提供混合模式的规则配置模版文件链接。

**格式：**

```
mixed-rules-url: <url>
```

**示例：**

```
mixed-rules-url: https://cdn.jsdelivr.net/gh/OneOhCloud/conf-template@dev/conf/{SingBoxVersion}/zh-cn/mixed-rules.jsonc
```

**约束条件：**

- 该字段的值**必须**以 `https://` 为前缀。
- 服务端**必须**根据客户端请求 UA 中的 `SingBoxVersion` 字段，提供与该内核版本相匹配的规则配置文件。
- 该链接**无需**支持 `HEAD` 请求。

---

## 5. 客户端标识规范（User-Agent）

### 5.1 UA 格式

客户端在发起请求时，`User-Agent` 请求头**必须**符合以下格式：

```
<ClientName>/<Version> (<OS> <Architecture> <OSVersion>; sing-box <SingBoxVersion>; language <Language>)
```

**示例：**

```
SFI/1.0.5 (ios arm64e 26.3.1; sing-box 1.13.0; language zh-Hans-CN)
SFM/1.3.6 (macos aarch64 26.3.1; sing-box 1.13.0; language zh-Hans-CN)
```

---

### 5.2 字段定义

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `ClientName` | 字符串 | 必填 | 客户端标识符，取值见第 5.3 节 |
| `Version` | 语义化版本号 | 必填 | 客户端应用版本号。版本号 ≥ 1.11 通常标识 sing-box 官方客户端；< 1.11 通常标识 OneBox 客户端，但不排除其他第三方实现 |
| `OS` | 字符串 | 必填 | 操作系统标识，如 `ios`、`macos`、`android`、`windows`、`linux` |
| `Architecture` | 字符串 | 必填 | 处理器架构标识，如 `arm64e`、`aarch64`、`x86_64` |
| `OSVersion` | 字符串 | 必填 | 操作系统版本号，如 `26.3.1` |
| `SingBoxVersion` | 语义化版本号 | **必填（关键）** | sing-box 内核版本号，如 `1.13.0`。服务端**必须**依据此版本提供对应的远程配置文件 |
| `Language` | BCP 47 语言标签 | 必填 | 客户端界面语言，如 `zh-Hans-CN` |

---

### 5.3 客户端标识符（ClientName）

| 标识符 | 平台 | 说明 |
|--------|------|------|
| `SFI` | iOS（iPhone / iPad） | sing-box 官方 iOS 客户端；OneBoxM iOS 客户端采用相同标识符 |
| `SFM` | macOS（MacBook / iMac） | sing-box 官方 macOS 客户端；OneBox macOS 客户端采用相同标识符 |
| `SFA` | Android（手机 / 平板） | sing-box 官方 Android 客户端；OneBoxM Android 客户端采用相同标识符 |
| `SFT` | Apple TV | sing-box 官方 Apple TV 客户端；当前无对应 OneBox(M) 实现 |
| `SFW` | Windows | sing-box Windows 客户端；由 OneBox 扩展支持 |
| `SFL` | Linux | sing-box Linux 客户端；由 OneBox 扩展支持 |

---

## 附录 A：规范性参考文件

- **[RFC 2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC 9110]** Fielding, R. et al., "HTTP Semantics", RFC 9110, June 2022.
- **[BCP 47]** Phillips, A. and Davis, M., "Tags for Identifying Languages", BCP 47, September 2006.

