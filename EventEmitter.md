# 📡 EventEmitter

> **EN:** A typed, framework-agnostic pub/sub event system. Works in Node.js 18+ and modern browsers.
>
> **ES:** Un sistema de eventos pub/sub tipado e independiente de frameworks. Funciona en Node.js 18+ y navegadores modernos.

---

## ¿Por qué EventEmitter? / Why EventEmitter?

**ES:** La comunicación entre módulos desacoplados necesita un bus de eventos confiable. `EventEmitter<T>` te da tipado estricto sobre los eventos que emites y escuchas, previene errores en tiempo de compilación y ofrece utilidades como `waitFor`, `once`, y conteo de listeners.

**EN:** Communication between decoupled modules needs a reliable event bus. `EventEmitter<T>` gives you strict typing over the events you emit and listen to, catches errors at compile time, and offers utilities like `waitFor`, `once`, and listener counting.

---

## 📦 Import

```typescript
import { EventEmitter, createEventEmitter } from "bytekit/event-emitter";
// or from the barrel | o desde el barrel:
import { EventEmitter, createEventEmitter } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const emitter = new EventEmitter<MyEvents>(options?: EventEmitterOptions);
// or use the factory | o usa la factoría:
const emitter = createEventEmitter<MyEvents>(options?: EventEmitterOptions);
```

### EventEmitterOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `maxListeners` | `number` | `10` | Max listeners per event before warning | Máximo de listeners por evento antes de advertencia |
| `captureRejections` | `boolean` | `false` | Route async errors to the error handler instead of throwing | Redirige errores async al handler de errores en vez de lanzarlos |

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Returns | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `on` | `on<K>(event: K, listener: EventListener<Events[K]>)` | `this` | Register a persistent event listener | Registra un listener de evento persistente |
| `once` | `once<K>(event: K, listener: EventListener<Events[K]>)` | `this` | Register a one-time listener (auto-removes after first call) | Registra un listener de una sola ejecución (se remueve tras la primera llamada) |
| `off` | `off<K>(event: K, listener: EventListener<Events[K]>)` | `this` | Remove a specific event listener | Remueve un listener específico de un evento |
| `emit` | `emit<K>(event: K, data: Events[K])` | `Promise<boolean>` | Emit event to all listeners; returns `true` if handlers existed | Emite evento a todos los listeners; retorna `true` si existían handlers |
| `emitSync` | `emitSync<K>(event: K, data: Events[K])` | `boolean` | Emit event synchronously | Emite evento de forma síncrona |
| `removeAllListeners` | `removeAllListeners<K>(event?: K)` | `this` | Remove all listeners for an event (or all events if omitted) | Remueve todos los listeners de un evento (o de todos si se omite) |
| `listenerCount` | `listenerCount<K>(event: K)` | `number` | Get the number of listeners for an event | Obtiene el número de listeners de un evento |
| `eventNames` | `eventNames()` | `(keyof Events)[]` | Get all event names with registered listeners | Obtiene los nombres de todos los eventos con listeners registrados |
| `getListeners` | `getListeners<K>(event: K)` | `EventListener<Events[K]>[]` | Get all listener functions for an event | Obtiene todas las funciones listener de un evento |
| `setMaxListeners` | `setMaxListeners(n: number)` | `this` | Override the max listener limit | Sobreescribe el límite máximo de listeners |
| `getMaxListeners` | `getMaxListeners()` | `number` | Get current max listener limit | Obtiene el límite máximo actual de listeners |
| `onError` | `onError(listener: EventListenerWithError)` | `this` | Register an error handler (used when `captureRejections` is `true`) | Registra un handler de errores (se usa cuando `captureRejections` es `true`) |

### Types / Tipos

```typescript
type EventListener<T = unknown> = (data: T) => void | Promise<void>;

type EventListenerWithError<T = unknown> = (
  data: T,
  error?: Error
) => void | Promise<void>;
```

---

## 🧠 How It Works / Cómo Funciona

> **EN:** `EventEmitter` stores listeners in a `Map<string, Set<EventListener>>`. When you call `emit()`, it iterates over the set and invokes each handler. `once` wraps the listener so it auto-removes after the first invocation. If `captureRejections` is `true`, async errors are routed to the `onError` handlers instead of throwing.
>
> **ES:** `EventEmitter` almacena los listeners en un `Map<string, Set<EventListener>>`. Cuando llamas `emit()`, itera sobre el set e invoca cada handler. `once` envuelve el listener para que se auto-remueva tras la primera invocación. Si `captureRejections` es `true`, los errores async se redirigen a los handlers de `onError` en vez de lanzarse.

```
┌─────────────────────────────────┐
│        EventEmitter<T>          │
│                                 │
│  eventMap: Map<K, Set<Fn>>      │
│  onceMap:  Map<K, Set<Fn>>      │
│                                 │
│  emit("login", user)            │
│    ├── handler1(user)           │
│    ├── handler2(user)           │
│    └── onceHandler(user) ──✕    │
└─────────────────────────────────┘
```

---

## 💡 Examples / Ejemplos

### Define Typed Events / Definir Eventos Tipados

```typescript
import { EventEmitter } from "bytekit/event-emitter";

// EN: Define the shape of your events
// ES: Define la forma de tus eventos
interface AppEvents {
  login:  { userId: string; timestamp: number };
  logout: { userId: string };
  error:  { code: number; message: string };
}

const bus = new EventEmitter<AppEvents>();
```

### on / off — Subscribe & Unsubscribe

```typescript
// EN: Register a listener for "login"
// ES: Registra un listener para "login"
const handler = (data: AppEvents["login"]) => {
  console.log(`User ${data.userId} logged in at ${data.timestamp}`);
};

bus.on("login", handler);

// EN: Later, unsubscribe
// ES: Después, desuscribirse
bus.off("login", handler);
```

### once — One-Time Listener

```typescript
// EN: This handler runs only once
// ES: Este handler se ejecuta solo una vez
bus.once("logout", (data) => {
  console.log(`Goodbye, user ${data.userId}!`);
});

await bus.emit("logout", { userId: "u-42" }); // ✅ fires
await bus.emit("logout", { userId: "u-42" }); // ❌ no-op, already removed
```

### emit — Fire Events

```typescript
// EN: Async emit — awaits all handlers, returns true if listeners existed
// ES: Emit async — espera todos los handlers, retorna true si existían listeners
const hadListeners = await bus.emit("login", {
  userId: "u-42",
  timestamp: Date.now(),
});

console.log(hadListeners); // true

// EN: Sync emit — does not await promises
// ES: Emit sincrónico — no espera promesas
bus.emitSync("error", { code: 500, message: "Something broke" });
```

### removeAllListeners

```typescript
// EN: Remove all listeners for a specific event
// ES: Remueve todos los listeners de un evento específico
bus.removeAllListeners("error");

// EN: Remove ALL listeners for ALL events
// ES: Remueve TODOS los listeners de TODOS los eventos
bus.removeAllListeners();
```

### listenerCount & eventNames

```typescript
bus.on("login", () => {});
bus.on("login", () => {});
bus.on("error", () => {});

console.log(bus.listenerCount("login")); // 2
console.log(bus.eventNames());           // ["login", "error"]
console.log(bus.getListeners("login"));  // [Function, Function]
```

### Error Handling with captureRejections

```typescript
const safeEmitter = new EventEmitter<AppEvents>({
  captureRejections: true,
});

// EN: Register an error handler
// ES: Registra un handler de errores
safeEmitter.onError((data, error) => {
  console.error("Caught error:", error?.message, "Data:", data);
});

// EN: This async handler throws, but it won't crash the app
// ES: Este handler async lanza un error, pero no rompe la app
safeEmitter.on("login", async () => {
  throw new Error("DB connection failed");
});

await safeEmitter.emit("login", { userId: "u-1", timestamp: Date.now() });
// Logs: "Caught error: DB connection failed Data: { userId: 'u-1', ... }"
```

### Factory Function / Función Factoría

```typescript
import { createEventEmitter } from "bytekit/event-emitter";

// EN: Shortcut — same as new EventEmitter<AppEvents>()
// ES: Atajo — igual que new EventEmitter<AppEvents>()
const bus = createEventEmitter<AppEvents>({ maxListeners: 20 });
```

---

## 🔗 Véase También / See Also

- [[ApiClient]] — HTTP client that uses events internally for interceptors / Cliente HTTP que usa eventos internamente para interceptores
- [[WebSocketHelper]] — WebSocket wrapper with event-based message handling / Wrapper de WebSocket con manejo de mensajes basado en eventos
- [[PollingHelper]] — Polling utility that can emit progress events / Utilidad de polling que puede emitir eventos de progreso
