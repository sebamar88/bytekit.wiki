# 📚 Bytekit Wiki

**EN:** Welcome to the comprehensive documentation for Bytekit.  
**ES:** Bienvenido a la documentación completa de Bytekit.

---

## 🎯 ¿Qué es Bytekit y por qué usarlo?

**Bytekit** nace de una necesidad común: las aplicaciones modernas necesitan consumir APIs y manejar asincronía de forma robusta, pero depender de librerías pesadas (como `axios` + sus dependencias) o escribir manualmente las mitigaciones de error sobre `fetch` termina creando código repetitivo y difícil de mantener.

### ¿Para quién es esta librería?
Desde **trainees hasta seniors**, Bytekit está diseñado para que implementes buenas prácticas de conectividad **por defecto**, sin tener que programarlas tú mismo.

### Ventajas clave (¿Por qué no usar solo `fetch` o `axios`?):
1. **🛡️ Resiliencia Automática:** ¿Se cayó la red por un microsegundo? Bytekit reintenta automáticamente. ¿El servidor externo se cayó por completo? El *Circuit Breaker* detiene las llamadas para no saturar tu app.
2. **✅ Tipado estricto y Validación:** No confíes ciegamente en lo que el backend te responde. Con adaptadores integrados para Zod y Valibot, Bytekit valida la estructura de los datos antes de que lleguen a tu código.
3. **🪶 Cero Dependencias Externas:** Es extremadamente ligero. Todo está construido de forma nativa para funcionar tanto en Node.js como en el Navegador (Isomórfico), sin engordar el bundle de tu aplicación.
4. **🚦 Control de Tráfico Purgado:** Incluye manejo de cache (`RequestCache`), deduplicación de peticiones en vuelo (`RequestDeduplicator`) y límites de tasa (`RateLimiter`) de forma nativa.

---

## 🚀 Guía Rápida para Principiantes

### 1. Instalación

Instala Bytekit en tu proyecto mediante tu gestor de paquetes favorito:

```bash
npm install bytekit
# o si usas pnpm
pnpm add bytekit
```

### 2. Tu Primer Cliente HTTP

La forma correcta de usar Bytekit es centralizar la configuración. Crea un archivo `api.ts` en tu proyecto:

```typescript
// api.ts
import { createApiClient } from "bytekit";

// Instanciamos el cliente una sola vez para toda la app
export const api = createApiClient({ 
    baseUrl: "https://api.tu-proyecto.com/v1",
    // Configura tiempos de espera y respuestas en español por defecto
    timeoutMs: 10000, 
    locale: "es"
});
```

### 3. Consumiendo Datos

Ahora en tus componentes o servicios, utilízalo con el tipado de TypeScript. ¡Notarás que `.get()`, `.post()`, etc., son extremadamente intuitivos!

```typescript
import { api } from "./api";

// Interfaz que define exactamente qué esperamos del backend
interface User {
    id: string;
    name: string;
    email: string;
}

async function fetchUsers() {
    try {
        // Al pasar <User[]> le decimos a TypeScript qué datos esperamos
        const users = await api.get<User[]>("/users");
        console.log(`Cargamos ${users.length} usuarios exitosamente.`);
    } catch (error) {
        // Los errores ya vienen parseados y listos para ser mostrados
        console.error("Error al cargar la lista:", error.message);
    }
}
```

---

## 🧩 Navegación de la Documentación

### 🌐 Módulo Core: Networking
El corazón de Bytekit. Entender estos conceptos es clave para una aplicación estable.

- **[ApiClient](ApiClient)** 🌟 *(Empieza por aquí)* - Cliente HTTP con reintentos, validación de esquemas y timeouts nativos.
- **[RetryPolicy](RetryPolicy)** - Estrategias para reintentar automáticamente conexiones fallidas.
- **[CircuitBreaker](CircuitBreaker)** - Protege tu aplicación cortando las llamadas si el servicio externo está caído.
- **[ResponseValidator](ResponseValidator)** - Garantiza que el backend responda con la estructura de datos prometida.
- **[RateLimiter](RateLimiter)** - Controla la cantidad de peticiones que tu cliente puede hacer.
- **[RequestCache](RequestCache)** - Almacena en memoria caché peticiones idénticas para ahorrar red.
- **[RequestDeduplicator](RequestDeduplicator)** - Evita que se disparen peticiones HTTP duplicadas al mismo tiempo.
- **[ErrorBoundary](ErrorBoundary)** - Captura y maneja cascadas de errores de red.

### 🛠️ Módulos Helpers
Utilidades de uso diario que te salvarán horas de dolores de cabeza.

- **[EnvManager](EnvManager)** - Gestiona y tipa tus variables de entorno fácilmente.
- **[StorageManager](StorageManager)** - API de `localStorage`/`sessionStorage` con soporte para tiempo de expiración (TTL).
- **[FileUploadHelper](FileUploadHelper)** - Simplifica la subida de archivos pesados.
- **[QueryStringHelper](QueryStringHelper)** - Transforma objetos Javascript complejos a cadenas para URLs de forma predecible.
- **[UrlSlugHelper](UrlSlugHelper)** - Genera slugs para URLs amigables con el SEO (ej: "Mi Post" -> "mi-post").
- **[StreamingHelper](StreamingHelper)** - Facilita la descarga y carga de datos en flujo constante.
- **[WebSocketHelper](WebSocketHelper)** - Conectividad bidireccional en tiempo real simplificada.

### ⚙️ Módulos de Utilidad
Herramientas avanzadas para mejorar la telemetría, el caché complejo y procesamiento de datos.

- **[Logger](Logger)** - Logger estructurado con diferentes niveles y colores (consola, archivo).
- **[Profiler](Profiler)** - Herramientas para medir cuánto tardan tus funciones de forma exacta.
- **[CacheManager](CacheManager)** - Caché multinivel avanzado para variables complejas.
- **[EventEmitter](EventEmitter)** - Sistema isomorfo para enviar y escuchar eventos en tu app.
- **[DiffUtils](DiffUtils)** - Herramienta para comparar dos objetos y ver qué campos cambiaron.
- **[PollingHelper](PollingHelper)** - Herramienta para realizar peticiones repetitivas a la API (Ej: preguntar cada 5s si algo se actualizó).
- **[CryptoUtils](CryptoUtils)** - Encriptación básica, base64, generación de UUIDs y firmas HMAC.
- **[CompressionUtils](CompressionUtils)** - Herramienta para comprimir strings y respuestas pesadas.

---

## 🔗 Enlaces Oficiales

- **[📦 Paquete NPM](https://www.npmjs.com/package/bytekit)**
- **[🐙 Repositorio en Github](https://github.com/sebamar88/bytekit)**
- **[📋 Reporte de Bugs (Issues)](https://github.com/sebamar88/bytekit/issues)**
- **[🚀 Ver Ejemplos de Implementación](https://github.com/sebamar88/bytekit/tree/main/examples)**

---

**💡 ¿Una duda no resuelta?** [Abre un issue](https://github.com/sebamar88/bytekit/issues) o consulta los [cientos de ejemplos pre-escritos](https://github.com/sebamar88/bytekit/tree/main/examples).
