---
name: dependency-audit
description: Úsala cuando el usuario pida revisar, auditar o actualizar dependencias (paquetes desactualizados, vulnerabilidades, subir versiones, migrar a una versión mayor). Mantiene todas las versiones exactas, confirma cambios con context7 y separa las actualizaciones por riesgo. No la uses para instalar un paquete nuevo en una tarea puntual ni para crear proyectos.
---
 
# Dependency Audit
 
Revisa y actualiza dependencias **sin romper el proyecto** y manteniendo versiones **exactas**. Nunca actualices a ciegas.
 
## 1. Diagnóstico (solo lectura)
Ejecuta en la raíz (en monorepo, con `-r`):
1. `pnpm outdated` (o `pnpm outdated -r`) para ver versión actual, última y tipo de salto.
2. `pnpm audit` para vulnerabilidades conocidas.
3. Revisa `engines.node` y la versión de Node en uso: algunos paquetes nuevos exigen una versión mínima.
 
Clasifica cada paquete en una tabla:
 
| Paquete | Actual | Objetivo | Salto | Riesgo | Notas |
| --- | --- | --- | :---: | :---: | --- |
 
- **Patch:** riesgo bajo.
- **Minor:** riesgo medio; revisa el changelog.
- **Major:** riesgo alto; **pregunta antes** y consulta `context7` por la guía de migración.
- **Vulnerabilidad:** prioridad alta aunque sea major; explica el impacto real.
 
## 2. Reglas de selección de versión
- Consulta `context7` para confirmar la versión estable, cambios incompatibles y compatibilidad con el resto del stack.
- Paquetes que deben moverse **juntos**: `prisma` + `@prisma/client`; `react` + `react-dom` + `@types/react*`; `next` + `eslint-config-next`; `vite` + `@vitejs/plugin-react`; `typescript-eslint` + `eslint`; `vitest` + `@vitest/coverage-v8`; `@tanstack/*` entre sí.
- Evita versiones publicadas hace muy poco (menos de 7-14 días) salvo que corrijan una vulnerabilidad activa; si el proyecto usa `minimumReleaseAge` en pnpm, respétalo.
- No uses versiones `beta`, `rc`, `canary` ni `next` salvo petición explícita.
 
## 3. Aplicar (por lotes)
Pide confirmación del plan y aplica **por lotes pequeños**, en este orden:
1. Seguridad.
2. Patch y minor (agrupados por ecosistema).
3. Majors, **uno por uno**.
 
Para cada paquete: `pnpm add -E <pkg>@<versión>` (o `pnpm add -D -E ...`; en monorepo, con `--filter` o `-w`). Si usas el catálogo de pnpm, actualiza la versión en `pnpm-workspace.yaml`.
 
Prohibido: `pnpm update --latest` o `pnpm up -L` sin revisar el resultado, porque pueden introducir rangos y saltos mayores sin control.
 
## 4. Verificar tras cada lote
1. `grep -rE '"[\^~]' --include=package.json --exclude-dir=node_modules .` debe devolver vacío (si aparece algo, corrígelo a versión exacta).
2. `pnpm install --frozen-lockfile` no debe quejarse del lockfile.
3. `pnpm typecheck`, `pnpm lint`, `pnpm format:check`, `pnpm test` y `pnpm build` pasan.
4. Si falla, revierte ese lote, identifica el paquete culpable y repórtalo en vez de forzar.
 
## 5. Informe final
Entrega una tabla con: paquete, versión anterior → nueva, tipo de salto, resultado de pruebas, y una lista de **pendientes** (majors pospuestos y por qué).
 
## 6. Commits
Solo si el usuario lo pide, con la skill `git-commit`, **un commit por lote**:
```text
🔧 chore(deps): actualizar dependencias de seguridad
🔧 chore(deps): actualizar patch y minor del frontend
🔧 chore(deps): migrar prisma a la versión mayor indicada
```
 