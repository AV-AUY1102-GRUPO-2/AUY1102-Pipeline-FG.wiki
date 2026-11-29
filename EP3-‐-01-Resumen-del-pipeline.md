# EP3 · 1 · Resumen del pipeline

> **Realizado por:** Jose y Felipe · Entrega final en el Pull Request [#29](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/29) (develop hacia main)

## Qué pedía la evaluación

En la EP2 medimos la calidad y la seguridad del proyecto con herramientas separadas. En la EP3 el desafío fue **unir todo en un solo pipeline automático** con GitHub Actions, que se ejecuta solo cada vez que alguien sube un cambio. La pauta pedía:

1. Un **Dockerfile** para empaquetar la aplicación.
2. Un workflow de GitHub Actions que **construya la imagen**, ejecute las **pruebas unitarias dentro del contenedor** y **publique la imagen en Docker Hub** solo si las pruebas pasan.
3. Que el workflow se dispare con cada **push a develop** y con cada **Pull Request a main**.
4. **SonarCloud** y **Snyk** dentro del pipeline, en los Pull Requests a main.
5. **GitHub Advanced Security** para revisar dependencias y buscar secretos.
6. **Docker Scout** para revisar las vulnerabilidades de la imagen.
7. **Interrumpir el despliegue** si se encuentran problemas críticos de calidad o seguridad.
8. Entregar en el repositorio del grupo, indicando la ruta del workflow y con el repositorio público.

El workflow quedó en la ruta **[`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml)**.

## La idea en una imagen

Un pipeline funciona como la **línea de control de calidad de una fábrica**. Cada producto pasa por varias estaciones de inspección. Si una sola estación encuentra una falla grave, el producto no sale a la venta. En nuestro caso, el producto es la imagen de Docker y la "venta" es publicarla en Docker Hub.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A["Push a develop<br/>o PR a main"] --> B["Build de la imagen<br/>y pruebas unitarias<br/>dentro del contenedor"]
    A --> C["TypeScript (tsc)"]
    A --> D["Snyk<br/>código y dependencias"]
    A --> E["GHAS<br/>CodeQL, Dependency review<br/>y Secret scanning"]
    B --> F["Docker Scout<br/>vulnerabilidades de la imagen"]
    B --> G["SonarCloud<br/>Quality Gate"]
    B & C & D & E & F & G --> H{"¿Algún control<br/>falló?"}
    H -- "sí" --> I["Se detiene<br/>no se publica nada"]
    H -- "no, y es push a develop" --> J["Publicar en<br/>Docker Hub"]
```

## Los controles del pipeline

El workflow tiene **9 jobs**. Los primeros ocho son controles; el último solo se ejecuta si todos los anteriores terminaron bien.

1. **Build + pruebas unitarias en contenedor:** construye la imagen de pruebas y ejecuta Jest dentro de ella.
2. **TypeScript (tsc):** revisa que el código no tenga errores de tipos.
3. **Snyk:** analiza el código fuente (SAST) y las dependencias de producción.
4. **GHAS - CodeQL:** análisis de seguridad del código de GitHub.
5. **GHAS - Dependency review:** revisa si un Pull Request agrega librerías vulnerables.
6. **GHAS - Secret scanning:** busca contraseñas y tokens con TruffleHog.
7. **Docker Scout:** revisa las vulnerabilidades de la imagen final.
8. **SonarCloud:** calidad y seguridad del código con su Quality Gate.
9. **Publicar en Docker Hub:** sube la imagen `joseyovera/auy1102-pipeline`.

SonarCloud y Dependency review se ejecutan solo en los Pull Requests a main, tal como pide la pauta. En un push a develop aparecen en gris (omitidos), y eso es lo esperado.

## Cómo trabajamos

Igual que en la EP2, nadie trabajó directo en main. Cada tarea tuvo su rama, terminó en un Pull Request hacia develop y, al final, develop se integró a main con el PR #29.

```mermaid
%%{init: {"theme": "neutral", "gitGraph": {"mainBranchName": "main"}}}%%
gitGraph
    commit id: "EP2"
    branch develop
    commit id: "PR 24 limpieza (Jose)"
    commit id: "PR 25 Dockerfile y pipeline (Jose)"
    commit id: "PR 26 imagen segura (Jose)"
    commit id: "PR 27 Sonar Snyk GHAS (Felipe)"
    commit id: "PR 28 CodeQL SARIF (Felipe)"
    commit id: "PR 30 codigo corregido (Jose y Felipe)"
    commit id: "PR 31 a 35 ajustes (Jose y Felipe)"
    commit id: "PR 36 secret scanning (Jose)"
    checkout main
    merge develop id: "PR 29 entrega final"
```

## Quién hizo qué

**Jose** preparó la base: limpió el proyecto (lockfile, dependencias sin uso y una prueba inestable, PR #24), creó el Dockerfile multietapa y el pipeline base con las pruebas en contenedor, Docker Scout y la publicación en Docker Hub (PR #25), y aseguró la imagen final (PR #26). También corrigió el código vulnerable de `src/` (dentro del PR #30), ajustó la barrera de Docker Scout (PR #31 y #35), cerró la alerta de XSS de Snyk (PR #32 y #34) y agregó el secret scanning (PR #36). Además tomó las evidencias y redactó esta documentación.

**Felipe** integró SonarCloud, Snyk y GitHub Advanced Security al pipeline, con la configuración de `sonar-project.properties` (PR #27). Corrigió la lectura de los resultados de CodeQL (PR #28), escribió las pruebas unitarias del código corregido (PR #30), aplicó la librería escape-html para el XSS (PR #33), abrió el Pull Request final hacia main e hizo su merge (PR #29).

## Páginas de esta sección

1. **Resumen del pipeline** (esta página)
2. [Dockerfile multietapa](EP3-‐-02-Dockerfile-multietapa)
3. [Workflow, disparadores y secretos](EP3-‐-03-Workflow-y-disparadores)
4. [Build, pruebas en contenedor y publicación](EP3-‐-04-Build-pruebas-y-publicacion)
5. [SonarCloud y Snyk](EP3-‐-05-SonarCloud-y-Snyk)
6. [GitHub Advanced Security](EP3-‐-06-GitHub-Advanced-Security)
7. [Docker Scout](EP3-‐-07-Docker-Scout)
8. [Barrera de despliegue y entrega final](EP3-‐-08-Barrera-y-entrega-final)
9. [Problemas encontrados y soluciones](EP3-‐-09-Problemas-y-soluciones)

---
[Inicio](Home) · Siguiente: [2 · Dockerfile multietapa](EP3-‐-02-Dockerfile-multietapa)
