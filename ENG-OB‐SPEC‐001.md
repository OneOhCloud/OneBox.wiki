# OneBox Standard Behavior Specification

**Document Number:** OB-SPEC-001
**Version:** 1.0.0
**Publication Date:** 2026-03-10
**Status:** Draft

---

## Foreword

This specification defines the standard behavior for remote configuration file interactions between OneBox clients and servers, with the goal of ensuring interoperability and data security.

The key words "**MUST**", "**MUST NOT**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", and "**MAY**" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

---

## 1. Scope

This specification applies to all clients and servers implementing the OneBox protocol. OneBox **SHALL** maintain compatibility with the subscription link format of the official sing-box client and additionally conform to the extended requirements defined herein.

---

## 2. Terms and Definitions

### 2.1 Remote Configuration File

A configuration file hosted on a remote server, commonly referred to in the market as a "subscription link." This specification adopts the term **remote configuration file** throughout.

### 2.2 Remote Configuration URL

The URL used to retrieve a remote configuration file.

### 2.3 Metadata

Supplementary information conveyed by the server to the client via HTTP response headers.

### 2.4 Client

A terminal application that implements the OneBox protocol.

### 2.5 Server

An HTTP service provider that serves remote configuration files and associated metadata.

---

## 3. Remote Configuration URL Requirements

### 3.1 Transport Security

Remote configuration URLs **MUST** use the `https://` scheme to preserve the confidentiality and integrity of data in transit. Clients **MUST NOT** trust or use URLs that employ unencrypted schemes such as `http://`.

### 3.2 HEAD Request Support

Servers **SHALL** support `HEAD` requests on remote configuration URLs, enabling clients to retrieve metadata without downloading the configuration file body.

---

## 4. Metadata Specification (HTTP Response Headers)

Metadata is conveyed via HTTP response headers and applies to both `HEAD` and `GET` responses.

### 4.1 `subscription-userinfo` (Required)

Servers **MUST** include the `subscription-userinfo` header field in responses to convey the user's traffic consumption and subscription validity period.

**Format:**

```
subscription-userinfo: upload=<bytes>; download=<bytes>; total=<bytes>; expire=<unix-timestamp>
```

**Example:**

```
subscription-userinfo: upload=0; download=58808587680; total=1099511627776; expire=4889654302
```

**Field Definitions:**

| Field | Data Type | Required | Description |
|-------|-----------|----------|-------------|
| `upload` | Non-negative integer (bytes) | Required | Uploaded traffic within the current billing period |
| `download` | Non-negative integer (bytes) | Required | Downloaded traffic within the current billing period |
| `total` | Positive integer (bytes) | Required | Total traffic quota for the current billing period |
| `expire` | Integer (Unix timestamp in seconds, no fractional part) | Required | Unix timestamp at which the subscription expires |

---

### 4.2 `official-website` (Optional)

Servers **MAY** include the `official-website` header field to convey the service provider's official website address to the client.

If this field is absent, clients **SHALL** use the default value `https://sing-box.net`.

**Format:**

```
official-website: <url>
```

**Example:**

```
official-website: https://example.com
```

---

### 4.3 `tun-rules-url` (Optional)

Servers **MAY** include the `tun-rules-url` header field to provide the client with a link to the TUN mode rule configuration template file.

**Format:**

```
tun-rules-url: <url>
```

**Example:**

```
tun-rules-url: https://cdn.jsdelivr.net/gh/OneOhCloud/conf-template@dev/conf/{SingBoxVersion}/zh-cn/tun-rules.jsonc
```

**Constraints:**

- The value of this field **MUST** use the `https://` scheme.
- Servers **MUST** resolve `{SingBoxVersion}` to the sing-box core version identified in the `SingBoxVersion` field of the client's request `User-Agent`, and provide the rule configuration file corresponding to that version.
- Support for `HEAD` requests on this URL is **NOT REQUIRED**.

---

### 4.4 `mixed-rules-url` (Optional)

Servers **MAY** include the `mixed-rules-url` header field to provide the client with a link to the mixed mode rule configuration template file.

**Format:**

```
mixed-rules-url: <url>
```

**Example:**

```
mixed-rules-url: https://cdn.jsdelivr.net/gh/OneOhCloud/conf-template@dev/conf/{SingBoxVersion}/zh-cn/mixed-rules.jsonc
```

**Constraints:**

- The value of this field **MUST** use the `https://` scheme.
- Servers **MUST** resolve `{SingBoxVersion}` to the sing-box core version identified in the `SingBoxVersion` field of the client's request `User-Agent`, and provide the rule configuration file corresponding to that version.
- Support for `HEAD` requests on this URL is **NOT REQUIRED**.

---

## 5. Client Identification Specification (User-Agent)

### 5.1 User-Agent Format

Clients **MUST** set the `User-Agent` request header to conform to the following format when issuing requests:

```
<ClientName>/<Version> (<OS> <Architecture> <OSVersion>; sing-box <SingBoxVersion>; language <Language>)
```

**Examples:**

```
SFI/1.0.5 (ios arm64e 26.3.1; sing-box 1.13.0; language zh-Hans-CN)
SFM/1.3.6 (macos aarch64 26.3.1; sing-box 1.13.0; language zh-Hans-CN)
```

---

### 5.2 Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ClientName` | String | Required | Client identifier; see Section 5.3 |
| `Version` | Semantic version | Required | Client application version. Values ≥ 1.11 typically identify an official sing-box client; values < 1.11 typically identify a OneBox client, though other third-party implementations are not excluded |
| `OS` | String | Required | Operating system identifier, e.g., `ios`, `macos`, `android`, `windows`, `linux` |
| `Architecture` | String | Required | Processor architecture identifier, e.g., `arm64e`, `aarch64`, `x86_64` |
| `OSVersion` | String | Required | Operating system version, e.g., `26.3.1` |
| `SingBoxVersion` | Semantic version | **Required (Critical)** | sing-box core version, e.g., `1.13.0`. Servers **MUST** use this value to select the appropriate remote configuration file |
| `Language` | BCP 47 language tag | Required | Client interface language, e.g., `zh-Hans-CN` |

---

### 5.3 Client Identifiers (ClientName)

| Identifier | Platform | Description |
|------------|----------|-------------|
| `SFI` | iOS (iPhone / iPad) | Used by both the official sing-box iOS client and the OneBoxM iOS client |
| `SFM` | macOS (MacBook / iMac) | Used by both the official sing-box macOS client and the OneBox macOS client |
| `SFA` | Android (Phone / Tablet) | Used by both the official sing-box Android client and the OneBoxM Android client |
| `SFT` | Apple TV | Reserved for the official sing-box Apple TV client; no OneBox(M) version currently available |
| `SFW` | Windows | Dedicated to Windows clients; not provided by the official sing-box, but supported by the OneBox client implementation |
| `SFL` | Linux | Dedicated to Linux clients; not provided by the official sing-box, but supported by the OneBox client implementation |

---

## Annex A: Normative References

- **[RFC 2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC 9110]** Fielding, R. et al., "HTTP Semantics", RFC 9110, June 2022.
- **[BCP 47]** Phillips, A. and Davis, M., "Tags for Identifying Languages", BCP 47, September 2006.