---
name: git-commit
description: Úsala cuando el usuario pida hacer un commit, redactar un mensaje de commit o commitear los cambios actuales. Aplica la convención emoji + tipo + alcance definida en AGENTS.md y revisa secretos y cambios mezclados antes de commitear. No la uses para push, merge, rebase ni para manejar ramas.
---
 
# Git Commit
 
Solo se ejecuta cuando el usuario pide un commit. **Nunca** hagas `git push`.
 
## 1. Inspeccionar
1. `git status --short` y `git diff --staged`.
2. Si no hay nada en staging, muestra los archivos modificados y pregunta cuáles añadir. **No uses `git add .` ni `git add -A` a ciegas.**
3. Mira `git log --oneline -n 10` para respetar el estilo ya usado en el repo.
 
## 2. Verificaciones previas
- **Secretos:** si algún archivo en staging es `.env`, `.env.*` (salvo `.env.example`), claves, tokens o credenciales, detente y avisa. No commitees.
- **Cambios mezclados:** si el diff mezcla varios cambios lógicos (por ejemplo una feature y un refactor), propón dividirlo en varios commits y pide confirmación.
- **Archivos generados o pesados** (`dist`, `.next`, `coverage`, `node_modules`, binarios): avisa si aparecen en staging.
- Si hay hooks (Husky), déjalos correr. No uses `--no-verify` salvo autorización explícita del usuario.
 
## 3. Redactar el mensaje
 
Formato:
 
```text
<emoji> <tipo>(<alcance>): <descripción>
```
 
| Tipo | Emoji | Uso |
| --- | :---: | --- |
| `feat` | ✨ | Nueva funcionalidad. |
| `fix` | 🐛 | Corrección de un error. |
| `hotfix` | 🚑 | Corrección urgente en producción. |
| `refactor` | ♻\u{fe0f} | Reestructurar sin cambiar el comportamiento. |
| `chore` | 🔧 | Mantenimiento, configuración, dependencias. |
| `release` | 🚀 | Publicar una versión o desplegar. |
| `docs` | 📝 | Documentación. |
| `style` | 🎨 | Formato o estilos/UI sin cambiar lógica. |
| `test` | ✅ | Añadir o actualizar pruebas. |
| `perf` | ⚡ | Mejorar rendimiento. |
 
Reglas:
- Idioma: español, salvo que el repositorio use inglés de forma consistente.
- Descripción en infinitivo, en minúscula, sin punto final, máximo ~72 caracteres en la primera línea.
- **Alcance:** módulo o área afectada (`form`, `auth`, `deps`). En monorepo usa el paquete: `api`, `web`, `shared` (por ejemplo `✨ feat(api): añadir endpoint de productos`).
- Si el cambio necesita contexto, añade un cuerpo separado por una línea en blanco explicando **el porqué**, no el qué.
- Un commit = un cambio lógico.
 
Ejemplos:
```text
✨ feat(form): añadir formulario de contacto
🐛 fix(email-validation): corregir validación del correo electrónico
🔧 chore(deps): actualizar vite a la versión exacta indicada
```
 
## 4. Ejecutar
1. Muestra el mensaje propuesto y haz el commit con `git commit -m "<mensaje>"` (usa varios `-m` si hay cuerpo).
2. Si un hook falla, corrige el problema (formato/lint) y vuelve a intentarlo creando un commit nuevo; no uses `--amend` salvo que el usuario lo pida.
3. Termina mostrando `git log -1 --stat` y recuerda que **no se hizo push**.
 