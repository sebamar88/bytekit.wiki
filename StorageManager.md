# StorageManager

> **Categoría:** Helper | **[⬅️ Volver al índice](Home)**

#### StorageManager

La clase `StorageManager` proporciona una envoltura alrededor de la API `Storage` nativa (local o de sesión), añadiendo el soporte para expiración de tiempo (TTL) y tipado estricto con los valores devueltos en TypeScript de manera transparente.

## API

### Constructor

- **`new StorageManager(storage?)`**  
  Crea una nueva instancia de `StorageManager`.
  - `storage`: Opcional. Usa `localStorage` por defecto, pero puede inyectarse `sessionStorage` u otra variante compatible.

### Métodos

- **`set<T>(key, value, ttlMs?)`**  
  Guarda un valor serializado en el almacenamiento por un tiempo determinado utilizando una llave.
  
  **Parámetros:**
  - `key`: `string`
  - `value`: `T`
  - `ttlMs`: `number` Opcional. El tiempo de expiración en mili segundos.

- **`get<T>(key)`**  
  Recupera un valor serializado del almacenamiento usando la llave correspondiente.
  
  **Parámetros:**
  - `key`: `string`

  **Retorna:** `T | null`. Retorna `null` si la llave no existe o si ha expirado debido al TTL configurado al guardarlo.

- **`remove(key)`**  
  Elimina el valor almacenado bajo la llave dada.

- **`clear()`**  
  Limpia todos los valores almacenados en bajo el Storage actual.

## Ejemplos

### Almacenamiento seguro por 1 hora

```ts
import { StorageManager } from "bytekit";

const myStorage = new StorageManager(); // Utiliza el origin localStorage por defecto

myStorage.set("misDatos", { tema: "oscuro" }, 3600000); // 1 hora de TTL

const value = myStorage.get<{ tema: string }>("misDatos");
console.log(value);

// Luego de 1 hora... el método get() retornará automáticamente `null`.
```
