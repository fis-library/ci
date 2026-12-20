# ci

Workflows de GitHub Actions reutilizables para los microservicios de bUkS (bloque 5 de la infraestructura común, [`docs/infrastructure/shared-blocks.md`](https://github.com/fis-library/docs/blob/main/infrastructure/shared-blocks.md)).

| Workflow | Para | Estado |
|---|---|---|
| `.github/workflows/node-service.yml` | Micros en Node (G5) | Listo |
| `.github/workflows/django-service.yml` | Micros en Django (G1–G4) | Listo |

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

## Qué hace `django-service.yml`

Igual que el de Node, con dos jobs:

1. **Tests**: levanta MongoDB como servicio (usuario `ci` / `ci`) e instala las dependencias. Si no se indica `install-command`, usa `requirements-dev.txt`, si no `requirements.txt` y si no `pyproject.toml`. Después ejecuta `python manage.py check`, el lint si se ha indicado y las pruebas *in-process*. Si hay `out-of-process-command`, levanta el micro, espera a que `health-url` responda y lanza esas pruebas.
2. **Imagen**: igual que en Node.

Variables definidas durante los tests:

| Variable | Valor |
|---|---|
| `ENV` | `ci` |
| `MONGODB_URI` | `mongodb://ci:ci@localhost:27017/buks_ci?authSource=admin` |
| `MONGODB_DB_NAME` | `buks_ci` |
| `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` | valores de CI |
| `DB_NAME`, `DB_HOST`, `DB_ROOT_USERNAME`, `DB_ROOT_PASSWORD`, `DEBUG`, `ALLOWED_HOSTS` | **temporales**, para los micros que aún no leen `MONGODB_URI` |

### Uso

El `ci.yml` del micro es el mismo que en Node, cambiando el workflow y los parámetros:

```yaml
jobs:
  ci:
    uses: fis-library/ci/.github/workflows/django-service.yml@main
    with:
      push-image: ${{ github.event_name == 'push' }}
      # Solo lo que difiera de los valores por defecto, p. ej.:
      # python-version: "3.13"
      # in-process-command: python -m pytest
```

### Parámetros

| Parámetro | Por defecto | Qué es |
|---|---|---|
| `python-version` | `3.12` | Versión de Python |
| `working-directory` | `.` | Carpeta del micro dentro del repositorio |
| `install-command` | *(detección)* | Instalación de dependencias |
| `lint-command` | *(vacío)* | Lint; vacío para omitirlo |
| `in-process-command` | `python manage.py test` | Pruebas *in-process*; vacío para omitirlas |
| `out-of-process-command` | *(vacío)* | Pruebas *out-of-process*; vacío para omitirlas |
| `server-command` | `python manage.py runserver 0.0.0.0:8000 --noreload` | Cómo se levanta el micro para las *out-of-process* |
| `health-url` | `http://localhost:8000/api/v1/health` | URL que se espera antes de las *out-of-process* |
| `mongo-version` | `7` | Etiqueta de la imagen `mongo` |
| `push-image` | `false` | Construir y subir la imagen a GHCR |

## Requisitos en la organización

- Si este repositorio es **privado**: *Settings → Actions → General → Access* → «Accessible from repositories in the 'fis-library' organization».
- Para subir a GHCR, el workflow que llama debe dar `packages: write` (como en el ejemplo). La primera vez que se publica un paquete conviene enlazarlo a su repositorio en *Packages → Package settings*.
