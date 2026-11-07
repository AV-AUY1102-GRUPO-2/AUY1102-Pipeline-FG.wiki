# 4 · GitHub Advanced Security

> 👤 **Realizado por:** Felipe

## 🧩 Qué es

GitHub Advanced Security reúne herramientas que revisan el repositorio **automáticamente**, sin que nadie tenga que acordarse de hacerlo.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TB
    R["📦 Repositorio"] --> D["🔔 Dependabot<br/>librerías con vulnerabilidades"]
    R --> S["🔑 Secret scanning<br/>contraseñas y tokens en el código"]
    R --> C["🔍 Code scanning (CodeQL)<br/>código inseguro"]
```

> 💡 **Analogía:** es un sistema de alarmas para la casa. Un sensor detecta materiales vencidos (Dependabot), otro detecta llaves olvidadas en la puerta (Secret scanning) y otro revisa si la construcción es insegura (CodeQL).

## 🛠️ Paso a paso

En el repositorio: **Settings → Advanced Security**. Se activaron:

- ✅ **Private vulnerability reporting:** permite que otras personas reporten fallas de seguridad en privado.
- ✅ **Dependency graph:** arma el mapa de todas las librerías del proyecto. Dependabot lo necesita.
- ✅ **Dependabot alerts:** avisa cuando una librería tiene una vulnerabilidad conocida.
- ✅ **Dependabot security updates:** abre Pull Requests automáticos con la versión corregida.
- ✅ **Grouped security updates:** junta esas correcciones en un solo Pull Request.
- ✅ **Secret Protection** y **Push protection:** detectan secretos y bloquean un push que intente subir uno.

**Code scanning (CodeQL) no se modificó**, porque ya funcionaba mediante el archivo `.github/workflows/codeql.yml`, que analiza el código en cada push y en cada Pull Request. Por eso los PRs de este proyecto muestran los checks de CodeQL.

![Captura F1](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F01-advanced-security-config.jpeg?raw=true)
*Captura F1 - Configuración de GitHub Advanced Security*

## ✅ Resultados

- **Dependabot ya está trabajando:** después de activarlo, abrió Pull Requests automáticos (#14 a #18) para actualizar librerías como husky, babel o eslint-plugin-prettier.
- **Secret scanning:** no encontró secretos (0 alertas abiertas y 0 cerradas). Los tokens que sí encontró SonarCloud no fueron detectados por GitHub, lo que muestra que conviene usar más de una herramienta.

<details>
<summary>🤔 <b>¿Por qué no aceptamos los Pull Requests de Dependabot?</b> (clic para ver)</summary>

Varios de esos PRs son saltos de **versión mayor** (por ejemplo, husky de 8 a 9 o babel de 7 a 8). Según Semantic Versioning, un cambio mayor puede romper la compatibilidad. Además, los checks de lint y test del pipeline ya fallaban por usar Node 14, así que no había una forma automática de comprobar que esas actualizaciones no rompieran nada.

Se dejaron abiertos y documentados: aceptarlos a ciegas habría sido arriesgado. Es una muestra de que **la automatización necesita un pipeline confiable** para aprovecharse de verdad.

</details>

> ✅ **Lo aprendido:** la seguridad puede revisarse **en cada cambio y de forma continua**. Y conviene combinar herramientas: el token del archivo `.npmrc` lo detectó SonarCloud (página 5), no Secret scanning, que solo reconoce secretos con formatos conocidos.

---
⬅️ [3 · npm audit](03-npm-audit) · 🏠 [Inicio](Home) · ➡️ [5 · SonarCloud](05-SonarCloud)
