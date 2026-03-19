# ResponseValidator

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`ResponseValidator` wraps validation adapter layers (specifically optimized for `Zod` or `Valibot`) shielding the frontend rendering logic against unexpectedly mutated backend payloads. Instead of allowing malformed JSON objects—silently modified by backend changes—to cascade fatal `undefined` runtime property errors randomly across the app, `ResponseValidator` kills the promise actively executing the boundary verification at the lowest edge, maintaining complete Type-Safe consistency.
   
**🇪🇸 Español:**
`ResponseValidator` envuelve una capa o adaptador de validación estricta (específicamente optimizados nativamente para `Zod` o `Valibot`), blindando la lógica de tu FrontEnd ante datos de Backend corrompidos o silenciosamente alterados. En lugar de permitir que un objeto JSON malformado se cuele en tu sistema disparando errores aleatorios de "Variable No Definida (undefined)", `ResponseValidator` aniquila la promesa deteniendo los datos de llegar al frontend, activando un Error de Interfaz que te permite recuperar el control de forma Tipada (Type-Safe).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Los Trainees envían una interfaz genérica Typescript `<User>` asumiendo inocentemente que un Backend "Dijo la verdad" y que el objeto luce tal cual se acordó hace dos meses. Cuando los desarrolladores del Backend cambian un campo (`email` ahora se llama `contact_email`) SIN ABISAR, Typecript en el cliente (runtime) se cega, estallando la App en un React White Screen of Death letal.

**EN:** Trainees throw generic Typescript `<User>` Interfaces blindly assuming an external backend truly respects the shapes strictly agreed 2 months ago. When Backend developers silently break an endpoint (`username` heavily changes into `login_handle`) ignoring SemVer bounds, Typescript goes completely blind upon live runtime executing fatally. Validating catches deviations accurately preventing catastrophic cascades natively.

---

## 🚀 Implementación / Implementation

### 1. El Esquema Base (Schema) / Core Setup

**ES:** Defines una Ley Universal irrompible apoyándote en **Zod**.  
**EN:** You carve an unbreakable Schema Law fully backed by Zod structure models.

```typescript
import { z } from "zod";
import { zodAdapter } from "bytekit"; // ES/EN: O en su lugar / Also valibotAdapter!

// El Backend JURÓ devolver esto: (ES)
// The external Backend SWORE this shape constraint: (EN)
const ProductSchemaDefinition = z.object({
    id: z.number(),
    price: z.number(),         
    name: z.string()
});
```

### 2. Aterrizar el Adaptador / Sticking Adapter Hooks

```typescript
// En vez de inyectarlo en ApiClient, puedes forzar un Chequeo local:
// If completely bypassing ApiClient (e.g WebSockets incoming data):
import { ResponseValidator } from "bytekit";

// El "Backend" rompe su promesa misteriosamente, mandó el `precio` en Texto.
// The raw REST API broke validation completely, sending Price bound generically nested in String.
const evilBackendFakeResponse = { 
    id: 15, 
    price: "49.99", //<-- ERROR! Typescript esperaba Number! (Typescript expected native Number)
    name: "MacBook Air" 
};

try {
    // Si la estructura no es idéntica matemáticamente: Falla inminentemente.
    // Executing the native block verifying parameters explicitly.
    const validated = ResponseValidator.validate(evilBackendFakeResponse, zodAdapter(ProductSchemaDefinition));
    
} catch (malformedException) {
    // ESTALLA! Atrapaste al backend intentando tumbar tu app.
    // CATCH ERRORS PREVENTING BOGUS DEVASTATING U.I. LEAKS.
    console.error("El backend generó JSON malo! Abortar interfaz: ", malformedException);
}
```

---

## 🎓 La Maravilla en ApiClient / ApiClient Marvel
**ES:** Por supuesto, nunca lo usarás crudo y suelto (A menos que te manden sockets), ya que el `ApiClient` acepta la función del Validador en su inicialización o parámetro (Opción `validateResponse`). Simplemente inyectas `zodAdapter(TuModeloZod)` en tu `api.get()` y tu App jamás sufrirá otro bug silencioso provocado por desarrolladores de Bases de Datos alterando formatos unilateralmente.  

**EN:** You frankly almost never trigger this generically locally (unless manipulating raw non-REST pipelines natively). Since core `ApiClient` ingests perfectly schema Validator functions on options generic setup, manually firing `api.get()` implicitly hooks boundary verifications avoiding endless UI rendering bugs out of mutated schema shapes unilaterally provoked by reckless external engineers.
