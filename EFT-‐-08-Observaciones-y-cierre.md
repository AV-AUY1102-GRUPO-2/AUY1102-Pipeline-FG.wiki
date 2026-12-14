# EFT · 8 · Observaciones y cierre

> **Realizado por:** Jose y Felipe

## Observaciones

**1. El pipeline también corre en los Pull Request hacia develop.** El enunciado pide ejecutarlo en el push a develop y en el Pull Request a main, y ambos están cubiertos. Lo agregamos además en los PR hacia develop para detectar los errores antes de integrarlos. Si solo corriera en el push, un error se descubriría cuando ya está en develop. Gracias a esto, el error intencional de la demostración se detectó en el PR #42 y nunca llegó a develop.

**2. La release es la 1.3.0 y no la 1.0.0.** El proyecto heredado ya venía en la versión 1.2.0. Según SemVer, una funcionalidad nueva y compatible sube el número MENOR, así que la versión correcta era la 1.3.0. Volver a la 1.0.0 habría significado retroceder el número de versión.

**3. La cobertura del código nuevo aparece en 0.0% en SonarCloud (Evidencia 12).** SonarCloud mide la cobertura sobre el código fuente (`src/`). El PR de la release no agregó código nuevo ahí, solo cambió la versión, el CHANGELOG y archivos del pipeline. Por eso no hay código nuevo que cubrir. El Quality Gate se aprobó igual.

**4. SonarCloud y Docker Scout aparecen como "skipped" cuando fallan las pruebas (Evidencia 13).** Ambos dependen del job de pruebas (`needs: test`). Si las pruebas fallan, no tiene sentido analizar ni escanear un código que ya se sabe que está roto. Por eso GitHub los marca como omitidos, y el merge sigue bloqueado.

**5. El primer intento del despliegue de la v1.3.0 falló por un problema de red.** En la primera ejecución de la etiqueta, el paso `docker/setup-buildx-action` falló con el error `read: connection reset by peer`. Fue una falla temporal de conexión del runner de GitHub, no de nuestro código. Se resolvió con *Re-run failed jobs*, que vuelve a ejecutar solo los jobs fallidos, y el despliegue terminó bien.

**6. El hotfix corrigió un error real.** La validación invertida de `DateValueObject` no se inventó para la demostración: venía del proyecto original y llegó a producción porque ese archivo casi no tenía pruebas (6.66% de cobertura). Las tres pruebas nuevas fallaban antes de la corrección y pasan después. Así el error queda cubierto y no puede volver sin que el pipeline lo detecte.

**7. Las alertas de Dependabot no bloquean el pipeline.** La pestaña Security muestra alertas de Dependabot sobre dependencias que el proyecto ya traía del repositorio original. Dependency review solo evalúa las dependencias que un Pull Request agrega o cambia, y ninguno de nuestros PR introdujo una dependencia vulnerable. Snyk revisa las dependencias de producción y no encontró vulnerabilidades críticas. Por eso los controles pasan.

## Cómo ejecutarlo localmente

Con Docker instalado, desde la raíz del repositorio:

```bash
# Pruebas unitarias dentro del contenedor
docker build --target test -t auy1102-pipeline:test .
docker run --rm auy1102-pipeline:test

# Pruebas de aceptación sobre la imagen final
docker build --target runtime -t auy1102-pipeline:candidata .
docker run --rm -v "${PWD}/test/acceptance:/acceptance:ro" auy1102-pipeline:candidata node /acceptance/acceptance.js
```

## Conclusión

Con este EFT el repositorio cubre el ciclo de vida completo del software. Ningún cambio entra a develop ni a main sin pasar las pruebas y los controles de seguridad. Ningún cambio llega a main sin la revisión de otro integrante. Y ninguna versión llega a producción sin pasar las pruebas de aceptación y una aprobación manual. El ciclo real que recorrimos lo comprueba: el pipeline detuvo un error intencional hasta que se corrigió, publicó la versión 1.3.0 y luego permitió corregir un error de producción con la 1.3.1, sin saltarse ninguna de esas barreras.

<br>

---
Anterior: [7 · Hotfix 1.3.1](EFT-‐-07-Hotfix) · [Inicio](Home)
