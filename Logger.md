# Logger

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

#### Logger

El módulo `Logger` de Bytekit ofrece un sistema de logging estructurado que funciona tanto en Node.js como en navegadores. Permite controlar el nivel de log, crear sub‑espacios de nombres para distintos componentes y enviar las entradas de log a uno o varios destinos (*transports*). Internamente detecta el entorno de ejecución y utiliza un transport por consola adecuado (ANSI en Node, CSS en el navegador). Es ideal para centralizar la salida de mensajes, rastrear errores con contexto y extenderla a backends de observabilidad.

## ¿Qué hace?

- **Niveles y prioridades.** Los niveles permitidos son `silent`, `error`, `warn`, `info` y `debug`. Cada uno tiene una prioridad asociada: 0 para `silent` y 4 para `debug`. El logger solo emitirá mensajes cuyo nivel sea menor o igual al nivel actual configurado.
- **Nivel por defecto.** En producción (`process.env.NODE_ENV === "production"`), el nivel por defecto es `info`; en desarrollo es `debug`. Puedes sobrescribirlo con la opción `level` en el constructor.
- **Transports automáticos.** Si no se pasan transports personalizados, el logger elige uno según el entorno: `consoleTransportNode` para Node imprime en `stdout` con colores ANSI y permite incluir marca de tiempo; `consoleTransportBrowser` para navegadores usa `console.log` con estilos CSS. Puedes combinar varios transports para enviar los logs a diferentes destinos y cualquier error en un transport se captura y se muestra en consola.
- **Namespaces y jerarquía.** Puedes asignar un `namespace` al logger para identificar la fuente del mensaje. El método `child(namespace)` genera un nuevo logger que hereda las opciones del padre y concatena el namespace (por ejemplo, `api:users`).
- **Cambiar el nivel en tiempo real.** Con `setLevel(level)` ajustas dinámicamente el nivel de log sin recrear el logger. También existe `Logger.silent()` para obtener un logger que no emite ninguna salida.
- **Contexto y errores.** Todos los métodos (`debug`, `info`, `warn`, `error`, `log`) aceptan un mensaje y opcionalmente un objeto de contexto (cualquier estructura JSON serializable). El método `error` admite además un parámetro `Error` para adjuntar la traza. Este contexto y error se pasan a los transports para una posible serialización o reporte.
- **Interfaz extensible.** Puedes proporcionar transports propios (por ejemplo, para enviar los logs a un servidor remoto o sistema de observabilidad). Un transport es una función que recibe el objeto `LogEntry` y puede ser síncrona o asíncrona.
- **Fábrica simple.** La función `createLogger(options)` es un atajo para instanciar un logger con las opciones dadas.

## API

### Tipos principales

- **`LogLevel`** – Unión de cadenas: `"silent" | "error" | "warn" | "info" | "debug"`. Define la severidad del log.
- **`LogEntry<TContext>`** – Objeto pasado a cada transport con las propiedades `level`, `message`, `namespace`, `timestamp`, `context` y `error`.
- **`LogTransport`** – Función `(entry: LogEntry) => void | Promise<void>` que procesa una entrada de log. Los transports se ejecutan en secuencia y pueden ser asíncronos.
- **`LoggerOptions`** – Configuración del constructor: `namespace?: string`, `level?: LogLevel`, `transports?: LogTransport[]`, `includeTimestamp?: boolean`.

### Clase `Logger`

```ts
class Logger<TContext extends Record<string, unknown> = Record<string, unknown>> {
  constructor(options?: LoggerOptions);

  // Configuración
  setLevel(level: LogLevel): void;
  child(namespace: string): Logger<TContext>;

  // Métodos de log
  debug(message: string, context?: TContext): void;
  info(message: string, context?: TContext): void;
  warn(message: string, context?: TContext): void;
  error(message: string, context?: TContext, error?: Error): void;
  log(level: LogLevel, message: string, context?: TContext, error?: Error): void;

  // Nivel silencioso
  static silent(): Logger;
}

function createLogger(options?: LoggerOptions): Logger;
```

### Notas de implementación

- El constructor combina los transports provistos con el transport por defecto según el entorno.
- Cada método de log construye una entrada con `timestamp` y la distribuye a todos los transports.
- La lógica `shouldLog` compara la prioridad del nivel pedido con el nivel configurado.

## Ejemplos de uso

### Logger básico con namespace

```ts
import { createLogger } from "bytekit";

const logger = createLogger({ namespace: "users-service", level: "info" });

logger.info("Usuarios sincronizados", { count: 42 });
// → INFO [users-service] Usuarios sincronizados { count: 42 }

logger.debug("Esto no se mostrará porque el nivel es info");
```

### Cambiar el nivel en tiempo de ejecución

```ts
logger.setLevel("debug");
logger.debug("Modo verbose activado");
```

### Crear loggers hijos

```ts
const baseLogger = createLogger({ namespace: "app" });
const apiLogger = baseLogger.child("api");
const dbLogger = baseLogger.child("db");

apiLogger.info("Request enviada", { url: "/users" });
dbLogger.error("Error al conectar", undefined, new Error("timeout"));
// Los mensajes se etiquetan como [app:api] y [app:db]
```

### Transport personalizado para registrar en un servidor

```ts
import { consoleTransportNode, createLogger } from "bytekit";

const remoteTransport = async (entry) => {
  await fetch("https://my-log-service.example/logs", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(entry),
  });
};

const logger = createLogger({
  namespace: "orders",
  transports: [consoleTransportNode({ includeTimestamp: false }), remoteTransport],
});

logger.warn("Pedido demorado", { orderId: 123 });
```

### Uso en navegador

En el navegador, el `Logger` utiliza `console.log` con estilos CSS para colorear los niveles y muestra los mensajes en la consola de DevTools. El uso es idéntico al de Node; simplemente importa `createLogger` o `Logger` desde `bytekit`.

## Instalación e importación

```bash
npm install bytekit
```

Importa el `Logger` directamente desde el submódulo para optimizar tu bundle:

```ts
import { Logger, createLogger, consoleTransportNode, consoleTransportBrowser } from "bytekit/logger";
```

También puedes importarlo desde el índice principal:

```ts
import { Logger } from "bytekit";
```

---

**💡 ¿Encontraste un error o tienes una sugerencia?** [Abre un issue](https://github.com/sebamar88/bytekit/issues) o contribuye al proyecto.
