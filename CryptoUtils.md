# CryptoUtils

> **Categoría:** Utilities | **[⬅️ Volver al índice](Home)**

#### CryptoUtils

### `CryptoUtils.generateToken(length = 32): string`

Generates a random hexadecimal string of `length` bytes (twice as many characters). In browsers it uses `crypto.getRandomValues`; in environments without WebCrypto it falls back to `Math.random`. This function is useful for generating session tokens or secrets.

### `CryptoUtils.generateUUID(): string`

Returns an RFC 4122 version 4 UUID (e.g. `550e8400‑e29b‑41d4‑a716‑446655440000`). When `crypto.randomUUID` is available it delegates to that function; otherwise it constructs a UUID by inserting dashes at the correct positions, setting the version and variant bits, and filling the rest with random hexadecimal characters.

### `CryptoUtils.base64Encode(str): string` / `CryptoUtils.base64Decode(str): string`

Encodes a UTF‑8 string into standard Base64 and decodes it back. In a browser it uses `btoa`/`atob`; in Node.js it uses `Buffer` as a fallback. Use these when you need to convert binary data or JSON to a compact textual representation.

### `CryptoUtils.base64UrlEncode(str): string` / `CryptoUtils.base64UrlDecode(str): string`

Encodes and decodes Base64 in a URL‑safe form by replacing `+` with `-`, `/` with `_` and removing trailing `=` characters. This format is suitable for URL parameters, JWTs or web‑safe identifiers.

### `CryptoUtils.simpleHash(str): string`

Computes a very simple non‑cryptographic hash of a string by iterating over its characters. It is intended for quick checksums and should **not** be used for security because it is predictable.

### `CryptoUtils.hash(str, algorithm?: "SHA-1" | "SHA-256" | "SHA-384" | "SHA-512"): Promise<string>`

Asynchronously hashes a string using WebCrypto in the browser or Node’s `crypto` library. If those APIs aren’t available, it falls back to `simpleHash`. The default algorithm is `SHA‑256`.

### `CryptoUtils.verifyHash(str, hash, algorithm): Promise<boolean>`

Recomputes the hash of `str` using `hash()` and compares it to the supplied hex digest, returning `true` if they match. Useful for verifying password hashes.

### `CryptoUtils.hmac(message, secret, algorithm?: "SHA-256" | "SHA-512"): Promise<string>`

Generates an HMAC signature for `message` with a secret key using WebCrypto or Node’s crypto. If neither is available it returns an empty string. HMACs are commonly used to authenticate API calls or webhook payloads.

### `CryptoUtils.randomBytes(length): Uint8Array`

Returns a `Uint8Array` of cryptographically secure random bytes. It uses `crypto.getRandomValues` when available and falls back to `Math.random`.

### `CryptoUtils.constantTimeCompare(a, b): boolean`

Performs a constant‑time comparison of two strings to prevent timing attacks. If the strings are different lengths it returns `false`; otherwise it iterates over every character and compares them bitwise.

### `CryptoUtils.xorEncrypt(str, key): string` and `CryptoUtils.xorDecrypt(encrypted, key): string`

Implements a simple XOR cipher for educational purposes. These methods base64‑encode the result and are marked as deprecated because XOR encryption is **not** cryptographically secure. Use proper encryption libraries such as TweetNaCl or libsodium in production.

## UUID Validation

The `Validator` helper module includes a `UUID_V4_REGEX` regular expression and an `isUUIDv4(value)` function. This regex matches canonical version 4 UUID strings of the form `xxxxxxxx‑xxxx‑4xxx‑[89ab]xxx‑xxxxxxxxxxxx`. The `isUUIDv4` function returns `true` if a string matches the regex and `false` otherwise.

## Examples

Here’s how you might use CryptoUtils in a real application:

```ts
import { CryptoUtils } from "bytekit";

// Generate a 32-byte token and a UUID v4
const token = CryptoUtils.generateToken(32); // 64 hex chars
const uuid = CryptoUtils.generateUUID(); // e.g. "3b12f1df-5232-4f84-8416-17d6e2d856e5"

// Base64 encoding/decoding
const encoded = CryptoUtils.base64Encode("Hello, World!");
const decoded = CryptoUtils.base64Decode(encoded);

// URL-safe base64
const urlSafe = CryptoUtils.base64UrlEncode("data+with/special=chars");
const restored = CryptoUtils.base64UrlDecode(urlSafe);

// Hashing and verification
const hash = await CryptoUtils.hash("password");
const isValid = await CryptoUtils.verifyHash("password", hash);

// Constant-time comparison to avoid timing attacks
const match = CryptoUtils.constantTimeCompare(token, "anotherToken");

// Sign a message with HMAC
const signature = await CryptoUtils.hmac("message", "secret");
```

The README for Bytekit includes similar examples.

## Best Practices and Notes

- **Security:** Always prefer the asynchronous `hash` and `hmac` methods over `simpleHash` or `xorEncrypt` when security is important. Use strong secrets for HMAC.
- **Environment fallback:** CryptoUtils detects whether it’s running in a browser or Node.js and uses the appropriate API. When crypto APIs aren’t available, it falls back to `Math.random` and simple hashing, which are not as secure. If your environment lacks WebCrypto, consider polyfilling it.
- **UUID generation:** `generateUUID` always produces version 4 UUIDs with the proper variant bits.
- **Validation:** Use `Validator.isUUIDv4` to verify incoming UUIDs before accepting them.
- **Modular imports:** You can import `CryptoUtils` from `"bytekit/crypto-utils"` to avoid pulling in unnecessary code. All functions are pure and have no side effects.
