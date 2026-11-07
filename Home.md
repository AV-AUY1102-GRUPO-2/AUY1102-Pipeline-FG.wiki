# 🚀 EP2 · Calidad y seguridad del software

![Asignatura](https://img.shields.io/badge/AUY1102-Ciclo_de_Vida_del_Software-1f6feb)
![Versión](https://img.shields.io/badge/versi%C3%B3n-1.2.0-2ea44f)
![Jest](https://img.shields.io/badge/Jest-pruebas_unitarias-C21325?logo=jest&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-an%C3%A1lisis_est%C3%A1tico-F3702A?logo=sonarcloud&logoColor=white)
![Snyk](https://img.shields.io/badge/Snyk-vulnerabilidades-4C4A73?logo=snyk&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Advanced_Security-181717?logo=github&logoColor=white)

**Integrantes:** José Yovera ([@joseyovera](https://github.com/joseyovera)) y Felipe ([@Felipexsi](https://github.com/Felipexsi)) · Duoc UC · Evaluación Parcial 2

## 🏢 El caso: Integration Solutions

La empresa *Integration Solutions* desarrolla y despliega su software de forma manual: los lanzamientos son lentos y nadie revisa la calidad ni la seguridad de forma automática. Quiere migrar a GitHub para trabajar más rápido, más seguro y en equipo.

Nuestra tarea fue dar los **primeros pasos de esa automatización**: medir la calidad del código con pruebas unitarias y revisar su seguridad con varias herramientas, sobre un fork del repositorio [AUY1102-Pipeline](https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline).

> 💡 **La idea en una imagen:** antes, revisar el código era como inspeccionar un edificio a ojo. Ahora instalamos **sensores automáticos** que revisan cada cambio apenas llega.

## 🗺️ El recorrido completo

```mermaid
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
%%{init: {"gitGraph": {"mainBranchName": "master"}}}%%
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
    merge fix/dockerfile-snyk id: "PR ✔ José"
```

<details>
<summary>📌 <b>Las reglas que seguimos</b> (clic para ver)</summary>

1. Una tarea, una rama: `feature/...` para algo nuevo y `fix/...` para una corrección.
2. Antes de empezar, actualizar `master` con `git pull origin master`.
3. Cada rama termina en un Pull Request, con el compañero (y la profesora) como revisores.
4. Después del merge, la rama se borra.
5. Las evidencias se guardan en la carpeta [`evidencias/`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/tree/master/evidencias): las de José empiezan con **J** y las de Felipe con **F**.

</details>

➡️ **Empieza aquí:** [1 · Preparación del entorno](01-Preparacion)
