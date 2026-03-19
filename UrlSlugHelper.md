# UrlSlugHelper

> **Categoría:** Helper | **[⬅️ Volver al índice](Home)**

#### UrlSlugHelper

La clase `UrlSlugHelper` proporciona métodos estáticos para procesar cadenas de texto o strings con el fin de generar slugs amigables con URLs y SEO. Remueve espacios, convierte caracteres especiales y lo normaliza en un string separado por guiones. 

## API

### Métodos

- **`generate(value, options?)`**  
  Convierte un string en un un slug amigable.  
  Ejemplos:
  - "Mejores celulares para 2026" -> "mejores-celulares-para-2026"
  - "Café & Té" -> "cafe-te"
  
  **Parámetros:**
  - `value`: `string | null | undefined`
  - `options`: Opcional. Opciones adicionales pasadas como interface `SlugifyOptions`.

  **Retorna:** `string`

## Ejemplos

### Generar un Slug

```ts
import { UrlSlugHelper } from "bytekit";

const result = UrlSlugHelper.generate("Este es un titulo excelente!");
console.log(result); // "este-es-un-titulo-excelente"
```
