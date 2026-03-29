# 🔌 WebSocketHelper

> **EN:** A typed WebSocket wrapper with automatic reconnection, heartbeat, request/response patterns, and event-based message handling.
>
> **ES:** Un wrapper de WebSocket tipado con reconexión automática, heartbeat, patrones request/response, y manejo de mensajes basado en eventos.

---

## ¿Por qué WebSocketHelper? / Why WebSocketHelper?

**ES:** La API nativa de WebSocket es de bajo nivel: no tiene reconexión automática, heartbeat, tipado de mensajes, ni patrones request/response. `WebSocketHelper` envuelve todo eso en una clase con API ergonómica, tipado de mensajes por tipo, reintentos con backoff lineal, y funciones de desuscripción limpias.

**EN:** The native WebSocket API is low-level: it lacks automatic reconnection, heartbeat, message typing, and request/response patterns. `WebSocketHelper` wraps all of that in a class with an ergonomic API, message typing by type, retries with linear backoff, and clean unsubscribe functions.

---

## 📦 Import

```typescript
import { WebSocketHelper } from "bytekit/websocket";
// or from the barrel | o desde el barrel:
import { WebSocketHelper } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const ws = new WebSocketHelper(url: string, options?: WebSocketOptions);
```

### WebSocketOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `reconnect` | `boolean` | `true` | Enable automatic reconnection on disconnect | Habilita reconexión automática al desconectarse |
| `maxReconnectAttempts` | `number` | `5` | Max reconnection attempts before giving up | Máximo de intentos de reconexión antes de rendirse |
| `reconnectDelayMs` | `number` | `3000` | Base delay between reconnection attempts (ms) | Retardo base entre intentos de reconexión (ms) |
| `heartbeatIntervalMs` | `number` | `30000` | Interval between heartbeat pings (ms) | Intervalo entre pings de heartbeat (ms) |
| `messageTimeout` | `number` | `5000` | Timeout for `request()` responses (ms) | Timeout para respuestas de `request()` (ms) |
| `backoffStrategy` | `"linear" \| "exponential" \| fn` | `"linear"` | Reconnect delay strategy. `"linear"` = `reconnectDelayMs × attempt`; `"exponential"` = `min(maxReconnectDelayMs, base × 2^(n-1))`; function receives 1-based attempt | Estrategia de retardo. `"linear"` preserva el comportamiento actual; `"exponential"` duplica el retardo; función personalizada |
| `maxReconnectDelayMs` | `number` | `30000` | Upper cap on reconnect delay (ms) — prevents unbounded exponential growth | Tope máximo del retardo de reconexión (ms) |
| `jitter` | `boolean` | `false` | If `true` and `backoffStrategy === "exponential"`, applies AWS Full Jitter: `Math.random() × cap` | Si es `true` y `backoffStrategy === "exponential"`, aplica Full Jitter para distribuir reconexiones |
| `heartbeatTimeoutMs` | `number` | `5000` | After sending `ping`, wait this many ms for any message before treating the connection as dead | Tras enviar `ping`, espera este tiempo para cualquier mensaje antes de tratar la conexión como caída |
| `schemas` | `Record<string, SchemaAdapter>` | `undefined` | Per-message-type validation schemas. Invalid messages fire `onValidationError` and are dropped | Schemas de validación por tipo de mensaje. Mensajes inválidos disparan `onValidationError` y se descartan |

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `connect` | `connect(): Promise<void>` | Open WebSocket connection (resolves when open) | Abre la conexión WebSocket (resuelve cuando está abierta) |
| `close` | `close(): void` | Close connection intentionally (no reconnect) | Cierra la conexión intencionalmente (sin reconexión) |
| `send` | `send<T>(type: string, data: T): void` | Send a typed message `{ type, data, timestamp }` | Envía un mensaje tipado `{ type, data, timestamp }` |
| `on` | `on<T>(type: string, handler: (data: T) => void): () => void` | Subscribe to messages of a given type; returns unsubscribe fn | Suscríbete a mensajes de un tipo dado; retorna fn de desuscripción |
| `onError` | `onError(handler: (error: Error) => void): () => void` | Subscribe to error events; returns unsubscribe fn | Suscíbete a eventos de error; retorna fn de desuscripción |
| `onReconnect` | `onReconnect(handler: (attempt, delay) => void): () => void` | **NEW** — Fires before each reconnect; receives attempt number and computed delay ms | **NUEVO** — Antes de cada reconexión; recibe el intento y el retardo calculado |
| `onMaxRetriesReached` | `onMaxRetriesReached(handler: () => void): () => void` | **NEW** — Fires when all reconnect attempts are exhausted | **NUEVO** — Cuando todos los intentos se agotan |
| `onValidationError` | `onValidationError(handler: (error, message) => void): () => void` | **NEW** — Fires when an incoming message fails schema validation; message is dropped | **NUEVO** — Cuando un mensaje falla la validación del schema; el mensaje se descarta |
| `request` | `request<TReq, TRes>(type: string, data: TReq, responseType?: string): Promise<TRes>` | Send and wait for a response (resolves or rejects on timeout) | Envía y espera una respuesta (resuelve o rechaza por timeout) |
| `isConnected` | `isConnected(): boolean` | Check if the WebSocket is currently open | Verifica si el WebSocket está actualmente abierto |
| `getState` | `getState(): number` | Get raw `readyState` (0=CONNECTING, 1=OPEN, 2=CLOSING, 3=CLOSED) | Obtiene `readyState` crudo (0=CONNECTING, 1=OPEN, 2=CLOSING, 3=CLOSED) |

---

## 🧩 Types / Tipos

### WebSocketMessage\<T\>

```typescript
interface WebSocketMessage<T = unknown> {
  type: string;       // Message type identifier | Identificador del tipo de mensaje
  data: T;            // Message payload | Carga útil del mensaje
  timestamp?: number; // Unix timestamp (auto-added by send()) | Timestamp Unix (agregado automáticamente por send())
}
```

### WebSocket readyState Constants

| Value | Constant | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `0` | `CONNECTING` | Connection is being established | La conexión se está estableciendo |
| `1` | `OPEN` | Connection is open and ready | La conexión está abierta y lista |
| `2` | `CLOSING` | Connection is closing | La conexión se está cerrando |
| `3` | `CLOSED` | Connection is closed | La conexión está cerrada |

---

## 🧠 How It Works / Cómo Funciona

> **EN:** `WebSocketHelper` wraps the native `WebSocket` API. On connection, it starts a heartbeat timer that sends `ping` every `heartbeatIntervalMs`. After each ping, a `heartbeatTimeoutMs` timer starts — any incoming message cancels it; silence triggers `ws.close()` and reconnect. Reconnect delays use `backoffStrategy` (`"linear"` by default; `"exponential"` doubles with optional Full Jitter; or a custom function). Each reconnect fires `onReconnect(attempt, delay)`; when exhausted, `onMaxRetriesReached` fires. Incoming messages are schema-validated before dispatch — failures fire `onValidationError` and the message is dropped.
>
> **ES:** `WebSocketHelper` envuelve la API nativa de `WebSocket`. Al conectar, inicia un timer de heartbeat que envía `ping` cada `heartbeatIntervalMs`. Tras cada ping, arranca un timer de `heartbeatTimeoutMs` — cualquier mensaje entrante lo cancela; el silencio llama a `ws.close()` y reconecta. Los retardos se calculan con `backoffStrategy` (`"linear"` por defecto; `"exponential"` duplica con Jitter opcional; o función personalizada). Cada intento dispara `onReconnect(attempt, delay)`; al agotarlos dispara `onMaxRetriesReached`. Los mensajes se validan con el schema correspondiente — fallos disparan `onValidationError` y el mensaje se descarta.

```
  Client                              Server
  ──────                              ──────
  connect() ─────────────────────────▶ onopen
       │
  ┌────▼────┐
  │Heartbeat│  ping ──────────────────▶
  │ Timer   │  (every 30s)
  └────┬────┘
       │
  send("chat", msg)  ────────────────▶ receives { type:"chat", data:msg }
       │
  on("chat:reply") ◀──────────────────  sends { type:"chat:reply", data:... }
       │
  ── connection drops ──
       │
  reconnect attempt 1 (3s delay) ────▶
  reconnect attempt 2 (6s delay) ────▶ onopen ✅
       │
  Heartbeat resumes
```

---

## 💡 Examples / Ejemplos

### Basic Connection / Conexión Básica

```typescript
import { WebSocketHelper } from "bytekit/websocket";

const ws = new WebSocketHelper("wss://api.example.com/ws");

await ws.connect();
console.log("Connected!", ws.isConnected()); // true
```

### Send & Receive Messages / Enviar y Recibir Mensajes

```typescript
interface ChatMessage {
  user: string;
  text: string;
}

const ws = new WebSocketHelper("wss://chat.example.com/ws");
await ws.connect();

// EN: Subscribe to "chat" messages — returns an unsubscribe function
// ES: Suscríbete a mensajes "chat" — retorna una función de desuscripción
const unsubscribe = ws.on<ChatMessage>("chat", (msg) => {
  console.log(`${msg.user}: ${msg.text}`);
});

// EN: Send a chat message
// ES: Envía un mensaje de chat
ws.send("chat", { user: "Ana", text: "Hello, World!" });

// EN: Later, unsubscribe
// ES: Después, desuscribirse
unsubscribe();
```

### Request/Response Pattern / Patrón Request/Response

```typescript
// EN: Send a request and wait for the server's response
// ES: Envía una petición y espera la respuesta del servidor

interface UserRequest {
  userId: string;
}

interface UserResponse {
  id: string;
  name: string;
  email: string;
}

const ws = new WebSocketHelper("wss://api.example.com/ws", {
  messageTimeout: 10000, // 10s timeout for responses
});

await ws.connect();

try {
  // EN: Sends { type: "getUser", data: { userId: "42" } }
  // EN: Waits for { type: "getUser:response", data: { ... } }
  // ES: Envía { type: "getUser", data: { userId: "42" } }
  // ES: Espera { type: "getUser:response", data: { ... } }
  const user = await ws.request<UserRequest, UserResponse>(
    "getUser",
    { userId: "42" }
  );

  console.log(`User: ${user.name} (${user.email})`);
} catch (error) {
  console.error("Request timed out:", error);
}
```

### Error Handling / Manejo de Errores

```typescript
const ws = new WebSocketHelper("wss://api.example.com/ws", {
  reconnect: true,
  maxReconnectAttempts: 10,
  reconnectDelayMs: 2000,
});

// EN: Subscribe to errors
// ES: Suscríbete a errores
const unsubError = ws.onError((error) => {
  console.error("WebSocket error:", error.message);
});

await ws.connect();

// EN: If the connection drops, it will auto-reconnect up to 10 times
// ES: Si la conexión cae, reconectará automáticamente hasta 10 veces
```

### Exponential Backoff + Reconnect Events (NEW)

```typescript
const ws = new WebSocketHelper("wss://api.example.com/ws", {
  reconnect: true,
  maxReconnectAttempts: 8,
  reconnectDelayMs: 1000,
  backoffStrategy: "exponential", // 1s, 2s, 4s, 8s… capped at 30s
  maxReconnectDelayMs: 30_000,
  jitter: true,                   // AWS Full Jitter — spreads reconnects
});

// No string-matching on error messages needed
ws.onReconnect((attempt, delay) => {
  console.log(`⟳ Reconnecting in ${delay}ms (attempt ${attempt})`);
});

ws.onMaxRetriesReached(() => {
  showOfflineBanner(); // EN: all attempts exhausted / ES: intentos agotados
});

await ws.connect();
```

### Schema Validation (NEW)

```typescript
import { zodAdapter } from "bytekit/core";  // or valibotAdapter
import { z } from "zod";

const TradeSchema = z.object({
  symbol: z.string(),
  price: z.number().positive(),
  quantity: z.number().int(),
});

const ws = new WebSocketHelper("wss://exchange.example.com/ws", {
  schemas: {
    trade: zodAdapter(TradeSchema),
    // types NOT listed pass through unvalidated
  },
});

// Invalid messages fire here; the message is dropped (on() handlers NOT called)
ws.onValidationError((error, rawMessage) => {
  console.error(`Bad "${rawMessage.type}" message:`, error.message);
});

ws.on<z.infer<typeof TradeSchema>>("trade", (trade) => {
  // Guaranteed to match TradeSchema here
  console.log(`${trade.symbol} @ ${trade.price}`);
});

await ws.connect();
```

### Pong Detection / Detección de Pong (NEW)

```typescript
const ws = new WebSocketHelper("wss://api.example.com/ws", {
  heartbeatIntervalMs: 15_000,  // ping every 15s
  heartbeatTimeoutMs: 5_000,    // reconnect if no message within 5s
  reconnect: true,
  backoffStrategy: "exponential",
});

// Fires when a heartbeat timeout triggers reconnect (not just explicit closes)
ws.onReconnect((attempt, delay) => {
  console.log(`Heartbeat missed — reconnecting (attempt ${attempt})`);
});

await ws.connect();
// Server must send any message (typically { type: "pong", data: {} }) within
// heartbeatTimeoutMs of each ping, or the connection is closed and reconnected.
```

### Intentional Disconnect / Desconexión Intencional

```typescript
// EN: close() marks the disconnect as intentional — no reconnection attempts
// ES: close() marca la desconexión como intencional — sin intentos de reconexión
ws.close();
console.log(ws.isConnected()); // false
console.log(ws.getState());    // 3 (CLOSED)
```

### React Hook Integration / Integración con React Hook

```tsx
import { WebSocketHelper } from "bytekit/websocket";
import { useEffect, useRef, useState } from "react";

function useWebSocket<T>(url: string, messageType: string) {
  const wsRef = useRef<WebSocketHelper | null>(null);
  const [messages, setMessages] = useState<T[]>([]);
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    const ws = new WebSocketHelper(url, {
      reconnect: true,
      maxReconnectAttempts: 10,
    });

    wsRef.current = ws;

    ws.connect().then(() => setConnected(true));

    const unsub = ws.on<T>(messageType, (data) => {
      setMessages((prev) => [...prev, data]);
    });

    ws.onError(() => setConnected(false));

    return () => {
      unsub();
      ws.close();
    };
  }, [url, messageType]);

  const send = (data: unknown) => wsRef.current?.send(messageType, data);

  return { messages, connected, send };
}

// Usage:
// const { messages, connected, send } = useWebSocket<ChatMessage>("wss://...", "chat");
```

---

## 🔗 Véase También / See Also

- [[StreamingHelper]] — HTTP-based streaming (SSE, NDJSON) for unidirectional data flow / Streaming basado en HTTP (SSE, NDJSON) para flujo de datos unidireccional
- [[EventEmitter]] — Typed pub/sub event system used internally / Sistema de eventos pub/sub tipado usado internamente
- [[ApiClient]] — HTTP client for REST endpoints / Cliente HTTP para endpoints REST
- [[RetryPolicy]] — Retry logic concepts also applied in WebSocket reconnection / Conceptos de lógica de reintentos también aplicados en la reconexión de WebSocket
