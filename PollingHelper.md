# PollingHelper

> **Category:** Utility | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`PollingHelper` provides a painless mechanism to automatically fire a repeated asynchronous action at a specific interval. Unlike writing pure `setInterval()` loops, `PollingHelper` correctly waits for promises to finish, handles unexpected API errors gracefully without exploding, and offers easy mechanisms to start, stop, or pause the repetition.
   
**🇪🇸 Español:**
`PollingHelper` proporciona un mecanismo sin dolor para ejecutar repetidamente una acción asíncrona a un intervalo específico. Mientras que usar bucles usando `setInterval()` es desastroso con Promesas de HTTP (causando cuellos de botella), `PollingHelper` sabe esperar a que termine la llamada previa antes de iniciar la siguiente, y gestiona correctamente la interrupción manual.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** ¿Necesitas verificar cada 5 segundos si el pago del usuario en otra pestaña finalmente se completó? ¿Quieres actualizar un tablero (Dashboard) en vivo sin usar WebSockets? Usa `PollingHelper`.

**EN:** Need to check every 5 seconds if a user's payment on a mobile app actually cleared? Want to update a live Dashboard grid without setting up WebSockets? Use `PollingHelper`.

---

## 🚀 Implementación / Implementation

### 1. Inicialización / Setup
**ES:** Crea el "poller" (Verificador). Le dices qué función correr y cada cuánto tiempo.  
**EN:** Create the poller. You instruct it which function to run and at what interval.

```typescript
import { createPoller } from "bytekit";

async function chequearEstadoTransaccion() {
    const status = await api.get("/transaction/8893/status");
    console.log(`El estado actual (ES) / Current status (EN) : ${status}`);
    
    // Si la transacción ya se pagó exitosamente, nos detenemos a nosotros mismos
    // If the transaction succeeded, stop ourselves!
    if (status === "PAID") {
        transactionPoller.stop();
        alert("¡Pago procesado exitosamente! / Payment succeeded!");
    }
}

const transactionPoller = createPoller({
    intervalMs: 5000, // CADA 5 SEGUNDOS (ES) / EVERY 5 SECONDS (EN)
    action: chequearEstadoTransaccion,
    
    // Si la acción arroja Error, qué hacer: 
    // What to do if the action throws an Exception:
    onError: (err) => console.error("Error en Polling:", err)
});
```

### 2. Controlar la Vida del Poller / Life-Cycle Control

**ES:** Un _poller_ no inicia a menos que le digas `start()`.  
**EN:** The poller won't start polling unless you call `start()`.

```typescript
// Cuando el usuario entra en la ventana / On user entering window
transactionPoller.start();

// ... Más tarde, cuando el componente de UI se desmonta o el usuario avanza (ES/EN)
transactionPoller.stop();
```

---

## 🧨 La Fuga de Memoria Clásica (Memory Leak Warning)

**ES:** Los Juniors usan `setInterval(callback, 5000)`. Pero si la llamada a la web tarda 6 segundos en procesarse, el 2do intervalo arrancará ANTES de que finalice el primero. Si el usuario tiene internet malo, acumulará 50 peticiones concurrentes y le quemará el PC. `PollingHelper` **asegura** esperar a que el anterior finalice antes de iniciar el siguiente cronómetro.

**EN:** Juniors commonly use `setInterval(callback, 5000)`. But if the network call takes 6 seconds, the 2nd interval hits BEFORE the first finished. Result? A terrible memory leak and 50 concurrent outgoing requests on slow connections. `PollingHelper` **ensures** that it waits until the previous call completely resolves or fails before starting the timer for the next execution.
