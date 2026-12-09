---
name: frontend-react-vite
description: Úsala cuando el usuario pida crear, inicializar o estructurar un frontend nuevo (SPA) con React + Vite + TypeScript, eligiendo una librería de UI (shadcn/ui por defecto, o Mantine, HeroUI, Chakra, MUI, Ant Design, Radix Themes, DaisyUI) y utilidades modernas (axios, dayjs, TanStack Query, React Hook Form, etc.), o definir su arquitectura de carpetas y su package.json. No la uses para Next.js (usa nextjs-fullstack), para backend ni para agregar una pantalla a un proyecto ya existente.
---
 
# Frontend React + Vite
 
Genera un frontend modular, tipado y con dependencias **exactas**. Sigue el orden indicado.
 
## 0. Datos previos
Si no los conoces, haz **una sola pregunta agrupada**:
- Nombre del proyecto, descripción corta, autor (`Nombre <correo> (url opcional)`) y licencia (`MIT` si es público; `UNLICENSED` + `"private": true` si es privado).
- Tipo de interfaz (landing, dashboard/admin, app de consumo, e-commerce) y si hay preferencia de librería de UI.
- Si necesita routing, datos de API, formularios, fechas, i18n, gráficos o tablas.
 
Si el usuario no responde algo, aplica los **valores por defecto** de la sección 3 y decláralos. No inventes el autor.
 
## 1. Verificar versiones (obligatorio)
- Consulta el MCP `context7` para cada dependencia: versión estable actual y compatibilidad entre **React, Vite, TypeScript, la librería de UI elegida, Tailwind (si aplica), React Router y TanStack Query**.
- Confirma en la documentación vigente cómo se integra la librería de UI con Vite (providers, plugins, alias, CSS base). No lo asumas de memoria.
- Muestra al usuario la tabla `paquete → versión exacta` antes de instalar.
 
## 2. Elección de la librería de UI
 
Elige **una sola** librería de componentes principal. No mezcles dos sistemas de componentes en el mismo proyecto (sí puedes añadir utilidades sueltas como iconos o toasts).
 
| Librería | Cuándo elegirla | ¿Requiere Tailwind? | Notas de integración |
| --- | --- | :---: | --- |
| **shadcn/ui** (por defecto) | Control total del código, diseño propio, apps modernas. Componentes copiados al repo sobre primitivas accesibles. | Sí | Inicializa con el CLI oficial (`pnpm dlx`); genera `components.json` y `components/ui`. Tras cada `shadcn add`, fija versiones exactas. |
| **Mantine** | Dashboards y apps con muchos componentes y hooks listos (formularios, fechas, notificaciones, tablas). | No | Provider raíz; estilos propios (CSS modules). Tailwind es opcional y no recomendable mezclarlo. |
| **HeroUI** (antes NextUI) | Look moderno y animado, componentes sobre Tailwind. | Sí | Plugin de Tailwind + provider raíz; confirma el flujo vigente. |
| **Chakra UI** | Prototipado rápido con props de estilo y theming propio. | No | Provider + sistema de tema; la integración cambia entre versiones mayores: confirma en context7. |
| **MUI (Material UI)** | Apps con Material Design o equipos que ya lo conocen. | No | Emotion/estilos propios; tema con `ThemeProvider`. |
| **Ant Design** | Paneles administrativos y herramientas internas con tablas/formularios complejos. | No | `ConfigProvider`; bundle más pesado. |
| **Radix Themes** | Sistema de diseño listo, simple y accesible sobre Radix. | No | `Theme` raíz + CSS del paquete. |
| **DaisyUI** | Prototipos rápidos con clases semánticas sobre Tailwind, poco JS. | Sí | Plugin de Tailwind; sin componentes React propios. |
 
### 2.1 Librerías principales de componentes UI

#### Sistemas base y ecosistemas completos
| Librería | Cuándo elegirla | ¿Requiere Tailwind? | Notas de integración |
| --- | --- | :---: | --- |
| **shadcn/ui** (por defecto) | Control total del código, diseño propio y apps modernas. Base estándar sobre primitivas accesibles (Radix/Base UI). | Sí | Inicializa con el CLI oficial (`pnpm dlx`); genera `components.json` y `components/ui`. Tras cada `shadcn add`, fija versiones exactas. |
| **Origin UI** | Extensión de `shadcn/ui` cuando necesitas cientos de variaciones listas y ultra pulidas de inputs, selectores, tablas y controles funcionales. | Sí | Copy-paste directo o vía CLI compatible con el registry de `shadcn`; hereda las variables CSS de tu tema. |
| **Mantine** | Dashboards y apps con muchos componentes y hooks listos (formularios, fechas, notificaciones, tablas). | No | Provider raíz; estilos propios (CSS modules). Tailwind es opcional y no recomendable mezclarlo. |
| **HeroUI** (antes NextUI) | Look moderno y animado con componentes listos sobre Tailwind. | Sí | Plugin de Tailwind + provider raíz; confirma el flujo vigente antes de instalar. |
| **Chakra UI** | Prototipado rápido con props de estilo y theming propio. | No | Provider + sistema de tema; la integración cambia entre versiones mayores: confirma en context7. |
| **MUI (Material UI)** | Apps con Material Design o equipos que ya lo conocen. | No | Emotion/estilos propios; tema con `ThemeProvider`. |
| **Ant Design** | Paneles administrativos y herramientas internas con tablas/formularios complejos. | No | `ConfigProvider`; bundle más pesado. |
| **Radix Themes** | Sistema de diseño listo, simple y accesible sobre Radix. | No | `Theme` raíz + CSS del paquete. |
| **DaisyUI** | Prototipos rápidos con clases semánticas sobre Tailwind y poco JS. | Sí | Plugin de Tailwind; sin componentes React propios. |

---

#### Librerías de microinteracciones, movimiento y estética moderna (Copy-Paste)
Ideales para landing pages, portafolios creativos y secciones hero con alto impacto visual. Funcionan bajo el modelo de copiar código al repositorio (sin dependencias pesadas globales).

| Librería | Cuándo elegirla | ¿Requiere Tailwind? | Notas de integración |
| --- | --- | :---: | --- |
| **React Bits** | Efectos de texto cinéticos, fondos interactivos (shaders, partículas, auroras) y tarjetas con físicas. | Opcional | Ofrece variantes en CSS puro o Tailwind (`JS/TS`). Requiere `motion` o `gsap` según el componente; vigila el rendimiento en móvil. |
| **Motion Primitives** | Microinteracciones sutiles y elegantes: textos animados, docks estilo macOS, sliders infinitos y transiciones de estado. | Sí | Copy-paste directo; requiere instalar `motion` (antes `framer-motion`). Muy ligero y composable con `shadcn/ui`. |
| **Animate UI** | Controles cotidianos (tabs, acordeones, modales, botones) con físicas y transiciones fluidas listas para producción. | Sí | Compatible con el CLI de `shadcn` (`npx shadcn@latest add ...`); requiere `motion` y primitivas de Radix. |
| **Skiper UI** | Portafolios creativos y experiencias experimentales con animaciones llamativas y layouts poco convencionales. | Sí | Instalación vía CLI o copy-paste directo al repo; depende de `motion` y utilidades de Tailwind. |
| **Kokonut UI** | Interfaces con estética de startup de IA: inputs de voz animados, fondos geométricos y bloques hero modernos. | Sí | Compatible con el registry de `shadcn`; combina Tailwind CSS, `motion` e iconos de `lucide-react`. |
| **Cult UI** | Interacciones juguetonas y dinámicas como carruseles 3D, paneles flotantes y tarjetas expandibles. | Sí | Copy-paste o CLI compatible con `shadcn`; requiere `motion`. |
| **Animata** | Catálogo abierto de microinteracciones, loaders creativos y efectos hover sin depender siempre de librerías de física. | Sí | Copy-paste directo; muchos componentes usan únicamente keyframes y transiciones nativas de Tailwind. |
| **Vengeance UI** | Secciones completas y bloques animados con estética oscura, bordes brillantes y efectos spotlight. | Sí | Copy-paste directo al proyecto; requiere Tailwind CSS y `motion`. |
| **21st.dev** *(Directorio)* | Buscar componentes específicos creados por la comunidad (pricing, heroes, inputs) con vista previa en vivo. | Sí | No es una librería única; permite instalar bloques individuales directo vía CLI de `shadcn` o mediante MCP en editores con IA. |

## 3. Catálogo de utilidades (elige por necesidad)
 
Instala solo lo que el proyecto necesita. Los marcados ⭐ son los **valores por defecto** si el usuario no dice nada.
 
| Categoría | Opción principal | Alternativas | Notas |
| --- | --- | --- | --- |
| Cliente HTTP | ⭐ `axios` | `ky`, `ofetch`, `fetch` nativo | Una instancia única con `baseURL`, `withCredentials`, timeout e interceptores. Si solo hay 2-3 llamadas simples, `fetch` nativo basta: dilo. |
| Fechas | ⭐ `dayjs` | `date-fns` | Con plugins `utc`, `timezone`, `relativeTime`, `customParseFormat` y locale `es`. Guarda y envía fechas en UTC (ISO 8601). |
| Datos del servidor | ⭐ `@tanstack/react-query` (+ `@tanstack/react-query-devtools` en dev) | `swr` | Query keys por feature, invalidación tras mutaciones. |
| Routing | ⭐ `react-router` | `@tanstack/react-router` | Confirma en context7 el modo vigente (declarativo vs data router). |
| Formularios | ⭐ `react-hook-form` + `@hookform/resolvers` + `zod` | `@tanstack/react-form` | Mismos schemas Zod para formulario y payload. |
| Notificaciones | ⭐ `sonner` | Notificaciones de Mantine/Antd/MUI | Usa las de la librería si ya trae las suyas. |
| Estado global (solo si hace falta) | `zustand` | `jotai` | Para estado de UI/cliente; no para datos del servidor. |
| Tablas | `@tanstack/react-table` | Tabla propia de Mantine/Antd | Virtualización con `@tanstack/react-virtual`. |
| Gráficos | `recharts` | `@nivo/*`, `visx` | |
| Animaciones | `motion` | CSS/Tailwind | Solo si hay animaciones reales. |
| Iconos | ⭐ `lucide-react` | `@tabler/icons-react`, `@phosphor-icons/react`, `react-icons` | Un solo set de iconos. |
| Estado en la URL | `nuqs` | `useSearchParams` | Filtros, paginación, tabs. |
| i18n | `i18next` + `react-i18next` | `react-intl` | Solo si hay más de un idioma. |
| Utilidades JS | Nativas primero | `es-toolkit`, `lodash-es` | Evita lodash completo; importa solo lo necesario. |
| Autenticación | `better-auth` (cliente `better-auth/react`) | — | Si el backend usa Better-Auth. |
| Mock de API en pruebas | `msw` | — | Handlers en `src/mocks`. |
| Monitoreo | `@sentry/react` | — | Opcional, solo si lo piden. |
 
Preguntar antes de añadir cualquier cosa que no esté en esta tabla.
 
## 4. Arquitectura de carpetas
 
Organización **por features** (dominio), con componentes genéricos separados.
 
```text
<proyecto>/
├── public/                     # Estáticos servidos tal cual (favicon, robots.txt)
├── src/
│   ├── main.tsx                # Punto de entrada: monta <App /> con los providers
│   ├── app/
│   │   ├── App.tsx             # Composición raíz
│   │   ├── providers.tsx       # Providers globales: QueryClient, router, tema/UI, toasts
│   │   └── router.tsx          # Definición de rutas
│   ├── pages/                  # Una pantalla por ruta; solo compone features y layouts
│   │   ├── home-page.tsx
│   │   └── not-found-page.tsx
│   ├── features/
│   │   └── <feature>/          # Ej.: auth, products, orders
│   │       ├── api/            # Funciones HTTP + hooks de query/mutation del dominio
│   │       ├── components/     # Componentes propios del feature
│   │       ├── hooks/          # Hooks propios del feature
│   │       ├── schemas.ts      # Schemas Zod + tipos inferidos
│   │       └── index.ts        # API pública del feature (lo único que se importa desde fuera)
│   ├── components/
│   │   ├── ui/                 # SOLO con shadcn/ui: componentes generados por el CLI
│   │   ├── layout/             # Header, Sidebar, Shell, Footer
│   │   └── shared/             # Reutilizables propios (EmptyState, ErrorFallback, DataTable)
│   ├── hooks/                  # Hooks genéricos (useDebounce, useMediaQuery)
│   ├── lib/
│   │   ├── utils.ts            # `cn()` (clsx + tailwind-merge) — solo si hay Tailwind
│   │   ├── http.ts             # Instancia de axios + interceptores + ApiError
│   │   ├── query-client.ts     # Configuración de QueryClient (retry, staleTime)
│   │   ├── dayjs.ts            # dayjs con plugins y locale configurados
│   │   └── auth-client.ts      # Cliente de Better-Auth (si aplica)
│   ├── stores/                 # Stores de zustand (solo si se usa)
│   ├── i18n/                   # Configuración y recursos de traducción (solo si hay i18n)
│   ├── mocks/                  # Handlers de msw para pruebas
│   ├── config/
│   │   └── env.ts              # Valida import.meta.env con Zod (solo variables VITE_*)
│   ├── styles/
│   │   └── globals.css         # Estilos base y tokens de tema
│   ├── types/                  # Tipos globales y declaraciones (vite-env.d.ts)
│   └── assets/                 # Imágenes y fuentes importadas por el código
├── tests/
│   ├── setup.ts                # Vitest + Testing Library + msw
│   └── utils/render.tsx        # render() con providers
├── .env.example
├── components.json             # Solo con shadcn/ui
├── index.html
├── tsconfig.json               # Referencias a app y node
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
├── vitest.config.ts            # (o dentro de vite.config.ts)
├── package.json
└── README.md
```
 
> Los archivos de calidad (`eslint.config.mjs`, `.prettierrc`, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc`, `.nvmrc`, hooks) **no se escriben aquí**: los genera la skill `project-tooling-setup` (sección 9).
 
Reglas:
- Un feature **no importa** de otro feature directamente; se comunican vía `pages/` o `shared/`.
- Imports con alias `@/` (en `tsconfig.app.json` **y** en `vite.config.ts`).
- Los componentes de UI base no contienen lógica de negocio.
- Un archivo por componente: `kebab-case` en archivos, `PascalCase` en componentes.
 
## 5. `package.json`: orden obligatorio de campos
 
1. `name`
2. `version`
3. `private`
4. `description`
5. `keywords`
6. `author`
7. `license`
8. `homepage`, `repository`, `bugs` (si existen)
9. `type` (`"module"`)
10. `engines`
11. `packageManager` (versión **exacta** de pnpm)
12. `scripts`
13. `lint-staged` (lo añade `project-tooling-setup`)
14. `dependencies` (alfabético)
15. `devDependencies` (alfabético)
16. `pnpm` (solo si hace falta)
 
> En una SPA no se usa `main`: el entregable es `dist/`.
 
### Plantilla con los valores por defecto (shadcn/ui + axios + dayjs + TanStack Query + React Router + RHF)
 
Reemplaza cada `x.y.z` por la versión exacta confirmada en context7. Adapta según la librería de UI y el catálogo elegidos.
 
```json
{
  "name": "nombre-del-proyecto",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve y clara de la aplicación web.",
  "keywords": ["react", "vite", "typescript"],
  "author": "Nombre Apellido <correo@dominio.com> (https://tu-sitio.com)",
  "license": "UNLICENSED",
  "type": "module",
  "engines": {
    "node": ">=x.y.z"
  },
  "packageManager": "pnpm@x.y.z",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  "dependencies": {
    "@hookform/resolvers": "x.y.z",
    "@tanstack/react-query": "x.y.z",
    "axios": "x.y.z",
    "class-variance-authority": "x.y.z",
    "clsx": "x.y.z",
    "dayjs": "x.y.z",
    "lucide-react": "x.y.z",
    "react": "x.y.z",
    "react-dom": "x.y.z",
    "react-hook-form": "x.y.z",
    "react-router": "x.y.z",
    "sonner": "x.y.z",
    "tailwind-merge": "x.y.z",
    "zod": "x.y.z"
  },
  "devDependencies": {
    "@tanstack/react-query-devtools": "x.y.z",
    "@testing-library/jest-dom": "x.y.z",
    "@testing-library/react": "x.y.z",
    "@testing-library/user-event": "x.y.z",
    "@types/node": "x.y.z",
    "@types/react": "x.y.z",
    "@types/react-dom": "x.y.z",
    "@vitejs/plugin-react": "x.y.z",
    "jsdom": "x.y.z",
    "msw": "x.y.z",
    "tailwindcss": "x.y.z",
    "typescript": "x.y.z",
    "vite": "x.y.z",
    "vitest": "x.y.z"
  }
}
```
 
Los scripts `lint`, `lint:fix`, `format`, `format:check`, `check`, `prepare`, el bloque `lint-staged` y las dependencias de ESLint/Prettier/Husky **los añade `project-tooling-setup`**.
 
Notas:
- Las dependencias que añada el CLI de shadcn/ui (primitivas, animaciones, etc.) las determina el CLI y la documentación vigente; fíjalas en exacto tras cada `shadcn add`.
- Si usas el plugin oficial de Tailwind para Vite, añade ese paquete (versión exacta) y no necesitas PostCSS ni `autoprefixer`.
- Con otra librería de UI, sustituye `class-variance-authority`, `clsx`, `tailwind-merge`, `tailwindcss` y `sonner` por los paquetes que pida su documentación (p. ej. `@mantine/core` + `@mantine/hooks`, o `antd`, o `@mui/material` + `@emotion/react` + `@emotion/styled`).
- `@vitejs/plugin-react-swc` es una alternativa de plugin; confirma cuál recomienda la plantilla vigente de Vite.
 
## 6. Dependencias exactas (regla estricta)
 
- **Prohibido** `^`, `~`, `*`, `latest` y rangos en `package.json`.
- Instala con `pnpm add -E <pkg>` y `pnpm add -D -E <pkg>` (el `.npmrc` con `save-exact=true` lo genera `project-tooling-setup`).
- Los CLI (`shadcn`, `create-vite`) pueden escribir rangos `^`: **corrígelos después de cada uso** con `pnpm add -E <pkg>@<versión>`.
- Commitea `pnpm-lock.yaml`; en CI usa `pnpm install --frozen-lockfile`.
- Verificación final: `grep -E '"[\^~]' package.json` debe devolver vacío.
 
## 7. Configuración base
 
- **`tsconfig.app.json`:** `strict: true`, `noUncheckedIndexedAccess: true`, `noUnusedLocals`, `noUnusedParameters`, `verbatimModuleSyntax: true`, `jsx: react-jsx`, `moduleResolution: bundler`, `paths: { "@/*": ["./src/*"] }`.
- **`vite.config.ts`:** plugin de React, integración de la librería de UI/Tailwind según la documentación, `resolve.alias` para `@`.
- **`.env.example`** (todo lo que lleva `VITE_` queda visible en el navegador; nunca pongas secretos):
  ```ini
  VITE_API_URL=http://localhost:3000/api
  ```
 
### `lib/http.ts` (patrón con axios)
```ts
import axios, { AxiosError } from 'axios';
import { env } from '@/config/env';
 
export class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: string,
    message: string,
  ) {
    super(message);
  }
}
 
type ApiErrorBody = { error?: { code: string; message: string } };
 
export const http = axios.create({
  baseURL: env.VITE_API_URL,
  withCredentials: true,
  timeout: 15_000,
});
 
http.interceptors.response.use(
  (response) => response,
  (error: AxiosError<ApiErrorBody>) => {
    const status = error.response?.status ?? 0;
    const body = error.response?.data?.error;
    return Promise.reject(
      new ApiError(status, body?.code ?? 'NETWORK_ERROR', body?.message ?? error.message),
    );
  },
);
```
Las funciones de `features/*/api` validan `response.data` con el schema Zod del feature antes de devolverlo.
 
### `lib/dayjs.ts`
```ts
import dayjs from 'dayjs';
import 'dayjs/locale/es';
import customParseFormat from 'dayjs/plugin/customParseFormat';
import relativeTime from 'dayjs/plugin/relativeTime';
import timezone from 'dayjs/plugin/timezone';
import utc from 'dayjs/plugin/utc';
 
dayjs.extend(customParseFormat);
dayjs.extend(relativeTime);
dayjs.extend(timezone);
dayjs.extend(utc);
dayjs.locale('es');
 
export { dayjs };
```
Importa `dayjs` siempre desde `@/lib/dayjs`, nunca directo del paquete.
 
## 8. Convenciones de código
 
- **`config/env.ts`:** schema Zod de `import.meta.env`; el resto del código importa `env`, nunca `import.meta.env`.
- **Datos del servidor:** TanStack Query; query keys en un archivo por feature; mutaciones invalidan las queries afectadas.
- **Estado local:** `useState`/`useReducer`; estado global (zustand) solo para UI/cliente cuando sea realmente necesario.
- **Formularios:** React Hook Form + Zod; mismos schemas para el formulario y el payload.
- **Errores en UI:** `ErrorBoundary` raíz y estados de carga/vacío/error en toda pantalla con datos; los `ApiError` se muestran con mensajes claros (toast o inline).
- **Fechas:** UTC en transporte y almacenamiento; formatea en la zona del usuario solo en la UI.
- **Accesibilidad:** HTML semántico, `label` en todos los inputs, foco visible, contraste suficiente.
- **Estilos:** tokens de tema de la librería elegida; sin colores hardcodeados.
- **TypeScript:** prohibido `any`; props tipadas explícitamente.
 
## 9. Calidad y herramientas
Al terminar el scaffold, ejecuta la skill **`project-tooling-setup`** con el tipo de proyecto `react-vite` (y `tailwind: sí/no` según la librería de UI elegida) para generar ESLint, Prettier, `.prettierignore`, `.gitignore`, `.editorconfig`, `.npmrc`, `.nvmrc` y los hooks.
 
## 10. Checklist final (ejecútalo antes de entregar)
 
1. `pnpm install` sin errores y lockfile generado.
2. `project-tooling-setup` aplicada.
3. `pnpm typecheck`, `pnpm lint`, `pnpm format:check`, `pnpm test` y `pnpm build` pasan.
4. `package.json` respeta el orden de campos y no contiene `^`/`~` (revisa de nuevo tras usar el CLI de la librería de UI).
5. Solo hay **una** librería de componentes principal y su provider está en `providers.tsx`.
6. `.env.example` completo y `.env` ignorado por git.
7. `pnpm dev` levanta y la página inicial renderiza sin errores en consola.
8. Resume al usuario: librería de UI elegida y por qué, utilidades instaladas, versiones y próximos pasos. No hagas commit salvo que lo pida.
 