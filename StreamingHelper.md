# 🌊 StreamingHelper

> **EN:** Static utilities for streaming JSON lines (NDJSON), Server-Sent Events (SSE), and file downloads with progress tracking. Uses the native Fetch/Streams API.
>
> **ES:** Utilidades estáticas para streaming de líneas JSON (NDJSON), Server-Sent Events (SSE) y descargas de archivos con seguimiento de progreso. Usa la API nativa de Fetch/Streams.

---

## ¿Por qué StreamingHelper? / Why StreamingHelper?

**ES:** Cuando trabajas con endpoints que devuelven datos incrementalmente — como logs en tiempo real, eventos SSE, o datasets NDJSON grandes — necesitas procesar cada fragmento sin cargar todo en memoria. `StreamingHelper` envuelve la API ReadableStream de forma ergonómica y te da callbacks por chunk, manejo de errores, y timeout integrado.

**EN:** When working with endpoints that return data incrementally — like real-time logs, SSE events, or large NDJSON datasets — you need to process each fragment without loading everything into memory. `StreamingHelper` wraps the ReadableStream API ergonomically and gives you per-chunk callbacks, error handling, and built-in timeout.

---

## 📦 Import

```typescript
import { StreamingHelper } from "bytekit/streaming";
// or from the barrel | o desde el barrel:
import { StreamingHelper } from "bytekit";
```

---

## 📋 Static Methods / Métodos Estáticos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `streamJsonLines` | `streamJsonLines<T>(endpoint: string, options?: StreamOptions): Promise<StreamResponse<T>>` | Stream NDJSON (newline-delimited JSON) lines from an endpoint | Transmite líneas NDJSON (JSON delimitado por saltos de línea) desde un endpoint |
| `streamSSE` | `streamSSE<T>(endpoint: string, options?: StreamOptions & { eventType?: string }): { subscribe, close }` | Connect to a Server-Sent Events endpoint | Conecta a un endpoint de Server-Sent Events |
| `downloadStream` | `downloadStream(endpoint: string, options?: StreamOptions & { onProgress? }): Promise<Blob>` | Download a file as a stream with progress tracking | Descarga un archivo como stream con seguimiento de progreso |

---

## 🧩 Types / Tipos

### StreamOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `timeout` | `number` | `30000` | Request timeout in milliseconds | Timeout de la petición en milisegundos |
| `headers` | `Record<string, string>` | `{}` | Custom request headers | Headers personalizados de la petición |
| `onChunk` | `(chunk: string) => void` | — | Called for each successfully parsed chunk | Se llama por cada chunk parseado exitosamente |
| `onError` | `(error: Error) => void` | — | Called when an error occurs | Se llama cuando ocurre un error |
| `onComplete` | `() => void` | — | Called when the stream finishes | Se llama cuando el stream termina |

### StreamResponse\<T\>

```typescript
interface StreamResponse<T> {
  data: T[];          // All parsed items collected | Todos los items parseados recolectados
  complete: boolean;  // Whether stream finished successfully | Si el stream terminó exitosamente
  error?: Error;      // Error object if stream failed | Objeto Error si el stream falló
}
```

### SSE Return Object

```typescript
{
  subscribe: (callback: (data: T) => void) => () => void;  // Returns unsubscribe fn
  close: () => void;                                         // Close the SSE connection
}
```

---

## 🧠 How It Works / Cómo Funciona

> **EN:** `streamJsonLines()` uses `fetch` + `ReadableStream` reader to consume NDJSON incrementally. Each line is parsed as JSON and pushed to the `data` array while invoking `onChunk`. `streamSSE()` wraps the native `EventSource` API, routing parsed messages to subscribers. `downloadStream()` collects raw `Uint8Array` chunks into a `Blob`, reporting progress based on `Content-Length`.
>
> **ES:** `streamJsonLines()` usa `fetch` + lector `ReadableStream` para consumir NDJSON incrementalmente. Cada línea se parsea como JSON y se agrega al array `data` mientras invoca `onChunk`. `streamSSE()` envuelve la API nativa `EventSource`, redirigiendo mensajes parseados a los suscriptores. `downloadStream()` recolecta chunks crudos `Uint8Array` en un `Blob`, reportando progreso basado en `Content-Length`.

```
  streamJsonLines()                     streamSSE()
  ─────────────────                     ───────────
  fetch(endpoint)                       new EventSource(endpoint)
       │                                      │
  ReadableStream.getReader()             onmessage event
       │                                      │
  ┌────▼────┐                           ┌─────▼─────┐
  │ Chunk 1 │ → JSON.parse → onChunk    │ SSE event │ → JSON.parse
  │ Chunk 2 │ → JSON.parse → onChunk    │ SSE event │ → subscribers
  │ Chunk N │ → JSON.parse → onChunk    │ SSE event │ → subscribers
  └────┬────┘                           └─────┬─────┘
       │                                      │
  StreamResponse<T>                     close() to disconnect
```

---

## 💡 Examples / Ejemplos

### Stream NDJSON / Transmitir NDJSON

```typescript
import { StreamingHelper } from "bytekit/streaming";

// EN: Stream large dataset line by line
// ES: Transmite un dataset grande línea por línea
interface LogEntry {
  timestamp: string;
  level: string;
  message: string;
}

const result = await StreamingHelper.streamJsonLines<LogEntry>(
  "https://api.example.com/logs/stream",
  {
    timeout: 60000,
    headers: { Authorization: "Bearer token123" },
    onChunk: (raw) => {
      console.log("Received line:", raw);
    },
    onComplete: () => {
      console.log("Stream finished!");
    },
    onError: (err) => {
      console.error("Stream error:", err.message);
    },
  }
);

console.log(`Received ${result.data.length} log entries`);
console.log(`Complete: ${result.complete}`);

// EN: Access all collected items
// ES: Accede a todos los items recolectados
for (const entry of result.data) {
  console.log(`[${entry.level}] ${entry.timestamp}: ${entry.message}`);
}
```

### Server-Sent Events (SSE)

```typescript
// EN: Subscribe to real-time events
// ES: Suscríbete a eventos en tiempo real
interface Notification {
  id: string;
  title: string;
  body: string;
}

const stream = StreamingHelper.streamSSE<Notification>(
  "https://api.example.com/events",
  {
    eventType: "notification",  // default: "message"
    onError: (err) => console.error("SSE error:", err.message),
    onComplete: () => console.log("SSE disconnected"),
  }
);

// EN: Subscribe — returns an unsubscribe function
// ES: Suscríbete — retorna una función para desuscribirte
const unsubscribe = stream.subscribe((notification) => {
  console.log(`📬 ${notification.title}: ${notification.body}`);
});

// EN: Later, unsubscribe from events
// ES: Después, desuscríbete de los eventos
unsubscribe();

// EN: Close the SSE connection entirely
// ES: Cierra la conexión SSE completamente
stream.close();
```

### Download with Progress / Descarga con Progreso

```typescript
// EN: Download a large file with progress reporting
// ES: Descarga un archivo grande con reporte de progreso
const blob = await StreamingHelper.downloadStream(
  "https://api.example.com/reports/annual.pdf",
  {
    timeout: 120000,
    headers: { Authorization: "Bearer token123" },
    onProgress: (percentage) => {
      console.log(`Download progress: ${percentage}%`);
      progressBar.style.width = `${percentage}%`;
    },
    onComplete: () => console.log("Download complete!"),
    onError: (err) => console.error("Download failed:", err.message),
  }
);

// EN: Create a download link from the blob
// ES: Crea un enlace de descarga desde el blob
const url = URL.createObjectURL(blob);
const a = document.createElement("a");
a.href = url;
a.download = "annual-report.pdf";
a.click();
URL.revokeObjectURL(url);
```

### React Integration — Live Log Viewer

```tsx
import { StreamingHelper } from "bytekit/streaming";
import { useEffect, useState } from "react";

interface LogEntry {
  level: string;
  message: string;
  timestamp: string;
}

function LiveLogViewer({ endpoint }: { endpoint: string }) {
  const [logs, setLogs] = useState<LogEntry[]>([]);

  useEffect(() => {
    const stream = StreamingHelper.streamSSE<LogEntry>(endpoint);

    const unsub = stream.subscribe((entry) => {
      setLogs((prev) => [...prev, entry].slice(-100)); // Keep last 100
    });

    return () => {
      unsub();
      stream.close();
    };
  }, [endpoint]);

  return (
    <ul>
      {logs.map((log, i) => (
        <li key={i} className={`log-${log.level}`}>
          <span>{log.timestamp}</span> — {log.message}
        </li>
      ))}
    </ul>
  );
}
```

---

## 🔗 Véase También / See Also

- [[ApiClient]] — HTTP client for standard request/response patterns / Cliente HTTP para patrones estándar de petición/respuesta
- [[WebSocketHelper]] — Bidirectional real-time communication / Comunicación bidireccional en tiempo real
- [[FileUploadHelper]] — Upload files with chunking and progress / Sube archivos con chunking y progreso
