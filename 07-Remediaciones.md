# 7 · Remediaciones

> 👤 **Realizado por:** José y Felipe

La pauta pide **corregir al menos un problema** detectado por SonarCloud o Snyk. Hicimos una con cada herramienta, más las correcciones previas de octubre.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    S["☁️ SonarCloud<br/>tokens expuestos<br/>(Blocker)"] --> J["🔧 José<br/>PR #19"]
    K["🛡️ Snyk<br/>imagen node:14<br/>sin soporte"] --> F["🔧 Felipe<br/>PR #20"]
    Q["🔍 CodeQL<br/>inyección de código<br/>y contraseña en logs"] --> O["🔧 José<br/>octubre"]
```

## 🔑 Remediación de SonarCloud: tokens expuestos

> 👤 **José** · Pull Request [#19](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/19), aprobado por Felipe

**Problema:** SonarCloud marcó como *Blocker* dos tokens de GitHub escritos en `.npmrc` y `credentials.yml`.

**Corrección:**

```bash
git checkout -b fix/tokens-y-evidencias
git rm .npmrc credentials.yml
```

Además, ambos archivos se agregaron al `.gitignore`, para que no vuelvan a subirse por error.

**Resultado:** SonarCloud revisó el Pull Request y lo aprobó con **Quality Gate passed** y 0 problemas nuevos (captura J7, en la [página 5](05-SonarCloud)).

> ⚠️ **Borrar no basta:** los tokens siguen en el **historial de Git**. La corrección completa es que su dueño los **revoque** (los desactive) en GitHub, para que dejen de funcionar.

## 🐳 Remediación de Snyk: imagen de Docker

> 👤 **Felipe** · Pull Request #20, aprobado por José

**Problema:** el `Dockerfile` usaba `node:14-alpine3.16`, una imagen sin soporte, con 37 vulnerabilidades según Snyk.

**Corrección:** Felipe editó el archivo directamente desde la página de GitHub, en la rama `fix/dockerfile-snyk`:

```dockerfile
FROM node:24-alpine

WORKDIR /usr/src/app/

COPY . .

RUN npm version
```

<details>
<summary>🔎 <b>¿Qué cambió exactamente?</b> (clic para ver)</summary>

- **`node:14-alpine3.16` → `node:24-alpine`:** Node 24 es una versión con soporte vigente, y es la que Snyk recomendaba en la columna *Fixed in*.
- **`WORKDIR` se movió antes de `COPY`:** el archivo original copiaba el código **antes** de entrar a la carpeta de trabajo, así que esa carpeta quedaba vacía. Es como descargar las cajas de una mudanza en la vereda antes de entrar a la casa.

</details>

**Resultado:** después del merge, Felipe volvió a analizar con **Retest now** y las vulnerabilidades bajaron de **37 a solo 1**: la crítica y las 14 altas desaparecieron. La única que queda es de severidad baja, en la librería `zlib` (CVE-2026-4738), sin exploit conocido; se corrige con la versión 1.4 de zlib, que llegará cuando se vuelva a construir la imagen con una versión más nueva de `node:24-alpine`.

![Captura F6](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F06-snyk-dockerfile-despues.jpg?raw=true)
*Captura F6 - Vulnerabilidades del Dockerfile después de la remediación*

## 🗓️ Remediaciones previas (octubre)

> 👤 **José**

Antes de esta evaluación, en el mismo repositorio, José corrigió dos alertas de **CodeQL** y aceptó ocho Pull Requests de **Dependabot**:

- **Inyección de código** en `src/quality/insecure-1-object.ts`: el texto que escribía el usuario se pegaba dentro de una plantilla que luego se ejecutaba. Se corrigió entregando ese texto como variable, para que nunca se ejecute como código.
- **Contraseña en los registros** en `src/quality/insecure-2-object.ts`: el programa imprimía la contraseña en un mensaje de error. Se quitó del mensaje.
- **Dependabot:** se aceptaron los PRs #1 a #8, que actualizaron librerías como lodash, handlebars y minimatch.

> 💡 **Una lección de esas actualizaciones:** corrigieron las vulnerabilidades críticas, pero trajeron versiones con otros problemas menores. Actualizar también tiene riesgos, y por eso conviene hacerlo con pruebas.

---
⬅️ [6 · Snyk](06-Snyk) · 🏠 [Inicio](Home) · ➡️ [8 · Conclusiones](08-Conclusiones)
