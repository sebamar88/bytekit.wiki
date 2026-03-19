# RetryPolicy

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`RetryPolicy` implements advanced auto-retransmission and self-healing algorithms for asynchronous operations inherently prone to sudden failures (like API REST HTTP pings spanning oceanic distances). Rather than giving up the instant an action fails, `RetryPolicy` meticulously schedules sequential subsequent attempts backed gracefully by customizable delays, exponential pacing (backoff), and timeout ceilings guaranteeing the interface ultimately survives intermittent data drops natively.
   
**🇪🇸 Español:**
`RetryPolicy` implementa avanzados algoritmos de retransmisión y auto-sanación para operaciones asíncronas muy propensas a fallar ocasionalmente (como peticiones HTTP cruzando continentes). En vez de rendirse al instante en que una red falla, `RetryPolicy` interviene y repite meticulosamente la acción usando retrasos controlados (backoffs exponenciales), garantizando que tu sistema Frontend o Backend esquive inteligentemente los microcortes de Internet sin que tu usuario se entere.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Un celular atravesando un túnel en tren perderá cobertura un instante. Si está comprando un billete y hace clic en "Pagar", `fetch` fallará tirando un Error Fatal en rojo. Todo se arruina por 1 segundo sin señal. Envolver tu función con una `RetryPolicy` hará que si la línea se cae, el sistema suspire y vuelva a lanzar la petición sutilmente luego de unos segundos, consiguiendo la aprobación de pago antes de devolver error. 

**EN:** A phone driving through a mountain tunnel drops mobile coverage abruptly. Hitting "Pay Cart" executes native `fetch` throwing severe Fatal Exception. Deal breaks completely for a 1-second physical problem. Wrapping the payment function through `RetryPolicy` gracefully forces the machine to wait it out, trying exactly later 2 or 3 times silently securing the backend transaction gracefully.

---

## 🚀 Implementación / Implementation

### 1. Parámetros / Establishing the Net
**ES:** Definamos las variables del reintento de "Auto-Sanado". ¿Le damos 3 intentos separados cada vez por más segundos?  
**EN:** Let's set the "Self-Healing" boundary parameters. Do we give 3 consecutive tries spaced out by exponentially increasing second-gaps?

```typescript
import { retry } from "bytekit";

// Acción propensa a fallos (ES) / Error-prone raw action (EN)
async function procesarPeticionInestable() {
    console.log("Intentando conectarme...");
    return await fetch("https://micro-servicio-inestable.com/status");
}
```

### 2. Auto-Reintento con Expansión Exponencial / Exponential Auto-Retry 
**ES:** La verdadera magia recae en forzar la ejecución envolviéndola en las reglas de reintento.  
**EN:** Executing sheer magic by rigorously enveloping the execution in survival parameters.

```typescript
// Envolver o Forzar (ES) / Enforcing bounds (EN)
try {
    const data = await retry(procesarPeticionInestable, {
        maxAttempts: 3,         // Intentará 3 veces antes de rendirse / Try 3 caps
        delayMs: 1000,          // Arrancará esperando 1 Seg. / Sleep 1s
        backoff: "exponential"  // 2er Intento esperará 2s, 3er esperará 4s
    });
    
    // Si llega aquí, es porque LA GRACIA DEL AUTO-REINTENTO SALVÓ LA SOLICITUD! (ES)
    // If it reaches here, THE SELF-HEALING GRIT SAVED THE API CALL! (EN)
    console.log("Éxito tras batalla ardua:", data);
} catch (error) {
    // Si pasaron 3 re-intentos brutales separados en el tiempo y NADA sirvió:
    // If it forcefully breached the 3 cap bounds out entirely:
    console.error("Servidor oficialmente abatido tras múltiples reintentos.");
}
```

---

## 🎓 La Arquitectura Interna de Bytekit / Bytekit's Architecture 

**ES:** Al igual que el `CircuitBreaker`, **TÚ NO NECESITAS USAR ESTO A MANO AL HACER METODOS CRUD HTTP.** El módulo principal [ApiClient](ApiClient) posee integrado *RetryPolicy* por defecto en todas las llamadas `get`, `post` de tu app (se configura en su inicialización). Sin embargo, exportamos esta utilidad libremente por si tú necesitas "Auto-Curar" componentes que no son HTTP, ¡por ejemplo: re-intentos fallidos al intentar escribir en un disco duro lento (Node.js/Filesystem), o al intentar conectarte a bases de datos directamente (`connectDB()`)!

**EN:** Just like `CircuitBreaker`, **YOU DO NOT NEED TO INSTANTIATE THIS OUTRIGHT WHEN TRIGGERING HTTP VERBS.** Bytekit's internal core [ApiClient](ApiClient) harnesses inherently *RetryPolicy* configurations. However, exposing this wrapper allows developers to auto-heal absolutely brutal, completely arbitrary actions, such as saving files against failing spinning disks (Node.js Disk Access), or explicitly stabilizing random backend Database TCP Socket connections (`connectDB()`).
