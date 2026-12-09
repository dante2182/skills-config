---
name: backend-express-scaffold
description: Úsala cuando el usuario pida crear, inicializar o estructurar un backend nuevo con Express + TypeScript + Prisma/PostgreSQL + Zod + Better-Auth (incluyendo seguridad, logging, rate limiting y documentación de API), o cuando pida definir su arquitectura de carpetas y su package.json. No la uses para agregar features a un backend ya existente ni para frontend.
---
 
# Backend Express Scaffold
 
Genera un backend modular, seguro, tipado y con dependencias **exactas**. Sigue el orden indicado.
 
## 0. Datos previos
Si no los conoces, haz **una sola pregunta agrupada**:
- Nombre del proyecto, descripción corta, autor (`Nombre <correo> (url opcional)`) y licencia (`MIT` si es público; `UNLICENSED` + `"private": true` si es privado).
- Si necesita: envío de correos, subida de archivos, tareas programadas/colas, tiempo real (WebSockets), documentación OpenAPI/Swagger o caché (Redis).
 
Si no responde algo, aplica los **valores por defecto** de la sección 4 y decláralos. No inventes el autor.
 
## 1. Verificar versiones (obligatorio)
- Consulta el MCP `context7` para cada dependencia: versión estable actual, compatibilidad con la versión de Node LTS elegida y cambios de API.
- Puntos críticos a confirmar: **Express** (versión mayor y tipos `@types/express` correspondientes), **Zod** (versión mayor: algunas librerías, como las de OpenAPI, solo soportan una), **Prisma** (¿`prisma.config.ts`?, ¿`output` explícito en el generator?, ¿driver adapter `@prisma/adapter-pg` + `pg`?) y **Better-Auth** (montaje con Express y adaptador de Prisma).
- Muestra al usuario la tabla `paquete → versión exacta` antes de instalar.
 
## 2. Arquitectura de carpetas
 
Organización por **módulos de dominio** (feature-based). Cada módulo es autocontenido.
 
```text
<proyecto>/
├── prisma/
│   ├── schema.prisma          # Modelos de datos
│   ├── migrations/            # Generadas por Prisma (se commitean)
│   └── seed.ts                # Datos iniciales
├── src/
│   ├── server.ts              # Punto de entrada: arranca el servidor, shutdown limpio
│   ├── app.ts                 # Crea la app Express (middlewares + rutas); sin listen()
│   ├── config/
│   │   └── env.ts             # Lee y valida process.env con Zod (falla al arrancar)
│   ├── lib/
│   │   ├── prisma.ts          # Instancia única de PrismaClient
│   │   ├── auth.ts            # Configuración de Better-Auth
│   │   ├── logger.ts          # Logger de aplicación (pino) y stream para Morgan
│   │   ├── mailer.ts          # Envío de correos (solo si se necesita)
│   │   ├── storage.ts         # Subida/lectura de archivos (solo si se necesita)
│   │   └── openapi.ts         # Registro OpenAPI generado desde Zod (solo si se necesita)
│   ├── middlewares/
│   │   ├── rate-limit.ts      # Límites de peticiones (global y estrictos para auth)
│   │   ├── error-handler.ts   # Manejo centralizado de errores
│   │   ├── not-found.ts       # 404 para rutas inexistentes
│   │   ├── validate.ts        # Valida body/query/params con un schema Zod
│   │   └── require-auth.ts    # Exige sesión válida de Better-Auth
│   ├── modules/
│   │   └── <feature>/         # Ej.: users, products, orders
│   │       ├── <feature>.routes.ts       # Endpoints y middlewares
│   │       ├── <feature>.controller.ts   # HTTP: lee request, responde (sin lógica de negocio)
│   │       ├── <feature>.service.ts      # Lógica de negocio
│   │       ├── <feature>.repository.ts   # Acceso a datos con Prisma (opcional si es simple)
│   │       ├── <feature>.schema.ts       # Schemas Zod + tipos inferidos
│   │       └── <feature>.test.ts         # Pruebas del módulo
│   ├── routes/
│   │   └── index.ts           # Monta las rutas de todos los módulos bajo /api
│   ├── jobs/                  # Tareas programadas / workers (solo si se necesitan)
│   ├── shared/
│   │   ├── errors/            # AppError, NotFoundError, ValidationError, etc.
│   │   ├── utils/             # Helpers puros y reutilizables
│   │   └── types/             # Tipos globales (extensión de Request, etc.)
│   └── generated/             # Solo si Prisma genera aquí (ignorado en git)
├── tests/
│   ├── setup.ts               # Configuración global de Vitest
│   └── e2e/                   # Pruebas de integración con supertest
├── .env.example               # Variables sin valores reales (se commitea)
├── tsconfig.json
├── tsconfig.build.json        # Excluye tests del build
├── vitest.config.ts
├── package.json
└── README.md
```
 
> Los archivos de calidad (`eslint.config.mjs`, `.prettierrc`, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc`, `.nvmrc`, hooks) **no se escriben aquí**: los genera la skill `project-tooling-setup` (sección 8).
 
Reglas de capas: `routes → controller → service → repository → prisma`. Un controller nunca usa Prisma directo; un service nunca toca `req`/`res`.
 
## 3. `package.json`: orden obligatorio de campos
 
1. `name`
2. `version`
3. `private`
4. `description`
5. `keywords`
6. `author`
7. `license`
8. `homepage`, `repository`, `bugs` (si existen)
9. `type` (`"module"`)
10. `main`
11. `engines`
12. `packageManager` (versión **exacta** de pnpm, ej. `pnpm@x.y.z`)
13. `scripts`
14. `lint-staged` (lo añade `project-tooling-setup`)
15. `dependencies` (alfabético)
16. `devDependencies` (alfabético)
17. `pnpm` (solo si hace falta, ej. `onlyBuiltDependencies`)
 
## 4. Catálogo de dependencias
 
### Núcleo (siempre)
| Paquete | Para qué |
| --- | --- |
| `express` | Framework HTTP. |
| `cors` | CORS con origen explícito desde env. |
| `morgan` | Log de peticiones HTTP (según tu stack). |
| `helmet` | Cabeceras de seguridad HTTP. |
| `dotenv` | Para el uso de variables de entorno. |
| `zod` | Validación de env, requests y respuestas externas. |
| `better-auth` | Autenticación y sesiones. |
| `@prisma/client` + `prisma` (dev) | ORM; **misma versión** ambos. Añade `@prisma/adapter-pg` + `pg` si la versión lo requiere. |

### Dev (siempre)
| Paquete | Para qué |
| --- | --- |
| `typescript` | Compilador y tipado estático de TypeScript. |
| `tsx` | Ejecuta y observa archivos TypeScript sin `ts-node` ni `nodemon`. |
| `@types/node` | Tipos de Node.js para APIs como `crypto`, `process`, `Buffer` y módulos nativos. |
| `@types/express` | Tipos de Express para aplicaciones, routers y tipos de `Request`/`Response`. |
| `@types/cors` | Tipos para el middleware CORS. |
| `@types/morgan` | Tipos para el middleware de logs HTTP Morgan. |
| `vitest` | Framework de pruebas unitarias e integración. |
| `supertest` | Pruebas HTTP de endpoints Express. |
| `@types/supertest` | Tipos de TypeScript para Supertest. |
| `@vitest/coverage-v8` | Reportes de cobertura con Vitest mediante V8. |

### Recomendadas por defecto (⭐ se instalan si el usuario no dice lo contrario)
| Paquete | Para qué |
| --- | --- |
| ⭐ `express-rate-limit` | Límite de peticiones; más estricto en rutas de auth. |
| ⭐ `compression` | Compresión gzip/brotli de respuestas. |
| ⭐ `pino` + `pino-pretty` (dev) | Logger estructurado de aplicación (reemplaza `console.log`); Morgan escribe a través de él. |
 
### Según necesidad (instala solo si el proyecto lo pide)
| Necesidad | Paquete(s) | Notas |
| --- | --- | --- |
| Correos | `nodemailer` o el SDK del proveedor (Resend, etc.) | Plantillas en `lib/mailer.ts`. |
| Subida de archivos | `multer` (+ `@aws-sdk/client-s3` o SDK del storage) | Límites de tamaño y tipos MIME validados. |
| Tareas programadas | `croner` o `node-cron` | En `jobs/`. |
| Colas / caché | `bullmq` + `ioredis` | Requiere Redis. |
| Documentación API | `@asteasolutions/zod-to-openapi` + `swagger-ui-express` (+ `@types/swagger-ui-express`) | **Verifica compatibilidad con tu versión mayor de Zod.** Solo exponer en desarrollo/staging. |
| Tiempo real | `socket.io` | Valida compatibilidad de CORS y sesión. |
| Pagos | `stripe` | Webhooks con verificación de firma. |
| Errores en producción | `@sentry/node` | Opcional. |
| Fechas | Nativo (`Date`, ISO 8601, UTC); `dayjs` solo si hay lógica compleja de fechas | |
 
### Evita
- `dotenv`: usa `--env-file` de Node.
- `axios` en backend: usa `fetch` nativo.
- `uuid`: usa `crypto.randomUUID()`.
- `bcrypt`/`jsonwebtoken` propios: Better-Auth ya gestiona hashing y sesiones.
- `body-parser`: Express ya incluye `express.json()`.
- `nodemon`/`ts-node`: usa `tsx`.
 
Pregunta antes de añadir cualquier paquete fuera de este catálogo.
 
### Plantilla (reemplaza cada `x.y.z` por la versión exacta confirmada en context7)
 
```json
{
  "name": "nombre-del-proyecto",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve y clara de la API.",
  "keywords": ["api", "express", "typescript"],
  "author": "Nombre Apellido <correo@dominio.com> (https://tu-sitio.com)",
  "license": "UNLICENSED",
  "type": "module",
  "main": "dist/server.js",
  "engines": {
    "node": ">=x.y.z"
  },
  "packageManager": "pnpm@x.y.z",
  "scripts": {
    "dev": "tsx watch --env-file=.env src/server.ts",
    "build": "tsc -p tsconfig.build.json",
    "start": "node --env-file=.env dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:deploy": "prisma migrate deploy",
    "db:seed": "tsx --env-file=.env prisma/seed.ts",
    "db:studio": "prisma studio"
  },
  "dependencies": {
    "@prisma/client": "x.y.z",
    "better-auth": "x.y.z",
    "compression": "x.y.z",
    "cors": "x.y.z",
    "express": "x.y.z",
    "express-rate-limit": "x.y.z",
    "helmet": "x.y.z",
    "morgan": "x.y.z",
    "pino": "x.y.z",
    "zod": "x.y.z"
  },
  "devDependencies": {
    "@types/compression": "x.y.z",
    "@types/cors": "x.y.z",
    "@types/express": "x.y.z",
    "@types/morgan": "x.y.z",
    "@types/node": "x.y.z",
    "@types/supertest": "x.y.z",
    "@vitest/coverage-v8": "x.y.z",
    "pino-pretty": "x.y.z",
    "prisma": "x.y.z",
    "supertest": "x.y.z",
    "tsx": "x.y.z",
    "typescript": "x.y.z",
    "vitest": "x.y.z"
  }
}
```
 
Los scripts `lint`, `lint:fix`, `format`, `format:check`, `check`, `prepare`, el bloque `lint-staged` y las dependencias de ESLint/Prettier/Husky **los añade `project-tooling-setup`**.
 
## 5. Dependencias exactas (regla estricta)
 
- **Prohibido** `^`, `~`, `*`, `latest` y rangos en `package.json`.
- Instala con `pnpm add -E <pkg>` y `pnpm add -D -E <pkg>` (el `.npmrc` con `save-exact=true` lo genera `project-tooling-setup`).
- Commitea `pnpm-lock.yaml`; en CI usa `pnpm install --frozen-lockfile`.
- Verificación final: `grep -E '"[\^~]' package.json` debe devolver vacío.
 
## 6. Configuración base
 
### `tsconfig.json`
- `strict: true`, `noUncheckedIndexedAccess: true`, `noImplicitOverride: true`, `exactOptionalPropertyTypes: true`, `verbatimModuleSyntax: true`.
- `module` y `moduleResolution`: `NodeNext`. Los imports relativos llevan extensión `.js`.
- `target` acorde a la versión de Node; `outDir: dist`, `rootDir: src`, `skipLibCheck: true`.
 
### `.env.example` (solo nombres, nunca valores reales)
```ini
NODE_ENV=development
PORT=3000
LOG_LEVEL=info
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/DB_NAME
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000
CORS_ORIGIN=http://localhost:5173
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=100
```
Añade variables adicionales solo para los servicios opcionales que se instalen (SMTP, storage, Redis, etc.).
 
## 7. Convenciones de código
 
- **`config/env.ts`:** schema Zod de todas las variables; `process.exit(1)` con mensaje claro si falla. El resto del código importa `env`, nunca `process.env`.
- **`app.ts` vs `server.ts`:** separados para poder testear con supertest sin abrir puerto. `server.ts` maneja `SIGTERM`/`SIGINT`, cierra el servidor HTTP y Prisma (`$disconnect`).
- **Orden de middlewares:** `trust proxy` (si hay proxy inverso) → `helmet` → `cors` → `compression` → `morgan` → `rate-limit` → handler de Better-Auth (montado **antes** de `express.json()`, según su documentación) → `express.json()` → rutas `/api` → `not-found` → `error-handler`.
- **CORS:** origen desde `env.CORS_ORIGIN`, `credentials: true`; nunca `*` con credenciales.
- **Rate limit:** límite global moderado y uno más estricto para login/registro/recuperación.
- **Logging:** Morgan en formato `dev` en desarrollo y `combined` en producción, enviado al logger de `pino`; no uses `console.log`. No registres cuerpos de petición con credenciales ni tokens.
- **Errores:** clase base `AppError(statusCode, code, message)`. El `error-handler` responde `{ error: { code, message } }` y no filtra stack ni detalles internos en producción. Express 5 propaga errores de handlers async; si la versión instalada es 4, envuelve los handlers.
- **Validación:** todo input pasa por `validate(schema)`; los tipos salen de `z.infer`. Nada de `any`.
- **Prisma:** una sola instancia en `lib/prisma.ts`; `select` explícito para no exponer campos sensibles; transacciones para operaciones multi-paso.
- **Respuestas:** formato consistente `{ data, meta? }` en éxito.
- **Healthcheck:** `GET /health` fuera de `/api` y sin autenticación (incluye comprobación de base de datos si es barata).
- **Documentación (si aplica):** los schemas Zod son la única fuente de verdad para validar y para generar OpenAPI.
 
## 8. Calidad y herramientas
Al terminar el scaffold, ejecuta la skill **`project-tooling-setup`** con el tipo de proyecto `backend` para generar ESLint, Prettier, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc`, `.nvmrc` y los hooks.
 
## 9. Checklist final (ejecútalo antes de entregar)
 
1. `pnpm install` sin errores y lockfile generado.
2. `project-tooling-setup` aplicada.
3. `pnpm typecheck`, `pnpm lint`, `pnpm format:check`, `pnpm test` y `pnpm build` pasan.
4. `package.json` respeta el orden de campos y no contiene `^`/`~`.
5. `.env.example` completo y `.env` ignorado por git.
6. El servidor arranca con `pnpm dev` y `GET /health` responde 200.
7. Las cabeceras de `helmet` están presentes y el rate limit responde 429 al excederse.
8. Resume al usuario: estructura creada, paquetes opcionales instalados (y por qué), versiones y próximos pasos. No hagas commit salvo que lo pida.
 