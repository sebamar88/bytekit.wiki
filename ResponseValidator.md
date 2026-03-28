# ✅ ResponseValidator

> **EN:** A lightweight, zero-dependency response validator built into bytekit. Validates data against a declarative schema without requiring external libraries.
>
> **ES:** Un validador de respuestas ligero, sin dependencias externas, integrado en bytekit. Valida datos contra un esquema declarativo sin requerir librerías externas.

---

## 📦 Import

```typescript
import { ResponseValidator, ValidationSchema, ValidationError } from "bytekit/response-validator";
// or | o también:
import { ResponseValidator } from "bytekit";
```

---

## 📐 API Overview / Resumen de la API

### Static Method / Método Estático

```typescript
ResponseValidator.validate(
  data: unknown,
  schema: ValidationSchema,
  path?: string  // default: "root"
): ValidationError[]
```

> **EN:** Returns an **array of errors**. An empty array means the data is valid.
>
> **ES:** Devuelve un **arreglo de errores**. Un arreglo vacío significa que los datos son válidos.

### ValidationError

```typescript
interface ValidationError {
  path: string;    // e.g., "root.user.email"
  message: string; // e.g., "Value is required"
  value?: unknown; // The actual value that failed validation
}
```

---

## 📋 ValidationSchema Properties / Propiedades del Esquema

| Property / Propiedad | Type / Tipo | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `type` | `"object" \| "array" \| "string" \| "number" \| "boolean"` | Expected data type | Tipo de dato esperado |
| `required` | `boolean` | If `true`, value must not be `null` or `undefined` | Si es `true`, el valor no puede ser `null` ni `undefined` |
| `properties` | `Record<string, ValidationSchema>` | Nested schemas for object properties | Esquemas anidados para propiedades de objeto |
| `items` | `ValidationSchema` | Schema for each element in an array | Esquema para cada elemento de un arreglo |
| `minLength` | `number` | Minimum string length | Longitud mínima de cadena |
| `maxLength` | `number` | Maximum string length | Longitud máxima de cadena |
| `minimum` | `number` | Minimum numeric value | Valor numérico mínimo |
| `maximum` | `number` | Maximum numeric value | Valor numérico máximo |
| `pattern` | `RegExp \| string` | Regex pattern the string must match | Patrón regex que la cadena debe cumplir |
| `enum` | `unknown[]` | Allowed values (whitelist) | Valores permitidos (lista blanca) |
| `custom` | `(value: unknown) => boolean \| string` | Custom validation function. Return `true` for valid, or a string error message. | Función de validación personalizada. Retorna `true` si es válido, o un mensaje de error. |

---

## 💡 Examples / Ejemplos

### Basic Object Validation / Validación Básica de Objetos

```typescript
import { ResponseValidator } from "bytekit/response-validator";

const schema = {
  type: "object" as const,
  properties: {
    name: { type: "string" as const, required: true, minLength: 1 },
    age: { type: "number" as const, minimum: 0, maximum: 150 },
    email: { type: "string" as const, pattern: /^[^@]+@[^@]+\.[^@]+$/ },
  },
};

const errors = ResponseValidator.validate(
  { name: "", age: -5, email: "invalid" },
  schema
);

console.log(errors);
// [
//   { path: "root.name", message: "String length must be at least 1", value: "" },
//   { path: "root.age", message: "Number must be at least 0", value: -5 },
//   { path: "root.email", message: "String does not match pattern ...", value: "invalid" }
// ]
```

### Array Validation / Validación de Arreglos

```typescript
const schema = {
  type: "array" as const,
  items: {
    type: "object" as const,
    properties: {
      id: { type: "number" as const, required: true },
      name: { type: "string" as const, required: true },
    },
  },
};

const errors = ResponseValidator.validate(
  [{ id: 1, name: "Alice" }, { id: null, name: "" }],
  schema
);
// errors for root[1].id → "Value is required"
```

### Required Fields / Campos Obligatorios

```typescript
const schema = {
  type: "object" as const,
  properties: {
    token: { type: "string" as const, required: true },
  },
};

const errors = ResponseValidator.validate({ token: undefined }, schema);
// [{ path: "root.token", message: "Value is required", value: undefined }]
```

### Enum Validation / Validación con Enum

```typescript
const schema = {
  type: "string" as const,
  enum: ["active", "inactive", "suspended"],
};

const errors = ResponseValidator.validate("deleted", schema);
// [{ path: "root", message: "Value must be one of: active, inactive, suspended", value: "deleted" }]
```

### Custom Validation / Validación Personalizada

```typescript
const schema = {
  type: "string" as const,
  custom: (value: unknown) => {
    if (typeof value === "string" && value.startsWith("sk_")) return true;
    return "API key must start with 'sk_'";
  },
};

const errors = ResponseValidator.validate("pk_123", schema);
// [{ path: "root", message: "API key must start with 'sk_'", value: "pk_123" }]
```

### With ApiClient / Con ApiClient

```typescript
import { ApiClient } from "bytekit/api-client";

const client = new ApiClient({ baseUrl: "https://api.example.com" });

const user = await client.get("/users/1", {
  validateResponse: {
    type: "object",
    properties: {
      id: { type: "number", required: true },
      name: { type: "string", required: true, minLength: 1 },
      role: { type: "string", enum: ["admin", "user", "guest"] },
    },
  },
});
```

### Pattern with String / Patrón con String

```typescript
// EN: You can use either a RegExp object or a string pattern
// ES: Puedes usar un objeto RegExp o un patrón string
const schema = {
  type: "string" as const,
  pattern: "^[A-Z]{2}\\d{4}$", // e.g., "AB1234"
};
```

---

## ⚠️ Important Notes / Notas Importantes

> **EN:** ResponseValidator is a **lightweight built-in** option for simple validation needs. For production applications with complex schemas, we recommend using [[SchemaAdapter]] with **Zod** or **Valibot** for better error messages, type inference, and composability.
>
> **ES:** ResponseValidator es una opción **ligera e integrada** para necesidades de validación simples. Para aplicaciones en producción con esquemas complejos, recomendamos usar [[SchemaAdapter]] con **Zod** o **Valibot** para mejores mensajes de error, inferencia de tipos y composabilidad.

---

## 🔗 See Also / Véase También

- [[SchemaAdapter]] — Plug Zod/Valibot for production validation / Conecta Zod/Valibot para validación en producción
- [[ApiClient]] — HTTP client that accepts both ValidationSchema and SchemaAdapter / Cliente HTTP que acepta tanto ValidationSchema como SchemaAdapter
