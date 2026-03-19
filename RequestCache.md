# RequestCache

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`RequestCache` prevents redundant outgoing API calls by keeping track of the identical responses you’ve successfully completed. If exactly the same parameters hit exactly the same endpoint within an active "time-to-live" (TTL) window, `RequestCache` instantly returns the cached data rather than launching another real HTTP request.
   
**🇪🇸 Español:**
`RequestCache` evita peticiones salientes redundantes a la API al mantener un registro de las respuestas idénticas completadas con éxito. Si envías los mismos parámetros al mismo endpoint dentro de una ventana de tiempo (TTL) activa, `RequestCache` devuelve al instante los datos locales (en memoria caché) en vez de lanzar otra petición HTTP real.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Ideal para acelerar catálogos que no cambian en segundos o minutos (ej: lista de países en un formulario, monedas, o configuración del usuario), ahorrando cuota, datos móviles del cliente, y mejorando masivamente el rendimiento visual (cero tiempos de carga).

**EN:** Ideal for accelerating static content fetches like country lists in forms, currencies, or user configurations, saving quote caps, client mobile data, and massively improving visual performance (zero load times).

---

## 🚀 Implementación / Implementation

### 1. Inicialización de la Caché / Cache Initialization
**ES:** Crea y configura cuánto tiempo debe "vivir" en caché una respuesta después de su primera llamada (TTL).  
**EN:** Create it and set how long a response should "live" in the cache after the first call (TTL).

```typescript
import { RequestCache } from "bytekit";

// Instancia global: 60,000 milisegundos = 1 minuto / Instance: 60 seconds
const productCache = new RequestCache({ 
    ttlMs: 60000 
});
```

### 2. Uso con Promesas asíncronas / Usage with Promises

**ES:** Utilizamos el método `getOrFetch()` para envolver la función que hace la verdadera solicitud HTTP.  
**EN:** We use `getOrFetch()` to wrap the actual function executing the real HTTP call.

```typescript
async function cargarCatalogo() {
    // Definimos una "llave" única para identificar ESTA solicitud exacta (ES)
    // We define a unique "key" to identify THIS exact request (EN)
    const uniqueKey = "CATALOG_GET_ALL";

    try {
        const productos = await productCache.getOrFetch(uniqueKey, async () => {
            // Esta función "cara" SOLO se ejecutará si la caché no tiene 
            // la respuesta activa aún.
            // This "expensive" function will ONLY run if cache misses.
            console.log("Cargando desde el Servidor (Red)...");
            return await api.get("/catalog");
        });

        console.log("Catálogo obtenido: ", productos);
    } catch (err) {
        console.error("Algo falló", err);
    }
}
```

### 3. Invalidación / Invalidation
**ES:** A veces el usuario edita o borra el catálogo, y sabes con total seguridad que la caché vieja ya no sirve.  
**EN:** Sometimes users edit or delete catalog items, so you know the cached data is now stale.

```typescript
// Forzar el borrado de la llave (ES) / Clear key specifically (EN)
productCache.clear("CATALOG_GET_ALL");

// Limpiar toda la caché por completo (ES) / Nuke entire cache (EN)
productCache.clearAll();
```

---

## 🎓 El Secreto Profesional de RequestCache

**ES:** Si llamas a `cargarCatalogo()` 100 veces seguidas por error, este módulo atrapará las 99 y solo dejará pasar **UNA**. Combínalo con [RequestDeduplicator](RequestDeduplicator) para una aplicación virtualmente inquebrantable a nivel de tráfico HTTP.  
**EN:** If you accidentally trigger `loadCatalog()` 100 consecutive times, this module catches 99 and only effectively fires **ONE**. Pair it with [RequestDeduplicator](RequestDeduplicator) for an ultra-resilient app.
