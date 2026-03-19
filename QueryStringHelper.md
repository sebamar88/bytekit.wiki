# QueryStringHelper

> **Category:** Helper | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`QueryStringHelper` is a dedicated utility module focused on securely serializing complex, deeply nested JavaScript objects and array parameters, converting them robustly into correct URI query strings. Instead of struggling manually with `encodeURIComponent` loops inside string literals, the module parses structures flawlessly, retaining exact nested shapes for backends requiring bracket notation (like PHP, Ruby, or strictly typed APIs).
   
**🇪🇸 Español:**
`QueryStringHelper` es un módulo de utilidad dedicado y centrado en serializar objetos de JavaScript complejos y anidados de forma segura, convirtiéndolos sólidamente a cadenas de consulta URIs correctas. En lugar de lidiar manualmente con loops de `encodeURIComponent` mal hechos, el módulo procesa estructuras impecablemente, reteniendo las formas lógicas para los backends que exigen notación de corchetes fuertes (como PHP, APIS tipadas).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Cuando construyes una URL de filtro avanzada, típicamente tienes objetos o arrays como `{ categorias: ['zapatos', 'relojes'], limite: 10 }`. Concatenar esto por tu cuenta con `${}` romperá todo el estándar Web. Usarlo garantiza que arrays y nulos no ensucen la URL final y el backend los "entienda".

**EN:** When building advanced filter URLs, heavily nested objects like `{ categories: ['shoes', 'watches'], limit: 10 }` exist normally. Trying to concatenate them manually via literal strings `${}` breaks HTTP standards entirely. Using it guarantees complex properties stay web-safe and nulls won't garbage up the endpoint.

---

## 🚀 Implementación / Implementation

### 1. Serialización Profunda / Deep Serialization

**ES:** Ingresa un objeto anidado real con valores booleanos o numéricos.  
**EN:** Submitting a real nested object with boolean or numeric values inside it.

```typescript
import { QueryStringHelper } from "bytekit";

const result = QueryStringHelper.stringify({
  busqueda: "Zapatillas Azules",
  filtros: { 
      enStock: true, 
      marcas: ["nike", "adidas"] 
  },
  pagina: 2
});

console.log(result);
// ES: Recrea la notación de corchetes perfecta 
// EN: Yields perfect bracket-notation sequence
// "busqueda=Zapatillas%20Azules&filtros[enStock]=true&filtros[marcas][]=nike&filtros[marcas][]=adidas&pagina=2"
```

### 2. Eliminación de Datos Vacíos / Empty-data Purging

**ES:** Por defecto, limpiará propiedades `null` o `undefined` para que la URI final no envíe tonterías como `&precioMin=undefined`.  
**EN:** By default, it prunes out internal `null`, or `undefined` properties, preventing embarrassing strings like `&priceMin=undefined`.

```typescript
const result = QueryStringHelper.stringify({
    titulo: "Camisa",
    descuento: null,        // Será purgado / Automatically pruned out
    descripcion: undefined  // Será purgado / Automatically pruned out
});

console.log(result); 
// "titulo=Camisa"
```

---

## 🎓 La Arquitectura Backend / The Architecture Backend

**ES:** Aunque es tentador usar `new URLSearchParams()` nativo del navegador, este mecanismo nativo **NO** soporta arrays estructurados ni anidados (`[x][y]`), enviando simplemente literales concatenados que hacen fallar a un backend robusto. `QueryStringHelper` es el puente profesional entre un JSON complejo en FrontEnd, y parámetros amigables con servidores en BackEnd.  

**EN:** It is very tempting to just rely on the browser's native `new URLSearchParams()`, but that mechanic strictly **FAILS** at supporting structured un-flat arrays (`[x][y]`), throwing raw bracket-less lists that break deep robust backends. `QueryStringHelper` stands as the professional bridge between rich Frontend JSON variables and server-friendly Backend params.
