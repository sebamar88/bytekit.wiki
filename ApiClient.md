# ApiClient

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

#### ApiClient

`ApiClient` es un cliente HTTP robusto que envuelve la API `fetch` nativa y añade
funcionalidades como URL base, encabezados por defecto, interceptores,
reintentos, _circuit breaking_, timeouts, paginación, ordenación, filtrado,
localización de mensajes de error y validación de respuestas.

## ¿Qué hace?

- **URL base y encabezados por defecto.** Acepta `baseUrl` y `defaultHeaders`
  para preconfigurar cada solicitud. El constructor se
  asegura de que la base termine en `/` y combina los encabezados por defecto
  con los específicos de cada llamada.
- **Mensajes de error localizados.** Proporciona mensajes por defecto en español
y en inglés para códigos de estado comunes. Puedes
  sobrescribirlos con `errorMessages` en la configuración o especificar
  `errorLocale` por llamada.
- **Interceptors.** Permite definir funciones `request` y `response` para
  modificar u observar la solicitud y la respuesta, que
  se ejecutan en `request`.
- **Timeouts y abort.** Aborta automáticamente las solicitudes que exceden
  `timeoutMs` (por defecto 15000 ms) usando `AbortController` y lanza un
  `ApiError` con `isTimeout = true`.
- **Reintentos y _circuit breaker_.** Integra un `RetryPolicy` y un
  `CircuitBreaker` para reintentar solicitudes fallidas y evitar fallos
  repetidos. Puedes omitir
  los reintentos por llamada con `skipRetry`.
- **Métodos HTTP.** Proporciona métodos convenientes `get`, `post`, `put`,
  `patch` y `delete` que delegan a `request` con el método apropiado.
- **Paginación, ordenación y filtrado.** El método `getList` acepta un objeto
  `ListOptions` con paginación (`page`, `limit`, `offset`), ordenación
  (`field`, `order`) y filtros. Construye los parámetros de búsqueda y llama
  a `request`.
- **Implementación `fetch` personalizada.** Permite inyectar tu propia
  implementación de `fetch` mediante `fetchImpl`; usa `cross-fetch` si
  `globalThis.fetch` no existe.
- **Validación de respuestas.** Puedes pasar un esquema `validateResponse` por
  llamada; si se proporciona, se valida la respuesta usando
  `ResponseValidator`.
- **ApiError.** Lanza un `ApiError` cuando la respuesta no es OK o se agota
  el tiempo de espera. Este error expone `status`, `statusText`, `body` y
  `isTimeout`.
- **Función factory.** `createApiClient` es una fábrica que devuelve un nuevo
  `ApiClient`.

## API

### `new ApiClient(config: ApiClientConfig)`

Crea una nueva instancia. Opciones disponibles:

- **baseUrl** (`string`, requerido): URL base para todas las solicitudes.
- **defaultHeaders** (`HeadersInit`): encabezados aplicados a todas las
  solicitudes.
- **fetchImpl** (función): implementación de `fetch` personalizada.
  Usa `fetch` nativo o `cross-fetch` por defecto.
- **locale** (`"en" | "es"`): idioma por defecto para mensajes de error.
- **errorMessages**: mensajes de error personalizados por código y por idioma.
- **timeoutMs** (`number`): tiempo de espera; por defecto `15000`.
- **interceptors**: funciones opcionales `{ request, response }`.
- **logger**: instancia del `Logger` de Bytekit para registrar solicitudes.
- **retryPolicy** / **circuitBreaker**: configuración de reintentos y _circuit
  breaker_.

### Métodos

- **`get<T>(path, options?)` / `delete<T>(path, options?)`**  
  Realizan solicitudes GET y DELETE respectivamente. Aceptan un objeto `options` de tipo `RequestOptions`.

- **`post<T>(path, bodyOrOptions?)` / `put<T>(path, bodyOrOptions?)` / `patch<T>(path, bodyOrOptions?)`**  
  Realizan solicitudes enviando datos. Ahora soportan dos formas de uso: pasando el cuerpo (Body) directamente (más intuitivo) o pasando el objeto completo `RequestOptions` para casos avanzados.

- **`getList<T>(path, options?)`**  
  Realiza una solicitud GET con paginación (`page`, `limit`, `offset`),
  orden (`field`, `order`) y filtros personalizados. Devuelve un
  `PaginatedResponse<T>` con `data` y `pagination`.

- **`request<T>(path, options: RequestOptions = {})`**  
  Método de bajo nivel que ejecuta la solicitud con las siguientes opciones:

  - **searchParams** (`Record<string, QueryParam>`): parámetros de consulta.
  - **body**: cuerpo de la solicitud; los objetos se serializan como JSON
    automáticamente y se establece `Content-Type: application/json`.
  - **errorLocale**: idioma de error para esta solicitud.
  - **timeoutMs**: tiempo de espera específico para la solicitud.
  - **validateResponse**: esquema de validación.
  - **skipRetry**: omite la política de reintentos.

  `request` construye la URL usando `buildUrl`, combina
  encabezados, prepara el cuerpo,
  aplica interceptors, registra la solicitud y la
  respuesta, parsea JSON o texto,
  valida la respuesta y devuelve los datos o lanza
  un `ApiError`.

### `createApiClient(config: ApiClientConfig)`

Función fábrica que retorna `new ApiClient(config)`.

## Tipos

- **QueryParam** y **QueryParamValue**: valores permitidos para
  parámetros de consulta.
- **RequestOptions**: extiende `RequestInit` con `searchParams`, `body`,
  `errorLocale`, `timeoutMs`, `validateResponse` y `skipRetry`.
- **PaginationParams**, **SortParams**, **FilterParams**, **ListOptions**:
  tipos para paginación y filtrado.
- **PaginatedResponse<T>**: estructura que devuelve `getList`.
- **ApiClientConfig**, **ApiClientInterceptors**: objetos de configuración.
- **ApiError**: tipo de error lanzado por errores HTTP y timeouts.

## Ejemplos

### Consulta GET básica

```ts
import { createApiClient } from "bytekit";

const api = createApiClient({ baseUrl: "https://api.example.com" });

async function loadUsers() {
  const users = await api.get<{ id: number; name: string }[]>("/users");
  console.log(users);
}

loadUsers().catch((err: any) => {
  if (err instanceof ApiError) {
    console.error(err.status, err.message);
  } else {
    console.error("Unexpected error", err);
  }
});
```

### POST con cuerpo JSON

```ts
const api = createApiClient({ baseUrl: "https://api.example.com", defaultHeaders: { "X-App": "MyApp" } });

const newUser = { name: "Alice", email: "alice@example.com" };
const createdUser = await api.post<{ id: number; name: string }>("/users", {
  body: newUser,
});
```

### Obtener una lista paginada

```ts
const api = createApiClient({ baseUrl: "https://api.example.com" });

const response = await api.getList<{ id: number; name: string }>("/users", {
  pagination: { page: 2, limit: 10 },
  sort: { field: "name", order: "asc" },
  filters: { role: "admin" },
});

console.log(response.data);
console.log(response.pagination.total);
```

### Usar interceptors para añadir `Authorization` y registrar respuestas

```ts
const api = createApiClient({
  baseUrl: "https://api.example.com",
  interceptors: {
    request: (url, init) => {
      const headers = new Headers(init.headers);
      headers.set("Authorization", `Bearer ${localStorage.getItem("token")}`);
      return [url, { ...init, headers }];
    },
    response: async (response) => {
      console.log("Response status:", response.status);
      return response;
    },
  },
});
```

### Mensajes de error personalizados y localización

```ts
const api = createApiClient({
  baseUrl: "/api",
  locale: "en",
  errorMessages: {
    en: { 404: "Resource could not be found" },
    es: { 401: "Debes iniciar sesión primero" },
  },
});

try {
  await api.get("/unknown");
} catch (err: any) {
  if (err instanceof ApiError) {
    console.log(err.message);
  }
}
```

### Omitir reintentos y establecer un timeout más corto por solicitud

```ts
await api.get("/reports", {
  timeoutMs: 3000,
  skipRetry: true,
});
```

### Validación de respuestas

```ts
import { ValidationSchema } from "bytekit";

const userSchema: ValidationSchema = {
  type: "object",
  properties: { id: { type: "number" }, name: { type: "string" } },
  required: ["id", "name"],
};

await api.get<{ id: number; name: string }>("/users/1", {
  validateResponse: userSchema,
});
```

## Consejos y buenas prácticas

- Define un `baseUrl` y `defaultHeaders` en el cliente para evitar repetir
  valores.
- Usa interceptors para inyectar encabezados (tokens, IDs de tenant) o para
  registrar logs; pueden ser asíncronos.
- Configura `timeoutMs` y `retryPolicy` según las necesidades de tu API; los
  valores por defecto son razonables en la mayoría de los casos.
- Maneja los errores mediante `ApiError`; revisa `status` e `isTimeout` para
  diferenciar entre errores de red y de negocio.
- Aprovecha `getList` para consultas paginadas; pasar `filters` como un
  objeto simplifica la generación de parámetros de consulta.
- Utiliza `validateResponse` si tu API devuelve esquemas conocidos para
  detectar errores de forma temprana.

---

### Instalación e importación

```bash
npm install bytekit
```

```ts
// Importación específica
import { ApiClient, createApiClient } from "bytekit/apiclient";

// Desde el índice principal
import { createApiClient } from "bytekit";
```

¿Encontraste un error o tienes una sugerencia? ¡[Abre un issue](https://github.com/sebamar88/bytekit/issues) o contribuye al proyecto!