# CacheManager

> **Category:** Utility | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`CacheManager` creates a robust, multi-tier, in-memory cache system tailored for your Frontend or Backend Node applications. Unlike the simple `RequestCache` (which only caches raw HTTP outcomes), `CacheManager` can store deeply nested objects, user sessions, temporary math computations, or any arbitrary data type with a strict eviction strategy like Least-Recently-Used (LRU) and individual Time-To-Live (TTL) tracking.
   
**🇪🇸 Español:**
`CacheManager` crea un sistema robusto de caché multi-nivel en memoria diseñado para tus aplicaciones de Frontend o Node backend. A diferencia del `RequestCache` sencillo (que solo almacena resultados HTTP brutos), `CacheManager` te permite almacenar objetos profundamente anidados, cálculos matemáticos pesados temporales, o cualquier tipo arbitrario de dato, implementando una estrategia LRU (el menos recientemente usado se borra) y un rastreo individual por tiempo de expiración (TTL).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Si tu app realiza sumatorias complejas sobre listas de 10,000 elementos, o renderizas un Dashboard que requiere juntar los datos de 5 colecciones que cambian 1 vez por día, no las recalcules cada vez que el usuario haga Scroll. Guárdalas en Memoria. Y mejor aún, no tienes que preocuparte de "quedarte sin RAM" en el cliente, gracias al algoritmo de Auto-Limpieza LRU.

**EN:** If your app runs complex aggregations over 10,000 items, or renders a Dashboard combining 5 collections that naturally update once a day, never re-calculate on every user scroll. Store them efficiently in Memory. You won't have to worry about "OOM" (Out of Memory) crashes on the client, thanks to the automatic LRU self-cleaning algorithm discarding unused entries.

---

## 🚀 Implementación / Implementation

### 1. Inicialización y Reglas / Initialization & Rules
**ES:** Definimos las reglas de tu caché. ¿Cuántas cosas puedes almacenar máximo, y cuánto vive típicamente una de ellas?  
**EN:** Define your cache guidelines. How many maximum items, and what's the baseline survival time for an element?

```typescript
import { CacheManager } from "bytekit";

// ES: Un caché para guardar Datos Demográficos. 
// Nunca crecerá más allá de 500 ítems (para salvar memoria).
// Su tiempo global de expiración por defecto es de 5 minutos (300000ms).
const demograficosCache = new CacheManager({
    maxSize: 500,         // Limite LRU (EN: LRU Maximum Keys)
    defaultTtl: 300000    // Tiempo Base de vida en Milisegundos (EN: Ms Baseline TTL)
});
```

### 2. Guardando y Recuperando Datos / Setting and Getting

**ES:** Guarda objetos masivos tipados, y revísalos más tarde.  
**EN:** Store massive typed objects safely, and retrieve them later.

```typescript
// La función original súper lenta / The super slow computing function:
const calculoInmenso = { poblacionTotal: 8493021, ciudad: "Bogotá", densa: true };

// ES: Guardamos y Tipamos.
// EN: We set and strictly type it.
demograficosCache.set("bogota-estadistica", calculoInmenso);


// Un componente montándose más tarde en la app (ES)
// A brand new component mounting later (EN)
const guardado = demograficosCache.get<{ poblacionTotal: number }>("bogota-estadistica");

if (guardado) {
    console.log(`¡Encontrado en Caché en 0 ms! : ${guardado.poblacionTotal}`);
} else {
    // Si la consola arroja que esto se ejecuta, es porque 
    // pasaron 5 minutos y se auto-eliminó, o porque 
    // superamos las 500 Keys y fue purgado por desuso.
    console.log("Datos viejos o expirados. Debes re-calcular.");
}
```

### 3. Expiración Individual (TTL Override)
**ES:** ¿Algunos datos deben morir súper rápido de forma especial? Envíalos y pisa el tiempo por defecto indicando milisegundos en el tercer parámetro.  
**EN:** Do certain critical numbers need to die incredibly fast? Send them and override the global baseline by adding milliseconds gracefully to the third argument.

```typescript
const liveBitcoinPrice = 85002;

// CACHÉ EXPLOSIVO MÁXIMO 2 SEGUNDOS DE VIDA (2000ms)
// MAX 2-SECOND LIFE EXPECTANCY EXPLOSIVE CACHE
demograficosCache.set("btc-usd-price", liveBitcoinPrice, 2000); 
```

### 4. Borrado Inteligente / Smart Cleanup

```typescript
// Destruye una clave inmediatamente (ES)
demograficosCache.delete("btc-usd-price");

// Comprueba cuántos elementos Válidos tienes ahora mismo ocupando memoria (ES/EN)
console.log(demograficosCache.size()); 

// Botón rojo: destruye TODOS los elementos dentro de este contexto de caché.
demograficosCache.clear();
```

---

## ⚡ Automatizado en la Arquitectura de Estado
**¿Tu app de React usa Context o Pinia/Vuex?** Instanciar un solo `CacheManager` e inyectarlo en tu manejador de estado te ofrece persistencia veloz como la luz entre re-renderizados sin necesidad de recurrir a bases de datos en navegador que usan escrituras a disco duras (`IndexedDB` o `LocalStorage`). Esto es puramente variable de Memoria. Volará de rápido.
