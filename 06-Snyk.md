# 6 · Snyk

> 👤 **Realizado por:** Felipe

## 🧩 Qué es

Snyk busca **vulnerabilidades conocidas** en las librerías del proyecto y en la **imagen de Docker**.

> 💡 **Analogía:** si SonarCloud revisa cómo está construida la casa, Snyk revisa si los **materiales** que se usaron tienen fallas de fábrica conocidas.

## 🛠️ Paso a paso

1. Entrar a [snyk.io](https://snyk.io) con la cuenta de GitHub.
2. **Add projects → GitHub**, dando acceso **solo** al repositorio AUY1102-Pipeline-FG.
3. Snyk creó dos proyectos: uno para el **Dockerfile** y otro para el **package.json**.

![Captura F4](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F04-snyk-proyectos.png?raw=true)
*Captura F4 - Proyectos importados en Snyk*

## 📊 Resultados

**Dockerfile:** Snyk encontró 🔧 COMPLETAR **[N] vulnerabilidades** ([C] críticas, [H] altas, [M] medias y [L] bajas). Casi todas vienen de la imagen base `node:14-alpine3.16`: Node 14 dejó de recibir actualizaciones de seguridad en 2023, y el propio Snyk advierte que Alpine 3.16 ya no tiene soporte.

![Captura F5](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F05-snyk-dockerfile-antes.png?raw=true)
*Captura F5 - Vulnerabilidades del Dockerfile antes de la remediación*

**package.json:** Snyk revisa solo las dependencias de producción. Sus problemas vienen de `chokidar` y `cosmiconfig`, las mismas librerías sin uso que encontró npm audit (página 3).

> ⚠️ **Ojo con los mensajes:** Snyk puede decir *"the base image is up to date"*. Eso solo significa que no hay una versión más nueva **de esa misma etiqueta**, no que sea segura: es como tener la última edición de un mapa de 1990.

La solución que propone Snyk, en la columna *Fixed in*, es usar una versión más nueva de Node. Felipe la aplicó: está en [Remediaciones](07-Remediaciones).

---
⬅️ [5 · SonarCloud](05-SonarCloud) · 🏠 [Inicio](Home) · ➡️ [7 · Remediaciones](07-Remediaciones)
