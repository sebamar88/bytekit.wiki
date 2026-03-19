# CryptoUtils

> **Category:** Utility | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`CryptoUtils` consolidates fundamental cryptographic primitives, secure pseudo-random generators (UUIDv4/Hex), universal Base64 encoding tools (solving unholy `window.btoa()` limitations locally), hashing strategies (SHA-256 natively wrapped), and HMAC messaging verifications. Functioning equally safe implicitly across browser architectures and pure Node.js environments.
   
**🇪🇸 Español:**
`CryptoUtils` consolida utilidades y primitivas criptográficas fundamentales para cualquier FrontEnd o Backend de hoy: Generadores seguros pseudo-aleatorios (Poderosos Identificadores UUIDv4 y Hex), codificadores universales de Base64 (salvándote mágicamente de las inyecciones de bytes extraños que rompen a `window.btoa()`), y estrategias genéricas de Hashing (SHA-256) y validación de mensajes encriptados (HMAC).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Codificar algo en Base64 en Javascript nativo (`window.btoa("hola")`) usualmente estalla y lanza `"The string to be encoded contains characters outside of the Latin1 range."` apenas cruzas tu primer acento o Emoji en el texto. Y generar un hash SHA-256 o UUID seguro a mano involucra docenas de líneas de buffers raros en la API WebCrypto. *CryptoUtils* lo unifica proporcionando una navaja suiza hiper segura y probada con una sola línea de código en tu app. 

**EN:** Booting typical native literal Base64 (`window.btoa("Hello")`) consistently crashes natively dropping `"The string to be encoded contains characters outside of the Latin1 range."` the literal second you inject an Emoji natively. Formulating explicitly secure hashes inherently demands vast raw `WebCrypto` byte-buffer explicit configurations unholy for generic workflows natively. *CryptoUtils* fundamentally unifies a severely bulletproof Swiss-Army pipeline implicit generically.

---

## 🚀 Implementación / Implementation

### 1. Codificación Base64 Segura / Unicode-Safe Base64

**ES:** Úsalo sabiendo que los caracteres internacionales, japoneses, Emojis, o símbolos no colgarán tu interfaz.  
**EN:** Engage fearlessly universally knowing UTF-16 specific byte characters, Japanese syntax bounds or severe generic UI Emoji inputs won't crash your core routines generically.

```typescript
import { CryptoUtils } from "bytekit";

// Literalmente Imposible usando JS nativo sin colapsar:
// A literal physical impossibility attempting native DOM functions unholy:
const base64Mio = CryptoUtils.utf8ToBase64("¡Bytekit es 🤘 el Mejor!");
const textoNormal = CryptoUtils.base64ToUtf8(base64Mio);

console.log(base64Mio); // "wqFCeXRla2l0IGVzIPCfpJggZWwgTWVqb3Ih"
```

### 2. Generación Inteligente UUIDv4 y Tokens Hex / Secure Tokens

**ES:** El santo grial de las Bases de datos Temporales o UI Keys. Garantiza colisiones matemáticamente imposibles.  
**EN:** The universally demanded standard primitive natively rendering impossible-collision variables generically explicit.

```typescript
// Generar una ID UUID V4 Estricta para tu Objeto JS de Frontend en memoria:
// Strict generic UUID V4 ID variables securing implicitly volatile generic RAM stores:
const randomId = CryptoUtils.generateUUID(); 
// Ej: "c18a243a-3c1d-487a-9b16-562db94fb1cc"

// Tokens hexadecimales ultrarrápidos para usos lógicos:
// Hex-strings explicitly natively rendering quick volatile variables:
const tokenTemporal = CryptoUtils.generateRandomHex(16);
```

### 3. Hashear Textos y Contraseñas (SHA-256) / Digest Verification

**ES:** ¿Necesitas una huella digital irreversible genérica de un Payload para pasárselo al Backend o evitar que modifiquen el objeto?  
**EN:** Building an irreversible explicit digital fingerprint natively universally sending encrypted generic payloads internally inherently.

```typescript
async function confirmarSeguridad() {
   // Obtiene una cadena estéril e imposible revertir de esos datos. / Irreversible signature natively.
   const signature = await CryptoUtils.sha256("MiContrasenaOcultaTemporal");
   console.log(signature); // "2f42a1353...b3d90e"
}
```

---

## ⚡ Firmas HMAC en 1 línea / Single Syntax Explicit HMAC Integration
**ES:** Si estás programando una pasarela de Pagos o Webhooks (como Stripe / MercadoPago / Paypal), te exigirán matemáticamente generar una firma encriptada de autenticidad entre su sistema y el tuyo (HMAC). *CryptoUtils* lo devuelve asíncronamente en una sola llamada ahorrándote horas de leer foros StackOverflow y lógicas de `SubtleCrypto` insoportables.  
**EN:** Connecting robust external billing gateways or Webhooks (Stripe / MercadoPago), inherently demands explicit verification authentication bounds (HMAC logic matrices). *CryptoUtils* wraps precisely async logic resolving severe boilerplate generic `SubtleCrypto` explicitly in single invocations generically universally.
