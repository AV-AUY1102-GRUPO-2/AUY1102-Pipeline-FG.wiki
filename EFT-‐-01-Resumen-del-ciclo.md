# EFT · 1 · Resumen del ciclo

> **Realizado por:** Jose y Felipe

**Ruta del workflow:** [`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml) · **Imagen:** [joseyovera/auy1102-pipeline](https://hub.docker.com/r/joseyovera/auy1102-pipeline/tags) · **Informe completo:** [README del repositorio](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG#readme)

## Introducción

En la EP3 construimos un pipeline de integración continua. En cada cambio construía la imagen de Docker, ejecutaba las pruebas dentro del contenedor y revisaba el código con SonarCloud, Snyk, GitHub Advanced Security y Docker Scout. En esta evaluación final completamos el ciclo de vida del software:

- una estrategia de ramas con Git Flow, ramas protegidas y versionado semántico;
- un despliegue continuo con pruebas de aceptación sobre la imagen final;
- un entorno de producción que solo recibe una versión cuando una persona la aprueba.

Para demostrarlo no usamos ejemplos aislados: hicimos un ciclo real completo sobre este repositorio. Una funcionalidad nueva entró a develop desde una rama feature. Se preparó y desplegó la versión 1.3.0 desde una rama release. Después se encontró un error en producción y se corrigió con una rama hotfix, que generó la versión 1.3.1. En el camino también provocamos a propósito una falla en las pruebas: el pipeline bloqueó el cambio, lo corregimos y volvió a pasar. Esa demostración tiene su propia sección más abajo.

## Recorrido general del ciclo

El diagrama muestra el camino que recorre un cambio desde que se escribe hasta que llega a producción. Cada flecha que entra a develop o a main pasa por un Pull Request con los 8 controles del pipeline en verde. Las que entran a main necesitan, además, la aprobación de otro integrante.

```mermaid
flowchart LR
    F["feature/despliegue-continuo"] -->|"PR #42 + 8 controles"| D["develop"]
    D -->|"push"| S["staging<br>Docker Hub: develop"]
    D --> R["release/1.3.0"]
    R -->|"PR #43 + aprobación"| M["main"]
    M -->|"tag v1.3.0"| A["Pruebas de aceptación"]
    A --> P["Aprobación manual"]
    P --> PR["produccion<br>Docker Hub: 1.3.0 y latest"]
    M --> H["hotfix/1.3.1"]
    H -->|"PR #45 + aprobación"| M
    M -->|"PR #44 y #46<br>back-merge"| D
```

Según el evento que ocurre en el repositorio, el mismo workflow hace cosas distintas:

- **Pull Request hacia develop o hacia main:** corre todos los controles de calidad y seguridad. Si alguno falla, el merge queda bloqueado.
- **Push a develop**, que ocurre al hacer merge de un PR: corre los controles y, si todos pasan, publica la imagen en el entorno staging con la etiqueta `develop`.
- **Etiqueta de versión `vX.Y.Z`**, que se crea al publicar una Release: corre los controles, ejecuta las pruebas de aceptación sobre la imagen final y espera la aprobación manual. Recién con esa aprobación publica la versión en producción con las etiquetas `X.Y.Z` y `latest`.

## Roles del equipo

**Jose Yovera** implementó los cambios del EFT: la configuración de rulesets y entornos, el workflow de despliegue continuo, las pruebas de aceptación, la release, el hotfix, la documentación y las evidencias.

**Felipe** actuó como revisor obligatorio. Revisó y aprobó el PR #43 de la release 1.3.0 y el PR #45 del hotfix 1.3.1 hacia main. Además figura como revisor del entorno `produccion`. Su aprobación demuestra que la política de revisión funciona: el autor de un cambio no puede aprobar su propio Pull Request hacia main.

<br>

---
[Inicio](Home) · Siguiente: [2 · Ramas y versionado](EFT-‐-02-Ramas-y-versionado)
