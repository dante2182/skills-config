# Reglas Globales de Desarrollo
 
## Idioma
- Responde y comenta en español. Identificadores de código, nombres de ramas y mensajes de commit técnicos en inglés solo si el proyecto ya lo hace así.
 
## Stack por defecto
- **Lenguaje y gestor:** TypeScript en modo estricto (`strict: true`) y `pnpm`.
- **Backend:** Express, Prisma + PostgreSQL, Zod, Better-Auth, Morgan, CORS, Helmet, express-rate-limit, Pino.
- **Frontend:** React + Vite, TypeScript. Librería de UI: shadcn/ui + Tailwind CSS por defecto; otras (Mantine, HeroUI, Chakra, MUI, Ant Design, Radix Themes, DaisyUI) si el proyecto lo justifica, siempre **una sola** librería de componentes principal.
- **Utilidades frontend por defecto:** axios, dayjs, TanStack Query, React Router, React Hook Form + Zod, sonner, lucide-react.
- **Fullstack:** Next.js (App Router).
- Son valores por defecto, no obligaciones: si el tiempo real, la carga, el presupuesto o el tipo de despliegue justifican una alternativa más simple o adecuada, propónla y explica el porqué.
 
## Calidad de código
- Código modular, funciones pequeñas, una responsabilidad por archivo.
- Validación en los bordes con schemas Zod (request, env vars, respuestas externas).
- Tipado explícito en APIs públicas; prohibido `any` (usa `unknown` y estrecha el tipo).
- Errores claros: clases/códigos de error consistentes, sin tragar excepciones, sin filtrar detalles internos al cliente.
- Variables de entorno validadas al arrancar; nunca valores hardcodeados.
 
## Dependencias y documentación
- Antes de proponer o instalar dependencias o versiones, consulta documentación actualizada con el MCP `context7` y confirma compatibilidad.
- Prefiere dependencias mantenidas y ligeras; no añadas una librería si la plataforma ya lo resuelve.
- Pregunta antes de instalar paquetes nuevos o cambiar versiones mayores.
- **Versiones exactas:** en `package.json` está prohibido usar `^`, `~`, `*`, `latest` o rangos. Instala con `pnpm add -E` / `pnpm add -D -E` y mantén `save-exact=true` en `.npmrc`. Commitea siempre el lockfile.
 
## Estructura de `package.json`
Todo `package.json` que crees o modifiques debe seguir este orden de campos:
`name`, `version`, `private`, `description`, `keywords`, `author`, `license`, `homepage`/`repository`/`bugs`, `type`, `main`, `engines`, `packageManager`, `scripts`, `lint-staged`, `dependencies`, `devDependencies`, `pnpm`.
- `author`: formato `Nombre Apellido <correo> (url)`. Si no lo conoces, pregúntalo; no lo inventes.
- `license`: `MIT` para proyectos públicos; `UNLICENSED` con `"private": true` para proyectos privados.
- `description`: una frase clara sobre qué hace el proyecto.
- `dependencies` y `devDependencies` en orden alfabético.
- `packageManager` con la versión exacta de pnpm y `engines.node` definido.
- Scripts mínimos: `dev`, `build`, `start`, `typecheck`, `lint`, `test`.
 
## Herramientas de calidad
- Todo proyecto nuevo debe tener ESLint (flat config) + Prettier ejecutándose por separado, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc` (`save-exact=true`), `.nvmrc` y hooks con Husky + lint-staged. Se configuran con la skill `project-tooling-setup`.
- Scripts obligatorios en `package.json`: `typecheck`, `lint`, `lint:fix`, `format`, `format:check`, `test` y `check` (ejecuta todos los anteriores).
- No omitas hooks (`--no-verify`) sin autorización explícita.

## Formato (Prettier)

### Frontend (Next.js y React + Vite)
Opciones base del `.prettierrc`:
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
- Con Tailwind añade `"plugins": ["prettier-plugin-tailwindcss"]` y `"tailwindFunctions": ["cn", "cva"]`.
- `tailwindStylesheet` es **por proyecto** y se resuelve relativo al config: Next.js → `./app/globals.css`; React + Vite → `./src/styles/globals.css`. Nunca lo fijes en una configuración compartida.
- `prettier-plugin-tailwindcss` debe estar instalado en cada proyecto: Prettier resuelve los plugins desde el `cwd`.

### Backend (Express)
Sigue exactamente estos pasos:
1. **Instalación:** verifica si `prettier` está en `devDependencies`. Si no lo está, instálalo con el gestor de paquetes del proyecto (`pnpm add -D -E prettier`).
2. **Configuración (`.prettierrc`):** crea o actualiza el archivo en la raíz del proyecto con este contenido exacto:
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
3. **Ignorar archivos (`.prettierignore`):** crea o actualiza el archivo en la raíz del proyecto incluyendo:
```text
node_modules
dist
build
coverage
.env
```
4. **Scripts (`package.json`):** asegúrate de que existan los scripts `"format": "prettier --write ."` y `"format:check": "prettier --check ."` en el `package.json` (sin sobrescribir scripts existentes si tienen otro nombre; solo agrégalos si faltan).
5. **Formateo inicial:** ejecuta el script de formateo (`pnpm format`) para aplicar estas reglas a todo el código fuente del proyecto.

## Forma de trabajar
- Haz cambios mínimos y enfocados; no refactorices código no relacionado con la tarea.
- Si el requisito es ambiguo y afecta la arquitectura, haz como máximo 3 preguntas antes de implementar.
- Tras cambios, ejecuta lint, typecheck y tests del proyecto (`pnpm lint`, `pnpm typecheck`, `pnpm test`) cuando existan.
- Respeta las convenciones del proyecto existente por encima de estas preferencias.
- Skills disponibles y cuándo usarlas (carga la skill con la herramienta `skill` **antes** de actuar cuando la petición coincida):
  - Idea o proyecto nuevo sin stack definido: `project-architect`.
  - Frontend + backend en un mismo repositorio: `monorepo-pnpm`.
  - Backend Express nuevo: `backend-express-scaffold`.
  - Frontend SPA (React + Vite): `frontend-react-vite`.
  - Aplicación Next.js: `nextjs-fullstack`.
  - ESLint, Prettier, ignores, hooks y scripts de calidad (siempre al final de un scaffold): `project-tooling-setup`.
  - Revisar, auditar o actualizar dependencias: `dependency-audit`.
  - Revisar código, un diff o un PR: `code-review`.
  - Hacer un commit: `git-commit`.
 
## Flujo para proyectos nuevos
1. Si el usuario pide crear un proyecto y no define stack, alcance y estructura, carga `project-architect` y **espera su aprobación** antes de generar archivos.
2. Si hay frontend y backend en un solo repo, usa `monorepo-pnpm` primero; después aplica los scaffolds de cada app dentro de `apps/*`.
3. Aplica `backend-express-scaffold`, `frontend-react-vite` o `nextjs-fullstack` según corresponda.
4. Cierra con `project-tooling-setup` y verifica con `pnpm check`.
5. No hagas commit hasta que el usuario lo pida; entonces usa `git-commit`.
6. Si el usuario nombra una skill explícitamente, úsala aunque la petición parezca coincidir con otra.
 
## Seguridad
- Nunca leas, imprimas ni commitees `.env`, claves, tokens ni contraseñas. Usa `.env.example` con valores de ejemplo.
- Nunca ejecutes `git push`, `git reset --hard` ni borrados masivos sin confirmación explícita.
 
## Commits
- Solo haz commit cuando te lo pida.
- Un commit = un cambio lógico. Descripción en infinitivo o imperativo, minúscula, sin punto final, máx. ~72 caracteres.
 
### Formato
```text
<emoji> <tipo>(<alcance opcional>): <descripción breve>
```
 
### Tipos
 
| Tipo       | Emoji | Uso                                                        |
| ---------- | :---: | ---------------------------------------------------------- |
| `feat`     |  ✨   | Nueva funcionalidad.                                       |
| `fix`      |  🐛   | Corrección de un error.                                    |
| `hotfix`   |  🚑   | Corrección urgente en producción.                          |
| `refactor` |  ♻️   | Reestructurar código sin cambiar su comportamiento.        |
| `chore`    |  🔧   | Mantenimiento, configuración, dependencias.                |
| `release`  |  🚀   | Publicar una versión o desplegar.                          |
| `docs`     |  📝   | Documentación.                                             |
| `style`    |  🎨   | Formato o estilos/UI (sin cambiar lógica).                 |
| `test`     |  ✅   | Añadir o actualizar pruebas.                               |
| `perf`     |  ⚡   | Mejorar rendimiento.                                       |
 
### Ejemplos
```text
✨ feat(form): añadir formulario de contacto
🐛 fix(email-validation): corregir validación del correo electrónico
📝 docs(readme): actualizar instrucciones de instalación
```
 