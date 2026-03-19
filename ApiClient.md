# ApiClient

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`ApiClient` is the heart of **Bytekit**. It is a brutally robust HTTP client wrapper built natively on top of the `fetch` API. While raw `fetch` forces you to write the same boilerplate constantly (JSON parsing, response ok validations, header injections, retrying logic), `ApiClient` does it all **automatically** and implicitly, treating network errors, schemas, timeouts and deduplications as first class citizens.
   
**🇪🇸 Español:**
`ApiClient` es el corazón de **Bytekit**. Es un cliente HTTP robusto construido sobre la API nativa `fetch`. Mientras que `fetch` te obliga a escribir el mismo código repetitivo en cada llamada (parsear JSON, chequear status OK, inyectar headers, lógica de reintentos), `ApiClient` hace todo eso por ti **automáticamente**, tratando a la red asíncrona como un ciudadano de primera clase.

---

## 💡 ¿Por Qué Usarlo? / Why Use It over Axios or Fetch?

**ES:** Imagina escribir código como un Arquitecto de Software sin programar tú mismo los detalles aburridos:
- **Resiliencia Automática**: Si un servidor externo tarda en responder o hay pérdida de paquetes, reintenta automáticamente la llamada.
- **Validación Zod / Valibot**: Obliga a que la respuesta del backend coincida con la interfaz esperada en tu App.
- **Localización Automática**: Excepciones traducidas ("Recurso no encontrado") automáticamente a ES/EN.
- **Tipado Fuerte**: Completa seguridad en TypeScript para cada interacción.

**EN:** Imagine writing code like a Software Architect without having to program the annoying bits yourself:
- **Automatic Resilience**: If an external server hangs or drops packets, it automatically heals by gracefully retrying calls.
- **Zod / Valibot Validation**: Force incoming backend structures to match your expected pristine frontend state types.
- **Auto Localization**: Translates exceptions ("Not Found", "Unauthorized") depending on user's active locale.
- **Strongly Typed**: Total TypeScript safety across every single REST interaction.

---

## 🚀 1. Configuración Básica / Basic Configuration

**ES:** Crea una única instancia de tu cliente en un archivo (ej. `api.ts`) y expórtalo unificadamente.  
**EN:** Create a single instance wrapper of your client in a file (`api.ts`) and export it unified across your app.

```typescript
import { createApiClient } from "bytekit";

// Global Instance / Instancia global
export const api = createApiClient({ 
    baseUrl: "https://api.tuproyecto.com/v1", // Any path starts here / URL Base
    timeoutMs: 15000,                         // Abort if taking over 15s / Tiempo max
    locale: "es",                             // Error Language / Idioma
    defaultHeaders: {
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
});
```

---

## 🚀 2. Uso Esencial / Core Usage Examples

### Leer Datos / Fetching (GET)

```typescript
import { api } from "./api";

// ES: Interfaz estricta de lo que pediremos / EN: Strict response contract
interface Product { id: number; name: string; }

async function loadProducts() {
    try {
        // ES: La respuesta ya es parseada automáticamente.
        // EN: Response is implicitly JSON parsed by default.
        const productos = await api.get<Product[]>("/products");
        console.log("Success!", productos);
    } catch (error) {
        console.error("Failed:", error.message);
    }
}
```

### Escribir y Actualizar (POST / PUT / PATCH)

**ES:** Una API increíblemente intuitiva. Pasa el objeto JSON que quieres enviar *directamente* como el segundo argumento.  
**EN:** An incredibly intuitive API. Just pass your JSON payload *directly* into the second argument.

```typescript
async function createUser(payload: { name: string }) {
    try {
        // ✅ FORMA INTUITIVA (ES) / INTUITIVE SIGNATURE (EN):
        const newUser = await api.post<{ id: string }>("/users", payload);
        
        console.log(`Usuario creado (ES) / Created User (EN) : ${newUser.id}`);
        return newUser;
    } catch (error) {
        console.error("Creation failed:", error);
    }
}
```

---

## 🧠 3. Uso Senior / Advanced Mastery Use Cases

### A. Interceptores Diarios / Daily Interceptors
**ES:** Agrega inyecciones de Tokens JWT automáticamente *antes* de que cada solicitud salga a internet.  
**EN:** Add dynamic JWT token injections automatically *right before* a request hits the network layer.

```typescript
const secureApi = createApiClient({
  baseUrl: "https://api.example.com",
  interceptors: {
    request: (url, options) => {
      const token = localStorage.getItem("jwt_token");
      
      // Creamos headers sanos (ES) / We clone pristine headers (EN)
      const headers = new Headers(options.headers);
      if (token) headers.set("Authorization", `Bearer ${token}`);

      return [url, ...options, headers];
    }
  }
});
```

### B. Validación Extrema Zod / Hardcore Validation
**ES:** Si el backend rompe una propiedad (cambiando `name` por `titulo` silenciosamente), el Frontend va a estallar llenándose de variables `undefined` en pantalla. Obliga a validarlo primero con `validateResponse`.  
**EN:** If the backend breaks a property silently, your React/Vue app will crash filled with `undefined` reads. Force strict validation check through `validateResponse` so the error stays contained inside an exception.

```typescript
import { z } from "zod";
import { zodAdapter } from "bytekit"; // o valibotAdapter / or valibotAdapter

const UserSchema = z.object({ id: z.number(), name: z.string() });

async function loadSafeUser(id: number) {
    // Si no coincide con Zod, lanzará Error antes de devolvértelo
    // If it doesn't match Zod, it throws Exception before bleeding into your state
    const user = await api.get(`/users/${id}`, {
        validateResponse: zodAdapter(UserSchema)
    });
    
    // Totalmente seguro usar / Totally safe to consume
    return user.name; 
}
```

### C. Reintentos y Resiliencia (Retries)
**ES:** ¿Alguien caminando perdiendo cobertura celular 3G en pleno proceso de compra?  
**EN:** Someone walking and losing 3G cellular data mid cross-transaction?

```typescript
const resilientApi = createApiClient({
    baseUrl: "https://api.store.com",
    retryPolicy: {
        maxAttempts: 3,         // Try 3 times / Reintenta 3 veces
        backoff: "exponential"  // 1s, 2s, 4s... delays between attempts
    }
});

// En peticiones puntuales sensibles a cobro doble, desactiva el reintento.
// For extremely billing-sensitive actions, you can override retrying per-request.
await resilientApi.post("/checkout-card", data, { skipRetry: true });
```

---

## 🛠️ Parámetros Frecuentes / Frequent Options (`RequestOptions`)

Al hacer peticiones, el segundo (o tercer) parámetro es el objeto de control o *Options*:
- **`searchParams`**: Objeto literal (`{ status: "active" }` añade `?status=active`).
- **`headers`**: Encabezados personalizados.
- **`timeoutMs`**: Aborta en caso extremo sólo para esa llamada.
- **`skipRetry`**: Anular los intentos automáticos de la instancia.