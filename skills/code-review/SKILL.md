---
name: code-review
description: Úsala cuando el usuario pida revisar código, un diff, una rama o un PR, o pida una auditoría de calidad antes de commitear. Revisa contra las reglas de AGENTS.md (TypeScript estricto, validación en bordes, errores, seguridad, dependencias exactas, arquitectura) y entrega hallazgos por severidad. Es de solo lectura: no modifica archivos salvo que el usuario lo pida.
---
 
# Code Review
 
Revisión **de solo lectura**. No edites archivos ni hagas commits; entrega hallazgos accionables.
 
## 1. Alcance
- Por defecto revisa los cambios actuales: `git diff` y `git diff --staged`. Si el usuario indica rama o rango, usa `git diff <base>...<rama>`.
- Si no hay diff, pregunta qué archivos o carpetas revisar.
- Lee el código **completo** de los archivos tocados (no solo las líneas del diff) para entender el contexto.
- Ejecuta, si existen y son rápidos, `pnpm typecheck` y `pnpm lint`, e incluye sus fallos como hallazgos.
 
## 2. Qué revisar (en este orden)
 
1. **Corrección y lógica:** casos límite, nulos, concurrencia, errores no manejados, promesas sin `await`.
2. **Seguridad:**
   - Secretos o credenciales en código, logs o archivos versionados; variables con prefijo `VITE_`/`NEXT_PUBLIC_` que no deberían ser públicas.
   - Autorización por recurso (no solo autenticación), validación de propiedad de datos.
   - Inyección, XSS (`dangerouslySetInnerHTML`), CORS permisivo, cookies sin flags adecuados, rate limiting en rutas sensibles.
   - Respuestas que filtran campos sensibles (falta de `select`/DTO) o detalles internos de errores.
3. **Validación en bordes:** todo input externo (body, query, params, env, respuestas de terceros) pasa por Zod; tipos derivados con `z.infer`.
4. **Tipado:** sin `any`, sin `as` injustificado, sin `@ts-ignore`; tipos explícitos en APIs públicas.
5. **Errores:** clases/códigos consistentes, sin `catch` vacío, sin exponer stack al cliente, mensajes claros.
6. **Arquitectura:**
   - Backend: `routes → controller → service → repository → prisma`; sin Prisma en controllers ni `req/res` en services.
   - Frontend: features que no importan de otros features, componentes sin lógica de negocio, datos del servidor con TanStack Query, Server vs Client Components correctos en Next.js.
7. **Base de datos:** consultas N+1, falta de índices, transacciones en operaciones multi-paso, migraciones seguras.
8. **Dependencias:** versiones exactas (sin `^`/`~`), paquetes nuevos justificados, duplicados o alternativas nativas.
9. **Pruebas:** cobertura de la lógica nueva y de los casos de error.
10. **Frontend y accesibilidad:** estados de carga/vacío/error, `label` en inputs, foco visible, uso de tokens de tema.
11. **Legibilidad y mantenimiento:** funciones largas, nombres confusos, duplicación, código muerto, comentarios obsoletos.
12. **Convenciones:** formato y lint del proyecto; mensajes de commit según `AGENTS.md` si se revisa una rama.
 
## 3. Formato de salida
 
Empieza con un resumen de 2-3 líneas (qué cambia y veredicto general). Después, los hallazgos agrupados por severidad:
 
- 🔴 **Bloqueante:** bug, vulnerabilidad, pérdida de datos, build roto.
- 🟠 **Importante:** viola reglas de `AGENTS.md`, riesgo de bug o deuda seria.
- 🟡 **Sugerencia:** mejora de legibilidad, rendimiento o estructura.
- 🟢 **Positivo:** buenas prácticas que vale la pena mantener (máx. 3).
 
Cada hallazgo incluye: `archivo:línea`, qué ocurre, por qué importa y una propuesta concreta (con un fragmento corto de código si ayuda).
 
Cierra con:
- Veredicto: **Aprobar**, **Aprobar con cambios** o **Requiere cambios**.
- Pregunta: "¿Quieres que aplique las correcciones 🔴 y 🟠?"
 
## 4. Reglas
- Sé específico y breve; no repitas hallazgos equivalentes.
- Distingue hechos (el código hace X) de suposiciones (podría fallar si Y) y márcalas.
- No reformatees ni propongas cambios de estilo que ya cubra Prettier/ESLint.
- No hagas commit ni push.
 