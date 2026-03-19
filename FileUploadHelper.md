# FileUploadHelper

> **Category:** Helper | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`FileUploadHelper` completely demystifies and simplifies sending heavy physical objects like Images, Videos, or massive generic blobs (PDFs) from the browser cleanly safely straight to APIs or Cloud S3 buckets using pure `multipart/form-data` logic underneath, bypassing tricky unformatted boundary payloads that usually blow up naive Node.js implementations on reception.
   
**🇪🇸 Español:**
`FileUploadHelper` desmitifica y simplifica por completo el envío de objetos físicos pesados (como Imágenes, Videos o PDFs enteros genéricos) desde el navegador directamente hacia las APIs REST usando lógica cruda y nativa `multipart/form-data`. Evita tener que lidiar a mano con los complejos delimitadores HTTP "boundaries" que usualmente terminan destrozando y corrompiendo archivos en las implementaciones inocentes de NodeJS como Express o NestJS al ser recibidos.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** ¿Te ha pasado que intentas mandar la foto de perfil del usuario junto a su Nombre ("John Doe"), y usas una petición JSON normal (`{ avatar: file, name: "John" }`) y de repente tu Backend crashea y te dice `Error 400 Bad Request` porque JSON simplemente no puede enviar archivos binarios incrustados? Este helper genera un "Paquete de Envío" (FormData) exacto, que mezcla variables normales de texto y un Archivo de múltiples Megabytes separándolos con limpieza.

**EN:** Attempting naïvely to upload a user avatar along with JSON text payloads natively inside nested arrays (`{ avatar: imgBlob, username: "John" }`) immediately triggers native backend parsers crashing into generic `400 Bad Request` exceptions due to JSON fundamentally not supporting dense binary bytes generically. This utility encapsulates flawlessly a complete "Shipping Package" (`FormData`) weaving simple key textual variables and Multi-Megabyte arrays tightly into perfect streams preventing memory explosion.

---

## 🚀 Implementación / Implementation

### 1. Extracción de Input y Envío / Creating Packages on Inputs

**ES:** Lo más usual en React o JS normal es capturar el archivo del `<input type="file" />`.  
**EN:** Heavily used primarily in standard JS or React natively capturing unparsed DOM `<input type="file" />`.

```typescript
import { FileUploadHelper, createApiClient } from "bytekit";

const miAPI = createApiClient({ baseUrl: "https://backend.com" });

async function mandarPDF(inputDOMElement, usuarioID) {
    // Tomamos el primer archivo detectado / Taking the absolutely first valid blob natively
    const file = inputDOMElement.files[0]; 
    if (!file) return console.log("¡Carga algo! // Upload something entirely!");

    // Generamos automáticamente el Objeto MULTIPART gigante (FormData) (ES)
    // Generating inherently the MULTIPART massive envelope structurally (EN)
    const formPreparado = FileUploadHelper.createFormData(
         file, 
         "nombreDelCampoQueElBackendEspera", // "avatar", "documento", etc.
         { 
            // TEXTO EXTRA ACOMPAÑANDO EL ARCHIVO! (ES / EN)
            // Extra strings travelling securely glued to the actual binary file:
            userId: usuarioID,
            uploader: "Admin" 
         }
    );

    // MÁGICAMENTE, ApiClient detecta el FormData y cambia los HEADERS solos! (ES)
    // ApiClient recognizes generically FormData manipulating inner RequestOptions! (EN)
    await miAPI.post("/upload/documents", formPreparado);
    
    // Cero problemas de "Corrupt Data" / Zero issues handling chunked strings.
}
```

### 2. Conversiones Útiles Internas / Built-in Conversions

**ES:** Si no usas un Formulario tradicional sino que dibujaste un Avatar a mano en un `<canvas>` o tienes un string súper largo en base64 de una imágen, también puedes pedirle al Helper convertirlo a archivo real antes de subirlo:  
**EN:** Explicit conversions translating custom Canvas DOM arrays deeply or arbitrary base64 literal strings into native physical Browser Blobs previously firing to S3 endpoints securely:

```typescript
// Si tu backend da Error diciendo: "Base64 es masivo // Base64 too huge natively":
const archivoVerdaderoBinario = FileUploadHelper.base64ToFile(
     "iVBORw0KGgoAAAANSUhEUgAA...", // Texto (Base64) originado por JS (ES/EN)
     "foto_perfil.png",             // Le ponemos nombre físico forzado (ES/EN)
     "image/png"                    // Tipo (MIME) forzado real y estricto (ES/EN)
);

// ¡Ya puedes meter "archivoVerdaderoBinario" en el createFormData() normal!
// You can strictly push "archivoVerdaderoBinario" into native setup createFormData()!
```

---

## ⚡ El Límite Absoluto del Navegador Web
**ES:** Combinar al core general `ApiClient` que intercepta y cambia automáticamente los headers `Content-Type` hacia genérico nulo (permitiendo al Navegador inyectar la barrera Aleatoria secreta *boundary=---1234*) con esta abstracción de `FormData` permite realizar sistemas de subida gigantes (Youtube, Imgur, DropBox Clones) en meramente 3 líneas de código seguras. Evita los Base64 si superas el MegaByte limitando la RAM innecesaria al codificar el doble de texto.
