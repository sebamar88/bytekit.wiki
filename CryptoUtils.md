# 🔐 CryptoUtils

> **EN:** Isomorphic cryptographic utilities for hashing, encoding, encryption, and token generation. All methods are **static** — no instantiation required. Uses Web Crypto API (`SubtleCrypto`) in browsers and Node.js's built-in `crypto` module. **v3:** `hash()` and `hmac()` now throw if a secure backend is unavailable — there is no silent fallback.
>
> **ES:** Utilidades criptográficas isomórficas para hashing, codificación, cifrado y generación de tokens. Todos los métodos son **estáticos** — no requiere instanciación. Usa Web Crypto API (`SubtleCrypto`) en browsers y el módulo `crypto` nativo en Node.js. **v3:** `hash()` y `hmac()` lanzan excepción si no hay backend seguro disponible — ya no hay fallback silencioso.

---

## 📦 Import

```typescript
import { CryptoUtils } from "bytekit/crypto-utils";
// or | o también:
import { CryptoUtils } from "bytekit";
```

---

## 📋 Methods / Métodos

### 🎲 Token & UUID Generation / Generación de Token y UUID

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `generateToken` | `static generateToken(length?: number): string` | Generates a hex-encoded cryptographically secure token (default: 32 bytes → 64 hex chars) | Genera un token hex criptográficamente seguro (default: 32 bytes → 64 chars hex) |
| `generateUUID` | `static generateUUID(): string` | Generates a v4 UUID using `crypto.randomUUID()` or secure fallback | Genera un UUID v4 usando `crypto.randomUUID()` o fallback seguro |
| `randomBytes` | `static randomBytes(length: number): Uint8Array` | Returns cryptographically secure random bytes | Retorna bytes aleatorios criptográficamente seguros |

### 🔤 Base64 Encoding / Codificación Base64

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `base64Encode` | `static base64Encode(str: string): string` | Standard Base64 encoding (handles Unicode) | Codificación Base64 estándar (soporta Unicode) |
| `base64Decode` | `static base64Decode(str: string): string` | Standard Base64 decoding | Decodificación Base64 estándar |
| `base64UrlEncode` | `static base64UrlEncode(str: string): string` | URL-safe Base64 encoding (no `+`, `/`, `=`) | Codificación Base64 segura para URLs (sin `+`, `/`, `=`) |
| `base64UrlDecode` | `static base64UrlDecode(str: string): string` | URL-safe Base64 decoding | Decodificación Base64 segura para URLs |

### #️⃣ Hashing

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `simpleHash` | `static simpleHash(str: string): string` | Fast 32-bit non-cryptographic hash (hex string) | Hash rápido no criptográfico de 32 bits (string hex) |
| `hash` | `static hash(str: string, algorithm?: string): Promise<string>` | Cryptographic hash via SubtleCrypto (default: SHA-256). **Throws** if no secure crypto backend is available (v3+). | Hash criptográfico vía SubtleCrypto (default: SHA-256). **Lanza excepción** si no hay backend criptográfico seguro (v3+). |
| `verifyHash` | `static verifyHash(str: string, hash: string, algorithm?: string): Promise<boolean>` | Compares a string against a hash | Compara un string contra un hash |

### 🔏 HMAC

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `hmac` | `static hmac(message: string, secret: string, algorithm?: string): Promise<string>` | Creates HMAC signature (SHA-256 or SHA-512). **Throws** if no secure crypto backend is available (v3+). | Crea firma HMAC (SHA-256 o SHA-512). **Lanza excepción** si no hay backend criptográfico seguro (v3+). |

### 🔒 Encryption / Cifrado

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `encrypt` | `static encrypt(str: string, key: string): Promise<string>` | AES-256-GCM encryption → Base64 output (`[iv:12B][ciphertext]`) | Cifrado AES-256-GCM → salida Base64 (`[iv:12B][ciphertext]`) |
| `decrypt` | `static decrypt(encrypted: string, key: string): Promise<string>` | AES-256-GCM decryption from Base64 input | Descifrado AES-256-GCM desde entrada Base64 |
| ~~`xorEncrypt`~~ | `static xorEncrypt(str: string, key: string): string` | ⚠️ **DEPRECATED** — XOR encryption, NOT secure. Use `encrypt()` | ⚠️ **OBSOLETO** — Cifrado XOR, NO seguro. Usar `encrypt()` |
| ~~`xorDecrypt`~~ | `static xorDecrypt(encrypted: string, key: string): string` | ⚠️ **DEPRECATED** — XOR decryption, NOT secure. Use `decrypt()` | ⚠️ **OBSOLETO** — Descifrado XOR, NO seguro. Usar `decrypt()` |

### 🛡️ Comparison / Comparación

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `constantTimeCompare` | `static constantTimeCompare(a: string, b: string): boolean` | Constant-time string comparison (prevents timing attacks) | Comparación de strings en tiempo constante (previene ataques de timing) |

---

## 🧠 How It Works / Cómo Funciona

> **EN:** All methods are static and isomorphic. In browsers, they use `globalThis.crypto` (Web Crypto API). In Node.js, they use the built-in `crypto` module. Since **v3**, `hash()` and `hmac()` throw an error if no secure crypto backend is present — silent fallback to weak algorithms has been removed. The `encrypt`/`decrypt` pair uses AES-256-GCM with a random 96-bit IV prepended to the ciphertext. The key is derived from the input string via SHA-256.
>
> **ES:** Todos los métodos son estáticos e isomórficos. En navegadores usan `globalThis.crypto` (Web Crypto API). En Node.js usan el módulo `crypto` nativo. Desde **v3**, `hash()` y `hmac()` lanzan un error si no hay backend criptográfico seguro — se eliminó el fallback silencioso a algoritmos débiles. El par `encrypt`/`decrypt` usa AES-256-GCM con un IV aleatorio de 96 bits antepuesto al texto cifrado. La clave se deriva del string de entrada mediante SHA-256.

```
encrypt(plaintext, key)
  ├── SHA-256(key) → 256-bit derived key
  ├── random IV (12 bytes)
  ├── AES-GCM(key, iv, plaintext) → ciphertext
  └── base64( [iv][ciphertext] ) → output

decrypt(base64input, key)
  ├── decode base64 → [iv:12B][ciphertext]
  ├── SHA-256(key) → 256-bit derived key
  └── AES-GCM.decrypt(key, iv, ciphertext) → plaintext
```

---

## 💡 Examples / Ejemplos

### Token & UUID generation / Generación de Token y UUID

```typescript
import { CryptoUtils } from "bytekit/crypto-utils";

const token = CryptoUtils.generateToken();       // 64-char hex string
const shortToken = CryptoUtils.generateToken(16); // 32-char hex string

const uuid = CryptoUtils.generateUUID();
// "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"

const bytes = CryptoUtils.randomBytes(16);
// Uint8Array(16) [132, 45, 201, ...]
```

### Base64 encoding / Codificación Base64

```typescript
const encoded = CryptoUtils.base64Encode("Hello, World!");
// "SGVsbG8sIFdvcmxkIQ=="

const decoded = CryptoUtils.base64Decode(encoded);
// "Hello, World!"

// URL-safe variant (for JWTs, URLs, etc.)
// Variante segura para URLs (para JWTs, URLs, etc.)
const urlSafe = CryptoUtils.base64UrlEncode("Hello, World!");
// "SGVsbG8sIFdvcmxkIQ"  (no padding, safe chars)

const original = CryptoUtils.base64UrlDecode(urlSafe);
// "Hello, World!"
```

### Hashing

```typescript
// Non-cryptographic fast hash / Hash rápido no criptográfico
const quick = CryptoUtils.simpleHash("my-cache-key");
// "1a2b3c4d"

// Cryptographic hash (default SHA-256) / Hash criptográfico (default SHA-256)
const sha = await CryptoUtils.hash("sensitive data");
// "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"

const sha512 = await CryptoUtils.hash("sensitive data", "SHA-512");

// Verify / Verificar
const isValid = await CryptoUtils.verifyHash("sensitive data", sha);
// true
```

### HMAC signatures / Firmas HMAC

```typescript
const signature = await CryptoUtils.hmac("payload", "my-secret");
// hex string of SHA-256 HMAC

const sig512 = await CryptoUtils.hmac("payload", "my-secret", "SHA-512");
```

### AES-256-GCM encryption / Cifrado AES-256-GCM

```typescript
const secret = "my-encryption-key";

const encrypted = await CryptoUtils.encrypt("confidential message", secret);
// Base64 string: "dGhpcyBpcyBub3QgcmVhbCBlbmNyeXB0ZWQ..."

const decrypted = await CryptoUtils.decrypt(encrypted, secret);
// "confidential message"
```

### Constant-time comparison / Comparación en tiempo constante

```typescript
// Prevents timing attacks when comparing tokens/hashes
// Previene ataques de timing al comparar tokens/hashes
const isSame = CryptoUtils.constantTimeCompare(receivedToken, storedToken);
if (!isSame) {
  throw new Error("Invalid token");
}
```

---

## ⚠️ Security Notes / Notas de Seguridad

> **EN:**
> - `simpleHash()` is **NOT** cryptographic — do not use it for passwords or security-sensitive operations. Use `hash()` instead.
> - **v3 breaking change:** `hash()` now throws instead of falling back to `simpleHash()`. Ensure `crypto.subtle` (browser) or Node.js `crypto` is available before calling it.
> - **v3 breaking change:** `hmac()` now throws instead of returning an empty string when secure crypto is unavailable.
> - `xorEncrypt()` / `xorDecrypt()` are **DEPRECATED** and offer no real security. Use `encrypt()` / `decrypt()` (AES-256-GCM) for production.
> - Always use `constantTimeCompare()` when comparing secrets to avoid timing side-channels.
>
> **ES:**
> - `simpleHash()` **NO** es criptográfico — no usarlo para contraseñas ni operaciones sensibles. Usar `hash()` en su lugar.
> - **Cambio de ruptura v3:** `hash()` ahora lanza excepción en vez de hacer fallback a `simpleHash()`. Asegurarse de que `crypto.subtle` (browser) o el `crypto` de Node.js esté disponible antes de llamarlo.
> - **Cambio de ruptura v3:** `hmac()` ahora lanza excepción en vez de devolver un string vacío cuando no hay crypto seguro disponible.
> - `xorEncrypt()` / `xorDecrypt()` están **OBSOLETOS** y no ofrecen seguridad real. Usar `encrypt()` / `decrypt()` (AES-256-GCM) en producción.
> - Siempre usar `constantTimeCompare()` al comparar secretos para evitar side-channels de timing.

---

## Véase También / See Also

- [[ApiClient]] — HTTP client that uses tokens for authentication / Cliente HTTP que usa tokens para autenticación
- [[EnvManager]] — Environment variable management with encrypted secrets / Gestión de variables de entorno con secretos cifrados
- [[StorageManager]] — Persistent storage that may benefit from encryption / Almacenamiento persistente que puede beneficiarse del cifrado
