# 📚 Bytekit Wiki

**🇺🇸 English:** Welcome to the comprehensive documentation for Bytekit.  
**🇪🇸 Español:** Bienvenido a la documentación completa de Bytekit.

---

## 🎯 What is Bytekit & Why Use It? / ¿Qué es Bytekit y por qué usarlo?

**ES:** **Bytekit** nace de una necesidad común: las aplicaciones modernas necesitan consumir APIs y manejar asincronía de forma robusta, pero depender de librerías pesadas (como `axios` + sus dependencias) o escribir manualmente las mitigaciones de error sobre `fetch` termina creando código repetitivo y difícil de mantener.

**EN:** **Bytekit** was born from a common need: modern apps must consume APIs and handle concurrency robustly. Relying on heavy libraries (like `axios` and its dependencies) or manually writing error mitigations over raw `fetch` ends up creating massive, repetitive, hard-to-maintain code.

### Who is this for? / ¿Para quién es esta librería?
**ES:** Desde **trainees hasta seniors**, Bytekit está diseñado para que implementes buenas prácticas de conectividad **por defecto**, sin tener que programarlas tú mismo.  
**EN:** Ranging from **trainees to senior architects**, Bytekit is designed for you to implement connectivity best practices **by default**, without manually programming them yourself.

### Key Advantages / Ventajas clave:
1. **🛡️ Automatic Resilience / Resiliencia Automática:**  
   **EN:** Did the network drop for a microsecond? Bytekit retries automatically. External server completely down? The *Circuit Breaker* stops outbound calls so your app doesn't freeze.  
   **ES:** ¿Se cayó la red por un microsegundo? Bytekit reintenta automáticamente. ¿El servidor externo se cayó por completo? El *Circuit Breaker* detiene las llamadas para no saturar tu app.
2. **✅ Strict Typing & Validation / Tipado estricto y Validación:**  
   **EN:** Never trust backend responses blindly. With built-in adapters for Zod and Valibot, Bytekit validates incoming data structures before they even touch your UI state.  
   **ES:** No confíes ciegamente en lo que el backend responde. Con adaptadores integrados para Zod y Valibot, Bytekit valida la estructura de los datos antes de que lleguen a tu código.
3. **🪶 Deep-Zero External Dependencies / Cero Dependencias:**  
   **EN:** Extremely lightweight. Built natively to run both in Node.js and the Browser (Isomorphic) without bloating your production bundle.  
   **ES:** Extremadamente ligero. Construido de forma nativa para funcionar tanto en Node.js como en el Navegador sin engordar el bundle.
4. **🚦 Traffic Control / Control de Tráfico Purgado:**  
   **EN:** Handling caching (`RequestCache`), in-flight request deduplication (`RequestDeduplicator`), and strict client rate limits (`RateLimiter`) directly from the core.  
   **ES:** Incluye manejo de caché, deduplicación de peticiones colisionando y límites de tasa de forma nativa.

---

## 🚀 Quick Guide for Beginners / Guía Rápida para Principiantes

### 1. Installation / Instalación

```bash
npm install bytekit
# or using pnpm / o usando pnpm
pnpm add bytekit
```

### 2. Your First HTTP Client / Tu Primer Cliente HTTP

**ES:** La forma correcta de usar Bytekit es centralizar la configuración en un archivo `api.ts`.  
**EN:** The correct way to consume Bytekit is centralizing its configuration in a shared `api.ts` file.

```typescript
// api.ts
import { createApiClient } from "bytekit";

// EN: Instantiate the client ONCE for the whole app.
// ES: Instanciamos el cliente una sola vez para toda la app.
export const api = createApiClient({ 
    baseUrl: "https://api.tu-proyecto.com/v1",
    timeoutMs: 10000, // 10s maximum lifespan
    locale: "es"      // Default error translations / Errores en español
});
```

### 3. Consuming Data / Consumiendo Datos

**ES:** Utilízalo en tus componentes con un tipado de TypeScript seguro. ¡Extremadamente intuitivo!  
**EN:** Use it inside components with robust TypeScript typings. Extremely intuitive!

```typescript
import { api } from "./api";

// EN: Interface defining exactly what we expect from the backend.
// ES: Interfaz que define exactamente qué esperamos del backend.
interface User {
    id: string;
    name: string;
}

async function fetchUsers() {
    try {
        // EN: By passing <User[]> we command TypeScript to type the output.
        // ES: Al pasar <User[]> le decimos a TypeScript qué datos esperamos.
        const users = await api.get<User[]>("/users");
        console.log(`Loaded ${users.length} users successfully.`);
    } catch (error) {
        // EN: Errors arrive already parsed and ready to be displayed.
        // ES: Los errores ya vienen parseados y listos para mostrar.
        console.error("Failed:", error.message);
    }
}
```

---

## 🧩 Documentation Navigation / Navegación

### 🌐 Core Module: Networking / Red
**ES:** El corazón de Bytekit. Entender esto es clave para apps estables.  
**EN:** The beating heart of Bytekit. Mastering this means stable applications.

- **[ApiClient](ApiClient)** 🌟 *(Empieza por aquí / Start here)* - HTTP client with retries, validation, and timeouts.
- **[RetryPolicy](RetryPolicy)** - Strategies for automatic network healing.
- **[CircuitBreaker](CircuitBreaker)** - Fuses that protect your app against dead external endpoints.
- **[ResponseValidator](ResponseValidator)** - Guarantee the backend structure matches your expected schema.
- **[RateLimiter](RateLimiter)** - Control maximum allowed calls inside defined timeframes.
- **[RequestCache](RequestCache)** - Powerful in-memory identical request caching.
- **[RequestDeduplicator](RequestDeduplicator)** - Prevent firing the same duplicated request simultaneously.
- **[ErrorBoundary](ErrorBoundary)** - Capture cascading async network errors gracefully.

### 🛠️ Helper Modules / Módulos Helpers
**ES:** Utilidades de uso diario que te salvarán horas.  
**EN:** Daily utility modules that will save you debugging hours.

- **[EnvManager](EnvManager)** - Manage and type environment variables safely.
- **[StorageManager](StorageManager)** - TTL-enabled `localStorage`/`sessionStorage` wrapper.
- **[FileUploadHelper](FileUploadHelper)** - Simplify heavy multipart/form-data uploading.
- **[UrlHelper](UrlHelper)** - Deep object serialization and SEO-friendly URL Slug generation for complex URIs.
- **[StreamingHelper](StreamingHelper)** - Stream uploading and downloading simplified.
- **[WebSocketHelper](WebSocketHelper)** - Bidirectional live-connectivity connections made easy.

### ⚙️ Utility Modules / Utilidades Avanzadas
**ES:** Herramientas para telemetría, caché complejo, y cifrado.  
**EN:** Telemetry, deep caching, and cryptography tools.

- **[Logger](Logger)** - Structured, multi-environment leveled loggers.
- **[Profiler](Profiler)** - Exact execution-time performance measurer.
- **[CacheManager](CacheManager)** - Deep LRU generic payload memory cache.
- **[EventEmitter](EventEmitter)** - Fully isomorphic publish-subscribe event bus.
- **[DiffUtils](DiffUtils)** - Spot deep object mutations and partial differences.
- **[PollingHelper](PollingHelper)** - Safe asynchronous repeated-task chronometers.
- **[CryptoUtils](CryptoUtils)** - Secure tokens, hashing, Base64, and HMAC generation.
- **[CompressionUtils](CompressionUtils)** - In-browser and Node string aggregations & compression.

---

## 🔗 Official Links / Oficial

- **[📦 NPM Package](https://www.npmjs.com/package/bytekit)**
- **[🐙 Github Repository](https://github.com/sebamar88/bytekit)**
- **[📋 Bug Reports & Issues](https://github.com/sebamar88/bytekit/issues)**
- **[🚀 Check Code Examples](https://github.com/sebamar88/bytekit/tree/main/examples)**
