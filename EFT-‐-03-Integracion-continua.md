# EFT · 3 · Integración continua con Docker

> **Realizado por:** Jose · Pull Request [#42](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/42)

## Parte 2 · Integración continua con GitHub Actions y Docker

### 2.1 Cuándo se ejecuta el pipeline

El workflow está en [`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml) y tiene estos disparadores:

```yaml
on:
  push:
    branches: [develop]
    tags: ['v*.*.*']
  pull_request:
    branches: [main, develop]
  workflow_dispatch:
```

El enunciado pide que el pipeline corra en el push a develop y en el Pull Request a main, y eso está cubierto. Además lo agregamos en los Pull Request hacia develop. Así un error se detecta antes de integrarse, y no después, cuando ya está en develop. El detalle está en las [observaciones](EFT-‐-08-Observaciones-y-cierre). El disparador de etiquetas `v*.*.*` es el que activa el despliegue a producción, que se explica en la Parte 4.

### 2.2 Construcción de la imagen y pruebas dentro del contenedor

El [Dockerfile](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/Dockerfile) es multietapa:

- `base` instala las dependencias exactas del lockfile;
- `test` ejecuta las pruebas;
- `compile` transforma TypeScript a JavaScript;
- `runtime` es la imagen final, que solo lleva las dependencias de producción y el código compilado, corre con un usuario sin privilegios y no incluye npm.

El primer job del pipeline, **Build + pruebas unitarias en contenedor**, construye la etapa `test` y ejecuta las pruebas unitarias con Jest *dentro* del contenedor:

```bash
docker run --rm -v "$PWD/coverage:/app/coverage" auy1102-pipeline:test \
  npm run test:coverage -- --coverageReporters=lcov --coverageReporters=text
```

El informe de cobertura que genera se guarda como artefacto y SonarCloud lo usa después. Si una prueba falla, este job falla, y los jobs que dependen de él (SonarCloud, Docker Scout y la publicación) no se ejecutan.

### 2.3 Pull Request de feature hacia develop

La funcionalidad de despliegue continuo se desarrolló en la rama `feature/despliegue-continuo` y entró a develop con el PR #42. La captura muestra los controles del pipeline en verde en ese PR, antes del merge.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2003%20-%20pull%20request%20de%20feature%20hacia%20develop.png?raw=true" alt="Evidencia 03">
  <br>
  <em>Evidencia 03 · Pull request de feature hacia develop</em>
</p>

### 2.4 Publicación en Docker Hub (entorno staging)

Cuando el PR se integra, el push a develop vuelve a ejecutar el pipeline. Si **todos** los controles terminan bien, el job **Publicar en Docker Hub (staging)** sube la imagen con la etiqueta `develop` y con el hash corto del commit. Si cualquier control falla o se cancela, la publicación no ocurre. Este job usa el entorno `staging` de GitHub, así que cada publicación queda registrada como un despliegue en ese entorno.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2009%20-%20pipeline%20de%20develop%20desplegado%20en%20staging.png?raw=true" alt="Evidencia 09">
  <br>
  <em>Evidencia 09 · Pipeline de develop desplegado en staging</em>
</p>

### 2.5 Imágenes publicadas

En Docker Hub quedan las etiquetas de cada entorno:

- `develop` y los hashes de commit, que vienen de staging;
- `1.3.0` y `1.3.1`, una por cada versión desplegada en producción;
- `latest`, que siempre apunta a la última versión de producción, hoy la 1.3.1.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2010%20-%20imagenes%20publicadas%20en%20Docker%20Hub.png?raw=true" alt="Evidencia 10">
  <br>
  <em>Evidencia 10 · Imagenes publicadas en Docker Hub</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2010b%20-%20imagenes%20publicadas%20en%20Docker%20Hub%20continuacion.png?raw=true" alt="Evidencia 10b">
  <br>
  <em>Evidencia 10b · Imagenes publicadas en Docker Hub continuacion</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2010c%20-%20imagenes%20publicadas%20en%20Docker%20Hub%20continuacion.png?raw=true" alt="Evidencia 10c">
  <br>
  <em>Evidencia 10c · Imagenes publicadas en Docker Hub continuacion</em>
</p>

<br>

---
Anterior: [2 · Ramas y versionado](EFT-‐-02-Ramas-y-versionado) · [Inicio](Home) · Siguiente: [4 · Calidad y seguridad](EFT-‐-04-Calidad-y-seguridad)
