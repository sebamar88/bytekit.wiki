# 📦 RequestCache

> **EN:** HTTP-aware cache with TTL and **stale-while-revalidate** support. Keeps serving stale data while fresh data is being fetched in the background.
>
> **ES:** Caché orientado a HTTP con TTL y soporte de **stale-while-revalidate**. Sigue sirviendo datos desactualizados mientras se obtienen datos frescos en segundo plano.

---

## 📦 Import

```typescript
import { RequestCache } from "bytekit/request-cache";
// or | o también:
import { RequestCache } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const cache = new RequestCache(config?: CacheConfig);
```

### CacheConfig

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `ttl` | `number` | `300000` (5 min) | Time-to-live in milliseconds | Tiempo de vida en milisegundos |
| `staleWhileRevalidate` | `number` | `60000` (1 min) | Extra window to serve stale data | Ventana extra para servir datos obsoletos |
| `keyGenerator` | `(url: string, options?: Record<string, unknown>) => string` | *(url + sorted options)* | Custom cache key generator | Generador de clave de caché personalizado |

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `get` | `get<T>(url: string, opts?): T \| null` | Gets cached data (returns stale if within revalidate window) | Obtiene datos en caché (devuelve obsoletos si está en ventana de revalidación) |
| `set` | `set<T>(url: string, data: T, ttl?: number, opts?): void` | Stores response data | Almacena datos de respuesta |
| `isStale` | `isStale(url: string, opts?): boolean` | Checks if entry is expired but still within stale window | Verifica si la entrada expiró pero aún está en la ventana de obsolescencia |
| `invalidate` | `invalidate(url: string, opts?): void` | Removes a specific cache entry | Elimina una entrada de caché específica |
| `invalidatePattern` | `invalidatePattern(pattern: string): void` | Invalidates all entries matching a glob pattern | Invalida todas las entradas que coincidan con un patrón glob |
| `clear` | `clear(): void` | Clears all cache entries and resets stats | Limpia todas las entradas y reinicia estadísticas |
| `getStats` | `getStats(): CacheStats` | Returns hit/miss/size/hitRate statistics | Devuelve estadísticas de aciertos/fallos/tamaño/tasa |
| `getSize` | `getSize(): number` | Returns approximate total size in bytes | Devuelve el tamaño total aproximado en bytes |
| `prune` | `prune(): number` | Removes all fully expired entries, returns count pruned | Elimina todas las entradas totalmente expiradas, devuelve la cantidad |

### CacheStats

```typescript
interface CacheStats {
  hits: number;
  misses: number;
  size: number;     // Number of entries / Número de entradas
  hitRate: number;   // 0–1
}
```

---

## 🧠 How Stale-While-Revalidate Works / Cómo Funciona Stale-While-Revalidate

> **EN:** After the TTL expires, the data enters a "stale" period (controlled by `staleWhileRevalidate`). During this window, `get()` still returns the old data so your UI stays responsive, while you trigger a background refresh. Once the stale window also expires, `get()` returns `null`.
>
> **ES:** Después de que el TTL expira, los datos entran en un período "obsoleto" (controlado por `staleWhileRevalidate`). Durante esta ventana, `get()` aún devuelve los datos viejos para que tu UI permanezca receptiva, mientras disparas una recarga en segundo plano. Una vez que la ventana obsoleta también expira, `get()` devuelve `null`.

```
|←───── ttl ─────→|←── staleWhileRevalidate ──→|
|     FRESH        |          STALE              |  EXPIRED (null)
|   get() = data   |   get() = data (stale)     |  get() = null
|  isStale = false  |  isStale = true            |
```

---

## 💡 Examples / Ejemplos

### Basic Usage / Uso Básico

```typescript
import { RequestCache } from "bytekit/request-cache";

const cache = new RequestCache({
  ttl: 60_000,                // 1 minute fresh
  staleWhileRevalidate: 30_000, // 30 seconds stale window
});

// EN: Store a response
cache.set("/api/users", [{ id: 1, name: "Alice" }]);

// EN: Retrieve it
const users = cache.get<{ id: number; name: string }[]>("/api/users");
console.log(users); // [{ id: 1, name: "Alice" }]
```

### Stale-While-Revalidate Pattern / Patrón Stale-While-Revalidate

```typescript
async function fetchUsers() {
  const url = "/api/users";
  const cached = cache.get<User[]>(url);

  if (cached) {
    // EN: If data is stale, refresh in the background
    // ES: Si los datos están obsoletos, refrescar en segundo plano
    if (cache.isStale(url)) {
      refreshInBackground(url);
    }
    return cached; // Return immediately (fresh or stale)
  }

  // EN: No cache at all — must fetch
  // ES: Sin caché — hay que obtener datos
  const data = await fetch(url).then(r => r.json());
  cache.set(url, data);
  return data;
}

async function refreshInBackground(url: string) {
  const freshData = await fetch(url).then(r => r.json());
  cache.set(url, freshData);
}
```

### Cache with Options Key / Caché con Clave de Opciones

```typescript
// EN: Different options = different cache entries
// ES: Diferentes opciones = diferentes entradas de caché
cache.set("/api/users", adminUsers, undefined, { role: "admin" });
cache.set("/api/users", guestUsers, undefined, { role: "guest" });

const admins = cache.get("/api/users", { role: "admin" });
const guests = cache.get("/api/users", { role: "guest" });
```

### Invalidation / Invalidación

```typescript
// EN: Invalidate a single entry
cache.invalidate("/api/users/42");

// EN: Invalidate all user-related entries using a glob pattern
// ES: Invalidar todas las entradas relacionadas con usuarios usando un patrón glob
cache.invalidatePattern("/api/users/*");
```

### Pruning Expired Entries / Limpiar Entradas Expiradas

```typescript
// EN: Remove all entries past their stale window
// ES: Eliminar todas las entradas que superaron su ventana de obsolescencia
const removedCount = cache.prune();
console.log(`Pruned ${removedCount} expired entries`);
```

### Monitoring / Monitoreo

```typescript
const stats = cache.getStats();
console.log(`Hit rate: ${(stats.hitRate * 100).toFixed(1)}%`);
console.log(`Cache entries: ${stats.size}`);
console.log(`Approx size: ${cache.getSize()} bytes`);
```

### Custom Key Generator / Generador de Claves Personalizado

```typescript
const cache = new RequestCache({
  keyGenerator: (url, options) => {
    // EN: Include only specific options in the cache key
    // ES: Incluir solo opciones específicas en la clave de caché
    const locale = (options as any)?.locale ?? "en";
    return `${url}:${locale}`;
  },
});
```

---

## 🔗 See Also / Véase También

- [[CacheManager]] — General-purpose multi-tier cache / Caché multi-nivel de propósito general
- [[RequestDeduplicator]] — Deduplicate concurrent identical requests / Deduplicar solicitudes idénticas concurrentes
- [[ApiClient]] — HTTP client that can leverage request caching / Cliente HTTP que puede aprovechar el caché de solicitudes
