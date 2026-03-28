# 🧰 bytekit Wiki

> **The zero-dependency TypeScript toolkit for isomorphic HTTP networking, async orchestration, and developer productivity.**

> **🇪🇸 El toolkit TypeScript sin dependencias para networking HTTP isomórfico, orquestación asíncrona y productividad del desarrollador.**

[![npm](https://img.shields.io/npm/v/bytekit)](https://www.npmjs.com/package/bytekit)
[![GitHub](https://img.shields.io/github/stars/sebamaster-control/bytekit)](https://github.com/sebamaster-control/bytekit)

---

## 📚 Table of Contents / Tabla de Contenidos

### 🌐 Core — Networking & HTTP

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [ApiClient](ApiClient) | Full-featured HTTP client with interceptors, retry, cache & streaming | Cliente HTTP completo con interceptores, reintentos, caché y streaming |
| [RetryPolicy](RetryPolicy) | Retry strategies with exponential/linear/custom backoff | Estrategias de reintento con backoff exponencial/lineal/personalizado |
| [CircuitBreaker](CircuitBreaker) | Circuit breaker pattern (closed → open → half-open) | Patrón circuit breaker (cerrado → abierto → semi-abierto) |
| [ResponseValidator](ResponseValidator) | Validate API responses against schemas | Valida respuestas de API contra esquemas |
| [SchemaAdapter](SchemaAdapter) | Transform API payloads between different schemas | Transforma payloads de API entre diferentes esquemas |

### ⚡ Async — Asynchronous Utilities

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [Async Toolkit](Async-Toolkit) | sleep, timeout, retry, parallel, sequential, race, allSettled, debounce, throttle | sleep, timeout, retry, parallel, sequential, race, allSettled, debounce, throttle |

### 📦 Caching & Deduplication

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [CacheManager](CacheManager) | TTL-based in-memory cache with LRU eviction | Caché en memoria con TTL y desalojo LRU |
| [RequestCache](RequestCache) | HTTP request-level caching | Caché a nivel de petición HTTP |
| [RequestDeduplicator](RequestDeduplicator) | Deduplicates identical in-flight requests | Deduplica peticiones idénticas en vuelo |

### 🔒 Security & Cryptography

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [CryptoUtils](CryptoUtils) | Tokens, UUIDs, hashing, HMAC, AES-256-GCM encryption | Tokens, UUIDs, hashing, HMAC, cifrado AES-256-GCM |

### 🛡️ Error Handling & Resilience

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [ErrorBoundary](ErrorBoundary) | Application error boundary with typed errors & recovery | Boundary de errores con tipos y recuperación |
| [RateLimiter](RateLimiter) | Token bucket / sliding window rate limiting | Limitador de tasa con token bucket / ventana deslizante |

### 📊 Observability & Debugging

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [Logger](Logger) | Structured logging with levels, formatters & transports | Logging estructurado con niveles, formateadores y transportes |
| [Profiler](Profiler) | Performance profiling & debug timing utilities | Perfilado de rendimiento y utilidades de temporización |

### 🔧 Helpers & Utilities

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [EventEmitter](EventEmitter) | Typed pub/sub event system | Sistema de eventos pub/sub tipado |
| [PollingHelper](PollingHelper) | Configurable polling with backoff & abort | Polling configurable con backoff y cancelación |
| [FileUploadHelper](FileUploadHelper) | File uploads with chunking & progress | Subida de archivos con chunking y progreso |
| [StreamingHelper](StreamingHelper) | Stream reading, SSE parsing, NDJSON | Lectura de streams, parsing SSE, NDJSON |
| [WebSocketHelper](WebSocketHelper) | WebSocket client with auto-reconnect | Cliente WebSocket con reconexión automática |
| [UrlHelper](UrlHelper) | URL parsing, building, query params & slugify | Parsing de URL, construcción, query params y slugify |
| [DiffUtils](DiffUtils) | Deep/shallow object diffing, patch/unpatch | Diff profundo/superficial de objetos, patch/unpatch |
| [CompressionUtils](CompressionUtils) | LZ-based string compression | Compresión de strings basada en LZ |

### 💾 Storage & Environment

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [StorageManager](StorageManager) | Isomorphic localStorage/sessionStorage abstraction | Abstracción isomórfica de localStorage/sessionStorage |
| [EnvManager](EnvManager) | Environment variable management with validation | Gestión de variables de entorno con validación |

### 🖥️ CLI Tools

| Module | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| [CLI Overview](CLI-Overview) | bytekit command-line interface | Interfaz de línea de comandos de bytekit |
| [Type Generator](CLI-Type-Generator) | Generate TypeScript types from API responses | Genera tipos TypeScript a partir de respuestas de API |
| [Swagger Generator](CLI-Swagger-Generator) | Generate DTOs from OpenAPI/Swagger specs | Genera DTOs a partir de specs OpenAPI/Swagger |
| [DDD Scaffolding](CLI-DDD-Scaffolding) | Hexagonal architecture boilerplate generator | Generador de boilerplate con arquitectura hexagonal |

---

## 🗺️ Architecture Overview / Vista General de la Arquitectura

```
bytekit
├── Core HTTP         ApiClient ← RetryPolicy ← CircuitBreaker
│                       ↕              ↕
│                   RequestCache   ResponseValidator ← SchemaAdapter
│                   RequestDeduplicator
│
├── Async             sleep · timeout · retry · parallel · sequential
│                     race · allSettled · debounce · throttle
│
├── Caching           CacheManager (LRU + TTL)
│
├── Security          CryptoUtils (tokens, hashing, encryption)
│
├── Resilience        ErrorBoundary · RateLimiter
│
├── Observability     Logger · Profiler
│
├── Helpers           EventEmitter · PollingHelper · FileUploadHelper
│                     StreamingHelper · WebSocketHelper · UrlHelper
│                     DiffUtils · CompressionUtils
│
├── Storage           StorageManager · EnvManager
│
└── CLI               --type · --swagger · --ddd
```

---

## 🚀 Quick Start / Inicio Rápido

```bash
# Install / Instalar
npm install bytekit
# or / o
pnpm add bytekit
```

```typescript
// HTTP Client
import { ApiClient } from "bytekit/api-client";

// Async Utilities
import { sleep, retry, parallel } from "bytekit/async";

// Caching
import { CacheManager } from "bytekit/cache";

// CLI (from terminal)
// npx bytekit --type https://api.example.com/users
```

---

## 🔗 Quick Links / Enlaces Rápidos

| Resource | Link |
|----------|------|
| 📦 npm | [bytekit on npm](https://www.npmjs.com/package/bytekit) |
| 🐙 GitHub | [bytekit on GitHub](https://github.com/sebamaster-control/bytekit) |
| 📂 Examples | [examples/](https://github.com/sebamaster-control/bytekit/tree/main/examples) |
| 📖 API Docs | [API Reference](https://github.com/sebamaster-control/bytekit/blob/main/docs/API.md) |
| 📝 Changelog | [CHANGELOG.md](https://github.com/sebamaster-control/bytekit/blob/main/CHANGELOG.md) |
| 🤝 Contributing | [CONTRIBUTING.md](https://github.com/sebamaster-control/bytekit/blob/main/CONTRIBUTING.md) |

---

## 📖 All Wiki Pages / Todas las Páginas del Wiki

1. [ApiClient](ApiClient)
2. [Async Toolkit](Async-Toolkit)
3. [CacheManager](CacheManager)
4. [CircuitBreaker](CircuitBreaker)
5. [CLI Overview](CLI-Overview)
6. [CLI DDD Scaffolding](CLI-DDD-Scaffolding)
7. [CLI Swagger Generator](CLI-Swagger-Generator)
8. [CLI Type Generator](CLI-Type-Generator)
9. [CompressionUtils](CompressionUtils)
10. [CryptoUtils](CryptoUtils)
11. [DiffUtils](DiffUtils)
12. [EnvManager](EnvManager)
13. [ErrorBoundary](ErrorBoundary)
14. [EventEmitter](EventEmitter)
15. [FileUploadHelper](FileUploadHelper)
16. [Logger](Logger)
17. [PollingHelper](PollingHelper)
18. [Profiler](Profiler)
19. [RateLimiter](RateLimiter)
20. [RequestCache](RequestCache)
21. [RequestDeduplicator](RequestDeduplicator)
22. [ResponseValidator](ResponseValidator)
23. [RetryPolicy](RetryPolicy)
24. [SchemaAdapter](SchemaAdapter)
25. [StorageManager](StorageManager)
26. [StreamingHelper](StreamingHelper)
27. [UrlHelper](UrlHelper)
28. [WebSocketHelper](WebSocketHelper)

---

*Last updated: 2025*
