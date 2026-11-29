# EP3 · 4 · Build, pruebas en contenedor y publicación

> **Realizado por:** Jose · Pull Request [#25](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/25) · Pruebas del código corregido escritas por Felipe en el PR [#30](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/30)

## Qué pedía la pauta

Que el pipeline **construya la imagen**, ejecute las **pruebas unitarias dentro del contenedor** y **publique en Docker Hub** solo si las pruebas pasan.

## Paso 1: construir la imagen de pruebas

El job `test` construye la etapa `test` del Dockerfile con la acción `docker/build-push-action`. Usa la caché de GitHub Actions (`cache-from` y `cache-to`), así que en las siguientes ejecuciones solo reconstruye las capas que cambiaron.

## Paso 2: ejecutar las pruebas dentro del contenedor

```bash
docker run --rm -v "$PWD/coverage:/app/coverage" auy1102-pipeline:test \
  npm run test:coverage -- --coverageReporters=lcov --coverageReporters=text
```

Las pruebas **no** se ejecutan en la máquina de GitHub, sino **dentro de la imagen recién construida**. Así se comprueba que el código funciona en el mismo entorno en que se va a distribuir. Es la diferencia entre probar un plato en la cocina de práctica o en la cocina real del restaurante.

La opción `-v` conecta una carpeta de la máquina con el contenedor, para sacar el informe de cobertura (`lcov.info`). El job lo guarda como *artifact* y después SonarCloud lo usa para medir la cobertura.

**Resultado:** 11 archivos de prueba y **31 pruebas aprobadas**, incluidas las 13 pruebas que Felipe escribió para el código corregido de `src/quality`.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2004%20pruebas%20unitarias%20dentro%20del%20contenedor.png?raw=true" alt="Evidencia 04">
  <br>
  <em>Evidencia 04 · Pruebas unitarias dentro del contenedor</em>
</p>

<br>

## Paso 3: publicar en Docker Hub

El job `publish` es el último. Tiene dos condiciones:

```yaml
needs: [test, typecheck, sonarcloud, snyk, codeql, dependency-review, docker-scout, secret-scanning]
if: >-
  ${{ always()
  && github.event_name == 'push'
  && !contains(needs.*.result, 'failure')
  && !contains(needs.*.result, 'cancelled') }}
```

1. **Solo en push a develop:** en un Pull Request el pipeline revisa, pero no publica.
2. **Solo si ningún control falló ni fue cancelado.** Se usa `always()` porque SonarCloud y Dependency review aparecen como "omitidos" en un push; sin esa función, GitHub cancelaría la publicación aunque todo estuviera bien.

Si se cumplen ambas, inicia sesión en Docker Hub con los secretos, construye la etapa `runtime` y la sube con **dos etiquetas**:

- **`develop`:** siempre apunta a la última versión aprobada.
- **El código corto del commit** (por ejemplo `38a171f`): identifica la versión exacta, para poder volver atrás si algo falla.

Imagen publicada: **[joseyovera/auy1102-pipeline](https://hub.docker.com/r/joseyovera/auy1102-pipeline)**

## Evidencias

La ejecución completa del pipeline en develop, con todos los controles en verde y la publicación realizada:

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2005%20pipeline%20develop%20todo%20en%20verde.png?raw=true" alt="Evidencia 05">
  <br>
  <em>Evidencia 05 · Pipeline develop todo en verde</em>
</p>

<br>

La imagen en Docker Hub, con la etiqueta `develop` y un tamaño comprimido cercano a 63 MB:

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2006%20imagen%20publicada%20en%20Docker%20Hub.png?raw=true" alt="Evidencia 06">
  <br>
  <em>Evidencia 06 · Imagen publicada en Docker Hub</em>
</p>

<br>

---
Anterior: [3 · Workflow y disparadores](EP3-‐-03-Workflow-y-disparadores) · [Inicio](Home) · Siguiente: [5 · SonarCloud y Snyk](EP3-‐-05-SonarCloud-y-Snyk)
