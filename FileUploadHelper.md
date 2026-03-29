# 📤 FileUploadHelper

> **EN:** Static utilities for uploading files with chunking, progress tracking, retry logic, and file validation. Works with the browser File/Blob API.
>
> **ES:** Utilidades estáticas para subir archivos con chunking, seguimiento de progreso, lógica de reintentos y validación de archivos. Funciona con la API File/Blob del navegador.

---

## ¿Por qué FileUploadHelper? / Why FileUploadHelper?

**ES:** Subir archivos grandes de forma confiable requiere chunking, reintentos con backoff exponencial, tracking de progreso y validación previa. `FileUploadHelper` encapsula toda esa complejidad en métodos estáticos que puedes usar directamente — sin instanciar clases ni configurar state.

**EN:** Reliably uploading large files requires chunking, retries with exponential backoff, progress tracking, and pre-validation. `FileUploadHelper` encapsulates all that complexity in static methods you can use directly — no class instantiation or state management needed.

---

## 📦 Import

```typescript
import { FileUploadHelper } from "bytekit/file-upload";
// or from the barrel | o desde el barrel:
import { FileUploadHelper } from "bytekit";
```

---

## 📋 Static Methods / Métodos Estáticos

| Method / Método | Signature / Firma | Description (EN) | Descripción (ES) |
|---|---|---|---|
| `uploadFile` | `uploadFile(file: File \| Blob, endpoint: string, options?: FileUploadOptions): Promise<UploadResponse>` | Upload a file with automatic chunking, progress, and retry | Sube un archivo con chunking automático, progreso y reintentos |
| `validateFile` | `validateFile(file: File, options?: ValidationOptions): { valid: boolean; error?: string }` | Validate file size, MIME type, and extension before upload | Valida tamaño, tipo MIME y extensión del archivo antes de subir |

---

## 🧩 Types / Tipos

### FileUploadOptions

| Property / Propiedad | Type / Tipo | Default | Description (EN) | Descripción (ES) |
|---|---|---|---|---|
| `onProgress` | `(progress: UploadProgress) => void` | — | Callback invoked after each chunk upload | Callback invocado tras la subida de cada chunk |
| `chunkSize` | `number` | `5 * 1024 * 1024` (5 MB) | Size of each chunk in bytes. Values ≤ 0 fall back to default | Tamaño de cada chunk en bytes. Valores ≤ 0 usan el default |
| `maxRetries` | `number` | `3` | Max retry attempts per chunk | Máximo de reintentos por chunk |
| `timeout` | `number` | `30000` | Timeout per chunk request (ms) | Timeout por petición de chunk (ms) |
| `headers` | `Record<string, string>` | `{}` | Custom headers for the upload request | Headers personalizados para la petición de subida |
| `resumeFrom` | `number` | `0` | 0-based chunk index to start from, skipping prior chunks. Pass `uploadedChunks` from a failed response to resume. Negative values clamped to 0. | Índice de chunk (base 0) desde el que empezar, saltando los anteriores. Pasar `uploadedChunks` de una respuesta fallida para reanudar. Valores negativos se clampean a 0. |
| `concurrency` | `number` | `1` | Max chunks uploaded in parallel (batched). Values < 1 clamped to 1. | Máximo de chunks en paralelo (por lotes). Valores < 1 se clampean a 1. |

### UploadProgress

```typescript
interface UploadProgress {
  loaded: number;      // Bytes uploaded so far | Bytes subidos hasta ahora
  total: number;       // Total file size in bytes | Tamaño total del archivo en bytes
  percentage: number;  // 0–100 | 0–100
}
```

### UploadResponse

```typescript
interface UploadResponse {
  success: boolean;           // Whether the upload completed | Si la subida se completó
  fileId?: string;            // Unique upload ID (UUID) | ID de subida único (UUID)
  url?: string;               // URL of the uploaded file | URL del archivo subido
  error?: string;             // Error message on failure | Mensaje de error en caso de fallo
  uploadedChunks?: number;    // Chunks successfully sent (absolute count, includes resumeFrom offset).
                              // On success equals totalChunks. On failure: safe to pass as next resumeFrom.
                              // | Chunks enviados con éxito (conteo absoluto). En fallo: útil como próximo resumeFrom.
  totalChunks?: number;       // Total chunks the file was divided into | Total de chunks en que se dividió el archivo
}
```

### ValidationOptions

```typescript
interface ValidationOptions {
  maxSize?: number;            // Max file size in bytes (default: 100 MB) | Tamaño máximo en bytes (default: 100 MB)
  allowedTypes?: string[];     // Allowed MIME types (e.g., ["image/png"]) | Tipos MIME permitidos (ej. ["image/png"])
  allowedExtensions?: string[]; // Allowed extensions without dot (e.g., ["png", "jpg"]) | Extensiones permitidas sin punto (ej. ["png", "jpg"])
}
```

---

## 🧠 How It Works / Cómo Funciona

> **EN:** `uploadFile()` splits the file into chunks of `chunkSize` bytes. Each chunk is sent via `fetch` as `FormData` with metadata headers (`X-Upload-ID`, `chunkIndex`, `totalChunks`). If a chunk fails, it retries with exponential backoff (`2^attempt` seconds). The `onProgress` callback fires after each successful chunk, reporting `loaded`, `total`, and `percentage`.
>
> **ES:** `uploadFile()` divide el archivo en chunks de `chunkSize` bytes. Cada chunk se envía via `fetch` como `FormData` con headers de metadata (`X-Upload-ID`, `chunkIndex`, `totalChunks`). Si un chunk falla, reintenta con backoff exponencial (`2^intento` segundos). El callback `onProgress` se dispara después de cada chunk exitoso, reportando `loaded`, `total` y `percentage`.

```
  File (15 MB)
  ┌──────┬──────┬──────┐
  │ 5 MB │ 5 MB │ 5 MB │   chunkSize = 5 MB
  └──┬───┴──┬───┴──┬───┘
     │      │      │
     ▼      ▼      ▼
  Chunk 0  Chunk 1  Chunk 2
     │      │      │
     │   ┌──▼──┐   │        If chunk fails:
     │   │Retry│   │        retry with 2^n backoff
     │   └──┬──┘   │
     ▼      ▼      ▼
  onProgress(33%) → onProgress(67%) → onProgress(100%)
     │
     ▼
  UploadResponse { success: true, fileId: "uuid-..." }
```

---

## 💡 Examples / Ejemplos

### Basic File Upload / Subida Básica de Archivos

```typescript
import { FileUploadHelper } from "bytekit/file-upload";

// EN: Upload a file selected from an <input type="file">
// ES: Sube un archivo seleccionado desde un <input type="file">
const input = document.querySelector<HTMLInputElement>("#file-input")!;
const file = input.files![0];

const result = await FileUploadHelper.uploadFile(
  file,
  "https://api.example.com/upload"
);

if (result.success) {
  console.log("Upload complete! ID:", result.fileId);
} else {
  console.error("Upload failed:", result.error);
}
```

### Upload with Progress Tracking / Subida con Seguimiento de Progreso

```typescript
const result = await FileUploadHelper.uploadFile(
  file,
  "https://api.example.com/upload",
  {
    onProgress: (progress) => {
      // EN: Update a progress bar
      // ES: Actualiza una barra de progreso
      progressBar.style.width = `${progress.percentage}%`;
      statusText.textContent = `${progress.percentage}% (${(progress.loaded / 1024 / 1024).toFixed(1)} MB / ${(progress.total / 1024 / 1024).toFixed(1)} MB)`;
    },
  }
);
```

### Custom Chunk Size and Headers / Tamaño de Chunk y Headers Personalizados

```typescript
// EN: Upload with 1 MB chunks and auth header
// ES: Sube con chunks de 1 MB y header de autenticación
const result = await FileUploadHelper.uploadFile(
  file,
  "https://api.example.com/upload",
  {
    chunkSize: 1 * 1024 * 1024,  // 1 MB chunks
    maxRetries: 5,
    timeout: 60000,               // 60 seconds per chunk
    headers: {
      Authorization: "Bearer eyJhbGci...",
      "X-Project-ID": "proj-123",
    },
    onProgress: ({ percentage }) => console.log(`${percentage}%`),
  }
);
```

### Resumable Upload / Subida Reanudable

```typescript
// EN: Resume an interrupted upload — pass uploadedChunks from the failed response.
// ES: Reanudar una subida interrumpida — pasar uploadedChunks de la respuesta fallida.
const CHUNK_SIZE = 2 * 1024 * 1024; // 2 MB

let result = await FileUploadHelper.uploadFile(file, "/api/upload", {
  chunkSize: CHUNK_SIZE,
});

while (!result.success && result.uploadedChunks !== undefined) {
  console.warn(`Interrupted at chunk ${result.uploadedChunks}/${result.totalChunks}. Resuming…`);

  result = await FileUploadHelper.uploadFile(file, "/api/upload", {
    chunkSize: CHUNK_SIZE,
    resumeFrom: result.uploadedChunks, // skip already-uploaded chunks
  });
}

console.log(result.success ? "Done!" : `Failed: ${result.error}`);
```

### Concurrent Chunks with Progress / Chunks Concurrentes con Progreso

```typescript
// EN: Upload up to 3 chunks in parallel with live progress reporting.
// ES: Subir hasta 3 chunks en paralelo con reporte de progreso en tiempo real.
const result = await FileUploadHelper.uploadFile(
  file,
  "https://api.example.com/upload",
  {
    chunkSize: 512 * 1024, // 512 KB chunks
    concurrency: 3,         // up to 3 parallel requests
    onProgress: ({ loaded, total, percentage }) => {
      progressBar.value = percentage;
      console.log(`${(loaded / 1024 / 1024).toFixed(2)} MB / ${(total / 1024 / 1024).toFixed(2)} MB`);
    },
  }
);
```

### File Validation Before Upload / Validación de Archivo Antes de Subir

```typescript
const file = input.files![0];

// EN: Validate before uploading — check size, MIME type, and extension
// ES: Valida antes de subir — verifica tamaño, tipo MIME y extensión
const validation = FileUploadHelper.validateFile(file, {
  maxSize: 10 * 1024 * 1024,                    // 10 MB max
  allowedTypes: ["image/png", "image/jpeg", "image/webp"],
  allowedExtensions: ["png", "jpg", "jpeg", "webp"],
});

if (!validation.valid) {
  alert(`Invalid file: ${validation.error}`);
  return;
}

// EN: File is valid — proceed with upload
// ES: Archivo válido — proceder con la subida
const result = await FileUploadHelper.uploadFile(
  file,
  "https://api.example.com/upload"
);
```

### React Integration / Integración con React

```tsx
import { FileUploadHelper } from "bytekit/file-upload";
import { useState } from "react";

function FileUploader() {
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState<"idle" | "uploading" | "done" | "error">("idle");

  const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    // EN: Validate first
    // ES: Validar primero
    const { valid, error } = FileUploadHelper.validateFile(file, {
      maxSize: 50 * 1024 * 1024,
      allowedTypes: ["application/pdf", "image/png"],
    });

    if (!valid) {
      alert(error);
      return;
    }

    setStatus("uploading");

    const result = await FileUploadHelper.uploadFile(file, "/api/upload", {
      onProgress: (p) => setProgress(p.percentage),
    });

    setStatus(result.success ? "done" : "error");
  };

  return (
    <div>
      <input type="file" onChange={handleUpload} />
      {status === "uploading" && <progress value={progress} max={100} />}
      {status === "done" && <p>✅ Upload complete!</p>}
      {status === "error" && <p>❌ Upload failed</p>}
    </div>
  );
}
```

---

## 🔗 Véase También / See Also

- [[ApiClient]] — HTTP client with built-in retry and timeout — can be used alongside FileUploadHelper / Cliente HTTP con reintentos y timeout integrados — se puede usar junto con FileUploadHelper
- [[StreamingHelper]] — Stream downloads and SSE processing / Descarga en streaming y procesamiento de SSE
- [[CryptoUtils]] — Generate UUIDs for upload IDs / Genera UUIDs para IDs de subida
