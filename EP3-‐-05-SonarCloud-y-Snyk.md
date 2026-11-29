# EP3 · 5 · SonarCloud y Snyk

> **Realizado por:** Felipe (integración, PR [#27](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/27)) y Jose (corrección del código, PR [#30](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/30), [#32](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/32) y [#34](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/34))

## Qué pedía la pauta

Integrar **SonarCloud** y **Snyk** en el pipeline para los Pull Requests a main, y detener el proceso si encuentran problemas graves.

## SonarCloud

SonarCloud revisa la **calidad y la seguridad del código**: errores, código inseguro, duplicaciones y cobertura de pruebas. Al final aplica un **Quality Gate**, que es como un examen con nota mínima: si el código nuevo no alcanza la nota, el examen se reprueba.

Felipe lo agregó como job del pipeline con la acción oficial `SonarSource/sonarqube-scan-action`:

```yaml
args: >
  -Dsonar.qualitygate.wait=true
  -Dsonar.qualitygate.timeout=300
```

La opción `qualitygate.wait=true` es la clave: hace que el job **espere el resultado** del Quality Gate y **falle** si no se aprueba, deteniendo el pipeline.

La configuración del proyecto está en [`sonar-project.properties`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/sonar-project.properties), en la raíz del repositorio. Ahí se indica la organización, el proyecto, las carpetas de código (`src`) y de pruebas (`test`) y la ruta del informe de cobertura que genera el job de pruebas. Para que no hubiera dos análisis compitiendo, se desactivó el *Automatic Analysis* en la página de SonarCloud y quedó solo el del pipeline.

**Lo que pasó:** en el primer Pull Request a main, SonarCloud reprobó el Quality Gate con una nota **E en seguridad** del código nuevo. La causa era el mismo problema de XSS que encontró Snyk (ver abajo). Después de corregirlo, el Quality Gate quedó **aprobado** con 0 problemas nuevos, 0 *security hotspots* y **98,8 % de cobertura** en el código nuevo.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2007%20SonarCloud%20Quality%20Gate%20aprobado.png?raw=true" alt="Evidencia 07">
  <br>
  <em>Evidencia 07 · SonarCloud Quality Gate aprobado</em>
</p>

<br>

## Snyk

Snyk se ejecuta en dos pasos, cada uno con su propio nivel de exigencia:

```yaml
- name: Snyk Code (análisis estático) - falla con severidad alta o superior
  run: snyk code test --severity-threshold=high

- name: Snyk Open Source (dependencias de producción) - falla con críticas
  run: snyk test --prod --severity-threshold=critical
```

1. **Snyk Code** revisa nuestro propio código buscando patrones inseguros, y detiene el pipeline ante cualquier problema **alto o crítico**.
2. **Snyk Open Source** revisa las librerías que usa el proyecto en producción (`--prod`) y lo detiene ante problemas **críticos**.

**Lo que pasó:** Snyk Code encontró al principio dos problemas altos en `src/`: una clave de API escrita directamente en el código y un **Cross-Site Scripting (XSS)** en `src/quality/insecure-1-object.ts`. La clave se movió a una variable de entorno, enviada en la cabecera `Authorization`. El XSS costó tres intentos, explicados en la [página 9](EP3-‐-09-Problemas-y-soluciones). La solución final fue responder en formato JSON en vez de HTML.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2008%20Snyk%20sin%20vulnerabilidades%20altas.png?raw=true" alt="Evidencia 08">
  <br>
  <em>Evidencia 08 · Snyk sin vulnerabilidades altas</em>
</p>

<br>

## Qué se corrigió en el código

La carpeta `src/quality` trae ejemplos de código con errores a propósito. Para que el pipeline pasara, se reescribieron de forma segura:

- **Inyección SQL:** las consultas ahora usan parámetros (`?`) en vez de pegar el texto del usuario dentro del SQL.
- **XSS:** la salida se escapa con la librería `escape-html` y la respuesta del servidor es JSON.
- **CSRF:** el token se compara con `timingSafeEqual`, que no revela información por el tiempo de respuesta.
- **Deserialización insegura:** el JSON recibido se valida antes de usarlo.
- **Contraseñas:** se guardan con `scrypt` y una sal aleatoria, nunca en texto plano.
- **Errores de calidad:** tipos coherentes y clases con una sola responsabilidad.

Felipe escribió 13 pruebas unitarias que comprueban cada una de estas correcciones.

---
Anterior: [4 · Build, pruebas y publicación](EP3-‐-04-Build-pruebas-y-publicacion) · [Inicio](Home) · Siguiente: [6 · GitHub Advanced Security](EP3-‐-06-GitHub-Advanced-Security)
