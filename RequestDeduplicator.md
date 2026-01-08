# RequestDeduplicator

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

`RequestDeduplicator` es una clase utilitaria diseñada para evitar que múltiples
componentes hagan la misma petición HTTP al mismo tiempo. Si ya existe una
petición "en vuelo" con la misma clave, se reutiliza la promesa original en
lugar de lanzar una nueva llamada. Esto minimiza el tráfico redundante y
asegura que todos los consumidores compartan la misma respuesta.

## ¿Qué hace?

- **Deduplicación de peticiones en vuelo**. Cuando llamas a `execute` con la
  misma URL y opciones que una llamada anterior que aún no terminó, la
  instancia retorna la misma `Promise` para ambos consumidores【379854245244525†L30-L43】. Una vez que la
  promesa se resuelve o rechaza, se elimina del mapa interno【379854245244525†L45-L60】.
- **Seguimiento de estadísticas**. Puedes obtener cuántas peticiones se han
  deduplicado y el total de ejecuciones mediante `getStats()`【379854245244525†L64-L75】. También puedes
  resetear estas estadísticas con `resetStats()`【379854245244525†L85-L90】.
- **Peticiones en vuelo**. `getInFlightCount()` devuelve cuántas peticiones
  siguen pendientes en ese momento【379854245244525†L79-L83】.
- **Limpieza**. Con `clear()` eliminas todas las promesas en vuelo y
  reinicias las estadísticas【379854245244525†L85-L90】.
- **Claves personalizadas**. Por defecto, la clave es la URL y un string
  ordenado de las opciones (query params)【379854245244525†L100-L112】, pero puedes pasar un
  `keyGenerator` en el constructor para definir tu propia lógica de
  deduplicación (por ejemplo, ignorar ciertos parámetros).

## API

```ts
class RequestDeduplicator {
  constructor(config?: { keyGenerator?: (url: string, options?: Record<string, unknown>) => string });

  async execute<T>(url: string, fn: () => Promise<T>, options?: Record<string, unknown>): Promise<T>;
  getStats(): { deduplicated: number; total: number; deduplicationRate: number };
  getInFlightCount(): number;
  clear(): void;
  resetStats(): void;
}
```

### `new RequestDeduplicator([config])`

Crea una nueva instancia. Puedes pasar un `keyGenerator` opcional que reciba
`url` y `options` y devuelva un string. Dos peticiones con la misma clave se
consideran duplicadas.

### `execute(url, fn, [options])`

- **url**: la URL o identificador de la petición.
- **fn**: una función que devuelve una `Promise<T>`. Sólo se ejecuta la
  primera vez que se llama con una clave; las llamadas duplicadas reciben
  la misma promesa【614260958500236†L4-L20】.
- **options**: parámetros adicionales (por ejemplo, query params) que se usan
  para generar la clave.

Devuelve la `Promise` resultante. Si la función arroja un error, todas
las llamadas duplicadas recibirán la misma excepción【614260958500236†L42-L65】.

### `getStats()`

Devuelve un objeto con tres propiedades: `deduplicated`, `total` y
`deduplicationRate` (la proporción de deduplicadas sobre el total)【614260958500236†L67-L82】.

### `getInFlightCount()`

Devuelve el número de peticiones que todavía están pendientes【614260958500236†L84-L97】.

### `clear()`

Elimina todas las peticiones en vuelo y reinicia las estadísticas.

### `resetStats()`

Reinicia sólo las estadísticas sin afectar las peticiones en curso.

## Ejemplos de uso

### Peticiones duplicadas

```ts
const dedup = new RequestDeduplicator();
let callCount = 0;
const fn = async () => {
  callCount++;
  return { id: 1 };
};

const [result1, result2] = await Promise.all([
  dedup.execute("/users/1", fn),
  dedup.execute("/users/1", fn),
]);
console.log(callCount); // 1
console.log(result1);   // { id: 1 }
console.log(result2);   // { id: 1 }
```

En este ejemplo, la función `fn` sólo se ejecuta una vez a pesar de
invocarse dos veces con la misma URL【614260958500236†L4-L20】.

### Peticiones diferentes

```ts
const dedup = new RequestDeduplicator();
let callCount = 0;
const fn = async () => {
  callCount++;
  return { id: callCount };
};
const [result1, result2] = await Promise.all([
  dedup.execute("/users/1", fn),
  dedup.execute("/users/2", fn),
]);
console.log(callCount); // 2
console.log(result1);   // { id: 1 }
console.log(result2);   // { id: 2 }
```

Como las URLs son distintas, se ejecuta la función dos veces【614260958500236†L23-L40】.

### Generador de claves personalizado

```ts
const dedup = new RequestDeduplicator({
  keyGenerator: (url, options) => {
    // Solo se deduplica por URL, ignora las opciones
    return url;
  },
});

let callCount = 0;
const fn = async () => {
  callCount++;
  return { id: callCount };
};
const [result1, result2] = await Promise.all([
  dedup.execute("/users", fn, { page: 1 }),
  dedup.execute("/users", fn, { page: 2 }),
]);
console.log(callCount); // 1
```

Aquí, aunque se pasan opciones distintas, ambas llamadas se consideran
iguales gracias al generador de claves personalizado【614260958500236†L99-L120】.

## Consejos y buenas prácticas

- Usa `RequestDeduplicator` en servicios donde la misma URL pueda ser
  solicitada en paralelo por múltiples componentes (por ejemplo, en
  fetchers globales o en caches). Así evitas cargar al servidor con
  peticiones redundantes.
- Si tus peticiones dependen de parámetros que no deberían deduplicar (como
  timestamps o IDs de autenticación), define un `keyGenerator` que ignore
  esos campos.
- Después de que las peticiones se resuelvan, considera llamar a `clear()` si
  no quieres que se acumulen estadísticas antiguas.

¿Encontraste un error o tienes una sugerencia? ¡[Abre un issue](https://github.com/sebamar88/bytekit/issues) o contribuye al proyecto!
