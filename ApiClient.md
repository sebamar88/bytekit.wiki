# ApiClient

> **Categoría:** Core | **[⬅️ Volver al índice](Home)**

#### ApiClient

`ApiClient` es el corazón de **Bytekit**. Es un cliente HTTP robusto construido sobre la API nativa `fetch`.  
Mientras que `fetch` te obliga a escribir el mismo código repetitivo en cada llamada (parsear JSON, manejar errores, inyectar headers, escribir lógica de reintentos), `ApiClient` hace todo eso por ti **automáticamente**.

## ¿Por qué usar ApiClient en lugar de Axios o Fetch?

Imagina escribir código como un programador Senior sin tener que programar los detalles aburridos:
- **Resiliencia Automática**: Si un servidor externo tarda en responder o la conexión falla por 1 segundo, `ApiClient` puede reintentar la llamada automáticamente.
- **Circuit Breaker Incluido**: Al igual que un fusible eléctrico, si el servidor está caído, `ApiClient` detiene las peticiones temporalmente para no saturar tu aplicación.
- **Validación de Esquemas (Zod / Valibot)**: Puedes obligar a que la respuesta del servidor coincida exactamente con lo que espera tu frontend. Si el backend cambia la estructura, `ApiClient` lo detecta antes de que tu aplicación colapse.
- **Localización Automática**: Los errores de red se traducen solos a español o inglés ("Recurso no encontrado", "Debes iniciar sesión").
- **Tipado Fuerte (TypeScript)**: Cada llamada devuelve exactamente el tipo que le indiques.

---

## 🚀 1. Configuración Básica

El primer paso es crear una única instancia de tu cliente. Lo ideal es hacerlo en un archivo separado (ej. `api.ts`) y exportarlo al resto de tu aplicación.

```ts
import { createApiClient } from "bytekit";

// Instancia global de tu cliente HTTP
export const api = createApiClient({ 
    baseUrl: "https://api.tuproyecto.com/v1", // Toda petición empezará con esto
    timeoutMs: 15000,                         // Si tarda más de 15 segundos, abortar
    locale: "es",                             // Mensajes de error en español
    defaultHeaders: {
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
});
```

---

## 🚀 2. Ejemplos de Peticiones Clásicas

### Obtener datos (GET)

Cuando hacemos un GET, podemos decirle a TypeScript exactamente qué esperamos recibir pasándole una Interfaz.

```ts
import { api } from "./api";

interface Product {
    id: number;
    name: string;
    price: number;
}

async function cargarProductos() {
    try {
        // La respuesta ya está "parseada" de JSON a Objeto, y tipada como Product[]
        const productos = await api.get<Product[]>("/products");
        console.log("¡Productos cargados!", productos);
    } catch (error) {
        console.error("Falló la carga:", error.message);
    }
}
```

### Enviar datos (POST / PUT / PATCH)

Para crear o actualizar datos, simplemente pasa tu objeto JavaScript directamente en tu método. `ApiClient` lo convertirá en JSON automáticamente.

```ts
interface CreateUserPayload {
    name: string;
    email: string;
}

interface UserResponse {
    id: string;
    name: string;
    email: string;
}

async function registrarUsuario(formulario: CreateUserPayload) {
    try {
        // ✅ FORMA INTUITIVA: Pasamos el objeto a enviar directamente como 2do parámetro
        const newUser = await api.post<UserResponse>("/users", formulario);
        
        console.log(`Usuario creado con ID: ${newUser.id}`);
        return newUser;
    } catch (error) {
        console.error("No se pudo registrar:", error);
    }
}
```

**Nota para versiones antiguas (v1.x)**: Si alguna vez ves código viejo usando `{ body: formulario }`, no te preocupes, ¡sigue funcionando! Pero la forma directa es mucho más clara.

### Borrar datos (DELETE)

```ts
async function borrarCuenta(userId: string) {
    // Retornamos { success: boolean } como tipado esperado
    await api.delete<{ success: boolean }>(`/users/${userId}`);
    alert("Cuenta eliminada exitosamente.");
}
```

---

## 🧠 3. Casos de Uso Avanzados (Como un Senior)

### A. Interceptor: Agregar un Token de Autorización a cada llamada
No escribas el token de usuario en cada petición. Usa un **Request Interceptor** para inyectar tus encabezados automáticamente.

```ts
const api = createApiClient({
  baseUrl: "https://api.example.com",
  interceptors: {
    // Esta función se ejecuta JUSTO antes de enviar cualquier petición
    request: (url, options) => {
      // Tomamos el token de donde lo tengas guardado (localStorage, State, etc)
      const token = localStorage.getItem("mi_token_secreto");
      
      // Creamos una copia de los headers y le sumamos el Authorization: Bearer
      const headers = new Headers(options.headers);
      if (token) {
         headers.set("Authorization", `Bearer ${token}`);
      }

      // Devolvemos la URL y las Nuevas Opciones para que continúe la llamada
      return [url, { ...options, headers }];
    }
  }
});
```

### B. Validación Extrema usando Zod
Si el backend te promete que enviará `{ id: 1, name: "Producto" }`, pero por un error te envía `{ identificador: 1, titulo: "Producto" }`, tu aplicación Frontend va a estallar y mostrará pantallas blancas o "undefined".
Solución: **Exige validación antes de devolver los datos**.

```ts
import { api } from "./api";
import { z } from "zod";
import { zodAdapter } from "bytekit"; // o valibotAdapter si usas Valibot

// 1. Definimos una "ley" o esquema estricto
const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  role: z.enum(["admin", "user"])
});

async function cargarUsuarioSeguro(id: number) {
    // 2. Le pasamos validateResponse indicando el Schema.
    // Si la respuesta no cumple la validación, arrojará un error enseguida, en lugar de 
    // devolver datos corruptos a tu aplicación Frontend!
    const user = await api.get(`/users/${id}`, {
        validateResponse: zodAdapter(UserSchema)
    });
    
    // Si llega a esta línea, garantizamos que user cumple todas las reglas
    console.log(user.name, user.role); 
}
```

### C. Listados Complejos: Paginación, Orden y Búsqueda
Muchas veces no quieres traer todos los usuarios, sino "La página 2, 10 resultados, ordenados por nombre y solo si el rol es Admin".
`ApiClient` tiene un poderoso auxiliar llamado `getList`:

```ts
async function buscarAdminsPagina2() {
    const response = await api.getList<User>("/users", {
        pagination: { page: 2, limit: 10 },
        sort: { field: "name", order: "asc" },
        filters: { role: "admin" } // Generará ?role=admin&page=2&limit=10...
    });

    console.log(`Página actual: ${response.pagination.page}`);
    console.log(`Total en la base de datos: ${response.pagination.total}`);
    console.log(`Usuarios en esta página:`, response.data);
}
```

### D. Reintentos Automáticos sobre redes inestables
Puedes habilitar políticas de reintento (`RetryPolicy`). Si el usuario está en el tren y su 3G falla en el momento preciso de guardar un carrito, Bytekit lo volverá a intentar mágicamente en 1 segundo, salvando la venta.

```ts
const resilientApi = createApiClient({
    baseUrl: "https://api.store.com",
    retryPolicy: {
        maxAttempts: 3,                 // Intentarlo 3 veces si falla
        backoff: "exponential"          // Esperar 1s, luego 2s, luego 4s...
    }
});

// En una petición individual, si es muy sensible (como procesar un pago real), 
// podemos pedir que NO se reintente para evitar cobros dobles.
await resilientApi.post("/checkout", data, { skipRetry: true });
```

---

## 🛠️ Resumen de Opciones por Solicitud (`RequestOptions`)

Aunque puedes pasar configuraciones al instanciar tu cliente (aplica para todo), puedes modificarlas **por petición única**. Como segundo (o tercer) parámetro al usar los métodos, estas son las opciones que puedes usar para tener el control total:

- **`searchParams`**: Objeto para parámetros en URL (`{ status: "active" }` añade `?status=active`).
- **`headers`**: Encabezados personalizados.
- **`timeoutMs`**: Sobrescribir el tiempo de espera máximo.
- **`validateResponse`**: Validador de esquemas (Zod, Valibot).
- **`skipRetry`**: Un `true` deshabilita los reintentos automáticos para esta petición puntual.
- **`errorLocale`**: Fuerza a traducir los errores de red a un idioma específico (`"en" | "es"`).

## 🎓 El Secreto Profesional de ApiClient
Instanciarlo una vez y reusar el cliente pre-configurado garantiza que toda tu app maneje la conectividad de forma uniforme. Esto es la diferencia visual y arquitectónica entre los programadores expertos y los que escriben código empastado o "spaghetti".

¿Encontraste un error o tienes una sugerencia? ¡[Abre un issue](https://github.com/sebamar88/bytekit/issues) o contribuye al proyecto!