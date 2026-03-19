# RequestDeduplicator

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`RequestDeduplicator` intercepts in-flight asynchronous operations targeting identical external endpoints, merging them elegantly into a single outgoing physical HTTP call. Rather than dispatching 10 simultaneous identical `fetch` requests when 10 components blindly mount on the screen asking for exactly the same JSON, it physically executes the very first one, queues the other 9 listening components, and automatically fans out the successful response array symmetrically precisely the moment the solo survivor arrives.
   
**🇪🇸 Español:**
`RequestDeduplicator` intercepta operaciones asíncronas idénticas (en vuelo) apuntando al mismo endpoint, fusionándolas elegantemente en una y solo una llamada HTTP física saliente. En vez de disparar 10 `fetch` al servidor porque tu app renderizó 10 componentes ciegos de UI en pantalla cargando el mismo Archivo, `RequestDeduplicator` ejecutará el 1ero genuinamente, listará los otros 9 en modo de espera esclavo, y distribuirá la misma respuesta simétricamente a todos cuando el viajero solitario llegue.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Especialmente útil en interfaces basadas en componentes reactivos modernos (React, Vue) donde la encapsulación fuerza a cada Widget visual (como `DolarValueHeader`, `DolarValueSidebar`) a hacer "fetch" de su propia data ciegamente sin hablar entre ellos al montarse, destrozando el límite de Tráfico (Rate Limits) del Backend por un evidente error de sincronización de Frontend en paralelo. 

**EN:** Especially vital in modern React/Vue applications where absolute component encapsulation forces dozens of disparate visual elements (Widgets) to fetch their required endpoints independently without talking, breaking REST Rate Limits by executing the exact parallel hit 15 times over overlapping.

---

## 🚀 Implementación / Implementation

### 1. Inicialización y Absorción / Setup & Intercepting Hits

**ES:** Creamos nuestro Deduplicador (Embudo) maestro.   
**EN:** Let's create our Master Deduplicator (Funnel).

```typescript
import { RequestDeduplicator } from "bytekit";

// Crea la instancia que interceptará el cuello de botella (ES / EN)
// Usually you'd set this up isolated beside the caching logic
const networkDeduplicator = new RequestDeduplicator();

// Este es el Widget "Lento y Caro" / "The expensive component call"
async function widgetLentoCargar() {

    // ES: "EXECUTE" envuelve la peticion, tomando una LLAVE única.
    // EN: "EXECUTE" wraps your ping logic, tracking a strict unique KEY.
    return networkDeduplicator.execute("UNIQUE_DOLAR_RATE_KEY", async () => {
         return await api.get("/financial/rates");
    });
}
```

### 2. El Caos Visual Demostrado / The Chaos Resolved
**ES:** 3 UI Widgets ciegos llaman simultáneamente a la Base de Datos. Puesto que no hablan entre ellos, envían de golpe 3 Requests. MIRA LO QUE PASA.
**EN:** 3 blind components mount up simultaneously hitting the DB logic blindly concurrently.

```typescript
// FRONTEND MONTA 3 VECES PARALELAS:
// FRONTEND MOUNTS 3 FIRES OBLIVIOUSLY:
Promise.all([
    widgetLentoCargar(), // Petición Real que SÍ SALE / Raw ping sent!
    widgetLentoCargar(), // IGNORADA! Espera a la Petición Real / Suspended 
    widgetLentoCargar()  // IGNORADA! Espera a la Petición Real / Suspended
]).then(results => {
    
    // Todos los componentes reciben un Objeto completo cada quien (ES)
    // All of the components receive deep exact full payloads (EN)
    console.log(results);
    
    // EL SERVIDOR BACKEND SOLO REGISTRÓ 1 SOLA VISITA (ES / EN)
    // REAL REST ENDPOINT MERELY LOGGED 1 TRAFFIC HIT!
});
```

---

## 🎓 La Arquitectura Backend / Architectural Core 

**ES:** Integrar esto al interior primitivo del [ApiClient](ApiClient) convierte a tus desarrollos Junior estáticos en Software Enterprise masivamente optimizado. Combinado con [RequestCache](RequestCache), **una arquitectura invencible** nace: Si 10 componentes se abren en paralelo, `Deduplicator` bloquea 9. Si el 1ero falla, `RetryPolicy` revive la red. Una hora después, si alguien clica de nuevo, `RequestCache` lo atiende sin usar red resolviendo el dato de inmediato.

**EN:** Embedding this deep down into Bytekit's own [ApiClient](ApiClient) elevates your statically crafted Junior components into heavily optimized Enterprise tier Software payloads. Merged next to [RequestCache](RequestCache), a flawless invulnerable architecture emerges: 10 blind components click concurrently -> `Deduplicator` drops 9. The final standing call loses WiFi edge -> `RetryPolicy` violently intercepts resends. An hour after successful mounting, checking back triggers `RequestCache` returning milliseconds later out of RAM bounds avoiding networking entirely.
