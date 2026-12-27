<div align="center">

# vork-core

Pure TypeScript ESM utilities & developer tool algorithms · `@vorkkit/core`

[Quick Start](#quick-start) · [Subpath Reference](#architecture--subpath-reference) · [Repository](https://github.com/skyiimaple/vork-core) · [简体中文](./README.md) | **English**

<br />

<img alt="vork-core architecture" src="./docs/architecture.svg" width="100%" />

<sub>28+ tree-shakable subpath exports · Isomorphic pure functions for Node.js & modern browsers</sub>

</div>

<br />

## Highlights

- **28+ Subpath Exports**: Marked `sideEffects: false` so only lightweight canonical APIs load from the root entry while heavier parsers stay out of your bundle.
- **Unified `Result` Model**: Fallible operations return `Result<T, ToolError>` with stable `code` and human-readable `message`.
- **Isomorphic Pure Functions**: Zero DOM, filesystem, or storage coupling; runs identically in Node.js and browsers.

## Quick Start

```bash
pnpm add @vorkkit/core
```

```ts
import { formatJson, generateUuidV4 } from '@vorkkit/core'
import { encodeBase64Utf8, decodeBase64Utf8 } from '@vorkkit/core/base64'
import { formatSql } from '@vorkkit/core/sql'

console.log(encodeBase64Utf8('hello')) // aGVsbG8=

const json = formatJson('{"answer":42}')
if (json.ok) console.log(json.value)
else console.error(json.error.code, json.error.message)

const decoded = decodeBase64Utf8('not base64!')
if (!decoded.ok && decoded.error.code === 'INVALID_BASE64') {
  console.error('Please provide valid Base64 input.')
}

const uuid = generateUuidV4()
if (uuid.ok) console.log(uuid.value)

const sql = formatSql('select 1')
if (sql.ok) console.log(sql.value)
```

> Requirements: Node.js `>= 22` or modern browsers (Web Crypto typically requires HTTPS or `localhost`). Note: `decodeJwt` performs Base64url JSON decoding only and **does not verify signatures, expiration, issuer, or audience**.

## Architecture & Subpath Reference

<details>
<summary>View core & domain subpath exports</summary>

<br />

### Core Subpaths

| Subpath | Main Exports | Notes & Error Codes |
| --- | --- | --- |
| `/result` | `ok`, `err` | `Result<T, ToolError>` constructors and types |
| `/json` | `formatJson`, `minifyJson`, `diffJson` | JSON formatting, minification, diff (`INVALID_JSON`, `INVALID_INDENT`) |
| `/base64` | `encodeBase64Utf8`, `decodeBase64Utf8` | UTF-8 / Base64 conversion (`INVALID_BASE64`, `INVALID_UTF8`) |
| `/jwt` | `decodeJwt` | Decodes `header`, `payload`, raw `signature` (`INVALID_JWT_*`) |
| `/hash` | `hashText`, `hmacHex` | Async lowercase hex digest / HMAC (`SHA-1`/`256`/`384`/`512`) |
| `/timestamp` | `parseTimestamp`, `parseDateTime` | Seconds/ms timestamps and UTC ISO (`INVALID_TIMESTAMP`, `TIMESTAMP_OUT_OF_RANGE`) |
| `/uuid` | `generateUuidV4`, `generateUuidBatch`, `generateUlid` | Secure UUID v4 (batch 1–100) and ULID |

> The root entry `@vorkkit/core` re-exports `formatJson`, `minifyJson`, `encodeBase64Utf8`, `decodeBase64Utf8`, `decodeJwt`, `hashText`, `parseDateTime`, `parseTimestamp`, `generateUuidV4`, and `generateUuidBatch`. `diffJson`, `hmacHex`, and `generateUlid` are subpath-only.

### Domain Subpaths

| Subpath | Capabilities |
| --- | --- |
| `/yaml`, `/toml`, `/csv`, `/sql` | YAML / TOML / CSV / TSV / JSON conversions and SQL formatting |
| `/text`, `/regex`, `/encoding` | Case/stats/masking/HTML entities, regex matching, URL/base/Unicode encoding |
| `/password`, `/crypto` | Password & token generators, AES-GCM, TOTP, RSA, bcrypt, BIP39 helpers |
| `/network`, `/phone`, `/iban`, `/user-agent` | IPv4/IPv6/MAC/port, phone numbers, IBAN, and User-Agent parsing |
| `/color`, `/cron`, `/qr`, `/docker` | Color conversion, cron analysis, QR/Wi-Fi payload, `docker run` to Compose |
| `/http`, `/math`, `/convert`, `/reference` | MIME/HTTP status codes, math/ETA, unit/Roman/chmod converters & references |

</details>

<details>
<summary>Development scripts</summary>

<br />

| Command | Description |
| --- | --- |
| `pnpm test` | Run Vitest unit tests (`vitest run src`) |
| `pnpm typecheck` | Run TypeScript typechecking for source and tests |
| `pnpm build` | Compile `dist/` with `.d.ts` declarations |

</details>

## Used By

- `vork-tool` · `vork-cli`

## License

[MIT](./LICENSE)
