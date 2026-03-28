# 💾 StorageManager

> **EN:** A simple typed wrapper around `localStorage` / `sessionStorage` with automatic TTL (expiration) support. Expired items are auto-cleaned on read.
>
> **ES:** Un wrapper tipado simple sobre `localStorage` / `sessionStorage` con soporte automático de TTL (expiración). Los elementos expirados se limpian automáticamente al leer.

---

## 📦 Import

```typescript
import { StorageManager } from "bytekit/storage-utils";
// or | o también:
import { StorageManager } from "bytekit";
```

---

## ⚙️ Constructor

```typescript
const storage = new StorageManager(storage?: Storage);
```

| Parameter / Parámetro | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `storage` | `Storage` | `localStorage` | The Storage backend to use | El backend de Storage a usar |

> **EN:** Pass `sessionStorage` if you want data to be cleared when the browser tab closes.
>
> **ES:** Pasa `sessionStorage` si quieres que los datos se borren cuando se cierre la pestaña del navegador.

---

## 📋 Methods / Métodos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `set` | `set<T>(key: string, value: T, ttlMs?: number): void` | Stores a value, optionally with a TTL in milliseconds | Almacena un valor, opcionalmente con un TTL en milisegundos |
| `get` | `get<T>(key: string): T \| null` | Retrieves a value. Returns `null` if missing or expired. | Obtiene un valor. Devuelve `null` si falta o expiró. |
| `remove` | `remove(key: string): void` | Removes a specific key | Elimina una clave específica |
| `clear` | `clear(): void` | Clears all data in the storage backend | Limpia todos los datos del backend de storage |

---

## 🧠 How It Works / Cómo Funciona

> **EN:** StorageManager serializes values to JSON and stores them alongside an expiration timestamp. When you call `get()`, it checks if the expiration has passed — if so, it automatically removes the item and returns `null`. This provides a clean TTL mechanism on top of the standard Web Storage API.
>
> **ES:** StorageManager serializa los valores a JSON y los almacena junto con un timestamp de expiración. Cuando llamas a `get()`, verifica si la expiración ha pasado — si es así, automáticamente elimina el item y devuelve `null`. Esto proporciona un mecanismo limpio de TTL sobre la API estándar de Web Storage.

### Internal Storage Format / Formato Interno de Almacenamiento

```json
{
  "value": { "your": "data" },
  "expires": 1711540800000
}
```

> **EN:** If no TTL is provided, `expires` is `null` and the item never auto-expires.
>
> **ES:** Si no se proporciona TTL, `expires` es `null` y el item nunca expira automáticamente.

---

## 💡 Examples / Ejemplos

### Basic Usage / Uso Básico

```typescript
import { StorageManager } from "bytekit/storage-utils";

const storage = new StorageManager();

// EN: Store a user object
storage.set("user", { id: 1, name: "Alice" });

// EN: Retrieve it (typed)
const user = storage.get<{ id: number; name: string }>("user");
console.log(user); // { id: 1, name: "Alice" }

// EN: Remove it
storage.remove("user");
console.log(storage.get("user")); // null
```

### With TTL / Con TTL

```typescript
const storage = new StorageManager();

// EN: Token expires in 1 hour
// ES: Token expira en 1 hora
storage.set("auth_token", "eyJhbGciOi...", 3600_000);

// EN: Before expiry
console.log(storage.get<string>("auth_token")); // "eyJhbGciOi..."

// EN: After 1 hour → auto-cleaned
// ES: Después de 1 hora → limpiado automáticamente
console.log(storage.get<string>("auth_token")); // null
```

### With sessionStorage / Con sessionStorage

```typescript
// EN: Data is cleared when the browser tab closes
// ES: Los datos se borran cuando se cierra la pestaña
const session = new StorageManager(sessionStorage);

session.set("wizard_step", 3);
console.log(session.get<number>("wizard_step")); // 3
// Closes tab → data gone / Cierra pestaña → datos eliminados
```

### Form Draft Persistence / Persistencia de Borradores de Formulario

```typescript
const storage = new StorageManager();

// EN: Save form draft — expires in 24 hours
// ES: Guardar borrador del formulario — expira en 24 horas
function saveDraft(formData: Record<string, string>) {
  storage.set("form_draft", formData, 86400_000);
}

function loadDraft(): Record<string, string> | null {
  return storage.get<Record<string, string>>("form_draft");
}

// EN: Clear on successful submit
// ES: Limpiar al enviar exitosamente
function onSubmitSuccess() {
  storage.remove("form_draft");
}
```

### Clear All / Limpiar Todo

```typescript
const storage = new StorageManager();

storage.set("a", 1);
storage.set("b", 2);
storage.clear(); // All gone / Todo eliminado
```

---

## ⚠️ Important Notes / Notas Importantes

> **EN:** StorageManager relies on the Web Storage API (`localStorage` / `sessionStorage`). It will **not work** in Node.js environments without a polyfill. For isomorphic caching, use [[CacheManager]] instead.
>
> **ES:** StorageManager depende de la API de Web Storage (`localStorage` / `sessionStorage`). **No funcionará** en entornos Node.js sin un polyfill. Para caché isomórfico, usa [[CacheManager]] en su lugar.

> **EN:** The TTL check only happens on `get()`. Expired items are **not** proactively cleaned — they are removed lazily when accessed.
>
> **ES:** La verificación de TTL solo ocurre en `get()`. Los items expirados **no** se limpian proactivamente — se eliminan de forma perezosa cuando se acceden.

---

## 🔗 See Also / Véase También

- [[CacheManager]] — Multi-tier cache (memory + localStorage) with LRU eviction / Caché multi-nivel (memoria + localStorage) con desalojo LRU
- [[RequestCache]] — HTTP-specific cache with stale-while-revalidate / Caché específico para HTTP con stale-while-revalidate
- [[EnvManager]] — Read environment variables isomorphically / Leer variables de entorno de forma isomórfica
