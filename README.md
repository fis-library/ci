# ci

Workflows de GitHub Actions reutilizables para los microservicios de bUkS (bloque 5 de la infraestructura común, [`docs/infrastructure/shared-blocks.md`](https://github.com/fis-library/docs/blob/main/infrastructure/shared-blocks.md)).

| Workflow | Para | Estado |
|---|---|---|
| `.github/workflows/node-service.yml` | Micros en Node (G5) | Listo |
| `.github/workflows/django-service.yml` | Micros en Django (G1–G4) | Pendiente |

## Qué hace `node-service.yml`

1. **Tests** (en cada push y PR): levanta MongoDB como servicio, `npm ci`, `npm run lint` si existe, y las pruebas de componente *in-process* y *out-of-process* en pasos separados (convenciones, punto 9).
2. **Imagen** (solo si `push-image` es `true`): construye el `Dockerfile` y lo sube a `ghcr.io/fis-library/<repo>` con las etiquetas `:<rama>`, `:sha-<commit>` y, en un *tag* `vX.Y.Z`, `:vX.Y.Z` (convenciones, punto 8). Si el repositorio aún no tiene `Dockerfile`, avisa y no hace nada.

Durante los tests están definidas `ENV=ci` y `MONGODB_URI=mongodb://localhost:27017/buks_ci`.

## Cómo usarlo en un micro

Crear `.github/workflows/ci.yml` en el repositorio del micro:

```yaml
name: CI

on:
  push:
    branches: [main, develop]
    tags: ["v*"]
  pull_request:

permissions:
  contents: read
  packages: write

jobs:
  ci:
    uses: fis-library/ci/.github/workflows/node-service.yml@main
    with:
      push-image: ${{ github.event_name == 'push' }}
```

### Parámetros

| Parámetro | Por defecto | Qué es |
|---|---|---|
| `node-version` | `22` | Versión de Node |
| `working-directory` | `.` | Carpeta del micro dentro del repositorio |
| `in-process-command` | `npm run test:in` | Pruebas *in-process*; vacío para omitirlas |
| `out-of-process-command` | `npm run test:out` | Pruebas *out-of-process*; vacío para omitirlas |
| `mongo-version` | `7` | Etiqueta de la imagen `mongo` |
| `push-image` | `false` | Construir y subir la imagen a GHCR |

El micro necesita en su `package.json` los scripts `test:in` y `test:out` (o pasar otros comandos) y leer la base de datos de `MONGODB_URI`.

## Requisitos en la organización

- Si este repositorio es **privado**: *Settings → Actions → General → Access* → «Accessible from repositories in the 'fis-library' organization».
- Para subir a GHCR, el workflow que llama debe dar `packages: write` (como en el ejemplo). La primera vez que se publica un paquete conviene enlazarlo a su repositorio en *Packages → Package settings*.
