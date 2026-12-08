---
name: nextjs-fullstack
description: Úsala cuando el usuario pida crear, inicializar o estructurar una aplicación nueva con Next.js (App Router) + TypeScript + Tailwind CSS + shadcn/ui, con o sin backend integrado (Prisma, Better-Auth, Zod), o definir su arquitectura de carpetas y su package.json. No la uses para SPAs con Vite (usa frontend-react-vite), para un backend Express independiente ni para agregar páginas a un proyecto ya existente.
---
 
# Next.js Fullstack (App Router)
 
Genera una aplicación modular, tipada y con dependencias **exactas**. Sigue el orden indicado.
 
## 0. Datos previos
Si no los conoces, pregunta en **una sola pregunta**: nombre del proyecto, descripción corta, autor (`Nombre <correo> (url opcional)`), licencia (`MIT` si es público; `UNLICENSED` + `"private": true` si es privado), y si necesita base de datos/autenticación propias o consumirá un backend externo. No inventes el autor.
 
## 1. Verificar versiones (obligatorio)
- Consulta el MCP `context7` para cada dependencia: versión estable actual y compatibilidad entre **Next.js, React, TypeScript, Tailwind CSS, shadcn/ui, Prisma y Better-Auth**.
- Next.js cambia con frecuencia (convenciones de archivos, caché, `middleware`/`proxy`, comando de lint, bundler por defecto, APIs asíncronas como `params` y `cookies`). **Confirma en la documentación vigente** antes de escribir código; no uses patrones de memoria.
- Confirma si tu versión de Prisma requiere `prisma.config.ts`, `output` explícito o un driver adapter.
- Muestra al usuario la tabla `paquete → versión exacta` antes de instalar.
 
## 2. Arquitectura de carpetas
 
Usa `src/` y organiza por **features**, con la carpeta `app/` solo para routing y composición.
 
```text
<proyecto>/
├── prisma/                       # Solo si hay base de datos propia
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── public/                       # Estáticos (favicon, imágenes, robots.txt)
├── src/
│   ├── app/                      # Routing: solo composición, sin lógica de negocio
│   │   ├── layout.tsx            # Layout raíz (fuentes, providers, metadata)
│   │   ├── page.tsx              # Home
│   │   ├── not-found.tsx
│   │   ├── error.tsx             # Error boundary global (Client Component)
│   │   ├── globals.css           # Tailwind + tokens de tema
│   │   ├── (public)/             # Route group: páginas públicas
│   │   ├── (auth)/               # Route group: login, registro
│   │   │   └── login/page.tsx
│   │   ├── (dashboard)/          # Route group: zona autenticada
│   │   │   ├── layout.tsx
│   │   │   └── <ruta>/
│   │   │       ├── page.tsx
│   │   │       ├── loading.tsx
│   │   │       └── error.tsx
│   │   └── api/                  # Route Handlers (webhooks, auth, integraciones)
│   │       └── auth/[...all]/route.ts   # Better-Auth (si aplica)
│   ├── features/
│   │   └── <feature>/            # Ej.: products, orders, profile
│   │       ├── components/       # Componentes del feature (Server por defecto)
│   │       ├── actions.ts        # Server Actions ("use server"): validan con Zod
│   │       ├── queries.ts        # Lecturas de datos (server-only)
│   │       ├── schemas.ts        # Schemas Zod + tipos inferidos
│   │       └── index.ts          # API pública del feature
│   ├── components/
│   │   ├── ui/                   # Componentes shadcn/ui (generados por el CLI)
│   │   ├── layout/               # Header, Sidebar, Footer
│   │   └── shared/               # Reutilizables propios
│   ├── server/                   # Código que SOLO corre en servidor (importa "server-only")
│   │   ├── db.ts                 # Instancia única de PrismaClient
│   │   └── services/             # Lógica de negocio compartida
│   ├── lib/
│   │   ├── utils.ts              # Helper `cn()` (clsx + tailwind-merge)
│   │   ├── auth.ts               # Configuración de Better-Auth (servidor)
│   │   ├── auth-client.ts        # Cliente de Better-Auth (navegador)
│   │   └── errors.ts             # Errores tipados de la aplicación
│   ├── hooks/                    # Hooks de cliente genéricos
│   ├── env.ts                    # Valida variables de entorno con Zod (servidor y NEXT_PUBLIC_*)
│   ├── proxy.ts                  # Protección de rutas (se llama `middleware.ts` en versiones anteriores; confirma en context7)
│   └── types/
├── tests/
│   ├── setup.ts
│   └── e2e/                      # Playwright (opcional)
├── .env.example
├── .gitignore
├── .npmrc                        # save-exact=true
├── components.json               # Configuración de shadcn/ui
├── eslint.config.mjs
├── .prettierrc
├── next.config.ts
├── postcss.config.mjs            # Si la versión de Tailwind lo requiere
├── tsconfig.json
├── vitest.config.ts
├── package.json
└── README.md
```
 
Reglas:
- **Server Components por defecto.** Usa `"use client"` solo en hojas del árbol que necesiten estado, efectos o eventos.
- El código de `src/server/` importa `server-only` para que no pueda llegar al bundle del cliente.
- Un feature **no importa** de otro feature directamente; se componen en `app/`.
- Imports con alias `@/*` → `src/*`.
- Mutaciones con **Server Actions** o Route Handlers; ambas validan el input con Zod y verifican la sesión.
- Si el backend es un servicio Express aparte, elimina `prisma/`, `server/` y `lib/auth.ts` y consume la API desde `features/*/queries.ts` con validación Zod de las respuestas.
 
## 3. `package.json`: orden obligatorio de campos
 
1. `name`
2. `version`
3. `private`
4. `description`
5. `keywords`
6. `author`
7. `license`
8. `homepage`, `repository`, `bugs` (si existen)
9. `engines`
10. `packageManager` (versión **exacta** de pnpm)
11. `scripts`
12. `lint-staged` (lo añade `project-tooling-setup`)
13. `dependencies` (alfabético)
14. `devDependencies` (alfabético)
15. `pnpm` (solo si hace falta, ej. `onlyBuiltDependencies`)
 
> Next.js no necesita `type: "module"` ni `main`. Si la plantilla oficial vigente los incluye o los omite, respeta la plantilla.
 
### Plantilla (reemplaza cada `x.y.z` por la versión exacta confirmada en context7)
 
```json
{
  "name": "nombre-del-proyecto",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve y clara de la aplicación.",
  "keywords": ["nextjs", "react", "typescript", "tailwindcss"],
  "author": "Nombre Apellido <correo@dominio.com> (https://tu-sitio.com)",
  "license": "UNLICENSED",
  "engines": {
    "node": ">=x.y.z"
  },
  "packageManager": "pnpm@x.y.z",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "test": "vitest run",
    "test:watch": "vitest",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:deploy": "prisma migrate deploy",
    "db:seed": "tsx --env-file=.env prisma/seed.ts",
    "db:studio": "prisma studio"
  },
  "dependencies": {
    "@prisma/client": "x.y.z",
    "better-auth": "x.y.z",
    "class-variance-authority": "x.y.z",
    "clsx": "x.y.z",
    "lucide-react": "x.y.z",
    "next": "x.y.z",
    "react": "x.y.z",
    "react-dom": "x.y.z",
    "server-only": "x.y.z",
    "tailwind-merge": "x.y.z",
    "zod": "x.y.z"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "x.y.z",
    "@testing-library/react": "x.y.z",
    "@testing-library/user-event": "x.y.z",
    "@types/node": "x.y.z",
    "@types/react": "x.y.z",
    "@types/react-dom": "x.y.z",
    "eslint": "x.y.z",
    "eslint-config-next": "x.y.z",
    "jsdom": "x.y.z",
    "prettier": "x.y.z",
    "prisma": "x.y.z",
    "tailwindcss": "x.y.z",
    "tsx": "x.y.z",
    "typescript": "x.y.z",
    "vitest": "x.y.z"
  }
}
```
 
Notas:
- Si **no** hay base de datos propia, elimina `@prisma/client`, `prisma`, `tsx` y los scripts `db:*`. Si no hay autenticación propia, elimina `better-auth`.
- `next`, `eslint-config-next` y `react`/`react-dom` deben ser compatibles entre sí: usa las versiones que indique context7 para tu versión de Next.
- `prisma` y `@prisma/client` deben tener **la misma versión**; si hace falta, añade `@prisma/adapter-pg` + `pg`.
- Las dependencias que añada el CLI de shadcn/ui (primitivas de Radix, animaciones, etc.) fíjalas en exacto tras cada `shadcn add`.
- **Opcionales, pregunta antes de añadir:** `@tanstack/react-query` (datos en cliente), `react-hook-form` + `@hookform/resolvers`, `sonner`, `next-themes`, `@playwright/test` (e2e).
 
## 4. Dependencias exactas (regla estricta)
 
- **Prohibido** `^`, `~`, `*`, `latest` y rangos en `package.json`.
- `.npmrc`:
  ```ini
  save-exact=true
  engine-strict=true
  ```
- Si creas el proyecto con `create-next-app`, **corrige después** los rangos (`^`) que genere: reinstala cada paquete con `pnpm add -E <pkg>@<versión>` o edita `package.json` y regenera el lockfile.
- Tras cada `shadcn add`, revisa `package.json` de nuevo.
- Commitea `pnpm-lock.yaml`; en CI usa `pnpm install --frozen-lockfile`.
- Verificación final: `grep -E '"[\^~]' package.json` debe devolver vacío.
 
## 5. Configuración base
 
- **`tsconfig.json`:** `strict: true`, `noUncheckedIndexedAccess: true`, `paths: { "@/*": ["./src/*"] }`, y el plugin de Next que genere la plantilla vigente.
- **`next.config.ts`:** `reactStrictMode: true`; cabeceras de seguridad básicas; configura `images.remotePatterns` solo para dominios necesarios.
- **`src/env.ts`:** schema Zod separado para variables de servidor y `NEXT_PUBLIC_*`; falla al arrancar si faltan. Nunca expongas secretos con el prefijo `NEXT_PUBLIC_`.
- **`.env.example`** (solo nombres):
  ```ini
  DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/DB_NAME
  BETTER_AUTH_SECRET=
  BETTER_AUTH_URL=http://localhost:3000
  NEXT_PUBLIC_APP_URL=http://localhost:3000
  ```
- **`.gitignore`:** `node_modules`, `.next`, `.env`, `.env.*` (excepto `.env.example`), `coverage`, `*.log`, `next-env.d.ts` si la plantilla lo ignora.
- **shadcn/ui:** inicializa con el CLI oficial usando `pnpm dlx` (confirma el comando vigente en context7).
 
## 6. Convenciones de código
 
- **Validación en bordes:** todo Server Action, Route Handler y formulario valida con Zod antes de tocar datos.
- **Autenticación:** verifica la sesión en el servidor dentro de cada acción/handler y en el layout protegido; el `proxy`/`middleware` solo es una primera barrera, no la única.
- **Datos:** lee en Server Components; evita `useEffect` para fetch inicial. Define explícitamente la estrategia de caché/revalidación de cada lectura según la documentación vigente.
- **Errores:** `error.tsx` y `not-found.tsx` por segmento relevante; las acciones devuelven resultados tipados (`{ ok: true, data } | { ok: false, error }`) sin filtrar detalles internos.
- **UI:** `loading.tsx` o `Suspense` para estados de carga; accesibilidad y tokens de tema igual que en SPA.
- **Metadata y SEO:** `metadata`/`generateMetadata` por página pública.
- **TypeScript:** prohibido `any`; props y retornos de acciones tipados.
 
## 7. Checklist final (ejecútalo antes de entregar)
 
1. `pnpm install` sin errores y lockfile generado.
2. Ejecuta la skill `project-tooling-setup` con tipo `nextjs` (ESLint, Prettier, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc`, `.nvmrc`, hooks). Ella añade los scripts `lint`, `format`, `format:check`, `check` y el bloque `lint-staged`.
3. `pnpm typecheck`, `pnpm lint`, `pnpm format:check`, `pnpm test` y `pnpm build` pasan.
3. `package.json` respeta el orden de campos y no contiene `^`/`~`.
4. `.env.example` completo y `.env` ignorado por git; `src/env.ts` valida todo.
5. `pnpm dev` levanta, la home renderiza y las rutas protegidas exigen sesión.
6. Ningún módulo de `src/server/` es importado desde un Client Component.
7. Resume al usuario: estructura creada, versiones instaladas y próximos pasos. No hagas commit salvo que lo pida.
 