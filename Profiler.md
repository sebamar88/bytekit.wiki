# Profiler

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

##### Clase `Profiler`

La clase `Profiler` es una solución sencilla para medir tiempos de ejecución mediante etiquetas. Puedes iniciar y finalizar secciones de código y, al finalizar, obtener un resumen de todas las mediciones realizadas.

### Características

- **Mediciones etiquetadas**: `start(label)` inicia una medición con la etiqueta indicada y devuelve una función que puedes invocar para detenerla. También puedes llamar a `end(label)` para terminar la última medición con esa etiqueta【503156986249420†L0-L18】.
- **Alta precisión**: utiliza `performance.now()` para calcular la diferencia de tiempo con precisión de milisegundos y microsegundos【503156986249420†L0-L18】.
- **Resumen agregado**: `summary()` devuelve un array de objetos con la etiqueta, el número de ejecuciones, la duración total y la media. Ideal para imprimir con `console.table`【503156986249420†L0-L18】.
- **Agrupación de mediciones**: si repites una etiqueta, el profiler acumula las duraciones para darte estadísticas útiles (suma total y promedio).

### Uso básico

```ts
import { Profiler } from "bytekit";

// crea una instancia del profiler
const profiler = new Profiler();

// mide una operación etiquetada
const finish = profiler.start("carga de datos");
// … código a medir …
finish();

// también puedes iniciar y finalizar con end()
profiler.start("renderizado");
// … código …
profiler.end("renderizado");

// al final obtén el resumen
console.table(profiler.summary());
```

## Utilidades de temporización (`debug.ts`)

Además de `Profiler`, Bytekit proporciona funciones para medir tiempos de manera granular y con integración opcional con el logger.

### `createStopwatch(options)`

Crea un cronómetro que registra el tiempo transcurrido desde su creación y ofrece métodos para detenerlo y registrar el resultado. Devuelve un objeto con:

- `elapsed()` – devuelve el tiempo transcurrido en milisegundos hasta el momento de la llamada.
- `stop()` – devuelve la duración total y detiene el cronómetro, evitando mediciones posteriores.
- `log(context?)` – si pasas un `logger` y `namespace` en las opciones, registra la duración automáticamente utilizando el logger【694088459511938†L71-L84】.

Opciones (`StopwatchOptions`) incluyen:

- `label`: etiqueta para el log.
- `logger`: instancia de `Logger` para registrar la medición.
- `precision`: número de decimales a mostrar (por defecto 2).
- `autoLog`: si es `true`, la medición se registrará al detenerse.
- `namespace`: cadena que se añadirá al namespace del logger para agrupar las mediciones.

Ejemplo:

```ts
const stopwatch = createStopwatch({ label: "procesamiento", logger });
doWork();
stopwatch.stop(); // devuelve la duración
stopwatch.log({ id: 123 }); // registra con contexto adicional
```

### `withTiming(label, fn, options)`

Ejecuta la función `fn` y devuelve su resultado, midiendo el tiempo de ejecución. Si proporcionas un `logger`, registra la duración de manera automática【694088459511938†L71-L84】. La función admite tanto funciones sincrónicas como asíncronas. La precisión y el namespace pueden configurarse mediante las opciones.

```ts
const result = await withTiming("consulta API", () => fetchUser(userId), { logger, precision: 1 });
```

### `measureSync` y `measureAsync`

Devuelven un objeto con el resultado de la función y la duración en milisegundos. `measureSync` sirve para funciones sincrónicas, mientras que `measureAsync` sirve para promesas o funciones `async`【694088459511938†L104-L126】.

```ts
const { result, ms } = measureSync("suma rápida", () => 1 + 1);
const { result: users, ms: duration } = await measureAsync("carga usuarios", () => fetchUsers());
```

### `captureDebug`

Función auxiliar que ejecuta `fn`, mide el tiempo y devuelve `{ result, ms }` sin realizar logs【694088459511938†L129-L138】. Útil para medir en pruebas o cuando no se quiere contaminar los logs.

## Ejemplo completo

El siguiente fragmento combina las utilidades anteriores para medir tanto tareas sincrónicas como asíncronas y registrar automáticamente las mediciones con un logger:

```ts
import { createLogger } from "bytekit";
import { createStopwatch, withTiming, measureAsync, Profiler } from "bytekit";

// crea un logger con namespace y nivel
const logger = createLogger({ namespace: "app:perf", level: "info" });

// mide una operación sincrónica
const watch = createStopwatch({ label: "cálculo", logger, autoLog: true });
realizaCalculoIntensivo();
watch.stop(); // auto-log activado

// mide una llamada asíncrona
await withTiming("api", () => fetchDatos(), { logger, namespace: "app:api" });

// mide y obtiene resultado + duración sin log automático
const { result, ms } = await measureAsync("sleep", () => new Promise(r => setTimeout(() => r("ok"), 500)));

// usa el profiler para múltiples secciones y resume
const profiler = new Profiler();
const finishCarga = profiler.start("carga");
await cargarDatos();
finishCarga();
profiler.start("transformación");
transformaDatos();
profiler.end("transformación");
console.table(profiler.summary());
```

En el ejemplo, el cronómetro se detiene y registra automáticamente gracias a `autoLog`, mientras que `withTiming` genera un log con la etiqueta y la duración. El `Profiler` acumula las mediciones por etiqueta y luego imprime un resumen tabular【411963301443954†L1739-L1755】.

## Buenas prácticas y consejos

- Usa `Profiler` cuando necesites medir muchas secciones de código con etiquetas repetidas y obtener un resumen agregado.
- Prefiere `createStopwatch` y `withTiming` para mediciones puntuales y cuando quieras integrar la duración en los logs de la aplicación.
- Pasa una instancia de `Logger` y `namespace` para que las mediciones aparezcan integradas en el mismo espacio de nombres y nivel de log.
- Ajusta el parámetro `precision` según la magnitud esperada de tus tareas; para tareas largas bastan 0 o 1 decimales.
- Evita activar `autoLog` si vas a llamar a `stop()` repetidas veces; el cronómetro se invalida después de detenerse.
- En entornos Node y navegador, las utilidades usan `performance.now()` o `Date.now()` dependiendo de la disponibilidad, asegurando alta resolución sin necesidad de dependencias externas.

## Importación

Puedes importar todas las utilidades desde la raíz de Bytekit o desde sus submódulos:

```ts
import { Profiler, createStopwatch, withTiming, measureSync, measureAsync, captureDebug } from "bytekit";
```

o bien:

```ts
import { Profiler } from "bytekit/profiler";
import { createStopwatch, withTiming } from "bytekit/utils/core/debug";
```

---

Con estas herramientas tendrás un sistema de medición robusto y flexible para optimizar el rendimiento de tus aplicaciones. Explota la combinación de `Logger` y `Profiler` para obtener visibilidad en tiempo real de los tiempos de ejecución y detectar fácilmente puntos de mejora.