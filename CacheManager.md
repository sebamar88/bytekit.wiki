# 🗃️ CacheManager

> **EN:** Multi-tier cache with in-memory LRU and optional localStorage persistence. Isomorphic — works in Node.js and browsers.
>
> **ES:** Caché multi-nivel con LRU en memoria y persistencia opcional en localStorage. Isomórfico — funciona en Node.js y navegadores.

---

## 📦 Import

```typescript
import { CacheManager, createCacheManager } from "bytekit/cache-manager";
// or | o también:
import { CacheManager, createCacheManager } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const cache = new CacheManager(options?: CacheManagerOptions);
// or use the factory | o usa la factoría:
const cache = createCacheManager(options?: CacheManagerOptions);
```

### CacheManagerOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `defaultTTL` | `number` | `Infinity` | Default time-to-live in milliseconds | Tiempo de vida por defecto en milisegundos |
| `maxMemorySize` | `number` | `100` | Max entries in memory cache (LRU eviction) | Máximo de entradas en caché de memoria (desalojo LRU) |
| `enableLocalStorage` | `boolean` | `false` | Enable localStorage as second tier | Habilitar localStorage como segundo nivel |
| `enableIndexedDB` | `boolean` | `false` | Reserved for future IndexedDB support | Reservado para soporte futuro de IndexedDB |

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `set` | `set(key: string, value: T, ttl?: number): void` | Stores a value with optional TTL (ms) | Almacena un valor con TTL opcional (ms) |
| `get` | `get(key: string): T \| null` | Retrieves a value (checks memory → localStorage) | Obtiene un valor (revisa memoria → localStorage) |
| `has` | `has(key: string): boolean` | Checks if a key exists and is not expired | Verifica si una clave existe y no ha expirado |
| `delete` | `delete(key: string): void` | Removes a specific key from all tiers | Elimina una clave específica de todos los niveles |
| `clear` | `clear(): void` | Clears all cached data | Limpia todos los datos en caché |
| `getStats` | `getStats(): CacheStatistics` | Returns hit/miss/size statistics | Devuelve estadísticas de aciertos/fallos/tamaño |
| `getOrCompute` | `getOrCompute(key: string, compute: () => Promise<T>, ttl?: number): Promise<T>` | Gets cached value or computes and caches it | Obtiene valor en caché o lo calcula y almacena |
| `clearPattern` | `clearPattern(pattern: string): Promise<void>` | Clears entries matching a pattern | Limpia entradas que coincidan con un patrón |

### CacheStatistics

```typescript
interface CacheStatistics {
  hits: number;    // Successful cache reads / Lecturas exitosas del caché
  misses: number;  // Cache misses / Fallos de caché
  size: number;    // Current number of entries / Número actual de entradas
  hitRate: number; // hits / (hits + misses), 0–1 / Tasa de aciertos, 0–1
}
```

---

## 🧠 How It Works / Cómo Funciona

> **EN:** CacheManager uses a two-tier strategy. The **memory tier** (Map-based with LRU eviction) serves as the fast primary cache. When `enableLocalStorage` is true, data is also persisted to **localStorage** as a backup tier. On `get()`, memory is checked first; if the entry is missing but exists in localStorage, it is promoted back to memory.
>
> **ES:** CacheManager usa una estrategia de dos niveles. El **nivel de memoria** (basado en Map con desalojo LRU) sirve como caché primario rápido. Cuando `enableLocalStorage` es true, los datos también se persisten en **localStorage** como nivel de respaldo. En `get()`, se revisa la memoria primero; si la entrada falta pero existe en localStorage, se promueve de vuelta a memoria.

```
┌──────────────────┐     miss     ┌───────────────────┐
│   Memory Cache   │ ──────────▶  │  localStorage     │
│   (LRU, fast)    │              │  (persistent)     │
│                  │  ◀────────── │                   │
└──────────────────┘   promote    └───────────────────┘
```

---

## 💡 Examples / Ejemplos

### Basic Usage / Uso Básico

```typescript
import { createCacheManager } from "bytekit/cache-manager";

const cache = createCacheManager<string>({
  defaultTTL: 60_000,  // 1 minute
  maxMemorySize: 50,
});

cache.set("greeting", "Hello, World!");
console.log(cache.get("greeting")); // "Hello, World!"
console.log(cache.has("greeting")); // true

cache.delete("greeting");
console.log(cache.get("greeting")); // null
```

### TTL (Time-To-Live)

```typescript
const cache = createCacheManager<number>();

// EN: This entry expires after 5 seconds
// ES: Esta entrada expira después de 5 segundos
cache.set("counter", 42, 5000);

console.log(cache.get("counter")); // 42
// ... after 5 seconds / ... después de 5 segundos
console.log(cache.get("counter")); // null
```

### With localStorage Persistence / Con Persistencia en localStorage

```typescript
const cache = createCacheManager<{ token: string }>({
  enableLocalStorage: true,
  defaultTTL: 3600_000, // 1 hour
});

// EN: Stored in memory AND localStorage — survives page refresh
// ES: Almacenado en memoria Y localStorage — sobrevive al recargar la página
cache.set("session", { token: "abc123" });
```

### getOrCompute Pattern / Patrón getOrCompute

```typescript
// EN: Fetch user only if not cached — avoids redundant API calls
// ES: Obtiene usuario solo si no está en caché — evita llamadas API redundantes
const user = await cache.getOrCompute("user:42", async () => {
  const res = await fetch("https://api.example.com/users/42");
  return res.json();
}, 300_000); // Cache for 5 minutes / Caché por 5 minutos
```

### Monitoring Stats / Monitorear Estadísticas

```typescript
const stats = cache.getStats();

console.log(`Hits: ${stats.hits}`);
console.log(`Misses: ${stats.misses}`);
console.log(`Size: ${stats.size}`);
console.log(`Hit Rate: ${(stats.hitRate * 100).toFixed(1)}%`);
// e.g., Hits: 87, Misses: 13, Size: 42, Hit Rate: 87.0%
```

### LRU Eviction / Desalojo LRU

```typescript
// EN: When memory reaches maxMemorySize, the oldest entry is evicted
// ES: Cuando la memoria alcanza maxMemorySize, la entrada más antigua se desaloja
const cache = createCacheManager<string>({ maxMemorySize: 3 });

cache.set("a", "1");
cache.set("b", "2");
cache.set("c", "3");
cache.set("d", "4"); // "a" is evicted / "a" es desalojado

console.log(cache.get("a")); // null
console.log(cache.get("d")); // "4"
```

---

## 🔗 See Also / Véase También

- [[RequestCache]] — HTTP-specific cache with stale-while-revalidate / Caché específico para HTTP con stale-while-revalidate
- [[StorageManager]] — Simple localStorage/sessionStorage wrapper with TTL / Wrapper simple de localStorage/sessionStorage con TTL
- [[ApiClient]] — HTTP client that can leverage caching utilities / Cliente HTTP que puede aprovechar utilidades de caché
