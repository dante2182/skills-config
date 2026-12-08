---
name: monorepo-pnpm
description: Úsala cuando el proyecto tenga frontend y backend (por ejemplo React + Express) u otros paquetes en un solo repositorio, o cuando el usuario pida un monorepo con pnpm workspaces. Define la estructura, el workspace, los scripts raíz, el paquete compartido con schemas Zod y cómo aplicar las skills backend-express-scaffold y frontend-react-vite dentro de apps/*. No la uses para proyectos de un solo paquete.
---
 
# Monorepo con pnpm workspaces
 
Crea la base del repositorio y coordina los scaffolds de cada app. Sigue el orden indicado.
 
## 0. Datos previos
Si no los conoces, haz **una sola pregunta agrupada**: nombre del repo, *scope* de los paquetes (ej. `@mi-org`), autor, licencia, qué apps incluye (`api`, `web`, otras) y si quiere un paquete `shared` (por defecto **sí** cuando hay frontend + backend en TypeScript).
 
## 1. Verificar versiones (obligatorio)
Consulta `context7` para: **pnpm** (workspaces, `catalog:`, `minimumReleaseAge`, lista de dependencias con scripts de build permitidas) y la herramienta de build del paquete compartido (`tsup` o `tsc`). Muestra la tabla `paquete → versión exacta` antes de instalar.
 
## 2. Estructura
 
```text
<repo>/
├── apps/
│   ├── api/                    # Backend: estructura de backend-express-scaffold
│   └── web/                    # Frontend: estructura de frontend-react-vite
├── packages/
│   └── shared/                 # Código isomórfico compartido
│       ├── src/
│       │   ├── schemas/        # Schemas Zod de requests/responses por dominio
│       │   ├── types/          # Tipos inferidos (z.infer) y utilidades de tipos
│       │   ├── constants/      # Enums, códigos de error, límites
│       │   └── index.ts        # API pública del paquete
│       ├── package.json
│       └── tsconfig.json
├── .husky/                     # Hooks (tooling)
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .npmrc
├── .nvmrc
├── .prettierignore
├── .prettierrc
├── eslint.config.mjs           # Config única en la raíz con overrides por app
├── package.json                # Raíz: private, scripts y tooling
├── pnpm-workspace.yaml
├── tsconfig.base.json          # Opciones estrictas compartidas
└── README.md
```
 
## 3. `pnpm-workspace.yaml`
 
```yaml
packages:
  - apps/*
  - packages/*
 
# Versiones compartidas entre paquetes (confirma la sintaxis vigente en context7)
catalog:
  typescript: x.y.z
  zod: x.y.z
```
 
- Las dependencias usadas por más de un paquete (`typescript`, `zod`, `vitest`…) se declaran en `catalog` con versión **exacta** y los paquetes las referencian como `"zod": "catalog:"`.
- Excepciones a la regla de versiones exactas, únicamente: `workspace:*` (paquetes internos) y `catalog:` (la versión exacta vive en el catálogo).
- Opcional (pregunta): `minimumReleaseAge` para no instalar versiones recién publicadas; confirma la sintaxis en context7.
 
## 4. `package.json` raíz
 
Orden de campos: el de `AGENTS.md` (`name`, `version`, `private`, `description`, `keywords`, `author`, `license`, `type`, `engines`, `packageManager`, `scripts`, `lint-staged`, `devDependencies`, `pnpm`). Siempre `"private": true`.
 
```json
{
  "name": "nombre-del-repo",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve del monorepo.",
  "author": "Nombre Apellido <correo@dominio.com> (https://tu-sitio.com)",
  "license": "UNLICENSED",
  "type": "module",
  "engines": { "node": ">=x.y.z" },
  "packageManager": "pnpm@x.y.z",
  "scripts": {
    "dev": "pnpm -r --parallel --filter \"./apps/*\" --filter \"./packages/*\" dev",
    "dev:api": "pnpm --filter @scope/api dev",
    "dev:web": "pnpm --filter @scope/web dev",
    "build": "pnpm -r build",
    "typecheck": "pnpm -r typecheck",
    "test": "pnpm -r test",
    "db:migrate": "pnpm --filter @scope/api db:migrate",
    "db:studio": "pnpm --filter @scope/api db:studio"
  }
}
```
 
Los scripts `lint`, `lint:fix`, `format`, `format:check`, `check`, `prepare`, el bloque `lint-staged` y las devDependencies de calidad los añade `project-tooling-setup` (tipo `monorepo`). `pnpm -r build` respeta el orden topológico (primero `shared`, luego las apps).
 
## 5. Paquete `packages/shared`
 
- Nombre `@scope/shared`, `"private": true`, `"type": "module"`.
- Contiene **solo código isomórfico**: schemas Zod, tipos, constantes. Sin APIs de Node ni del DOM, sin secretos, sin Prisma.
- Compílalo con `tsup` (o `tsc`) a `dist/` con tipos; `exports` apunta a `dist/`. Su script `dev` corre en modo *watch* para que `api` y `web` vean los cambios.
- Las apps lo consumen con `"@scope/shared": "workspace:*"`.
- Regla de oro: el schema Zod se escribe **una vez** aquí; el backend lo usa en `validate(schema)` y el frontend en React Hook Form y en la validación de respuestas.
 
## 6. Aplicar los scaffolds dentro de `apps/*`
 
1. Backend: aplica `backend-express-scaffold` con raíz en `apps/api`; el `name` del paquete es `@scope/api` y `private: true`.
2. Frontend: aplica `frontend-react-vite` con raíz en `apps/web`; el `name` es `@scope/web` y `private: true`.
3. **No generes dentro de cada app** (viven en la raíz): `.gitignore`, `.npmrc`, `.nvmrc`, `.prettierrc`, `.prettierignore`, `.editorconfig`, `eslint.config.mjs`, hooks de Husky, `packageManager`, `lint-staged`.
4. Cada app tiene su propio `tsconfig.json` que **extiende** `tsconfig.base.json`; `api` usa `NodeNext` y `web` usa `bundler`.
5. Cada app tiene su propio `.env.example`. Coordina puertos y orígenes: `api` en `PORT=3000`; `web` en 5173; `CORS_ORIGIN` de `api` = origen de `web`; `VITE_API_URL` de `web` = URL de `api` + `/api`.
6. Instalación: dependencias de runtime en cada app (`pnpm --filter @scope/api add -E <pkg>`); herramientas comunes de calidad en la raíz (`pnpm add -D -E -w <pkg>`).
7. Los schemas de dominio (p. ej. `createProductSchema`) se crean en `packages/shared` y se importan desde `api` y `web`; `*.schema.ts` de cada módulo del backend reexporta o extiende, no duplica.
 
## 7. Dependencias exactas
- Mismas reglas que en las demás skills: sin `^`, `~`, `*`, `latest`.
- Verificación en **todos** los `package.json` del repo:
  `grep -rE '"[\^~]' --include=package.json --exclude-dir=node_modules .` debe devolver vacío.
- Un solo `pnpm-lock.yaml` en la raíz; en CI: `pnpm install --frozen-lockfile`.
 
## 8. Despliegue (a considerar)
- Cada app se despliega por separado; el contexto de build es la **raíz** del repo (para resolver `workspace:*`).
- Recomienda filtros de build (`pnpm --filter @scope/web... build`) y variables de entorno por app.
 
## 9. Checklist final
1. `pnpm install` en la raíz sin errores y un solo lockfile.
2. `project-tooling-setup` aplicada con tipo `monorepo`.
3. `pnpm typecheck`, `pnpm lint`, `pnpm format:check`, `pnpm test` y `pnpm build` pasan desde la raíz.
4. `pnpm dev` levanta `api` y `web`; `web` consume un endpoint de `api` usando un schema de `shared`.
5. No hay `^`/`~` en ningún `package.json`.
6. Resume al usuario: estructura, nombres de paquetes, puertos y comandos útiles. No hagas commit salvo que lo pida.
 