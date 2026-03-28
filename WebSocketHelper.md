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

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `connect` | `connect(): Promise<void>` | Open WebSocket connection (resolves when open) | Abre la conexión WebSocket (resuelve cuando está abierta) |
| `close` | `close(): void` | Close connection intentionally (no reconnect) | Cierra la conexión intencionalmente (sin reconexión) |
| `send` | `send<T>(type: string, data: T): void` | Send a typed message `{ type, data, timestamp }` | Envía un mensaje tipado `{ type, data, timestamp }` |
| `on` | `on<T>(type: string, handler: (data: T) => void): () => void` | Subscribe to messages of a given type; returns unsubscribe fn | Suscríbete a mensajes de un tipo dado; retorna fn de desuscripción |
| `onError` | `onError(handler: (error: Error) => void): () => void` | Subscribe to error events; returns unsubscribe fn | Suscríbete a eventos de error; retorna fn de desuscripción |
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

> **EN:** `WebSocketHelper` wraps the native `WebSocket` API. On connection, it starts a heartbeat timer that sends `ping` messages at `heartbeatIntervalMs`. Incoming messages are parsed as JSON and routed to type-specific handlers registered via `on()`. If the connection drops unexpectedly, it automatically reconnects with linear backoff (`reconnectDelayMs × attempt`) up to `maxReconnectAttempts`. The `request()` method implements a request/response pattern by sending a message and waiting for a response on `${type}:response`.
>
> **ES:** `WebSocketHelper` envuelve la API nativa de `WebSocket`. Al conectar, inicia un timer de heartbeat que envía mensajes `ping` cada `heartbeatIntervalMs`. Los mensajes entrantes se parsean como JSON y se enrutan a handlers específicos por tipo registrados con `on()`. Si la conexión cae inesperadamente, reconecta automáticamente con backoff lineal (`reconnectDelayMs × intento`) hasta `maxReconnectAttempts`. El método `request()` implementa un patrón request/response enviando un mensaje y esperando respuesta en `${type}:response`.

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

### Reconnection with Custom Config / Reconexión con Configuración Personalizada

```typescript
const ws = new WebSocketHelper("wss://api.example.com/ws", {
  reconnect: true,
  maxReconnectAttempts: 5,
  reconnectDelayMs: 3000,      // 3s, 6s, 9s, 12s, 15s
  heartbeatIntervalMs: 15000,  // Ping every 15 seconds
});

ws.onError((err) => {
  if (err.message === "Max reconnection attempts reached") {
    // EN: All retry attempts exhausted — show offline UI
    // ES: Todos los intentos de reconexión agotados — mostrar UI offline
    showOfflineBanner();
  }
});

await ws.connect();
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
