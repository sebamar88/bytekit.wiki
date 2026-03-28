# 🔀 DiffUtils

> **EN:** Static utilities for comparing objects, generating patches, and tracking changes. Deep and shallow diff, patch/unpatch, and merge support.
>
> **ES:** Utilidades estáticas para comparar objetos, generar parches y rastrear cambios. Diff profundo y superficial, patch/unpatch, y soporte para merge.

---

## ¿Por qué DiffUtils? / Why DiffUtils?

**ES:** Cuando necesitas detectar exactamente qué cambió entre dos versiones de un objeto — para auditoría, undo/redo, sincronización optimista, o simplemente para logging — `DiffUtils` te da herramientas precisas con soporte para rutas anidadas, patches reversibles y resúmenes legibles.

**EN:** When you need to detect exactly what changed between two versions of an object — for auditing, undo/redo, optimistic sync, or simply logging — `DiffUtils` gives you precise tools with nested path support, reversible patches, and human-readable summaries.

---

## 📦 Import

```typescript
import { DiffUtils } from "bytekit/diff-utils";
// or from the barrel | o desde el barrel:
import { DiffUtils } from "bytekit";
```

---

## 📋 Static Methods / Métodos Estáticos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `deepEqual` | `deepEqual(a: unknown, b: unknown): boolean` | Deep recursive equality check | Verificación profunda de igualdad recursiva |
| `diff` | `diff(oldObj: Record<string, unknown>, newObj: Record<string, unknown>): DiffResult` | Shallow diff — returns changed, added, removed top-level keys | Diff superficial — retorna claves de primer nivel cambiadas, agregadas, eliminadas |
| `deepDiff` | `deepDiff(oldObj: unknown, newObj: unknown, prefix?: string): DiffResult` | Deep diff — recursive comparison with dot-notation paths | Diff profundo — comparación recursiva con rutas dot-notation |
| `createPatch` | `createPatch(oldObj: Record<string, unknown>, newObj: Record<string, unknown>): Patch[]` | Generate JSON Patch-like operations from old to new | Genera operaciones tipo JSON Patch de viejo a nuevo |
| `applyPatch` | `applyPatch(obj: Record<string, unknown>, patches: Patch[]): Record<string, unknown>` | Apply patches to an object (returns new object) | Aplica parches a un objeto (retorna nuevo objeto) |
| `reversePatch` | `reversePatch(patches: Patch[]): Patch[]` | Reverse patches for undo operations | Invierte parches para operaciones de deshacer |
| `merge` | `merge(obj1: Record<string, unknown>, obj2: Record<string, unknown>, strategy?: "first" \| "second" \| "merge"): Record<string, unknown>` | Merge two objects with conflict resolution strategy | Combina dos objetos con estrategia de resolución de conflictos |
| `getSummary` | `getSummary(diff: DiffResult): string` | Human-readable summary of changes | Resumen legible de los cambios |

---

## 🧩 Types / Tipos

### DiffResult

```typescript
interface DiffResult {
  changed: string[];  // Keys/paths that changed value | Claves/rutas que cambiaron de valor
  added:   string[];  // Keys/paths present only in newObj | Claves/rutas presentes solo en newObj
  removed: string[];  // Keys/paths present only in oldObj | Claves/rutas presentes solo en oldObj
}
```

### Patch

```typescript
interface Patch {
  op: "add" | "remove" | "replace";  // Operation type | Tipo de operación
  path: string;                       // Property path | Ruta de la propiedad
  value?: unknown;                    // New value (for add/replace) | Valor nuevo (para add/replace)
  oldValue?: unknown;                 // Previous value (for remove/replace) | Valor anterior (para remove/replace)
}
```

---

## 🧠 How It Works / Cómo Funciona

> **EN:** `diff()` compares top-level keys using `deepEqual`. `deepDiff()` walks the object tree recursively, building dot-notation paths (e.g., `"address.city"`). `createPatch()` converts a `DiffResult` into `Patch[]` operations (`add`, `remove`, `replace`), which can be applied with `applyPatch()` or reversed with `reversePatch()` for undo support.
>
> **ES:** `diff()` compara claves de primer nivel usando `deepEqual`. `deepDiff()` recorre el árbol de objetos recursivamente, construyendo rutas dot-notation (ej. `"address.city"`). `createPatch()` convierte un `DiffResult` en operaciones `Patch[]` (`add`, `remove`, `replace`), que se pueden aplicar con `applyPatch()` o invertir con `reversePatch()` para soporte de deshacer.

```
   oldObj                newObj
┌───────────┐      ┌───────────┐
│ name: Ana │      │ name: Ana │
│ age: 25   │      │ age: 26   │  ← changed
│ city: BCN │      │ role: dev │  ← city removed, role added
└───────────┘      └───────────┘
         │                │
         └──── diff() ────┘
                 │
         ┌──────▼──────┐
         │ changed:[age]│
         │ added:[role] │
         │ removed:[city│]
         └─────────────┘
```

---

## 💡 Examples / Ejemplos

### Shallow Diff / Diff Superficial

```typescript
import { DiffUtils } from "bytekit/diff-utils";

const oldUser = { name: "Ana", age: 25, city: "Barcelona" };
const newUser = { name: "Ana", age: 26, role: "developer" };

const result = DiffUtils.diff(oldUser, newUser);

console.log(result.changed); // ["age"]
console.log(result.added);   // ["role"]
console.log(result.removed); // ["city"]
```

### Deep Diff / Diff Profundo

```typescript
const oldConfig = {
  db: { host: "localhost", port: 5432 },
  cache: { ttl: 3600 },
};

const newConfig = {
  db: { host: "production.db", port: 5432 },
  cache: { ttl: 7200 },
  logging: { level: "info" },
};

const deepResult = DiffUtils.deepDiff(oldConfig, newConfig);

console.log(deepResult.changed); // ["db.host", "cache.ttl"]
console.log(deepResult.added);   // ["logging"]
console.log(deepResult.removed); // []
```

### deepEqual — Quick Equality Check

```typescript
// EN: Recursively compares two values
// ES: Compara dos valores recursivamente
console.log(DiffUtils.deepEqual({ a: 1 }, { a: 1 }));           // true
console.log(DiffUtils.deepEqual({ a: 1 }, { a: 2 }));           // false
console.log(DiffUtils.deepEqual([1, 2, 3], [1, 2, 3]));         // true
console.log(DiffUtils.deepEqual({ a: { b: 1 } }, { a: { b: 1 } })); // true
```

### createPatch & applyPatch — Patch Workflow

```typescript
const v1 = { name: "Ana", age: 25, city: "Barcelona" };
const v2 = { name: "Ana", age: 26, role: "developer" };

// EN: Generate patches from v1 → v2
// ES: Genera parches de v1 → v2
const patches = DiffUtils.createPatch(v1, v2);
console.log(patches);
// [
//   { op: "remove",  path: "city", oldValue: "Barcelona" },
//   { op: "replace", path: "age",  value: 26, oldValue: 25 },
//   { op: "add",     path: "role", value: "developer" }
// ]

// EN: Apply patches to reconstruct v2
// ES: Aplica parches para reconstruir v2
const reconstructed = DiffUtils.applyPatch(v1, patches);
console.log(reconstructed); // { name: "Ana", age: 26, role: "developer" }
```

### reversePatch — Undo / Deshacer

```typescript
// EN: Reverse the patches to go back from v2 → v1
// ES: Invierte los parches para volver de v2 → v1
const undoPatches = DiffUtils.reversePatch(patches);
const original = DiffUtils.applyPatch(reconstructed, undoPatches);

console.log(original); // { name: "Ana", age: 25, city: "Barcelona" }
```

### merge — Merge Objects / Fusionar Objetos

```typescript
const base   = { theme: "light", lang: "en", debug: false };
const remote = { theme: "dark", notifications: true };

// EN: "merge" strategy: deep merge, remote wins on conflict
// ES: Estrategia "merge": fusión profunda, remoto gana en conflicto
const merged = DiffUtils.merge(base, remote, "merge");
console.log(merged);
// { theme: "dark", lang: "en", debug: false, notifications: true }

// EN: "first" strategy: keep base, ignore remote
// ES: Estrategia "first": mantiene base, ignora remoto
const first = DiffUtils.merge(base, remote, "first");
console.log(first); // { theme: "light", lang: "en", debug: false }
```

### getSummary — Human-Readable Summary

```typescript
const diff = DiffUtils.diff(
  { a: 1, b: 2, c: 3 },
  { a: 1, b: 99, d: 4 }
);

console.log(DiffUtils.getSummary(diff));
// "1 changed, 1 added, 1 removed"
```

---

## 🔗 Véase También / See Also

- [[CacheManager]] — Uses diff logic for cache invalidation strategies / Usa lógica de diff para estrategias de invalidación de caché
- [[StorageManager]] — Persistent storage that can leverage patches for updates / Almacenamiento persistente que puede usar parches para actualizaciones
- [[ApiClient]] — HTTP client where diffs can optimize PUT/PATCH payloads / Cliente HTTP donde los diffs pueden optimizar payloads PUT/PATCH
