# QueryStringHelper

> **Categoría:** Helper | **[⬅️ Volver al índice](Home)**

#### QueryStringHelper

La clase `QueryStringHelper` proporciona métodos estáticos para convertir objetos de JavaScript en query strings para URLs. Maneja arrays, objetos anidados, y configuraciones personalizadas de formato de manera predecible.

## API

### Métodos

- **`stringify(params, customOptions?)`**  
  Convierte un objeto en un query string.
  
  **Parámetros:**
  - `params`: `Record<string, unknown> | null | undefined`
  - `customOptions`: Opcional. Opciones adicionales pasadas como interface `QueryStringOptions`.

  **Retorna:** `string`

## Ejemplos

### Serializar un Objeto a Query String

```ts
import { QueryStringHelper } from "bytekit";

const result = QueryStringHelper.stringify({
  search: "test",
  filters: { active: true, category: "books" },
  sort: ["price", "desc"]
});

console.log(result);
// "search=test&filters[active]=true&filters[category]=books&sort[]=price&sort[]=desc"
```
