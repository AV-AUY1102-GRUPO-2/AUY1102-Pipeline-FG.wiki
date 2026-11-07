# 3 · Análisis de seguridad con npm audit

> 👤 **Realizado por:** José · Pull Request [#13](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/13), revisado y aprobado por Felipe

## 🧩 Qué es npm audit

`npm audit` compara cada librería instalada con una **base de datos pública de vulnerabilidades conocidas**.

> 💡 **Analogía:** es como revisar los números de lote de los alimentos de tu despensa contra la lista oficial de productos retirados del mercado.

## 🛠️ Paso a paso

Se trabajó desde un **Codespace**, en la rama `feature/npm-audit`.

**1. Primera ejecución, todo el proyecto:**

```bash
npm audit
```

![Captura J4](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J04-npm-audit-total.png?raw=true)
*Captura J4 - npm audit sobre todas las dependencias*

Resultado: **85 vulnerabilidades** (28 altas, 46 moderadas y 11 bajas), sin críticas.

**2. Solo lo que llega al usuario final:**

```bash
npm audit --omit=dev
```

`--omit=dev` deja fuera las herramientas de desarrollo, como Jest o ESLint, que no viajan con el programa.

![Captura J5](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J05-npm-audit-produccion.png?raw=true)
*Captura J5 - npm audit solo sobre dependencias de producción*

Resultado: **solo 8** (5 altas y 3 moderadas). Las otras 77 están en herramientas de desarrollo.

**3. Configuración: tres comandos en `package.json`**

```json
"audit:all": "npm audit",
"audit:prod": "npm audit --omit=dev",
"audit:ci": "npm audit --omit=dev --audit-level=high"
```

`audit:ci` está pensado para un pipeline: **falla** solo si hay vulnerabilidades altas o críticas en producción, como un portero que solo detiene a quien trae algo realmente peligroso.

```bash
npm run audit:ci
echo $?
```

![Captura J6](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J06-npm-audit-ci.png?raw=true)
*Captura J6 - audit:ci termina con código de salida 1*

El código de salida fue **1**: un pipeline se habría detenido.

## 📊 Análisis

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A["85<br/>todas las dependencias"] --> B["8<br/>solo producción"]
    B --> C["origen: chokidar y cosmiconfig<br/>(declaradas pero sin uso)"]
```

- **El número depende del entorno.** En el notebook de José, `npm i` reportó 120; en el Codespace, 85; y GitHub (Dependabot) muestra alrededor de 28. Cada herramienta mira una parte distinta: npm revisa todo lo instalado y Dependabot solo el `package-lock.json`.
- **Las vulnerabilidades cambian aunque el código no cambie:** de un día a otro, GitHub pasó de 25 a 28 alertas porque se descubrieron fallas nuevas. Por eso la revisión debe ser **continua**.
- **Las 8 de producción** vienen de `chokidar` y `cosmiconfig`, dos librerías declaradas en el proyecto que **ningún archivo usa**. La mejor corrección sería eliminarlas.

> ⚠️ **Por qué no usamos `npm audit fix`:** en una prueba previa, ese comando subió las vulnerabilidades en vez de bajarlas y rompió una prueba, porque actualizó una librería a una versión "compatible" que cambió su comportamiento. Las actualizaciones automáticas deben ir acompañadas de pruebas.

---
⬅️ [2 · Script de pruebas](02-Script-de-pruebas) · 🏠 [Inicio](Home) · ➡️ [4 · Advanced Security](04-GitHub-Advanced-Security)
