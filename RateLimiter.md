# RateLimiter

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`RateLimiter` is a traffic control mechanism meant to restrict the number of actions a user or an operation can perform within a specific timeframe securely on the client-side. This keeps you from unintentionally spamming your own or external APIs (e.g., stopping users from clicking a "Submit" button 50 times in one second).
   
**🇪🇸 Español:**
`RateLimiter` es un mecanismo de control de tráfico destinado a restringir el número de acciones (como solicitudes a una API) que pueden ejecutarse en un marco de tiempo determinado. Ideal para evitar que tu frontend envíe spam por error a un backend (ej: un usuario que hace clic 50 veces en "Comprar" en un milisegundo).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Especialmente útil en interfaces reactivas donde botones, búsquedas o _scroll events_ provocan carga pesada. Evitarás ser bloqueado por servicios externos con errores HTTP 429 (Too Many Requests).

**EN:** Extremely useful in reactive interfaces where buttons, search inputs, or scroll events trigger heavy load. You'll avoid being throttled by external services with HTTP 429 (Too Many Requests) errors.

---

## 🚀 Implementación / Implementation

### 1. Inicialización Básica / Basic Initialization
**ES:** Definimos un límite, por ejemplo: _Máximo 3 llamadas cada 10 segundos._  
**EN:** Define a limit, for instance: _Maximum 3 calls every 10 seconds._

```typescript
import { RateLimiter } from "bytekit";

// ES: 3 tokens (permitidos), ventana de 10000ms (10s)
// EN: 3 tokens allowed per 10000ms (10s) window
const buttonLimiter = new RateLimiter({
    maxRequests: 3, 
    windowMs: 10000 
});
```

### 2. Uso en Acción / Usage in Action

**ES:** Antes de ejecutar la acción pesada o llamar a la API, usamos `acquire()` para comprobar si hay "cupo" disponible.  
**EN:** Check if there are available tokens to execute using `acquire()` before hitting a heavy API.

```typescript
async function handlePaymentClick() {
    // 1. Verificamos cupo (ES) / Check quota (EN)
    if (!buttonLimiter.acquire()) {
        alert("Demasiados intentos. Espera unos segundos y vuelve a intentar.");
        // "Too many attempts, wait a moment."
        return; 
    }

    // 2. Ejecutar acción segura / Execute safely
    try {
        await api.post("/checkout", payData);
    } catch (err) {
        console.error("Payment failed", err);
    }
}
```

### 3. Verificar sin Consumir / Checking without consuming
**ES:** Si solo quieres saber si el usuario puede hacer la acción (para deshabilitar el botón visualmente), usa `canProceed()`. No consumirá un "token".  
**EN:** Use `canProceed()` to check limit status without burning a token, perfect for disabling buttons in React/Vue.

```typescript
// Render reactivo del botón / Reactive button render
const isButtonDisabled = !buttonLimiter.canProceed();

console.log(isButtonDisabled ? "Disabled!" : "Clickable!");
```

---

## 🎓 Best Practice / Mejor Práctica

**ES:** Úsalo junto con el cliente HTTP (`ApiClient`) para moderar las llamadas globales hacia servicios facturados o lentos (Como llamadas a LLMs o pasarelas de pago).  
**EN:** Attach it next to your `ApiClient` to protect against rate limits from costly third-party providers (like LLM generations or Payment Gateways).
