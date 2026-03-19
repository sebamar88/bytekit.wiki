# Profiler

> **Category:** Utility | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`Profiler` is an advanced telemetry mechanism providing precise, high-resolution execution time metric measurements for your most vital functions. Bypassing generic crude `Date.now()` unreliable math, it strictly logs start-to-finish durations enabling you to identify deep invisible performance bottlenecks within logic effortlessly natively.
   
**🇪🇸 Español:**
`Profiler` es un mecanismo de telemetría avanzado que proporciona métricas (Mediciones) de tiempo de ejecución de alta resolución, súper precisas para tus funciones más pesadas. Evitando las matemáticas mediocres de usar `Date.now()` para registrar "Antes y Después", Profiler rastrea las duraciones de inicio a fin indicándote los cuellos de botella invisibles donde tu app tiene Lags lógicos sin esfuerzo físico nativo.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** En React, si algo tarda mucho, la pantalla se queda tildada un instante (bloqueas el Hilo Principal). Si intentas averiguar *dónde* está el retraso poniendo `Date.now()` al principio y al final de tu función, el reloj del JS Engine fallará perdiendo rastro de microsegundos vitales asíncronos en los cambios de tarea. Las opciones provistas `measureSync`, `measureAsync` y `Stopwatch` resuelven esta investigación de forma científica.

**EN:** Blocking inherently the JavaScript Main Render UI pipeline results generically into choppy frame-dropping screen halts natively. Investigating specifically *where* that bottleneck resides using pure `Date.now()` maths yields inaccurate timestamps losing precise asynchronous microsecond traces natively. Implementing explicit `measureSync` & `measureAsync` resolves structural scientific trace investigations implicitly.

---

## 🚀 Implementación / Implementation

### 1. El Cronómetro Manual / Explicit Stopwatches

**ES:** Usa el reloj manual para trazar un proceso inmenso y tomar notas de cuánto tardó cada subtarea en el camino.  
**EN:** Engage manual trackers analyzing colossal algorithmic journeys grabbing timestamps per sub-task executed natively.

```typescript
import { createStopwatch } from "bytekit";

const reloj = createStopwatch();

// Arrancamos el tiempo! (ES) / Timer starts implicitly natively! (EN)
reloj.start();

// Simulamos matemáticas complejas (ES)
for(let i=0; i<9999999; i++) { /* pesadilla matemática // maths */ }

// Chequear el lapso intermedio (ES) / Check lap timing implicitly (EN)
console.log(`Lleva procesando: ${reloj.getElapsedMs()} milisegundos`);

// Al finalizar todo, puedes pausar el reloj nativamente (ES/EN)
reloj.stop();
console.log(`TIEMPO FINAL TOTAL / ABSOLUTE TIME TOTAL: ${reloj.getElapsedMs()} ms`);
```

### 2. Envoltura de Métodos (Wrappers de Telemetría)

**ES:** El método recomendado: Simplemente envuelve esa función tuya que sospechas que tranca la aplicación. La librería se encarga de medirla y registrarla al terminar automáticamente.  
**EN:** The recommended standard pattern: Merely engulf arbitrarily that suspicious heavily constrained function recursively natively triggering metrics logging seamlessly inherently.

```typescript
import { measureAsync } from "bytekit";

// La sospechosa (ES) / The Suspicious Method constraint natively (EN)
async function procesarDatosGigantescos(fotosArray) {
   // ... Lógica inmensa comprimiendo imágenes (ES)
}

// Envuelves tu función (Métricas, Nombre Identificador, y Función Real).
// Wrap inherently yielding: (Diagnostic Array, Explicit Tracing Name, Actual Method).
const { result, durationMs } = await measureAsync("CompresorDeImagenes", async () => {
    return await procesarDatosGigantescos(variasFotos); 
});

// AHORA SABES CUANTO TARDÓ EXACTAMENTE EN MILISEGUNDOS REALES (ES)
// YOU NOW HOLD EXACT HIGH-PRECISION MEASUREMENTS MILISECONDS NATIVELY (EN)
console.log(`Logró comprimirlas en: ${durationMs} ms. Resultado listo.`);

// Ej: "Logró comprimirlas en 3491.5 ms"
```

---

## ⚡ Vinculación del Entorno / Best Metric Practices
**ES:** Una arquitectura "Senior" inyecta internamente este sistema conectándolo a tu sistema global de analíticas ([Ver el módulo Logger](Logger)), permitiendo avisarte si una API externa de tu proveedor comienza inesperadamente a demorar el triple de lo normal antes de que los usuarios se empiecen a quejar de lentitud misteriosa.
