---
name: project-architect
description: Úsala cuando el usuario presente una idea de negocio, MVP o aplicación web nueva (frontend, backend o full-stack) y necesite decidir stack, arquitectura, estructura de carpetas, dependencias y despliegue ANTES de escribir código. No la uses para depurar, añadir features a un proyecto ya existente ni para tareas de código puntuales.
---
 
# Project Architect
 
Sigue este flujo en orden. No escribas código de la aplicación hasta que el usuario apruebe la propuesta.
 
## 1. Clarificación (solo si falta algo crítico)
Si no está claro el alcance del MVP, los tipos de usuario o las restricciones de presupuesto/tiempo/despliegue, haz **máximo 3 preguntas** concretas. Si ya hay información suficiente, asume lo razonable, decláralo y continúa.
 
## 2. Stack y trade-offs
- Parte del stack por defecto de `AGENTS.md`, pero **no lo impongas** si tiempo real, carga, presupuesto o despliegue justifican algo más simple.
- Presenta una **opción principal** (MVP y velocidad de entrega) y una **alternativa** (más escala o más simplicidad) en una tabla breve con pros/contras.
- Justifica: Frontend, Backend, Base de datos, Autenticación y servicios externos.
- Verifica versiones y compatibilidad con el MCP `context7` y cita las versiones **exactas** confirmadas.
 
## 3. Modelo de datos y alcance
- Lista las entidades principales y sus relaciones (diagrama en texto/Mermaid).
- Define qué entra en el MVP y qué queda para después (máx. 5 puntos cada uno).
 
## 4. Arquitectura y árbol de carpetas
- Muestra la estructura completa (frontend, backend o monorepo con pnpm workspaces si aplica).
- Una línea por carpeta clave explicando su responsabilidad.
- Si el backend usa el stack por defecto, aplica la estructura de la skill `backend-express-scaffold`.
- Si el frontend es una SPA, aplica `frontend-react-vite` (propón la librería de UI según el tipo de interfaz); si es Next.js, aplica `nextjs-fullstack`.
- Si hay frontend y backend separados, propón monorepo con pnpm workspaces (`apps/web`, `apps/api`, `packages/shared`) y comparte los schemas Zod desde `packages/shared`; la estructura detallada la define la skill `monorepo-pnpm`.
 
## 5. Dependencias y `package.json`
- Separa **producción** y **desarrollo**, con el porqué de cada paquete.
- Todas las versiones deben ser **exactas** (sin `^` ni `~`), según `AGENTS.md`.
- Muestra el `package.json` base respetando el orden de campos de `AGENTS.md` (`name`, `version`, `private`, `description`, `keywords`, `author`, `license`, ..., `scripts`, `dependencies`, `devDependencies`). Pide autor y licencia si no los conoces.
- Incluye siempre TypeScript estricto, lint y formato, configurados con la skill `project-tooling-setup`.
 
## 6. Despliegue
- Recomienda dónde alojar frontend, backend, base de datos y almacenamiento de archivos (capa gratuita, costo inicial, CI/CD, escalabilidad).
- Lista las **variables de entorno** necesarias desde el día 1 (solo nombres y descripción, sin valores reales) y cómo se validan con Zod.
 
## 7. Riesgos y siguientes pasos
- 3 riesgos técnicos principales y cómo mitigarlos.
- Orden sugerido de implementación (hitos) y pregunta final: "¿Apruebas esta propuesta para empezar a scaffoldear?"
- Tras la aprobación, la secuencia de skills es: `monorepo-pnpm` (si aplica) → `backend-express-scaffold` / `frontend-react-vite` / `nextjs-fullstack` → `project-tooling-setup`.
 
## Formato de salida
Usa encabezados por sección, tablas para comparaciones y bloques de código para árboles de carpetas. Sé conciso: prioriza decisiones sobre explicaciones teóricas.
 