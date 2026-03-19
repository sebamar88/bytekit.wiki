# EnvManager

> **Category:** Helper | **[⬅️ Back to index / Volver al índice](Home)**

---

**🇺🇸 English:** 
`EnvManager` is a robust utility designed to handle environment variables safely and predictably in your frontend or backend applications. Instead of accessing `process.env.MY_VAR` and hoping it exists and is of the correct type, `EnvManager` allows you to define expected variables, strictly type them, supply default fallbacks, and prevent identical application crashes in production due to missing configuration.
   
**🇪🇸 Español:**
`EnvManager` es una herramienta robusta diseñada para manejar variables de entorno de forma segura y predecible. En lugar de acceder ciegamente a `process.env.MI_VARIABLE` cruzando los dedos, `EnvManager` te permite exigir variables obligatorias, tiparlas estrictamente, proveer valores por defecto y evitar que la app explote en producción por una mala configuración.

---

## 💡 ¿Por Qué Usarlo? / Why Use It?

**ES:** ¿Alguna vez se cayó tu aplicación en producción porque olvidaste agregar una API_KEY en Vercel o AWS? `EnvManager` ataja ese problema. Te permite lanzar un error descriptivo en la inicialización o usar un fallback si no se encuentra.

**EN:** Has your app ever completely crashed in production because someone forgot to add an API_KEY in Vercel or AWS? `EnvManager` catches this early. It throws a descriptive error on initialization or safely falls back if the variable is missing.

---

## 🚀 Implementación / Implementation

### 1. Basic Extraction / Extracción Básica
**ES:** Obtén una variable asegurándote de que sea un `string`.  
**EN:** Get a variable ensuring it is a string.

```typescript
import { EnvManager } from "bytekit";

// ES: Extrae de forma segura. Si no existe, retorna undefined.
// EN: Safely extracts. If it doesn't exist, returns undefined.
const apiUrl = EnvManager.get("API_URL"); 
```

### 2. Default Fallbacks / Valores por Defecto
**ES:** Provee un valor de emergencia si la configuración no se provee. Ideal para entornos locales de desarrollo.  
**EN:** Provide a fallback value if configuration is missing. Great for local development environments.

```typescript
const timeout = EnvManager.get("REQUEST_TIMEOUT", "5000"); // '5000' si no existe
```

### 3. Strict Typing / Tipado Estricto (Numbers, Booleans)
**ES:** A menudo, las variables de entorno siempre son texto (`"true"`, `"10"`). EnvManager las convierte a tipos reales de forma confiable.  
**EN:** Environment variables are always text strings. EnvManager converts them to actual boolean or number types reliably.

```typescript
// Convierte "true"/"false" (texto) a boolean real (true/false)
const isDebugMode = EnvManager.getBoolean("DEBUG_MODE", false);

// Convierte "8080" (texto) al número real 8080
const port = EnvManager.getNumber("PORT", 3000); 
```

### 4. Required Variables (Fail-Fast) / Variables Obligatorias
**ES:** Las de tipo `require()` garantizarán que tu aplicación NO siga adelante si falta un secreto vital.  
**EN:** The `require()` methods guarantee your app DOES NOT proceed if a vital secret is missing.

```typescript
try {
    // Si JWT_SECRET no existe, lanzará una Excepción clara.
    const secret = EnvManager.require("JWT_SECRET");
} catch (error) {
    console.error("Critical Configuration Error:", error);
    process.exit(1);
}
```

---

## 🎓 Best Practice / Mejor Práctica

**ES:** Crea un archivo `config.ts` o `env.ts` donde exportes un objeto congelado. Así, en vez de buscar variables por todas partes, tienes un punto central de verdad.  
**EN:** Create a `config.ts` file where you export a frozen configuration object. This gives you a single source of truth instead of scattering variables everywhere.

```typescript
// src/config.ts
import { EnvManager } from "bytekit";

export const ENV = Object.freeze({
    API_URL: EnvManager.require("API_URL"),
    TIMEOUT: EnvManager.getNumber("API_TIMEOUT_MS", 15000),
    IS_PROD: EnvManager.getBoolean("PROD_MODE", false)
});

// En el resto de tu app / Everywhere else:
// import { ENV } from './config';
// console.log(ENV.API_URL);
```
