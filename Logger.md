# 📝 Logger

> **EN:** Isomorphic structured logger with namespaces, log levels, and pluggable transports for Node.js and browsers.
>
> **ES:** Logger estructurado isomórfico con namespaces, niveles de log y transportes intercambiables para Node.js y navegadores.

---

## 📦 Import

```typescript
import {
  Logger,
  createLogger,
  consoleTransportNode,
  consoleTransportBrowser,
} from "bytekit/logger";
// or | o también:
import { Logger, createLogger } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const logger = new Logger(options?: LoggerOptions);
// or use the factory | o usa la factoría:
const logger = createLogger(options?: LoggerOptions);
```

### LoggerOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `namespace` | `string` | `undefined` | Prefix for log messages (e.g., `"api"`, `"auth"`) | Prefijo para mensajes de log |
| `level` | `LogLevel` | `"debug"` (dev) / `"info"` (prod) | Minimum level to log | Nivel mínimo a registrar |
| `transports` | `LogTransport[]` | *(auto-detected)* | Custom transport functions | Funciones de transporte personalizadas |
| `includeTimestamp` | `boolean` | `undefined` | Include ISO timestamp in output | Incluir marca de tiempo ISO en la salida |

### LogLevel (Priority / Prioridad)

```
silent (0) → error (1) → warn (2) → info (3) → debug (4)
```

> **EN:** Setting a level shows that level and everything more severe. For example, `"warn"` shows `warn` and `error`, but hides `info` and `debug`.
>
> **ES:** Establecer un nivel muestra ese nivel y todo lo más severo. Por ejemplo, `"warn"` muestra `warn` y `error`, pero oculta `info` y `debug`.

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `debug` | `debug(message: string, context?: TContext)` | Logs at debug level | Registra en nivel debug |
| `info` | `info(message: string, context?: TContext)` | Logs at info level | Registra en nivel info |
| `warn` | `warn(message: string, context?: TContext)` | Logs at warn level | Registra en nivel warn |
| `error` | `error(message: string, context?: TContext, error?: Error)` | Logs at error level with optional Error object | Registra en nivel error con objeto Error opcional |
| `log` | `log(level: LogLevel, message: string, context?: TContext, error?: Error)` | Generic log method | Método de log genérico |
| `setLevel` | `setLevel(level: LogLevel)` | Changes the minimum log level at runtime | Cambia el nivel mínimo en tiempo de ejecución |
| `child` | `child(namespace: string): Logger` | Creates a child logger with a sub-namespace | Crea un logger hijo con sub-namespace |
| `static silent` | `Logger.silent(): Logger` | Creates a logger that produces no output | Crea un logger que no produce salida |

---

## 🔌 Transports / Transportes

> **EN:** Transports are functions that receive a `LogEntry` and decide how/where to output it. By default, Logger auto-picks the correct console transport based on the runtime environment.
>
> **ES:** Los transportes son funciones que reciben un `LogEntry` y deciden cómo/dónde mostrarlo. Por defecto, Logger elige automáticamente el transporte de consola correcto según el entorno de ejecución.

### Built-in Transport Factories / Factorías de Transporte Incluidas

| Factory / Factoría | Environment / Entorno | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `consoleTransportNode({ includeTimestamp? })` | Node.js | ANSI-colored output with `\x1b` codes | Salida con colores ANSI |
| `consoleTransportBrowser({ includeTimestamp? })` | Browser | `%c` CSS-styled output | Salida con estilos CSS |

### LogEntry Structure / Estructura de LogEntry

```typescript
interface LogEntry<TContext = Record<string, unknown>> {
  level: LogLevel;
  message: string;
  namespace?: string;
  timestamp: Date;
  context?: TContext;
  error?: Error;
}
```

### Custom Transport Example / Ejemplo de Transporte Personalizado

```typescript
import type { LogTransport, LogEntry } from "bytekit/logger";

const httpTransport: LogTransport = async (entry: LogEntry) => {
  await fetch("https://logs.example.com/ingest", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      level: entry.level,
      message: entry.message,
      namespace: entry.namespace,
      timestamp: entry.timestamp.toISOString(),
      context: entry.context,
      error: entry.error?.message,
    }),
  });
};

const logger = createLogger({
  transports: [consoleTransportNode(), httpTransport],
});
```

---

## 💡 Examples / Ejemplos

### Basic Usage / Uso Básico

```typescript
import { createLogger } from "bytekit/logger";

const logger = createLogger({ namespace: "app" });

logger.debug("Application starting");
logger.info("Server listening", { port: 3000 });
logger.warn("Deprecated API called", { endpoint: "/v1/users" });
logger.error("Failed to connect", {}, new Error("ECONNREFUSED"));
```

**Node.js output / Salida en Node.js:**
```
2026-03-27T10:00:00.000Z DEBUG [app] Application starting
2026-03-27T10:00:00.001Z INFO  [app] Server listening { port: 3000 }
2026-03-27T10:00:00.002Z WARN  [app] Deprecated API called { endpoint: '/v1/users' }
2026-03-27T10:00:00.003Z ERROR [app] Failed to connect Error: ECONNREFUSED
```

### Child Loggers / Loggers Hijos

```typescript
const logger = createLogger({ namespace: "api" });
const authLogger = logger.child("auth");
const dbLogger = logger.child("db");

authLogger.info("User logged in", { userId: "123" });
// → INFO [api:auth] User logged in { userId: '123' }

dbLogger.warn("Slow query detected", { queryMs: 1500 });
// → WARN [api:db] Slow query detected { queryMs: 1500 }
```

### Changing Level at Runtime / Cambiar Nivel en Tiempo de Ejecución

```typescript
const logger = createLogger({ level: "info" });

logger.debug("This is hidden");  // ❌ Not shown / No se muestra
logger.info("This is shown");    // ✅ Shown / Se muestra

logger.setLevel("debug");
logger.debug("Now this is shown too"); // ✅ Shown / Se muestra
```

### Silent Logger (Testing) / Logger Silencioso (Testing)

```typescript
// EN: Perfect for unit tests — no console noise
// ES: Perfecto para tests unitarios — sin ruido en consola
const silentLogger = Logger.silent();
silentLogger.error("This produces no output"); // Nothing happens
```

### Auto-detection / Detección Automática

```typescript
// EN: Logger auto-detects the environment and picks the right transport:
//   - Node.js → consoleTransportNode (ANSI colors)
//   - Browser → consoleTransportBrowser (CSS %c styles)
// ES: Logger detecta automáticamente el entorno y elige el transporte correcto:
//   - Node.js → consoleTransportNode (colores ANSI)
//   - Browser → consoleTransportBrowser (estilos CSS %c)
const logger = createLogger(); // Just works / Simplemente funciona
```

### Default Level by Environment / Nivel por Defecto según Entorno

```typescript
// NODE_ENV=production → default level is "info"
// NODE_ENV=development (or unset) → default level is "debug"

const logger = createLogger(); // Level is automatic / El nivel es automático
```

---

## 🔗 See Also / Véase También

- [[ApiClient]] — Uses Logger internally for request/response logging / Usa Logger internamente para registrar solicitudes/respuestas
- [[EnvManager]] — Read environment variables isomorphically / Leer variables de entorno de forma isomórfica
