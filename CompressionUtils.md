# 🗜️ CompressionUtils

> **EN:** Static utilities for data compression, encoding, and size analysis. Isomorphic — works in Node.js 18+ and modern browsers with automatic environment detection.
>
> **ES:** Utilidades estáticas para compresión de datos, codificación y análisis de tamaño. Isomórfico — funciona en Node.js 18+ y navegadores modernos con detección automática de entorno.

---

## ¿Por qué CompressionUtils? / Why CompressionUtils?

**ES:** Reducir el tamaño de datos antes de almacenarlos en localStorage, enviarlos por red, o persistirlos en caché puede mejorar dramáticamente el rendimiento. `CompressionUtils` ofrece compresión LZ simplificada, codificación Base64 (estándar y URL-safe), serialización comprimida de JSON, y acceso a gzip/deflate nativo en Node.js — todo con una API estática y cero dependencias externas.

**EN:** Reducing data size before storing it in localStorage, sending over the network, or persisting in cache can dramatically improve performance. `CompressionUtils` offers simplified LZ compression, Base64 encoding (standard and URL-safe), compressed JSON serialization, and access to native gzip/deflate in Node.js — all with a static API and zero external dependencies.

---

## 📦 Import

```typescript
import { CompressionUtils } from "bytekit/compression-utils";
// or from the barrel | o desde el barrel:
import { CompressionUtils } from "bytekit";
```

---

## 📋 Static Methods / Métodos Estáticos

### Compression / Compresión

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `compress` | `compress(str: string): string` | LZ-based compression + Base64 encoding | Compresión basada en LZ + codificación Base64 |
| `decompress` | `decompress(compressed: string): string` | Decompress a previously compressed string | Descomprime una cadena previamente comprimida |
| `serializeCompressed` | `serializeCompressed(obj: unknown): string` | `JSON.stringify` → compress | `JSON.stringify` → comprimir |
| `deserializeCompressed` | `deserializeCompressed(compressed: string): unknown` | Decompress → `JSON.parse` | Descomprimir → `JSON.parse` |

### Base64 Encoding / Codificación Base64

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `base64Encode` | `base64Encode(str: string): string` | Standard Base64 encoding (`btoa` / `Buffer`) | Codificación Base64 estándar (`btoa` / `Buffer`) |
| `base64Decode` | `base64Decode(str: string): string` | Standard Base64 decoding (`atob` / `Buffer`) | Decodificación Base64 estándar (`atob` / `Buffer`) |
| `base64UrlEncode` | `base64UrlEncode(str: string): string` | URL-safe Base64 (replaces `+/=` with `-_`) | Base64 URL-safe (reemplaza `+/=` con `-_`) |
| `base64UrlDecode` | `base64UrlDecode(str: string): string` | Decode URL-safe Base64 | Decodifica Base64 URL-safe |

### Node.js Native Compression / Compresión Nativa de Node.js

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `gzip` | `gzip(str: string): Promise<Buffer \| string>` | Gzip compress (Node.js native `zlib`; falls back to `compress` in browser) | Comprime con gzip (Node.js nativo `zlib`; usa `compress` como fallback en browser) |
| `gunzip` | `gunzip(data: Buffer \| string): Promise<string>` | Gzip decompress | Descomprime gzip |
| `deflate` | `deflate(str: string): Promise<Buffer \| string>` | Deflate compress (Node.js native `zlib`) | Comprime con deflate (Node.js nativo `zlib`) |
| `inflate` | `inflate(data: Buffer \| string): Promise<string>` | Inflate decompress | Descomprime inflate |

### Size & Analysis / Tamaño y Análisis

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `getCompressionRatio` | `getCompressionRatio(original: string, compressed: string): number` | Returns 0–100 (higher = better compression; 0 if compressed is larger) | Retorna 0–100 (mayor = mejor compresión; 0 si el comprimido es más grande) |
| `getSize` | `getSize(str: string): number` | Size in bytes (uses `Blob` in browser, `Buffer` in Node.js) | Tamaño en bytes (usa `Blob` en browser, `Buffer` en Node.js) |
| `formatBytes` | `formatBytes(bytes: number, decimals?: number): string` | Human-readable size (e.g., `"1.5 KB"`) | Tamaño legible (ej. `"1.5 KB"`) |

### JSON Helpers

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `minifyJSON` | `minifyJSON(json: string): string` | Remove whitespace from JSON string | Elimina espacios en blanco de una cadena JSON |
| `prettyJSON` | `prettyJSON(json: string, indent?: number): string` | Pretty-print JSON with configurable indent | Formatea JSON con indentación configurable |

---

## 🧠 How It Works / Cómo Funciona

> **EN:** The `compress`/`decompress` methods use a simplified run-length encoding scheme followed by Base64 encoding, making the output safe for localStorage or URL params. For production-grade compression, the `gzip`/`gunzip` and `deflate`/`inflate` methods use Node.js native `zlib` with automatic fallback to the simple algorithm in browser environments.
>
> **ES:** Los métodos `compress`/`decompress` usan un esquema simplificado de codificación por longitud de ejecución seguido de codificación Base64, haciendo el resultado seguro para localStorage o parámetros de URL. Para compresión de grado producción, los métodos `gzip`/`gunzip` y `deflate`/`inflate` usan `zlib` nativo de Node.js con fallback automático al algoritmo simple en entornos de navegador.

```
         Input string
              │
   ┌──────────▼──────────┐
   │  Run-Length Encode   │   compress()
   │  "aaabbc" → "3a2bc"  │
   └──────────┬──────────┘
              │
   ┌──────────▼──────────┐
   │   Base64 Encode     │
   │  "3a2bc" → "M2EyYmM="│
   └──────────┬──────────┘
              │
        Compressed output
```

---

## 💡 Examples / Ejemplos

### Basic Compression / Compresión Básica

```typescript
import { CompressionUtils } from "bytekit/compression-utils";

const original = "aaaaaabbbbbccccdddeef";

const compressed = CompressionUtils.compress(original);
console.log(compressed); // Base64 encoded compressed string

const restored = CompressionUtils.decompress(compressed);
console.log(restored); // "aaaaaabbbbbccccdddeef"
console.log(original === restored); // true
```

### Compressed JSON Serialization / Serialización JSON Comprimida

```typescript
// EN: Compress a JSON object for storage
// ES: Comprime un objeto JSON para almacenamiento
const config = {
  theme: "dark",
  language: "es",
  features: ["analytics", "notifications", "export"],
  limits: { maxUpload: 10485760, maxItems: 1000 },
};

const packed = CompressionUtils.serializeCompressed(config);
console.log(packed); // Short Base64 string

// EN: Restore the original object
// ES: Restaura el objeto original
const unpacked = CompressionUtils.deserializeCompressed(packed);
console.log(unpacked); // { theme: "dark", language: "es", ... }
```

### Base64 Encoding / Codificación Base64

```typescript
// EN: Standard Base64
// ES: Base64 estándar
const encoded = CompressionUtils.base64Encode("Hello, World!");
console.log(encoded); // "SGVsbG8sIFdvcmxkIQ=="

const decoded = CompressionUtils.base64Decode(encoded);
console.log(decoded); // "Hello, World!"

// EN: URL-safe Base64 (no +, /, or = characters)
// ES: Base64 URL-safe (sin caracteres +, /, o =)
const urlSafe = CompressionUtils.base64UrlEncode("data with +/= chars");
console.log(urlSafe); // No special URL characters
```

### Compression Ratio Analysis / Análisis de Ratio de Compresión

```typescript
const data = "A".repeat(1000); // Highly repetitive data
const compressed = CompressionUtils.compress(data);

const ratio = CompressionUtils.getCompressionRatio(data, compressed);
console.log(`Compression ratio: ${ratio.toFixed(1)}%`); // e.g., "99.2%"

// EN: Check sizes
// ES: Verificar tamaños
const originalSize = CompressionUtils.getSize(data);
const compressedSize = CompressionUtils.getSize(compressed);

console.log(`Original:   ${CompressionUtils.formatBytes(originalSize)}`);   // "1000 Bytes"
console.log(`Compressed: ${CompressionUtils.formatBytes(compressedSize)}`); // Much smaller
```

### Gzip (Node.js) / Gzip (Node.js)

```typescript
// EN: Uses native zlib in Node.js, falls back to compress() in browsers
// ES: Usa zlib nativo en Node.js, cae a compress() en navegadores
const original = JSON.stringify({ data: "large payload".repeat(100) });

const gzipped = await CompressionUtils.gzip(original);
const restored = await CompressionUtils.gunzip(gzipped);

console.log(original === restored); // true
```

### JSON Pretty Print / Formateo de JSON

```typescript
const minified = CompressionUtils.minifyJSON(`{
  "name": "bytekit",
  "version": "2.0.0"
}`);
console.log(minified); // '{ "name": "bytekit", "version": "2.0.0" }'

const pretty = CompressionUtils.prettyJSON('{"a":1,"b":2}', 4);
console.log(pretty);
// {
//     "a": 1,
//     "b": 2
// }
```

### localStorage with Compression / localStorage con Compresión

```typescript
// EN: Store large data efficiently in localStorage
// ES: Almacena datos grandes eficientemente en localStorage
const bigData = { users: Array.from({ length: 500 }, (_, i) => ({
  id: i,
  name: `User ${i}`,
  email: `user${i}@example.com`,
}))};

const compressed = CompressionUtils.serializeCompressed(bigData);
localStorage.setItem("cached_users", compressed);

// EN: Retrieve and decompress
// ES: Recuperar y descomprimir
const stored = localStorage.getItem("cached_users")!;
const users = CompressionUtils.deserializeCompressed(stored);
```

---

## 🔗 Véase También / See Also

- [[CacheManager]] — Multi-tier cache that can leverage compression for localStorage tier / Caché multi-nivel que puede aprovechar la compresión para el nivel localStorage
- [[StorageManager]] — Storage wrapper where compressed values reduce storage footprint / Wrapper de almacenamiento donde los valores comprimidos reducen el uso de espacio
- [[CryptoUtils]] — Encryption and hashing utilities / Utilidades de cifrado y hashing
