# 📚 Bytekit Wiki

**EN:** Welcome to the comprehensive documentation for Bytekit utilities.  
**ES:** Bienvenido a la documentación completa de las utilidades de Bytekit.

## 🚀 Quick Navigation / Navegación Rápida

### Core Modules / Módulos Core
**EN:** Essential modules for HTTP clients, logging, and core functionality.  
**ES:** Módulos esenciales para clientes HTTP, logging y funcionalidad core.

- **[ApiClient](ApiClient)** - Typed HTTP client with retries, localized errors, and custom fetch support.
- **[Logger](Logger)** - Structured logger with levels, namespaces, and transports for Node/browser.
- **[Profiler](Profiler)** - Profiler utilities and helpers.
- **[RetryPolicy](RetryPolicy)** - RetryPolicy utilities and helpers.
- **[ResponseValidator](ResponseValidator)** - ResponseValidator utilities and helpers.
- **[RequestCache](RequestCache)** - RequestCache utilities and helpers.
- **[RateLimiter](RateLimiter)** - RateLimiter utilities and helpers.
- **[RequestDeduplicator](RequestDeduplicator)** - RequestDeduplicator utilities and helpers.
- **[ErrorBoundary](ErrorBoundary)** - ErrorBoundary utilities and helpers.

### Helper Modules / Módulos Helpers
**EN:** Utility modules for common tasks like environment management, storage, file uploads, URLs, and streaming.  
**ES:** Módulos de utilidad para tareas comunes como variables de entorno, almacenamiento, URLs, subidas de archivos  y streaming.

- **[EnvManager](EnvManager)** - EnvManager utilities and helpers
- **[StorageManager](StorageManager)** - Key-value browser storage with TTL and encryption
- **[FileUploadHelper](FileUploadHelper)** - FileUploadHelper utilities and helpers
- **[StreamingHelper](StreamingHelper)** - StreamingHelper utilities and helpers
- **[WebSocketHelper](WebSocketHelper)** - WebSocketHelper utilities and helpers
- **[QueryStringHelper](QueryStringHelper)** - Powerful object-to-query-string serialization
- **[UrlSlugHelper](UrlSlugHelper)** - Generate SEO-friendly URL slugs

### Utility Modules / Módulos Utilities  
**EN:** Advanced utilities for events, caching, compression, diffing, and specialized tasks.  
**ES:** Utilidades avanzadas para eventos, caching, compresión, diff y tareas especializadas.

- **[EventEmitter](EventEmitter)** - EventEmitter utilities and helpers
- **[DiffUtils](DiffUtils)** - DiffUtils utilities and helpers
- **[PollingHelper](PollingHelper)** - PollingHelper utilities and helpers
- **[CryptoUtils](CryptoUtils)** - Token/UUID generation, base64 encoding, hashing, and HMAC
- **[CacheManager](CacheManager)** - Multi-tier cache with TTL, LRU eviction, and statistics
- **[CompressionUtils](CompressionUtils)** - CompressionUtils utilities and helpers
- **[CircuitBreaker](CircuitBreaker)** - Circuit breaker utility for handling repeated failures

## 📖 Getting Started / Comenzando

### Installation / Instalación

```bash
npm install bytekit
# or / o
pnpm add bytekit
# or / o  
yarn add bytekit
```

### Basic Usage / Uso Básico

```typescript
import { ApiClient, createApiClient } from "bytekit";

const client = createApiClient({ baseUrl: "https://api.example.com" });
// The response is safely validated and typed
const user = await client.get("/users/1");
```

## 🔗 External Links / Enlaces Externos

- **[📦 NPM Package](https://www.npmjs.com/package/bytekit)**
- **[🐙 GitHub Repository](https://github.com/sebamar88/bytekit)**
- **[📋 Issues & Support](https://github.com/sebamar88/bytekit/issues)**
- **[🚀 Examples](https://github.com/sebamar88/bytekit/tree/main/examples)**

---

**💡 ¿Necesitas ayuda?** [Abre un issue](https://github.com/sebamar88/bytekit/issues) o consulta los [ejemplos](https://github.com/sebamar88/bytekit/tree/main/examples).
