# CircuitBreaker

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`CircuitBreaker` implements the classical architectural pattern "Circuit Breaker" to physically protect calls directly towards unstable services. It detects continuous failures, and after a set limit, it "trips" the circuit open, preventing new requests from being sent immediately. This relieves backend pressure so it can recover, and saves the client hanging browser threads waiting.
   
**🇪🇸 Español:**
`CircuitBreaker` implementa el clásico patrón de sistema "Fusible (Circuit Breaker)" para blindar llamadas críticas hacia servicios que tienden a caerse. Si detecta demasiados fallos seguidos, el fusible "salta" (Circuit Open), e impide inmediatamente y sin espera enviar nuevas solicitudes. Se le da un respiro al backend asfixiado para que se recupere, y salva a la conexión del cliente (frontend) de quedarse colgada inútilmente esperando.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Si tu proveedor de Email (e.g. SendGrid) se cae. Si simplemente intentaras conectarte, cada vez recibirías un timeout en tu UI luego de 30 segundos, congelando la interfaz a docenas de usuarios. Con un Circuit Breaker, al 3er fallo consecutivo, la 4ta persona recibirá el error de red de forma **INMEDIATA** (0 ms) sin intentar enviar el email a un servidor ya muerto. La app se vuelve súper fluida en su peor momento.

**EN:** If your external email provider goes down, subsequent requests will just hang your UI waiting for an impossible server reply (timeouts). With a CircuitBreaker, after 3 back-to-back failures, users 4 and 5 will get a network fallback Error **IMMEDIATELY** without triggering a real ping. The web app stays incredibly fast and resilient even during severe backend downtime.

---

## 🚀 Implementación / Implementation

### 1. Inicialización del Fusible / Circuit Setup
**ES:** Vamos a crear el Breaker, indicando en qué momento debe "abrirse" (salto de protección).  
**EN:** Let's create the Breaker, telling it exactly when to "open" the circuit (trip the fuse).

```typescript
import { CircuitBreaker } from "bytekit";

const externalApiBreaker = new CircuitBreaker({ 
    failureThreshold: 3,     // Saltar si ocurren 3 fallos seguidos (ES)
                             // Trip open if 3 consecutive failures occur (EN)
                             
    resetTimeoutMs: 15000    // Esperar 15 segundos antes de "volver a intentar" 
                             // en modo medio cerrado (ES/EN)
});
```

### 2. Ejecutando Tareas Sensibles / Executing Sensitive Operations

**ES:** No hables directamente con tu API, inyéctala dentro de `execute()`.  
**EN:** Don't talk directly with the failing API, wire it inside `execute()`.

```typescript
async function fetchCriticalData() {
    try {
        // En vez de ejecutar api.get directamente
        // Instead of running api.get directly
        
        const data = await externalApiBreaker.execute(async () => {
             // Solo hará esto si el Circuito está "Cerrado" y Sano
             // It will ONLY run this if the circuit is "Closed" and Healthy!
             return await fetch("https://third-party-api.com/status");
        });
        
        console.log("Respuesta real conseguida!", data);

    } catch (error) {
        // ES: Si el Circuito estaba abierto (roto), error caerá aquí 
        // instantáneamente sin si quiera intentar el Fetch.
        // EN: If Circuit was Open (Broken), the error will land here  
        // instantly without even trying the fetch.
        
        console.log("El Servicio está caído en este momento. Intente más tarde.");
    }
}
```

### 3. Estados / Circuit States
- **Cerrado (`"closed"`)**: Sano. Todos los HTTP fluyen normal.
- **Abierto (`"open"`)**: Roto. Los HTTP lanzan error Inmediatamente y no salen.
- **Semi Abierto (`"half-open"`)**: Han pasado los segundos definidos en `resetTimeoutMs`. Al primer intento, si funciona, volveremos a modo Sano (`closed`). Si este primer tester vuelve a fallar, nos volcamos instantáneo de nuevo hacia Roto (`open`).

```typescript
console.log(externalApiBreaker.getState()); // Ej: "closed"
```

---

## ⚡ Automatizado en Bytekit
**¿Un secreto?** El core `ApiClient` de Bytekit incluye uno internamente y automáticamente si se lo configuras al iniciar el HTTP client. Sin embargo, usar este `CircuitBreaker` tú mismo y a mano es vital para proteger conexiones directas a APIs que no pasen por Bytekit (Llamadas a Firebase SDK, Sockets de terceros, o AWS SDK).
