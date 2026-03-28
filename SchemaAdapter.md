# 🔌 SchemaAdapter

> **EN:** A generic interface to plug any validation library (Zod, Valibot, ArkType…) into bytekit's ApiClient for type-safe response validation.
>
> **ES:** Una interfaz genérica para conectar cualquier librería de validación (Zod, Valibot, ArkType…) al ApiClient de bytekit para validación de respuestas con tipado seguro.

---

## 📦 Import

```typescript
import {
  zodAdapter,
  valibotAdapter,
  isSchemaAdapter,
} from "bytekit/schema-adapter";
// or | o también:
import { zodAdapter, valibotAdapter, isSchemaAdapter } from "bytekit";
```

---

## 📐 Interface / Interfaz

```typescript
interface SchemaAdapter<T = unknown> {
  parse: (data: unknown) => T;
}
```

> **EN:** Any object that has a `parse(data): T` method qualifies as a SchemaAdapter. Zod schemas already satisfy this interface out of the box.
>
> **ES:** Cualquier objeto que tenga un método `parse(data): T` califica como SchemaAdapter. Los esquemas de Zod ya satisfacen esta interfaz directamente.

---

## 📋 Functions / Funciones

| Function / Función | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `zodAdapter` | `zodAdapter<T>(schema: { parse: (data: unknown) => T }): SchemaAdapter<T>` | Wraps a Zod schema into a SchemaAdapter | Envuelve un esquema Zod en un SchemaAdapter |
| `valibotAdapter` | `valibotAdapter<T>(schema: unknown, parseFn: (schema, data) => T): SchemaAdapter<T>` | Wraps a Valibot schema + parse function | Envuelve un esquema Valibot + función parse |
| `isSchemaAdapter` | `isSchemaAdapter(obj: unknown): obj is SchemaAdapter` | Type guard — checks if an object is a SchemaAdapter | Type guard — verifica si un objeto es un SchemaAdapter |

---

## 🧠 How It Works / Cómo Funciona

> **EN:** SchemaAdapter decouples bytekit from any specific validation library. You provide a thin adapter that converts your schema into a standard `{ parse }` interface. When used with ApiClient's `validateResponse` option, the response data is automatically validated and typed after parsing the JSON.
>
> **ES:** SchemaAdapter desacopla bytekit de cualquier librería de validación específica. Provees un adaptador ligero que convierte tu esquema en una interfaz estándar `{ parse }`. Al usarlo con la opción `validateResponse` del ApiClient, los datos de respuesta se validan y tipan automáticamente después de parsear el JSON.

```
API Response (JSON)  →  JSON.parse()  →  SchemaAdapter.parse()  →  Typed & Validated Data
                                                                         ↑
                                                          Throws if invalid / Lanza error si es inválido
```

---

## 💡 Examples / Ejemplos

### With Zod / Con Zod

```typescript
import { z } from "zod";
import { zodAdapter } from "bytekit/schema-adapter";
import { ApiClient } from "bytekit/api-client";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

const client = new ApiClient({ baseUrl: "https://api.example.com" });

// EN: Response is automatically validated and typed as User
// ES: La respuesta se valida automáticamente y se tipa como User
const user = await client.get<User>("/users/1", {
  validateResponse: zodAdapter(UserSchema),
});

console.log(user.name); // ✅ TypeScript knows this is a string
```

### Zod — Direct Pass (No Wrapper Needed) / Paso Directo (Sin Wrapper)

```typescript
import { z } from "zod";
import { ApiClient } from "bytekit/api-client";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
});

// EN: Zod schemas already have .parse(), so they work directly!
// ES: ¡Los esquemas Zod ya tienen .parse(), así que funcionan directamente!
const user = await client.get<z.infer<typeof UserSchema>>("/users/1", {
  validateResponse: UserSchema,
});
```

### With Valibot / Con Valibot

```typescript
import { object, string, number, parse } from "valibot";
import { valibotAdapter } from "bytekit/schema-adapter";
import { ApiClient } from "bytekit/api-client";

const UserSchema = object({
  id: number(),
  name: string(),
  email: string(),
});

const client = new ApiClient({ baseUrl: "https://api.example.com" });

const user = await client.get("/users/1", {
  validateResponse: valibotAdapter(UserSchema, parse),
});
```

### Type Guard / Guardia de Tipo

```typescript
import { isSchemaAdapter } from "bytekit/schema-adapter";

function validate(schemaOrAdapter: unknown) {
  if (isSchemaAdapter(schemaOrAdapter)) {
    // EN: Safe to call .parse()
    // ES: Seguro llamar a .parse()
    const result = schemaOrAdapter.parse(data);
  }
}
```

### Custom Adapter / Adaptador Personalizado

```typescript
// EN: You can create an adapter for any library that validates data
// ES: Puedes crear un adaptador para cualquier librería que valide datos
import type { SchemaAdapter } from "bytekit/schema-adapter";

function myCustomAdapter<T>(validateFn: (data: unknown) => T): SchemaAdapter<T> {
  return {
    parse: (data: unknown) => validateFn(data),
  };
}
```

---

## ⚠️ Important Notes / Notas Importantes

> **EN:** The `parse` method should **throw** an error if validation fails — do not return `null` or `undefined`. This ensures ApiClient can properly handle validation failures.
>
> **ES:** El método `parse` debe **lanzar** un error si la validación falla — no retornes `null` o `undefined`. Esto asegura que ApiClient pueda manejar correctamente los fallos de validación.

---

## 🔗 See Also / Véase También

- [[ResponseValidator]] — Built-in lightweight validator (no external deps) / Validador ligero integrado (sin deps externas)
- [[ApiClient]] — HTTP client that consumes SchemaAdapter / Cliente HTTP que consume SchemaAdapter
