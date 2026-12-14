# AUY1102 · Ciclo de Vida del Software

**Integrantes:** Jose Yovera ([@joseyovera](https://github.com/joseyovera)) y Felipe ([@Felipexsi](https://github.com/Felipexsi)) · Duoc UC

Esta wiki documenta las tres evaluaciones del ramo sobre el mismo repositorio. La **EP2** midió la calidad y la seguridad del código, la **EP3** construyó un pipeline CI/CD completo y la **EFT** cierra el ciclo de vida con Git Flow, versionado semántico y despliegue continuo con aprobación.

## EFT · Ciclo de vida completo con despliegue continuo

Una estrategia de ramas Git Flow con main y develop protegidas, versionado semántico y un despliegue continuo que prueba la imagen final con pruebas de aceptación y solo llega a producción con una aprobación manual. Se demostró con un ciclo real: la release **1.3.0**, el hotfix **1.3.1** y un error intencional que el pipeline detuvo hasta que se corrigió.

**Ruta del workflow:** [`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml) · **Imagen:** [joseyovera/auy1102-pipeline](https://hub.docker.com/r/joseyovera/auy1102-pipeline/tags) · **Informe:** [README del repositorio](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG#readme)

1. [Resumen del ciclo](EFT-‐-01-Resumen-del-ciclo) · Jose y Felipe
2. [Ramas y versionado](EFT-‐-02-Ramas-y-versionado) · Jose
3. [Integración continua con Docker](EFT-‐-03-Integracion-continua) · Jose
4. [Calidad y seguridad](EFT-‐-04-Calidad-y-seguridad) · Jose
5. [El pipeline falla y vuelve a pasar](EFT-‐-05-Falla-y-remediacion) · Jose
6. [Despliegue continuo](EFT-‐-06-Despliegue-continuo) · Jose y Felipe
7. [Hotfix 1.3.1](EFT-‐-07-Hotfix) · Jose y Felipe
8. [Observaciones y cierre](EFT-‐-08-Observaciones-y-cierre) · Jose y Felipe

Empieza aquí: [EFT · 1 · Resumen del ciclo](EFT-‐-01-Resumen-del-ciclo)

---

## EP3 · Pipeline CI/CD con Docker y seguridad

Un workflow de GitHub Actions que construye la imagen de Docker, ejecuta las pruebas unitarias dentro del contenedor, revisa el código y la imagen con SonarCloud, Snyk, GitHub Advanced Security y Docker Scout, y publica en Docker Hub **solo si todos los controles pasan**.

**Ruta del workflow:** [`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml) · **Imagen:** [joseyovera/auy1102-pipeline](https://hub.docker.com/r/joseyovera/auy1102-pipeline) · **Informe:** [INFORME-EP3.md](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/INFORME-EP3.md)

1. [Resumen del pipeline](EP3-‐-01-Resumen-del-pipeline) · Jose y Felipe
2. [Dockerfile multietapa](EP3-‐-02-Dockerfile-multietapa) · Jose
3. [Workflow, disparadores y secretos](EP3-‐-03-Workflow-y-disparadores) · Jose y Felipe
4. [Build, pruebas en contenedor y publicación](EP3-‐-04-Build-pruebas-y-publicacion) · Jose
5. [SonarCloud y Snyk](EP3-‐-05-SonarCloud-y-Snyk) · Felipe y Jose
6. [GitHub Advanced Security](EP3-‐-06-GitHub-Advanced-Security) · Felipe y Jose
7. [Docker Scout](EP3-‐-07-Docker-Scout) · Jose
8. [Barrera de despliegue y entrega final](EP3-‐-08-Barrera-y-entrega-final) · Jose y Felipe
9. [Problemas encontrados y soluciones](EP3-‐-09-Problemas-y-soluciones) · Jose y Felipe

Empieza aquí: [EP3 · 1 · Resumen del pipeline](EP3-‐-01-Resumen-del-pipeline)

---

## EP2 · Calidad y seguridad del software



## 🏢 El caso: Integration Solutions

La empresa *Integration Solutions* desarrolla y despliega su software de forma manual: los lanzamientos son lentos y nadie revisa la calidad ni la seguridad de forma automática. Quiere migrar a GitHub para trabajar más rápido, más seguro y en equipo.

Nuestra tarea fue dar los **primeros pasos de esa automatización**: medir la calidad del código con pruebas unitarias y revisar su seguridad con varias herramientas, sobre un fork del repositorio [AUY1102-Pipeline](https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline).

> 💡 **La idea en una imagen:** antes, revisar el código era como inspeccionar un edificio a ojo. Ahora instalamos **sensores automáticos** que revisan cada cambio apenas llega.

## 🗺️ El recorrido completo

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A["🍴 Fork del<br/>repositorio"] --> B["🧪 Parte 1<br/>Script de pruebas<br/>y cobertura"]
    B --> C["🛡️ Parte 2<br/>Análisis de<br/>seguridad"]
    C --> D["🔧 Remediaciones"]
    D --> E["📘 Parte 3<br/>Documentación"]
    C --- C1["npm audit"]
    C --- C2["GitHub Advanced<br/>Security"]
    C --- C3["SonarCloud"]
    C --- C4["Snyk"]
```

## 📑 Índice

| | Página | Parte de la pauta | Realizado por |
|---|---|---|---|
| 1 | [Preparación del entorno](01-Preparacion) | Parte 1 | 👤 Felipe y 👤 José |
| 2 | [Script de pruebas y cobertura](02-Script-de-pruebas) | Parte 1 | 👤 José |
| 3 | [npm audit](03-npm-audit) | Parte 2 | 👤 José |
| 4 | [GitHub Advanced Security](04-GitHub-Advanced-Security) | Parte 2 | 👤 Felipe |
| 5 | [SonarCloud](05-SonarCloud) | Parte 2 | 👤 Felipe |
| 6 | [Snyk](06-Snyk) | Parte 2 | 👤 Felipe |
| 7 | [Remediaciones](07-Remediaciones) | Parte 2 | 👤 José y 👤 Felipe |
| 8 | [Conclusiones](08-Conclusiones) | Parte 3 | 👤 José y 👤 Felipe |
| 📖 | [Glosario](Glosario) | Referencia | |

## 🤝 Cómo trabajamos en equipo

Nadie trabajó directo en `master`. Cada tarea tuvo su propia rama, terminó en un Pull Request y **el otro integrante la revisó y aprobó** antes del merge. Así el historial de GitHub muestra quién hizo cada cosa.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#6e7781", "git1": "#8c959f", "git2": "#8c959f", "git3": "#8c959f", "git4": "#8c959f", "gitBranchLabel0": "#ffffff", "gitBranchLabel1": "#ffffff", "gitBranchLabel2": "#ffffff", "gitBranchLabel3": "#ffffff", "gitBranchLabel4": "#ffffff", "commitLabelBackground": "#f6f8fa"}, "gitGraph": {"mainBranchName": "master"}}}%%
gitGraph
    commit id: "fork"
    branch feature/test-report
    commit id: "script (José)"
    checkout master
    merge feature/test-report id: "PR #12 ✔ Felipe"
    branch feature/npm-audit
    commit id: "audit (José)"
    checkout master
    merge feature/npm-audit id: "PR #13 ✔ Felipe"
    branch fix/tokens-y-evidencias
    commit id: "tokens (José)"
    checkout master
    merge fix/tokens-y-evidencias id: "PR #19 ✔ Felipe"
    branch fix/dockerfile-snyk
    commit id: "Dockerfile (Felipe)"
    checkout master
    merge fix/dockerfile-snyk id: "PR #20 ✔ José"
```

<details>
<summary>📌 <b>Las reglas que seguimos</b> (clic para ver)</summary>

1. Una tarea, una rama: `feature/...` para algo nuevo y `fix/...` para una corrección.
2. Antes de empezar, actualizar `master` con `git pull origin master`.
3. Cada rama termina en un Pull Request, con el compañero (y la profesora) como revisores.
4. Después del merge, la rama se borra.
5. Las evidencias se guardan en la carpeta [`evidencias/`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/tree/main/evidencias): las de José empiezan con **J** y las de Felipe con **F**.

</details>

➡️ **Empieza aquí:** [1 · Preparación del entorno](01-Preparacion)
