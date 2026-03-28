# ⌨️ CLI Overview

**🇺🇸 English:** Bytekit ships a powerful CLI for inspecting APIs, generating TypeScript types, scaffolding Swagger/OpenAPI DTOs, and bootstrapping DDD hexagonal architectures — all from a single command.
**🇪🇸 Español:** Bytekit incluye un potente CLI para inspeccionar APIs, generar tipos TypeScript, crear DTOs a partir de Swagger/OpenAPI y construir arquitecturas hexagonales DDD — todo desde un solo comando.

---

## Instalación / Installation

**ES:** No necesitas instalar nada globalmente. Usa `npx` o el binario del proyecto:

**EN:** No global install required. Use `npx` or the project binary:

```bash
# With npx (recommended)
npx bytekit <url>

# Or if bytekit is installed locally
npx bytekit --help
```

---

## Modos principales / Main Modes

**ES:** El CLI ofrece cuatro modos de operación, cada uno pensado para un paso distinto de tu flujo de trabajo.

**EN:** The CLI offers four operation modes, each designed for a different step in your workflow.

| # | Mode | Command | Description (EN) | Descripción (ES) |
|---|------|---------|-------------------|-------------------|
| 1 | **Simple Fetch** | `bytekit <url>` | Fetches JSON from a URL and pretty-prints it | Hace fetch a una URL y muestra el JSON formateado |
| 2 | **Type Generation** | `bytekit --type <url>` | Generates TypeScript interfaces from the API response | Genera interfaces TypeScript a partir de la respuesta de la API |
| 3 | **Swagger Generation** | `bytekit --swagger <url>` | Reads an OpenAPI/Swagger spec and generates all DTOs | Lee un spec OpenAPI/Swagger y genera todos los DTOs |
| 4 | **DDD Scaffolding** | `bytekit --ddd --domain=<name> --port=<name>` | Generates hexagonal architecture folder structure | Genera estructura de carpetas con arquitectura hexagonal |

---

## Opciones del CLI / CLI Options

**ES:** Referencia completa de todas las flags disponibles.

**EN:** Full reference of all available flags.

| Option | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| `--type` | Generate TypeScript types from a single API response. Saves to `src/types/{endpoint}.ts` | Genera tipos TypeScript desde una respuesta de API. Guarda en `src/types/{endpoint}.ts` |
| `--swagger` | Generate all TypeScript DTOs from a Swagger/OpenAPI spec. Saves to `src/types/api-docs.ts` | Genera todos los DTOs TypeScript de un spec Swagger/OpenAPI. Guarda en `src/types/api-docs.ts` |
| `--ddd` | Generate DDD hexagonal architecture folders and stubs | Genera carpetas DDD y stubs de puertos hexagonales |
| `--domain=<name>` | Bounded context name (only with `--ddd`) | Nombre del contexto acotado (solo con `--ddd`) |
| `--port=<name>` | Driven port interface name (only with `--ddd`) | Nombre de la interfaz del puerto outbound (solo con `--ddd`) |
| `--out=<dir>` | Output directory for `--ddd` (default: `./<domain-slug>/`) | Directorio de salida para `--ddd` (por defecto: `./<domain-slug>/`) |
| `--actions=<list>` | Comma-separated domain actions (only with `--ddd`) | Acciones de dominio separadas por coma (solo con `--ddd`) |
| `--method=<METHOD>` | HTTP method: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`. Default: `GET` | Método HTTP: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`. Por defecto: `GET` |
| `--body=<body>` | JSON body for the request | Cuerpo JSON para la petición |
| `--header=<key:val>` | Custom HTTP header (repeatable) | Cabecera HTTP personalizada (repetible) |
| `--headers=<key:val>` | Alias for `--header` | Alias de `--header` |
| `--help`, `-h` | Show help | Mostrar ayuda |

---

## Modo 1: Simple Fetch

**ES:** El modo más sencillo. Haz una petición HTTP y visualiza la respuesta JSON directamente en tu terminal. Ideal para inspeccionar endpoints rápidamente.

**EN:** The simplest mode. Make an HTTP request and view the JSON response directly in your terminal. Ideal for quickly inspecting endpoints.

```bash
# Basic GET request
bytekit https://jsonplaceholder.typicode.com/users/1

# POST with body and custom header
bytekit --method=POST \
  --body='{"title":"Hello","body":"World","userId":1}' \
  --header="Authorization:Bearer my-token" \
  https://jsonplaceholder.typicode.com/posts
```

**Output / Salida:**

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz"
}
```

> 📖 **EN:** For more details see the sub-pages linked below.
> 📖 **ES:** Para más detalles consulta las sub-páginas enlazadas abajo.

---

## Modo 2: Type Generation

**ES:** Genera interfaces TypeScript automáticamente a partir de la respuesta JSON de un endpoint. Perfecto para tipar tus llamadas a APIs REST.

**EN:** Automatically generates TypeScript interfaces from a JSON endpoint response. Perfect for typing your REST API calls.

```bash
# Generate types from a GET endpoint
bytekit --type https://jsonplaceholder.typicode.com/users/1

# Generate types from a POST endpoint
bytekit --type --method=POST \
  --body='{"name":"test"}' \
  https://api.example.com/users
```

**ES:** Esto creará `src/types/users.ts` con interfaces inferidas del JSON:

**EN:** This creates `src/types/users.ts` with interfaces inferred from the JSON:

```typescript
// Auto-generated types from API response
// Generated at 2026-03-27T12:00:00.000Z

export interface Users {
  id: number;
  name: string;
  username: string;
  email: string;
  address: {
    street: string;
    suite: string;
    city: string;
    zipcode: string;
  };
}
```

> 📖 **Full documentation / Documentación completa:** [[CLI Type Generator]]

---

## Modo 3: Swagger Generation

**ES:** Lee un spec OpenAPI/Swagger y genera automáticamente *todos* los DTOs como interfaces TypeScript. Si le das la URL de la documentación (Swagger UI), intentará descubrir el JSON automáticamente.

**EN:** Reads an OpenAPI/Swagger spec and automatically generates *all* DTOs as TypeScript interfaces. If you provide the Swagger UI URL, it will auto-discover the JSON spec.

```bash
# From a direct spec URL
bytekit --swagger https://petstore.swagger.io/v2/swagger.json

# From a Swagger UI page (auto-discovers JSON spec)
bytekit --swagger https://petstore.swagger.io
```

**ES:** Genera `src/types/api-docs.ts` con todas las interfaces del spec:

**EN:** Generates `src/types/api-docs.ts` with all interfaces from the spec:

```typescript
/**
 * Auto-generated types from Swagger/OpenAPI
 * Generated at 2026-03-27T12:00:00.000Z
 */

export interface Pet {
  id: number;
  name: string;
  status?: 'available' | 'pending' | 'sold';
  category?: Category;
  tags?: Tag[];
}

export interface Category {
  id: number;
  name: string;
}
```

> 📖 **Full documentation / Documentación completa:** [[CLI Swagger Generator]]

---

## Modo 4: DDD Scaffolding

**ES:** Genera una estructura de carpetas completa con arquitectura hexagonal (Domain-Driven Design). Crea entidades, interfaces de repositorio, casos de uso y adaptadores HTTP.

**EN:** Generates a full folder structure with hexagonal architecture (Domain-Driven Design). Creates entities, repository interfaces, use cases, and HTTP adapters.

```bash
# Basic DDD scaffold
bytekit --ddd --domain=orders --port=OrderRepository

# With custom actions and output directory
bytekit --ddd \
  --domain="User Management" \
  --port=UserRepository \
  --actions=create,findById,update,delete \
  --out=./apps/users

# Minimal scaffold (no actions)
bytekit --ddd --domain=Product --port=ProductRepository
```

**ES:** Esto genera una estructura como:

**EN:** This generates a structure like:

```
orders/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── aggregates/
│   ├── events/
│   ├── repositories/
│   └── services/
├── application/
│   ├── use-cases/
│   ├── dto/
│   └── ports/
│       ├── inbound/
│       └── outbound/
│           └── OrderRepository.ts   ← driven port interface
├── infrastructure/
│   ├── persistence/
│   └── config/
└── presentation/
    └── http/
        ├── routes/
        └── controllers/
```

**ES:** Cuando usas `--actions`, se genera un caso de uso y un método en la interfaz del repositorio por cada acción:

**EN:** When using `--actions`, a use case and a repository interface method is generated for each action:

```bash
bytekit --ddd --domain=Product --port=ProductRepository --actions=create,findById,update,delete
```

```typescript
// application/ports/outbound/ProductRepository.ts
export interface ProductRepository {
  create(data: Partial<Product>): Promise<Product>;
  findById(id: string): Promise<Product | null>;
  update(id: string, data: Partial<Product>): Promise<Product>;
  delete(id: string): Promise<void>;
}
```

---

## Combinando opciones / Combining Options

**ES:** Las flags `--method`, `--body`, `--header` funcionan tanto con Simple Fetch como con `--type`:

**EN:** The `--method`, `--body`, `--header` flags work with both Simple Fetch and `--type`:

```bash
# Authenticated POST with type generation
bytekit --type \
  --method=POST \
  --body='{"email":"john@example.com","password":"secret"}' \
  --header="X-Api-Key:abc123" \
  https://api.example.com/auth/login

# Multiple headers
bytekit --header="Authorization:Bearer token123" \
  --header="Accept-Language:es" \
  https://api.example.com/profile
```

---

## Ayuda rápida / Quick Help

```bash
bytekit --help
# or
bytekit -h
```

**Output / Salida:**

```
bytekit CLI - API Inspection & Type Generation

Usage:
  bytekit [options] <url>

Options:
  --type                Generate TypeScript types from a single API response.
  --swagger             Generate all TypeScript DTOs from a Swagger/OpenAPI spec.
  --ddd                 Generate DDD hexagonal architecture folders and stubs.
  --domain=<name>       Bounded context (with --ddd).
  --port=<name>         Driven port interface name (with --ddd).
  --out=<dir>           Output directory for --ddd.
  --actions=<list>      Comma-separated domain actions (with --ddd).
  --method=<METHOD>     HTTP method (GET, POST, PUT, DELETE, PATCH). Default: GET.
  --body=<body>         JSON body for the request.
  --header=<key:val>    Custom HTTP header (can be used multiple times).
  --headers=<key:val>   Alias for --header.

Examples:
  bytekit https://api.example.com/users
  bytekit --type https://api.example.com/users
  bytekit --swagger https://api.example.com/swagger.json
  bytekit --ddd --domain=orders --port=OrderRepository
```

---

## Véase También / See Also

- [[CLI Type Generator]] — Documentación detallada del generador de tipos / Detailed type generator docs
- [[CLI Swagger Generator]] — Documentación detallada del generador Swagger / Detailed Swagger generator docs
- [[ApiClient]] — Cliente HTTP de Bytekit / Bytekit HTTP client
- [[SchemaAdapter]] — Adaptador de esquemas / Schema adapter
