# Changelog

Todos los cambios relevantes de **Feria Andina API** se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

## [1.1.0] - 2026-12-06

### Added

- Regla de descuento mayorista desde 10 unidades inclusive (`src/descuentos.ts`) con tests de límites (`tests/descuentos.test.ts`).
- Especificación OpenAPI 3.1 en `docs/openapi.yaml` alineada con las rutas reales de `/productos` y `/productos/{id}`.
- Pipeline de CI en `.github/workflows/ci.yml` (`npm ci`, `npm run lint`, `npm test`, `npm run build`) con permisos mínimos (`contents: read`).
- Plantilla de Pull Request en `.github/pull_request_template.md` y skill de IA `/describir-pr` en `.agents/skills/describir-pr/SKILL.md`.
- Scripts de automatización `check` y `audit` en `package.json`.
- Bitácora del Módulo 5 en `docs/bitacora-m5.md`.

### Changed

- `README.md` reescrito a partir de `package.json`, `.env.example` y la estructura real del proyecto, verificado en un clon limpio.

### Fixed

- Ruta `DELETE /productos/{id}` separada de `/productos` en `docs/openapi.yaml`, eliminando la duplicación del header `x-token-admin` y agregando el esquema de error `ErrorRespuesta` (`400`, `401`, `404`, `500`).
- Documentación de carga de variables de entorno en `README.md` (`node --env-file=.env` o variables en la terminal, ya que `npm run dev` no carga `.env` automáticamente).

### Security

- El middleware `soloAdmin` falla cerrado (`401`) si `TOKEN_ADMIN` no está definido en el entorno.
- El workflow de CI restringe los permisos del `GITHUB_TOKEN` a `contents: read`.

## [1.0.0] - 2026-12-01

### Added

- API inicial con `GET /productos` (filtro por cooperativa y paginación) y `DELETE /productos/:id` protegido con `soloAdmin`.
- Validación de parámetros y manejo genérico de errores `500`.
- Suite de tests de integración con Vitest y Supertest.
