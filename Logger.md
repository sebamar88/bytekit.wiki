# Logger

> **Category:** Core | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`Logger` establishes a robust, leveled, and structured logging module optimized for tracking application flow in multiple environments (Development vs Production). It cleanly manages output severity (Info, Warn, Error, Debug), isolates namespaces to identify precisely which module failed, and enables custom transports (Console output, File logging on Node, or Remote ingestion like Datadog).
   
**🇪🇸 Español:**
`Logger` establece un módulo robusto, nivelado y estructurado de Logs (Registros de Consola) optimizado para rastrear tu aplicación entre diferentes entornos (Desarrollo vs Producción). Este módulo jerarquiza tu información (Info, Warning, Error), aísla "namespaces" para saber instantáneamente qué parte explotó y te permite inyectar Transportes (Para imprimir en Terminal de Node.js, Consola del Navegador, o remotamente hacia Datadog/Sentry).

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** Los Trainees abusan de usar crudos `console.log("llegó aquí")` en todos los archivos. Cuando la app crece a miles de líneas, la consola es una jungla de textos inútiles, perdiendo los errores reales, y en Producción, esos `console.log` arrastran memoria y ensucian la terminal de tus servidores estérilmente. El `Logger` corta el ruido permitiéndote silenciar todo a gusto, agregando sellos temporales y categorizando el output profesionalmente.

**EN:** Trainees abuse crude `console.log("made it here")` everywhere. The console eventually turns into an unreadable jungle tracing 10,000 files simultaneously. When shipping to Production, native logs drag massive unformatted CPU memory leaks. The `Logger` surgically slices pure noise, enables global muting, adds native timestamps, and categorizes variables into actual traceable logs securely.

---

## 🚀 Implementación / Implementation

### 1. Inicialización Nivelada / Instantiating Levels 

**ES:** Definamos nuestro núcleo de logueo. Para Producción, generalmente ignoramos los "Debugs" superficiales.  
**EN:** Set up our core engine. In Production deployments, we mostly mute trivial "Debug" outputs.

```typescript
import { createLogger, consoleTransportBrowser } from "bytekit";

// EN: Setting a universal logger for the active environment
// ES: Configurando el log universal para nuestro entorno local:

const myLogger = createLogger({
    // Silenciar logs absurdos (ES) / Mute low-priority text (EN)
    level: "warn",  
    
    // De dónde sale la información primaria:
    // Core label stating origin module:
    namespace: "AuthService",
    
    // Dónde renderizarlos (Consola, Archivos, APIs...)
    // Where they should be physically printed:
    transports: [consoleTransportBrowser]
});
```

### 2. Uso Estructurado Diario / Routine Tracing Use-Cases
**ES:** Deja de pegar cadenas de texto complejas y confusas. Inyecta el error masivo crudo.  
**EN:** Stop hacking confusing strings. Inject raw errors securely.

```typescript
// ESTO YA NO PASARÁ AL TRANSPORT YA QUE "info" ES MENOS QUE EL "warn" 
// THIS WON'T RENDER NOR DELAY EXECUTION SINCE "info" IS BENEATH "warn"
myLogger.info("Usuario detectado.", { userId: 554 });

try {
    throw new Error("Contraseña corrupta.");
} catch (error) {
    // ESTE SÍ VA A PASAR Y ALARMAR EL PANEL (ES)
    // THIS WILL REACH THE PANEL (EN)
    myLogger.error("Falló la validación del Login", { rawError: error });
}
```

### 3. Namespace Hijos / Child Namespaces (Traceability)
**ES:** Puedes derivar una sub-familia de un Módulo mayor, para saber de un solo vistazo dóde exactamente estalló un error heredando su configuración.  
**EN:** Fork a sub-logger inherently cloning its parent config structure to instantly figure out exactly where exceptions blew out.

```typescript
const apiLogger = createLogger({ namespace: "HttpApi" });

// Crear un Hijo de Módulo (ES) / Cloning a Sub-Module (EN)
const userEndpointLogger = apiLogger.child("UserModule"); 

userEndpointLogger.warn("Limites de API casi excedidos");
// OUTPUT TEXT: [WARN] [HttpApi:UserModule] Limites de API casi excedidos
```

---

## ⚡ El Secreto del Rendimiento (Isomorfismo)
**ES:** Este logger es Isomorfo: Usar los `consoleTransport...` nativos detectan automáticamente si estás ejecutando en el Navegador Chrome para usar hermosos colores CSS, o en una estéril Terminal (Powershell) de Node.js donde pinta en colores ANSI para un rastreo backend sin necesidad de que modifiques tu código.
