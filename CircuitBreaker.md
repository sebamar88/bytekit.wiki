# CircuitBreaker

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

#### CircuitBreaker

La clase `CircuitBreaker` implementa el patrón de diseño "Circuit Breaker" para proteger las llamadas a servicios o funciones inestables. Previene que una aplicación continuamente intente ejecutar una operación que probablemente falle, dando tiempo al sistema subyacente para recuperarse después de que un cierto número de fallos ocurran.

## API

### Constructor

- **`new CircuitBreaker(config)`**  
  Crea una nueva instancia de un Circuit Breaker.
  - `config`: `CircuitBreakerConfig` (Opcional)

### Métodos

- **`execute<T>(fn)`**  
  Ejecuta de manera asincrónica la función proporcionada y lanza un error si el circuito se encuentra abierto.  
  
  **Parámetros:**
  - `fn`: `() => Promise<T>`

  **Retorna:** `Promise<T>`

- **`getState()`**  
  Obtiene el estado actual en el que se encuentra el circuito ("closed", "open", "half-open").
  
  **Retorna:** `CircuitBreakerState`

- **`reset()`**  
  Fuerza el restablecimiento manual del estado del circuito, volviéndolo al estado cerrado ("closed").

## Ejemplos

### Uso básico con una función asíncrona

```ts
import { CircuitBreaker } from "bytekit";

const breaker = new CircuitBreaker({ 
    failureThreshold: 3, 
    resetTimeoutMs: 10000 
});

async function makeApiCalls() {
    try {
        const result = await breaker.execute(() => fetch("https://api.example.com/data"));
        console.log(result);
    } catch (error) {
        console.error("Call failed or circuit is open:", error);
    }
}
```
