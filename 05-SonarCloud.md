# 5 · SonarCloud

> 👤 **Realizado por:** Felipe (conexión y análisis) · José (remediación de los problemas Blocker)

## 🧩 Qué es

SonarCloud analiza el código **sin ejecutarlo** (análisis estático) y le pone notas de la **A** (excelente) a la **E** (muy mala) en tres aspectos:

- 🔒 **Seguridad:** fallas que un atacante podría aprovechar.
- ⚙️ **Confiabilidad:** errores que pueden hacer fallar el programa.
- 🧹 **Mantenibilidad:** qué tan ordenado y fácil de cambiar está el código.

## 🛠️ Paso a paso

1. Entrar a [sonarcloud.io](https://sonarcloud.io) con la cuenta de GitHub.
2. **+ → Analyze new project** → elegir la organización **AV-AUY1102-GRUPO-2**.
3. Dar acceso solo al repositorio **AUY1102-Pipeline-FG** y presionar **Set up**.
4. SonarCloud analizó el código en un par de minutos. Desde entonces, también **revisa cada Pull Request** y deja un comentario con su resultado.

## 📊 Resultados

![Captura F2](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F02-sonarcloud-overview.jpeg?raw=true)
*Captura F2 - Resumen del análisis de SonarCloud*

```
🔴 Seguridad         E   16 problemas
🟠 Confiabilidad     D    2 problemas
🟢 Mantenibilidad    A    1 problema
🟢 Duplicación       0,0 %
⚪ Cobertura         sin datos
```

**Interpretación:** el código está **ordenado y sin duplicados**, pero tiene **serios problemas de seguridad**. Un código puede estar bien escrito y aun así ser inseguro: por eso se miden por separado.

<details>
<summary>❓ <b>¿Por qué la cobertura aparece vacía y el Quality Gate dice "Not computed"?</b></summary>

- **Cobertura:** SonarCloud no ejecuta las pruebas. Necesitaría que el pipeline le envíe el informe que genera nuestro script `test:report` (página 2). Es una mejora pendiente.
- **Quality Gate "Not computed":** en el primer análisis, SonarCloud no tiene todavía "código nuevo" con el cual comparar. Su enfoque, llamado **Clean as You Code**, evalúa sobre todo el código nuevo de cada cambio. Por eso, en los Pull Requests siguientes sí apareció **Quality Gate passed**.

</details>

![Captura F3](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-F03-sonarcloud-issues.jpeg?raw=true)
*Captura F3 - Lista de problemas de seguridad*

Los dos problemas más graves, de nivel **Blocker**, eran **tokens de GitHub escritos en el código**: uno en `.npmrc` y otro en `credentials.yml`. Un token es como una contraseña: si queda en un repositorio público, cualquiera puede usarlo.

Otros problemas detectados:

- Los workflows instalan librerías con `npm install`, que no respeta las versiones exactas del `package-lock.json` y permite que las librerías ejecuten scripts propios.
- El `Dockerfile` copia todo el proyecto a la imagen con `COPY . .`, incluidos los archivos sensibles.
- El contenedor se ejecuta como usuario administrador (`root`).

## 🔧 Remediación de los Blocker (José)

José eliminó ambos tokens en el Pull Request [#19](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/19), aprobado por Felipe. El detalle está en [Remediaciones](07-Remediaciones).

![Captura J7](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J07-pr19-sonarcloud-aprobado.png?raw=true)
*Captura J7 - SonarCloud revisa el PR #19: Quality Gate passed, aprobado por Felipe*

> ✅ **Lo aprendido:** SonarCloud encontró los tokens que **Secret scanning no detectó**. Cada herramienta ve cosas distintas, y por eso se combinan.

---
⬅️ [4 · Advanced Security](04-GitHub-Advanced-Security) · 🏠 [Inicio](Home) · ➡️ [6 · Snyk](06-Snyk)
