# Bitácora M5 · Feria Andina se verifica sola

## README

- **Qué falló al seguirlo en limpio:**
  1. El `README.md` original era la guía de la Clase 4 y no explicaba cómo configurar `.env`, cómo levantar la API (`npm run dev`), la estructura de carpetas ni los endpoints reales (además mencionaba `docs/PR-filtro-precio.md`, que no existe en `main`).
  2. Tras reescribirlo y probarlo en un clon limpio (`git clone` en una carpeta vacía, `npm ci`, `cp .env.example .env`, `npm run dev`), `GET /productos?coop=1` devolvió `200`, pero `DELETE /productos/1` con el header `x-token-admin: colocar-un-token-local` de `.env` **falló con `401`**. El motivo es que el proyecto no tiene `dotenv` y `npm run dev` (`tsx watch src/servidor.ts`) no carga `.env` automáticamente, por lo que `process.env.TOKEN_ADMIN` queda `undefined` y `soloAdmin` falla cerrado.
  3. En Windows PowerShell, el ejemplo `curl -X DELETE` colisiona con el alias `Invoke-WebRequest` si no se aclara usar `curl.exe`.
- **Qué corregí:**
  - Reescribí `README.md` tomando como fuente real `package.json`, `.env.example` y la estructura actual de carpetas.
  - Documenté explícitamente que `npm run dev` no lee `.env` por sí solo y agregué las dos formas verificadas de levantar la API con variables de entorno: exportándolas en la shell (`bash` y PowerShell) o ejecutando `npm run build` seguido de `node --env-file=.env dist/servidor.js` (verificado en el clon limpio: `DELETE /productos/1` respondió `204`).
  - Aclaré el uso de `curl.exe` en Windows PowerShell.

## OpenAPI

- **Diferencias que encontró la comparación** entre `docs/openapi.yaml` y las rutas reales (`src/rutas/productos.ts`, `src/middlewares/soloAdmin.ts`, `src/app.ts`):
  1. **Path incorrecto en `DELETE`:** `delete` estaba definido dentro de `/productos` con un parámetro `in: path` llamado `id`, cuando en `src/rutas/productos.ts` la ruta real es `DELETE /productos/:id`. Se corrigió moviéndolo a un path propio `/productos/{id}`.
  2. **Header de autenticación duplicado:** `x-token-admin` figuraba tanto en `components.securitySchemes.AdminToken` como en `parameters` del endpoint `DELETE`. Se eliminó el parámetro duplicado.
  3. **Faltaba documentar los cuerpos de error y el código `500`:** el código devuelve `{ error: string }` en `400`, `401`, `404` y `500` (`src/app.ts`). Se agregó el esquema `ErrorRespuesta` y se documentó el `500` genérico.
  4. **Ausencia de `/pedidos` en el código:** la consigna menciona `/productos` y `/pedidos`, pero este repositorio solo implementa `/productos`. Para no documentar endpoints inexistentes, se mantuvo únicamente `/productos` y `/productos/{id}` alineados con el código real.

## PR y versión

- **PR:** https://github.com/Leo-apu/clase4-curso-IADeveloper/pull/3 (PR de entrega del Módulo 5, redactado con `/describir-pr`) · PR de demostración de CI rojo/verde: https://github.com/Leo-apu/clase4-curso-IADeveloper/pull/2
- **Versión nueva y por qué (SemVer):** `1.1.0` (subida de **MINOR** respecto de `1.0.0`). Se incorporaron capacidades nuevas compatibles hacia atrás —regla de descuento mayorista `calcularDescuento` con tests de límites, especificación OpenAPI 3.1 verificada, pipeline de CI, plantilla de PR, skill `/describir-pr`, scripts `check`/`audit` y esta bitácora— sin cambios incompatibles (*breaking changes*) en los endpoints existentes. La versión `1.1.0` se alineó en `CHANGELOG.md`, `package.json`, `package-lock.json` y `docs/openapi.yaml`.

## Pipeline

- **Workflow y versiones verificadas:** `.github/workflows/ci.yml` corre en `pull_request` y `push` hacia `main` (`npm ci`, `npm run lint`, `npm test`, `npm run build`) con permisos mínimos (`permissions: contents: read`). Se verificaron las versiones en sus repositorios oficiales: `actions/checkout@v7` (release oficial `v7.0.1`) y `actions/setup-node@v7` (release oficial `v7.2.0`).
- **Corrida en rojo:** https://github.com/Leo-apu/clase4-curso-IADeveloper/actions/runs/46986345758 · Rompí a propósito la regla mayorista en `src/descuentos.ts` cambiando `cantidad >= 10` por `cantidad > 10` (commit `1558382` en la rama `demo/pipeline-rojo`), haciendo fallar el test `aplica la regla mayorista desde 10 unidades` en `tests/descuentos.test.ts`.
- **Corrida en verde:** https://github.com/Leo-apu/clase4-curso-IADeveloper/actions/runs/46990121157 (commit `59bd824`, corrigiendo la condición a `cantidad >= 10`).

## Automatizaciones

| Tarea | Script o IA | Por qué |
|---|---|---|
| Validar tipos y tests locales (`npm run check`) | Script de npm | Es una validación 100% determinista y repetitiva (`tsc --noEmit && vitest run`); un script es rápido, reproducible y no requiere criterio subjetivo. |
| Auditar vulnerabilidades de dependencias (`npm run audit`) | Script de npm | Chequeo determinista basado en la base oficial de advisories (`npm audit --audit-level=high`). |
| Verificar cada PR en CI (`.github/workflows/ci.yml`) | Script / GitHub Actions | Las compuertas de calidad (`npm ci`, lint, tests y build) deben ejecutarse siempre igual y frenar merges rotos de forma confiable. |
| Redactar descripción del PR (`/describir-pr` en `.agents/skills/describir-pr/SKILL.md`) | Comando personalizado de IA | Implica leer el diff real, respetar `AGENTS.md` y sintetizar en lenguaje claro qué cambia, por qué, cómo probarlo y riesgos; se revisa manualmente antes de publicar. |

- **Lo que decidí no automatizar:**
  - **Aprobación y merge de Pull Requests a `main`:** la decisión de aceptar riesgos, validar reglas de negocio y confirmar seguridad debe seguir siendo humana.
  - **Decisión de versión SemVer y publicación de releases sin revisión:** determinar si un cambio es `MAJOR`, `MINOR` o `PATCH` exige evaluar el impacto en quienes consumen la API.
  - **Gestión o propagación de secretos (`TOKEN_ADMIN`):** las credenciales nunca deben generarse ni inyectarse automáticamente desde prompts o scripts versionados.
