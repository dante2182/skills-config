---
name: project-tooling-setup
description: Úsala al inicializar un proyecto TypeScript nuevo (backend Express, React + Vite, Next.js o monorepo pnpm), o cuando el usuario pida configurar o corregir ESLint, Prettier, .prettierignore, .gitignore, .editorconfig, .npmrc, .nvmrc, scripts de calidad en package.json o hooks de git (Husky + lint-staged). Las skills backend-express-scaffold, frontend-react-vite y nextjs-fullstack la invocan al final. No la uses para escribir lógica de la aplicación.
---
 
# Project Tooling Setup
 
Deja el proyecto con linting, formato, ignores y hooks coherentes y **con versiones exactas**. Sigue el orden indicado.
 
## 0. Datos de entrada
Determina (del contexto o preguntando en **una sola pregunta**):
- **Tipo de proyecto:** `backend` | `react-vite` | `nextjs` | `monorepo`.
- **¿Usa Tailwind?** (activa el plugin de Prettier para ordenar clases).
- **¿Quiere hooks de git?** (por defecto sí: Husky + lint-staged).
- **¿Quiere carpeta `.vscode/`?** (por defecto sí, solo `settings.json` y `extensions.json`).
 
Si el proyecto **ya existe** y tiene configuración, no la sobrescribas: muestra las diferencias propuestas y pide confirmación.
 
## 1. Verificar versiones (obligatorio)
- Consulta el MCP `context7` para ESLint, `typescript-eslint`, Prettier, `eslint-config-prettier`, `globals`, Husky, lint-staged y los plugins del tipo de proyecto.
- Confirma:
  - La **versión mayor de ESLint** y que cada plugin la soporte (peer dependencies).
  - La API vigente de **flat config** (`defineConfig`/`globalIgnores` de `eslint/config` o `tseslint.config`, según la documentación).
  - El nombre actual de los presets de cada plugin (cambian entre versiones).
  - Si `prettier-plugin-tailwindcss` requiere indicar la hoja de estilos de Tailwind (v4) en la configuración.
  - La versión LTS vigente de Node para `.nvmrc` y `engines`.
- Muestra la tabla `paquete → versión exacta` antes de instalar.
 
## 2. Paquetes por tipo de proyecto
 
Instala todo con `pnpm add -D -E`.
 
| Paquete | backend | react-vite | nextjs | Para qué |
| --- | :---: | :---: | :---: | --- |
| `eslint` | ✅ | ✅ | ✅ | Linter. |
| `@eslint/js` | ✅ | ✅ | ✅ | Reglas base recomendadas. |
| `typescript-eslint` | ✅ | ✅ | ✅ | Parser y reglas TypeScript (con tipos). |
| `globals` | ✅ | ✅ | ✅ | Variables globales (node/browser). |
| `eslint-config-prettier` | ✅ | ✅ | ✅ | Desactiva reglas que chocan con Prettier. |
| `prettier` | ✅ | ✅ | ✅ | Formateador. |
| `eslint-plugin-react-hooks` | — | ✅ | (incluido en `eslint-config-next`) | Reglas de hooks. |
| `eslint-plugin-react-refresh` | — | ✅ | — | Compatibilidad con Fast Refresh. |
| `eslint-plugin-jsx-a11y` | — | ✅ (recomendado) | (incluido en `eslint-config-next`) | Accesibilidad. |
| `eslint-config-next` | — | — | ✅ | Reglas oficiales de Next.js. |
| `prettier-plugin-tailwindcss` | — | si Tailwind | si Tailwind | Ordena clases de Tailwind. |
| `husky` | ✅ | ✅ | ✅ | Hooks de git. |
| `lint-staged` | ✅ | ✅ | ✅ | Ejecuta lint/format solo sobre archivos en staging. |
 
No uses `eslint-plugin-prettier` (ejecutar Prettier dentro de ESLint es más lento): Prettier y ESLint corren por separado.
 
## 3. ESLint (`eslint.config.mjs`)
 
Usa **flat config**. Esqueleto base (ajusta imports y presets a lo que confirme context7):
 
```js
import js from '@eslint/js';
import prettier from 'eslint-config-prettier';
import globals from 'globals';
import tseslint from 'typescript-eslint';
import { defineConfig, globalIgnores } from 'eslint/config';
 
export default defineConfig([
  globalIgnores(['dist', 'build', '.next', 'coverage', 'node_modules', 'src/generated', 'prisma/migrations']),
  {
    files: ['**/*.{ts,tsx,mts,cts}'],
    extends: [js.configs.recommended, tseslint.configs.recommendedTypeChecked],
    languageOptions: {
      globals: globals.node, // react-vite/nextjs: globals.browser (+ node en configs)
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/consistent-type-imports': ['error', { fixStyle: 'inline-type-imports' }],
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_', varsIgnorePattern: '^_' }],
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      eqeqeq: ['error', 'always'],
      'prefer-const': 'error',
      'no-console': 'error', // backend: usa el logger. Frontend: ['warn', { allow: ['warn', 'error'] }]
    },
  },
  {
    // Archivos de configuración JS sin información de tipos
    files: ['**/*.{js,mjs,cjs}'],
    extends: [js.configs.recommended, tseslint.configs.disableTypeChecked],
    languageOptions: { globals: globals.node },
  },
  prettier, // SIEMPRE al final
]);
```
 
Diferencias por tipo de proyecto:
 
- **backend:** `globals.node`; `no-console: 'error'`; añade override para `tests/**` y `prisma/seed.ts` si necesitan relajar `no-console`.
- **react-vite:** `globals.browser`; añade `eslint-plugin-react-hooks` y `eslint-plugin-react-refresh` (preset para Vite) y, si se usa, `jsx-a11y`. `no-console: ['warn', { allow: ['warn', 'error'] }]`. Si usas shadcn/ui, desactiva `react-refresh/only-export-components` para `src/components/ui/**`.
- **nextjs:** parte de los presets de `eslint-config-next` en flat config (core web vitals + TypeScript) según la documentación vigente; mantén las reglas de la lista anterior. En Next el comando de lint es `eslint .` (confirma que `next lint` no se use si la versión lo eliminó).
- **monorepo:** un `eslint.config.mjs` en la raíz con `files` por paquete, o uno por paquete extendiendo uno compartido en `packages/config`.
 
## 4. Prettier
 
### `.prettierrc`
```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "none",
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "lf"
}
```
Con Tailwind, añade `"plugins": ["prettier-plugin-tailwindcss"]` (debe ser el **último** plugin) y `"tailwindFunctions": ["cn", "cva"]`.

Configura siempre `tailwindStylesheet`, relativo a la ubicación del config:
- **nextjs:** `"tailwindStylesheet": "./app/globals.css"`
- **react-vite:** `"tailwindStylesheet": "./src/styles/globals.css"`

`prettier-plugin-tailwindcss` debe quedar instalado como devDependency en cada proyecto: Prettier resuelve los plugins desde el `cwd`, no desde la configuración.
 
### `.prettierignore`
```text
# Dependencias y builds
node_modules
dist
build
.next
out
coverage
.turbo
.vite
 
# Lockfiles y generados
pnpm-lock.yaml
src/generated
prisma/migrations
 
# Estáticos y binarios
public
*.min.js
*.min.css
 
# Entorno
.env
.env.*
!.env.example
```
No ignores `src/components/ui` (shadcn): se formatea como el resto del código.
 
## 5. Archivos de entorno y repositorio
 
### `.gitignore` (adapta por tipo: quita lo que no aplique)
```gitignore
# Dependencias
node_modules/
 
# Builds
dist/
build/
out/
.next/
*.tsbuildinfo
next-env.d.ts
 
# Entorno (se commitea solo .env.example)
.env
.env.*
!.env.example
 
# Logs
*.log
npm-debug.log*
pnpm-debug.log*
 
# Tests y cobertura
coverage/
playwright-report/
test-results/
 
# Caches
.eslintcache
.cache/
.turbo/
.vite/
 
# Prisma (solo si el cliente se genera dentro del repo)
src/generated/
 
# Despliegue
.vercel/
 
# Sistema operativo
.DS_Store
Thumbs.db
 
# Editores (se versionan solo settings.json y extensions.json)
.idea/
.vscode/*
!.vscode/settings.json
!.vscode/extensions.json
```
Verifica con `git check-ignore -v .env` que `.env` queda ignorado y que `.env.example` no.
 
### `.editorconfig`
```ini
root = true
 
[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true
 
[*.md]
trim_trailing_whitespace = false
```
 
### `.gitattributes`
```gitattributes
* text=auto eol=lf
pnpm-lock.yaml -diff
```
 
### `.npmrc`
```ini
save-exact=true
engine-strict=true
```
 
### `.nvmrc`
Una sola línea con la versión **exacta** de Node LTS confirmada (sin prefijo si el equipo usa `nvm`/`fnm`/`mise`). Debe ser coherente con `engines.node` en `package.json`.
 
## 6. `package.json`
 
### Scripts a añadir (sin duplicar los que ya existan)
```json
{
  "scripts": {
    "lint": "eslint . --cache",
    "lint:fix": "eslint . --cache --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "check": "pnpm typecheck && pnpm lint && pnpm format:check && pnpm test",
    "prepare": "husky"
  }
}
```
- `typecheck` y `test` los define el scaffold del proyecto; `check` los reutiliza.
- En CI define `HUSKY=0` para no instalar hooks.
 
### Bloque `lint-staged` (va justo después de `scripts`)
```json
{
  "lint-staged": {
    "*.{ts,tsx,js,jsx,mjs,cjs}": ["eslint --fix --max-warnings=0", "prettier --write"],
    "*.{json,md,css,yml,yaml,html}": ["prettier --write"]
  }
}
```
 
### Orden de campos
Respeta el orden de `AGENTS.md`; `lint-staged` va entre `scripts` y `dependencies`.
 
### Versiones
Todo en exacto. Tras instalar, `grep -E '"[\^~]' package.json` debe devolver vacío.
 
## 7. Hooks de git (Husky)
 
1. Inicializa Husky según la documentación vigente (`pnpm exec husky init` o equivalente confirmado en context7).
2. `.husky/pre-commit`:
   ```sh
   pnpm exec lint-staged
   ```
3. Opcional (pregunta antes): `.husky/pre-push` con `pnpm typecheck`.
4. **No** añadas `commitlint`: tu convención usa emojis (`✨ feat(scope): ...`) y requiere reglas personalizadas. Solo si el usuario lo pide, configúralo con un parser a medida.
5. Los hooks nunca se saltan con `--no-verify` sin autorización explícita.
 
## 8. VS Code (opcional, carpeta `.vscode/`)
 
`settings.json`:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "files.eol": "\n"
}
```
`extensions.json`:
```json
{
  "recommendations": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode", "editorconfig.editorconfig"]
}
```
Con Tailwind, añade `bradlc.vscode-tailwindcss`.
 
## 9. Verificación (obligatoria antes de terminar)
 
1. `pnpm install` sin errores ni *peer dependency warnings* relevantes.
2. `pnpm lint` y `pnpm format:check` pasan sobre el código del scaffold (si fallan, ejecuta `pnpm format` y `pnpm lint:fix` y reintenta).
3. `pnpm typecheck` pasa.
4. `git check-ignore -v .env` confirma que `.env` está ignorado; `.env.example` no.
5. Un commit de prueba con un archivo mal formateado dispara el hook y lo corrige (no dejes ese commit hecho: solo verifica el comportamiento).
6. `package.json` sin `^`/`~` y con el orden de campos correcto.
7. Resume al usuario qué archivos creaste o modificaste y las versiones instaladas. No hagas commit salvo que lo pida.
 