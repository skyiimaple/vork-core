# vork-core (`@vorkkit/core`)

纯 TypeScript ESM 通用计算与开发工具算法库，支持 Node.js >= 22 与现代浏览器。根入口仅导出轻量核心 API，不引入可选重型解析库；重型算法通过具名子路径按需导入。

- **包名**：`@vorkkit/core`
- **仓库**：<https://github.com/skyiimaple/vork-core>
- **运行要求**：Node.js >= 22 / 现代浏览器（Web Crypto 在浏览器中通常要求 HTTPS 或 localhost）

## 特性亮点

- **按需子路径导出**：共 28+ 个 `exports` 子路径，`sideEffects: false`，避免无关解析库进入业务包体积。
- **统一 `Result` 返回模型**：可能失败的操作统一返回 `Result<T, ToolError>`，包含稳定错误码 `code` 与可读 `message`。
- **前后端同构纯计算**：浏览器 DOM、文件与存储适配留在调用方应用，本包保持纯函数计算。

## 安装与快速上手

```bash
pnpm add @vorkkit/core
```

```ts
import { formatJson, generateUuidV4 } from '@vorkkit/core'
import { formatSql } from '@vorkkit/core/sql'
import { encodeBase64Utf8, decodeBase64Utf8 } from '@vorkkit/core/base64'

console.log(encodeBase64Utf8('你好')) // 5L2g5aW9

const json = formatJson('{"answer":42}')
if (json.ok) console.log(json.value)
else console.error(json.error.code, json.error.message)

const decoded = decodeBase64Utf8('not base64!')
if (!decoded.ok && decoded.error.code === 'INVALID_BASE64') {
  console.error('请输入合法的 Base64 文本。')
}

const uuid = generateUuidV4()
if (uuid.ok) console.log(uuid.value)

const sql = formatSql('select 1')
if (sql.ok) console.log(sql.value)
```

## 核心能力与子路径概览

![vork-core 架构图](./docs/architecture.svg)

### 核心子路径（轻量 API）

| 子路径 | 主要函数 | 说明与错误码 |
| --- | --- | --- |
| `/result` | `ok`、`err` | 构造成功/失败结果，导出 `Result`、`ToolError` 类型 |
| `/json` | `formatJson(input, indent = 2)`、`minifyJson(input)`、`diffJson(left, right)` | JSON 格式化、压缩与对比；错误码：`INVALID_JSON`、`INVALID_INDENT`（缩进需为 0–10 整数） |
| `/base64` | `encodeBase64Utf8(input)`、`decodeBase64Utf8(input)` | UTF-8 与标准 Base64 编解码；错误码：`INVALID_BASE64`、`INVALID_UTF8` |
| `/jwt` | `decodeJwt(token)` | 解码 `header`、`payload` 与原始 `signature`；错误码：`INVALID_JWT_STRUCTURE`、`INVALID_JWT_ENCODING`、`INVALID_JWT_JSON` |
| `/hash` | `hashText(input, algorithm, cryptoProvider?)`、`hmacHex(key, message, algorithm)` | 异步小写十六进制摘要 / HMAC（支持 `SHA-1`、`SHA-256`、`SHA-384`、`SHA-512`） |
| `/timestamp` | `parseTimestamp(input, unit)`、`parseDateTime(input)` | 返回 UTC ISO 与秒/毫秒时间戳（`unit`：`seconds` / `milliseconds`）；错误码：`INVALID_TIMESTAMP`、`INVALID_DATE_TIME`、`TIMESTAMP_OUT_OF_RANGE` |
| `/uuid` | `generateUuidV4(cryptoProvider?)`、`generateUuidBatch(count, cryptoProvider?)`、`generateUlid(now?)` | 安全 UUID v4（批量 1–100）与 ULID |

> `formatJson`、`minifyJson`、`encodeBase64Utf8`、`decodeBase64Utf8`、`decodeJwt`、`hashText`、`parseDateTime`、`parseTimestamp`、`generateUuidV4`、`generateUuidBatch` 同时从根入口导出；`diffJson`、`hmacHex`、`generateUlid` 仅在各自子路径导出。

### 领域扩展子路径

| 子路径 | 用途 |
| --- | --- |
| `/yaml`、`/toml`、`/csv`、`/sql` | YAML / TOML / CSV / TSV / JSON 互转与 SQL 格式化 |
| `/text`、`/regex`、`/encoding` | 文本大小写/统计/脱敏/HTML 实体、正则匹配、URL/进制/二进制/Unicode 转换 |
| `/password`、`/crypto` | 密码/令牌生成，AES-GCM、TOTP、RSA、bcrypt 与 BIP39 辅助能力 |
| `/network`、`/phone`、`/iban`、`/user-agent` | IPv4/IPv6/MAC/端口、电话号码、IBAN 与 UA 解析 |
| `/color`、`/cron`、`/qr`、`/docker` | 颜色转换、Cron 分析、二维码/WiFi 载荷、`docker run` 转 Compose |
| `/http`、`/math`、`/convert`、`/reference` | MIME/HTTP 状态码、表达式计算/ETA/百分比、温度/罗马数字/chmod、参考速查工具 |

### JWT 安全提示

`decodeJwt` 仅做 Base64url JSON 解码，**不校验签名、过期时间、签发者或受众**。认证鉴权场景务必使用专业验签库与可信密钥；`decodeJwt(token, { signatureMode: 'inspection' })` 仅用于 Token 检查界面查看未签名/不透明签名令牌。

## 本地开发与测试

| 命令 | 说明 |
| --- | --- |
| `pnpm test` | 运行 Vitest 单元测试（`vitest run src`） |
| `pnpm typecheck` | 执行源码与测试的 TypeScript 类型检查 |
| `pnpm build` | 编译输出 `dist/`（含 `.d.ts` 声明） |

## 发版与关联项目

- 对外发布至 npm（`publishConfig.access: public`），发布产物包含 `dist`、`README.md`、`LICENSE`。
- 关联项目：`vork-tool`（浏览器工具站）、`vork-cli`（CLI `tools` 子命令）均消费 `@vorkkit/core`。

## License

[MIT](./LICENSE)
