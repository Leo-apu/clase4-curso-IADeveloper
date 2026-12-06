# Feria Andina API

API REST de Feria Andina, marketplace de cooperativas de la Quebrada y la Puna, desarrollada con **Node.js, Express y TypeScript estricto**.

> Nota: para simplificar el entorno local de desarrollo y pruebas, los datos iniciales viven en memoria (`src/datos/productos.ts`).

## Requisitos

- **Node.js** 20.19 o superior (probado en Node 22 y en CI con Node 24)
- **npm**
- **Git**

## Puesta en marcha

1. Cloná el repositorio y entrá a la carpeta:

```bash
git clone https://github.com/Leo-apu/clase4-curso-IADeveloper.git
cd clase4-curso-IADeveloper
```

2. Instalá las dependencias exactas del `package-lock.json`:

```bash
npm ci
```

3. Configurá las variables de entorno a partir del ejemplo:

```bash
cp .env.example .env
```

Editá `.env` con tus valores locales (nunca subas `.env` al repositorio).

> **Importante:** el proyecto no usa `dotenv`, por lo que `npm run dev` **no** lee el archivo `.env` automáticamente. Si necesitás probar rutas protegidas (`DELETE /productos/:id`) o cambiar `PORT`, cargá las variables antes de iniciar el servidor (ver paso 4).

4. Levantá el servidor:

**Opción A — Desarrollo con recarga automática (`npm run dev`):**

En bash / zsh:
```bash
TOKEN_ADMIN=colocar-un-token-local PORT=3000 npm run dev
```

En PowerShell (Windows):
```powershell
$env:TOKEN_ADMIN="colocar-un-token-local"; $env:PORT="3000"; npm run dev
```

**Opción B — Compilado leyendo `.env` nativamente con Node 20.19+:**

```bash
npm run build
node --env-file=.env dist/servidor.js
```

La API quedará escuchando en `http://localhost:3000` (o en el puerto indicado en `PORT`).

## Variables de entorno

Definidas en [.env.example](.env.example):

| Variable | Requerida | Descripción | Valor por defecto |
|---|---|---|---|
| `PORT` | No | Puerto HTTP donde escucha la API. | `3000` |
| `TOKEN_ADMIN` | Sí (para rutas admin) | Token esperado en el header `x-token-admin` para `DELETE /productos/:id`. Si falta, el middleware `soloAdmin` falla cerrado (`401`). | — |

## Scripts disponibles

Todos los comandos están definidos en `package.json`:

| Comando | Qué hace |
|---|---|
| `npm run dev` | Levanta `src/servidor.ts` en modo watch con `tsx`. |
| `npm run lint` | Verifica tipos con TypeScript en modo estricto (`tsc --noEmit`). |
| `npm test` | Ejecuta la suite de tests (Vitest + Supertest). |
| `npm run build` | Compila TypeScript a `dist/` usando `tsconfig.build.json`. |
| `npm run check` | Corre `npm run lint && npm test` en un solo paso. |
| `npm run audit` | Revisa vulnerabilidades de dependencias (`--audit-level=high`). |

## Estructura del proyecto

```text
.
├── .agents/skills/describir-pr/   # Skill de IA para redactar descripciones de PR
├── .github/
│   ├── pull_request_template.md   # Plantilla obligatoria para PRs
│   └── workflows/ci.yml           # Pipeline de CI (npm ci, lint, test, build)
├── docs/
│   ├── openapi.yaml               # Contrato OpenAPI 3.1 de la API
│   └── bitacora-m5.md             # Bitácora del Módulo 5
├── src/
│   ├── app.ts                     # Configuración de Express y manejo de errores 500
│   ├── servidor.ts                # Punto de entrada HTTP
│   ├── descuentos.ts              # Regla de descuento mayorista (>= 10 unidades)
│   ├── datos/productos.ts         # Repositorio en memoria de cooperativas y productos
│   ├── middlewares/soloAdmin.ts   # Control de acceso por header x-token-admin
│   └── rutas/productos.ts         # Endpoints GET /productos y DELETE /productos/:id
├── tests/
│   ├── descuentos.test.ts         # Tests de límites de la regla mayorista
│   └── productos.test.ts          # Tests de integración con Supertest
├── .env.example                   # Plantilla de variables de entorno
├── AGENTS.md                      # Convenciones y reglas técnicas del proyecto
├── CHANGELOG.md                   # Historial de versiones (Keep a Changelog + SemVer)
└── package.json                   # Dependencias y scripts
```

## Endpoints principales

El contrato completo está documentado en [docs/openapi.yaml](docs/openapi.yaml).

- `GET /productos?coop=1&pagina=1` — Lista los productos de una cooperativa (hasta 20 por página).
- `DELETE /productos/:id` — Elimina un producto (requiere header `x-token-admin`).

Ejemplos rápidos (en Windows PowerShell usá `curl.exe` en lugar de `curl`):

```bash
curl "http://localhost:3000/productos?coop=1"

curl -X DELETE "http://localhost:3000/productos/1" \
  -H "x-token-admin: colocar-un-token-local"
```

## Convenciones y CI

- **Commits**: seguir [Conventional Commits](https://www.conventionalcommits.org/).
- **Pull Requests**: completar las secciones *Qué cambia*, *Por qué*, *Cómo probarlo* y *Riesgos* (podés usar la skill `/describir-pr`).
- **CI**: cada PR hacia `main` ejecuta automáticamente `npm ci`, `npm run lint`, `npm test` y `npm run build` con permisos mínimos (`contents: read`).
- **Historial**: registrar los cambios relevantes en [CHANGELOG.md](CHANGELOG.md).
