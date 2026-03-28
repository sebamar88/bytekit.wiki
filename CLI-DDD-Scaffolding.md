# 🏗️ CLI DDD Scaffolding

**🇺🇸 English:** The `--ddd` mode scaffolds a full hexagonal (ports & adapters) architecture from a single command. It generates the folder structure, port interfaces, entities, repository contracts, use cases, and HTTP adapters — ready for clean DDD development.
**🇪🇸 Español:** El modo `--ddd` genera una arquitectura hexagonal (puertos y adaptadores) completa desde un solo comando. Crea la estructura de carpetas, interfaces de puertos, entidades, contratos de repositorio, casos de uso y adaptadores HTTP — lista para desarrollo DDD limpio.

---

## Fuente / Source

> `src/cli/ddd-boilerplate.ts`

---

## API Programática / Programmatic API

**EN:** You can also invoke the generator programmatically from TypeScript:

**ES:** También puedes invocar el generador de forma programática desde TypeScript:

```typescript
import { generateDddBoilerplate } from "bytekit/cli/ddd-boilerplate";

const result = await generateDddBoilerplate({
    domain: "Order Management",
    port: "OrderRepository",
    actions: ["create", "findById", "update", "delete"],
});

console.log(result.rootDir); // Absolute path to generated root
console.log(result.slug);    // "order-management"
```

### Firma / Signature

```typescript
export function generateDddBoilerplate(
    options: DddBoilerplateOptions
): Promise<{ rootDir: string; slug: string }>;
```

### DddBoilerplateOptions

| Property | Type | Required | Default | Description (EN) | Descripción (ES) |
|----------|------|----------|---------|-------------------|-------------------|
| `domain` | `string` | ✅ | — | Bounded context name (readable name or slug) | Nombre del contexto acotado (nombre legible o slug) |
| `port` | `string` | ✅ | — | Secondary (driven) port name, e.g. `"OrderRepository"` | Nombre del puerto secundario (driven), ej. `"OrderRepository"` |
| `outDir` | `string` | ❌ | `./<domain-slug>` | Output base directory | Directorio base de salida |
| `actions` | `string[]` | ❌ | `undefined` | Domain actions to scaffold, e.g. `["create", "findById"]` | Acciones de dominio a generar, ej. `["create", "findById"]` |

---

## Helper Functions / Funciones Auxiliares

**EN:** Two utility functions are exported for slug and name conversions:

**ES:** Se exportan dos funciones auxiliares para conversión de slugs y nombres:

### `slugifyDomain(domain: string): string`

Converts a domain name to kebab-case for use in paths and filenames.
Convierte un nombre de dominio a kebab-case para rutas y archivos.

```typescript
import { slugifyDomain } from "bytekit/cli/ddd-boilerplate";

slugifyDomain("Order Management");   // → "order-management"
slugifyDomain("userProfile");        // → "user-profile"
slugifyDomain("  My Cool API  ");    // → "my-cool-api"
slugifyDomain("");                   // → "domain" (fallback)
```

### `pascalFromKebabSlug(slug: string): string`

Converts a kebab-case slug to PascalCase for class and interface names.
Convierte un slug kebab-case a PascalCase para nombres de clases e interfaces.

```typescript
import { pascalFromKebabSlug } from "bytekit/cli/ddd-boilerplate";

pascalFromKebabSlug("order-management"); // → "OrderManagement"
pascalFromKebabSlug("user-profile");     // → "UserProfile"
```

---

## Uso desde la terminal / Terminal Usage

```bash
bytekit --ddd --domain=<name> --port=<name> [--out=<dir>] [--actions=<list>]
```

### Opciones / Options

| Option | Description (EN) | Descripción (ES) |
|--------|-------------------|-------------------|
| `--ddd` | Activate DDD scaffolding mode | Activar modo de scaffolding DDD |
| `--domain=<name>` | Bounded context name | Nombre del contexto acotado |
| `--port=<name>` | Outbound port interface name | Nombre de la interfaz del puerto outbound |
| `--out=<dir>` | Output directory (default: `./<domain-slug>/`) | Directorio de salida (por defecto: `./<domain-slug>/`) |
| `--actions=<list>` | Comma-separated domain actions | Acciones de dominio separadas por coma |

---

## Estructura generada / Generated Folder Structure

**EN:** The generator always creates the following hexagonal architecture tree. Every leaf folder gets a `.gitkeep` file (except port directories, which get interface stubs).

**ES:** El generador siempre crea la siguiente estructura hexagonal. Cada carpeta hoja recibe un archivo `.gitkeep` (excepto los directorios de puertos, que reciben stubs de interfaces).

```
<domain-slug>/
├── domain/                          ← 🧠 Core domain logic
│   ├── entities/                    ← Aggregate roots & entities
│   ├── value-objects/               ← Immutable value types
│   ├── aggregates/                  ← Aggregate boundaries
│   ├── events/                      ← Domain events
│   ├── repositories/                ← Repository contracts (interfaces)
│   └── services/                    ← Domain services
├── application/                     ← 🎯 Use cases & orchestration
│   ├── use-cases/                   ← One class per action
│   ├── dto/                         ← Data transfer objects
│   └── ports/
│       ├── inbound/                 ← Primary port .ts (driving)
│       └── outbound/                ← Secondary port .ts (driven)
├── infrastructure/                  ← 🔌 External adapters
│   ├── persistence/                 ← DB / HTTP repository adapters
│   └── config/                      ← Infrastructure config
└── presentation/                    ← 🌐 Delivery mechanism
    └── http/
        ├── routes/                  ← Route definitions
        └── controllers/             ← HTTP controllers
```

---

## Modo básico (sin `--actions`) / Basic Mode (without `--actions`)

**EN:** Without `--actions`, the generator creates only the folder structure, `.gitkeep` placeholder files, and port interface stubs.

**ES:** Sin `--actions`, el generador crea solo la estructura de carpetas, archivos `.gitkeep` de marcador de posición, y stubs de interfaces de puertos.

### Ejemplo / Example

```bash
bytekit --ddd --domain="Payment Gateway" --port="PaymentProcessor"
```

**EN:** This creates:

**ES:** Esto crea:

```
payment-gateway/
├── domain/                         # Reglas de negocio e invariantes (Capa Central)
│   ├── entities/                   # Objetos con identidad (ej: Payment.ts)
│   ├── value-objects/              # Objetos sin identidad (ej: Money, Currency)
│   ├── aggregates/                 # Conjunto de entidades tratadas como unidad
│   ├── events/                     # Notificaciones de cambios (ej: PaymentApproved)
│   ├── repositories/               # Interfaces (Contratos) para persistencia
│   └── services/                   # Lógica que no pertenece a una sola entidad
├── application/                    # Casos de uso y orquestación
│   ├── use-cases/                  # Lógica de aplicación (ej: ProcessPayment.ts)
│   ├── dto/                        # Objetos de transferencia de datos
│   └── ports/                      # Definición de interfaces de comunicación
│       ├── inbound/                # Lo que la app expone (Primary Ports)
│       └── outbound/               # Lo que la app necesita (Secondary Ports)
├── infrastructure/                 # Implementaciones técnicas y herramientas
│   ├── persistence/                # Repositorios concretos (TypeORM, Prisma, etc.)
│   └── config/                     # Variables de entorno y constantes
└── presentation/                   # Interfaz de entrada (Drivers)
    └── http/
        ├── routes/                 # Definición de endpoints
        └── controllers/            # Manejo de requests y ejecución de Use Cases
```

### Generated port stubs / Stubs de puertos generados

**`application/ports/inbound/payment-gateway-primary.port.ts`**
```typescript
/**
 * Puerto primario (driving): contrato por el que el mundo exterior invoca la aplicación
 * (HTTP, CLI, jobs, mensajes, etc.). Los adaptadores de entrada lo implementan
 * o llaman a los casos de uso.
 *
 * Contexto: payment-gateway
 * Generado por bytekit --ddd
 */
export interface PaymentGatewayPrimaryPort {
    // Ej.: firmas que exponen comandos o consultas hacia el dominio / casos de uso
}
```

**`application/ports/outbound/payment-processor.port.ts`**
```typescript
/**
 * Puerto secundario (driven): contrato que la aplicación define para hablar con el exterior
 * (persistencia, APIs de terceros, sistema de archivos, colas, etc.).
 * Las implementaciones viven en infrastructure/.
 *
 * Puerto: PaymentProcessor
 * Contexto: payment-gateway
 * Generado por bytekit --ddd
 */
export interface PaymentProcessor {
    // Ej.: guardar o recuperar agregados, publicar eventos, llamar a un servicio externo
}
```

---

## Modo completo (`--actions`) / Full Mode (`--actions`)

**EN:** When `--actions` is provided, the generator **additionally** creates fully-wired DDD layer files:

**ES:** Cuando se proporciona `--actions`, el generador **además** crea archivos DDD completamente conectados:

| # | Layer | File | Description (EN) | Descripción (ES) |
|---|-------|------|-------------------|-------------------|
| 1 | **Entity** | `domain/entities/<slug>.entity.ts` | Class with `id`, `createdAt`, validation. Exports `<Pascal>EntityProps` interface. | Clase con `id`, `createdAt`, validación. Exporta interfaz `<Pascal>EntityProps`. |
| 2 | **Repository Interface** | `domain/repositories/i-<slug>.repository.ts` | Interface with one method per action | Interfaz con un método por acción |
| 3 | **Use Cases** | `application/use-cases/<action>-<slug>.use-case.ts` | One file per action; each class delegates to the repository | Un archivo por acción; cada clase delega al repositorio |
| 4 | **HTTP Adapter** | `infrastructure/persistence/http-<slug>.repository.ts` | Implements repository interface using `ApiClient` from `bytekit/api-client` | Implementa la interfaz del repositorio usando `ApiClient` de `bytekit/api-client` |

### Ejemplo completo / Full Example

```bash
bytekit --ddd \
  --domain="Order Management" \
  --port="OrderRepository" \
  --actions=create,findById,update,delete
```

**EN:** This generates all the base structure PLUS the following files:

**ES:** Esto genera toda la estructura base MÁS los siguientes archivos:

```
order-management/
├── domain/
│   ├── entities/
│   │   └── order-management.entity.ts          ← Entity class
│   ├── repositories/
│   │   └── i-order-management.repository.ts    ← Repository interface
│   └── ...
├── application/
│   ├── use-cases/
│   │   ├── create-order-management.use-case.ts
│   │   ├── find-by-id-order-management.use-case.ts
│   │   ├── update-order-management.use-case.ts
│   │   └── delete-order-management.use-case.ts
│   └── ports/
│       ├── inbound/order-management-primary.port.ts
│       └── outbound/order-repository.port.ts
├── infrastructure/
│   └── persistence/
│       └── http-order-management.repository.ts  ← HTTP adapter
└── presentation/
    └── ...
```

---

## Inferencia de acciones / Action Inference

**EN:** The generator infers the HTTP method, parameters, and return types from the action name:

**ES:** El generador infiere el método HTTP, parámetros y tipos de retorno a partir del nombre de la acción:

| Action Pattern | HTTP Verb | Parameters | Return Type | Example Actions |
|----------------|-----------|------------|-------------|-----------------|
| `create`, `add`, `save`, `insert` | `POST` | `entity: <Pascal>Entity` | `<Pascal>Entity` | `create`, `addOrder` |
| `update`, `replace` | `PUT` | `id: string`, `entity: <Pascal>Entity` | `<Pascal>Entity` | `update`, `replaceOrder` |
| `patch` | `PATCH` | `id: string`, `data: Partial<<Pascal>EntityProps>` | `<Pascal>Entity` | `patch` |
| `delete`, `remove`, `destroy` | `DELETE` | `id: string` | `void` | `delete`, `removeOrder` |
| `findAll`, `findMany`, `list`, `search` | `GET` | *(none)* | `<Pascal>Entity[]` | `findAll`, `listOrders` |
| `findById`, `get` *(default)* | `GET` | `id: string` | `<Pascal>Entity \| null` | `findById`, `getOrder` |

---

## Código generado — Ejemplo con `create` / Generated Code — Example with `create`

**EN:** Here is the exact code generated for the `create` action with domain `"Order Management"`:

**ES:** Este es el código exacto generado para la acción `create` con dominio `"Order Management"`:

### 1. Entity — `domain/entities/order-management.entity.ts`

```typescript
/**
 * Aggregate root entity for the OrderManagement bounded context.
 * Contains core domain invariants — keep business rules here, not in use cases.
 *
 * @generated bytekit --ddd
 */
export class OrderManagementEntity {
    readonly id: string;
    readonly createdAt: Date;

    constructor(props: OrderManagementEntityProps) {
        if (!props.id?.trim()) {
            throw new Error("OrderManagementEntity: 'id' is required and cannot be empty.");
        }
        this.id = props.id.trim();
        this.createdAt = props.createdAt ?? new Date();
    }
}

/** Constructor properties for {@link OrderManagementEntity}. */
export interface OrderManagementEntityProps {
    id: string;
    createdAt?: Date;
}
```

### 2. Repository Interface — `domain/repositories/i-order-management.repository.ts`

```typescript
import type { OrderManagementEntity } from "../entities/order-management.entity.js";

/**
 * Outbound port (secondary): persistence and data-access contract for OrderManagement.
 * Domain and application layers depend on this interface — never on its implementations.
 *
 * @generated bytekit --ddd
 */
export interface IOrderManagementRepository {
    create(entity: OrderManagementEntity): Promise<OrderManagementEntity>;
    findById(id: string): Promise<OrderManagementEntity | null>;
    update(id: string, entity: OrderManagementEntity): Promise<OrderManagementEntity>;
    delete(id: string): Promise<void>;
}
```

### 3. Use Case — `application/use-cases/create-order-management.use-case.ts`

```typescript
import type { IOrderManagementRepository } from "../../domain/repositories/i-order-management.repository.js";
import type { OrderManagementEntity } from "../../domain/entities/order-management.entity.js";

/**
 * Use case: Create OrderManagement.
 * Orchestrates domain logic without containing it — delegates to the repository port.
 *
 * @generated bytekit --ddd
 */
export class CreateOrderManagementUseCase {
    constructor(private readonly repository: IOrderManagementRepository) {}

    async execute(entity: OrderManagementEntity): Promise<OrderManagementEntity> {
        return this.repository.create(entity);
    }
}
```

### 4. HTTP Adapter — `infrastructure/persistence/http-order-management.repository.ts`

```typescript
import { ApiClient } from "bytekit/api-client";
import type { OrderManagementEntity } from "../../domain/entities/order-management.entity.js";
import type { IOrderManagementRepository } from "../../domain/repositories/i-order-management.repository.js";

/**
 * HTTP adapter: implements {@link IOrderManagementRepository} using {@link ApiClient} from bytekit.
 * Lives in the infrastructure layer — domain and application layers must not import this class.
 *
 * @generated bytekit --ddd
 */
export class HttpOrderManagementRepository implements IOrderManagementRepository {
    constructor(private readonly client: ApiClient) {}

    async create(entity: OrderManagementEntity): Promise<OrderManagementEntity> {
        return this.client.post<OrderManagementEntity>("/order-management", entity);
    }

    async findById(id: string): Promise<OrderManagementEntity | null> {
        return this.client.get<OrderManagementEntity | null>(`/order-management/${id}`);
    }

    async update(id: string, entity: OrderManagementEntity): Promise<OrderManagementEntity> {
        return this.client.put<OrderManagementEntity>(`/order-management/${id}`, entity);
    }

    async delete(id: string): Promise<void> {
        await this.client.delete<void>(`/order-management/${id}`);
    }
}
```

---

## Diagrama de dependencias / Dependency Diagram

**EN:** The generated code follows the Dependency Rule — inner layers never depend on outer layers:

**ES:** El código generado sigue la Regla de Dependencia — las capas internas nunca dependen de las externas:

```
┌──────────────────────────────────────────────────────────┐
│  presentation/http        (controllers, routes)          │
│    ↓ calls                                               │
│  application/use-cases    (CreateOrderUseCase, ...)      │
│    ↓ depends on interface                                │
│  domain/repositories      (IOrderRepository)             │
│    ↑ implements                                          │
│  infrastructure/persistence (HttpOrderRepository)        │
│    ↓ uses                                                │
│  bytekit/api-client       (ApiClient)                    │
└──────────────────────────────────────────────────────────┘
```

---

## Tips / Consejos

- **EN:** You can combine any actions: `--actions=create,findById,findAll,update,patch,delete`
- **ES:** Puedes combinar cualquier acción: `--actions=create,findById,findAll,update,patch,delete`

- **EN:** Custom action names also work — they default to `GET` with `id` parameter if the name doesn't match any known pattern.
- **ES:** Los nombres de acción personalizados también funcionan — por defecto usan `GET` con parámetro `id` si el nombre no coincide con ningún patrón conocido.

- **EN:** The `outDir` option lets you place the generated code anywhere: `--out=src/modules/orders`
- **ES:** La opción `outDir` permite colocar el código generado en cualquier lugar: `--out=src/modules/orders`

- **EN:** All generated files include a `@generated bytekit --ddd` JSDoc tag for easy identification.
- **ES:** Todos los archivos generados incluyen una etiqueta JSDoc `@generated bytekit --ddd` para fácil identificación.

---

## Véase también / See Also

- [CLI Overview](CLI-Overview) — All CLI modes and global options
- [Type Generator](CLI-Type-Generator) — Generate TypeScript types from API responses
- [Swagger Generator](CLI-Swagger-Generator) — Generate DTOs from OpenAPI/Swagger specs
- [ApiClient](ApiClient) — The HTTP client used by the generated HTTP adapter
- [RetryPolicy](RetryPolicy) — Add retry strategies to your API calls
- [CircuitBreaker](CircuitBreaker) — Protect your services with the circuit breaker pattern
