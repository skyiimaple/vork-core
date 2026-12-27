# vork-core (`@vorkkit/core`)

简体中文 | [English](./README.en.md)

纯 TypeScript ESM 通用计算与开发工具算法库，支持 **Node.js `>= 22`** 与现代浏览器。根入口仅导出轻量核心 API，重型解析能力通过具名子路径按需导入。

- **包名**：`@vorkkit/core`
- **源码仓库**：<https://github.com/skyiimaple/vork-core>
- **运行要求**：Node.js `>= 22` / 现代浏览器（浏览器端 Web Crypto 通常需要 HTTPS 或 `localhost`）

## 核心亮点

- **28+ 具名子路径按需导出**：`sideEffects: false`，避免未使用的重型解析库进入业务打包产物。
- **统一 `Result` 错误模型**：可能失败的操作统一返回 `Result<T, ToolError>`，携带稳定错误码 `code` 与可读提示 `message`。
- **前后端同构纯函数**：不包含 DOM、文件系统或存储耦合，浏览器与服务端直接复用。

## 安装与用法

```bash
pnpm add @vorkkit/core
```

```ts
import { formatJson, generateUuidV4 } from '@vorkkit/core'
import { encodeBase64Utf8, decodeBase64Utf8 } from '@vorkkit/core/base64'
import { formatSql } from '@vorkkit/core/sql'

console.log(encodeBase64Utf8('你好')) // 5L2g5aW9

const json = formatJson('{"answer":42}')
if (json.ok) console.log(json.value)
else console.error(json.error.code, json.error.message)

const decoded = decodeBase64Utf8('not base64!')
if (!decoded.ok && decoded.error.code === 'INVALID_BASE64') {
  console.error('请输入合法的 Base64 文本')
}

const uuid = generateUuidV4()
if (uuid.ok) console.log(uuid.value)

const sql = formatSql('select 1')
if (sql.ok) console.log(sql.value)
```

## 架构与子路径速查

![vork-core 架构图](./docs/architecture.svg)

### 轻量核心子路径

| 子路径 | 主要导出 | 说明与典型错误码 |
| --- | --- | --- |
| `/result` | `ok`、`err` | 构造成功/失败结果，导出 `Result`、`ToolError` 类型 |
| `/json` | `formatJson`、`minifyJson`、`diffJson` | JSON 格式化、压缩与对比（`INVALID_JSON`、`INVALID_INDENT`） |
| `/base64` | `encodeBase64Utf8`、`decodeBase64Utf8` | UTF-8 与标准 Base64 互转（`INVALID_BASE64`、`INVALID_UTF8`） |
| `/jwt` | `decodeJwt` | 解析 `header`、`payload` 与原始 `signature`（`INVALID_JWT_*`） |
| `/hash` | `hashText`、`hmacHex` | 异步小写十六进制摘要 / HMAC（`SHA-1`/`256`/`384`/`512`） |
| `/timestamp` | `parseTimestamp`、`parseDateTime` | 秒/毫秒时间戳与 UTC ISO 互转（`INVALID_TIMESTAMP`、`TIMESTAMP_OUT_OF_RANGE`） |
| `/uuid` | `generateUuidV4`、`generateUuidBatch`、`generateUlid` | 安全 UUID v4（批量 1–100）与 ULID |

> 根入口 `@vorkkit/core` 同步导出了 `formatJson`、`minifyJson`、`encodeBase64Utf8`、`decodeBase64Utf8`、`decodeJwt`、`hashText`、`parseDateTime`、`parseTimestamp`、`generateUuidV4`、`generateUuidBatch`；`diffJson`、`hmacHex`、`generateUlid` 仅由各自子路径导出。

### 领域扩展子路径

| 子路径 | 覆盖能力 |
| --- | --- |
| `/yaml`、`/toml`、`/csv`、`/sql` | YAML / TOML / CSV / TSV / JSON 互转与 SQL 格式化 |
| `/text`、`/regex`、`/encoding` | 文本大小写/统计/脱敏/HTML 实体、正则匹配、URL/进制/Unicode 编解码 |
| `/password`、`/crypto` | 密码与令牌生成、AES-GCM、TOTP、RSA、bcrypt 与 BIP39 辅助 |
| `/network`、`/phone`、`/iban`、`/user-agent` | IPv4/IPv6/MAC/端口、电话号码、IBAN 与 User-Agent 解析 |
| `/color`、`/cron`、`/qr`、`/docker` | 颜色空间转换、Cron 表达式分析、二维码/WiFi 载荷、`docker run` 转 Compose |
| `/http`、`/math`、`/convert`、`/reference` | MIME/HTTP 状态码、数学计算/ETA、单位/罗马数字/chmod 转换与速查 |

## 安全提示

`decodeJwt` 仅执行 Base64url JSON 解码，**不校验签名、过期时间、签发者或受众**。鉴权场景务必使用专业验签库与可信密钥；`decodeJwt(token, { signatureMode: 'inspection' })` 仅限检查类界面使用。

## 本地开发与测试

| 命令 | 说明 |
| --- | --- |
| `pnpm test` | 运行 Vitest 单元测试（`vitest run src`） |
| `pnpm typecheck` | 执行源码与测试的 TypeScript 类型检查 |
| `pnpm build` | 编译输出 `dist/`（含 `.d.ts` 类型声明） |

## 关联项目

- `vork-tool`（浏览器工具站）与 `vork-cli`（CLI `vcli tools` 子命令）均直接消费 `@vorkkit/core`。

## License

[MIT](./LICENSE)
