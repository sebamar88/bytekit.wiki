# StorageManager

> **Category:** Helper | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`StorageManager` provides a strict, typed wrapper wrapped securely around native web storage mechanisms (`localStorage`, `sessionStorage`). It forcefully adds Time-to-Live (TTL) expiration timestamps onto your stored keys and silently handles underlying JSON serialization & deserialization errors.
   
**🇪🇸 Español:**
`StorageManager` proporciona una envoltura segura y estrictamente tipada alrededor de los mecanismos nativos web de estado (`localStorage` o `sessionStorage`). Añade a la fuerza una capacidad increíble: "Marcas de tiempo de expiración (TTL)", y silenciosamente gestiona los tediosos errores de parsing JSON que rompen el árbol de renderización.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** LocalStorage es eterno, **no expira**. Si un usuario cambia su tema de "claro" a "oscuro" y usas `localStorage` crudo, siempre vivirá ahí hasta que lo borres manualmente, lo que a menudo termina en cachés corruptas arrastrando datos de versiones anteriores y rompiendo la UI en la cara del cliente. Usar `StorageManager` expira automáticamente datos por tiempo sin molestar al desarrollador frontend, o perdiendo tipeo estricto Typescript.

**EN:** By nature, local Storage variables are eternal; they **do not expire**. If a user tweaks settings or caches heavy dashboard metadata securely into crude localStorage, it lives indefinitely—until manual erasure—leading to horrible out-of-date state bugs. Using `StorageManager` auto-expires entries gracefully, returning to a pristine clean-slate state after X milliseconds without the frontend engineer managing chronological math checks.

---

## 🚀 Implementación / Implementation

### 1. Inicialización e Inyección / Custom Initialization 

**ES:** Decide con qué almacenamiento nativo quieres que tu App trate, local (persistente) o sesión (solo en la pestaña actual).  
**EN:** Point it to whatever native web mechanism required; Local (persistent on hard-drive) or Session-bound (living only on active memory tab).

```typescript
import { StorageManager } from "bytekit";

// Persiste a través de reinicios del computador 
// Persists through hard restarts
const localSt   = new StorageManager(); // Native Default (window.localStorage)

// Persiste SOLO hasta que el usuario cierra esta pestaña Chrome
// Persist SOLELY until the Chrome Tab hits close X
const sessionSt = new StorageManager(window.sessionStorage);
```

### 2. Time-To-Live TTL Seguro / Safe Auto-Expiring Items
**ES:** Vamos a guardar la configuración elegida, y prometerle a Typescript que nos la devuelva formateada o expire a propósito.  
**EN:** Let's persist an entire complex object cleanly, ensuring it auto-purges if time hits limit, or returns safely.

```typescript
const ONE_HOUR = 3600000;

// Tipamos y guardamos / Saving & strictly typing
localSt.set("USER_PREFERENCES", { color: "blue", animations: true }, ONE_HOUR);

// [...] ES: Días después, el usuario vuelve a entrar a la aplicación
// [...] EN: Days later, when user spins app open randomly again:

// Recuperar y parsear mágicamente el objeto JSON guardado 
// Safely recover, inherently parsing internal raw string
const prefs = localSt.get<{ color: string }>("USER_PREFERENCES");

if (!prefs) {
    // ES: Cayó aquí porque expiró automáticamente. Re-generas por API.
    // EN: Fell over here solely because TTL forced it null. Re-fetch clean.
    console.log("Empty or naturally expired. Reload default setup!");
}
```

### 3. Clear y Limpiezas / Overriding State
**ES:** Al hacer Log-out (Cerrar sesión), debemos asegurar limpiar todo rastro explícito.  
**EN:** When triggering User Log-out actions, cleaning all residual app trace.

```typescript
// ES: Si solo quieres borrar los settings:
localSt.remove("USER_PREFERENCES");

// EN: Complete nuke all keys the whole generic Storage provider:
localSt.clear();
```

---

## ⚡ Automatizado a prueba de Fallas / Fail-Safe Built In
**ES:** Un error catastrófico hiper-común (Trainees) es intentar recuperar de LocalStorage un valor estropeado ("`[object Object]`") y ejecutar un `JSON.parse()` sobre él, petando la aplicación con un Error Fatal de React/Vue *("Unexpected Token 'o' in JSON at position 1")*. **StorageManager** captura este error catastrófico subyacente de forma enmudecida para simplemente devolver `null` simulando un sistema ileso y fresco, recuperando y evitando que tu JS explote fatalmente sin aviso.
