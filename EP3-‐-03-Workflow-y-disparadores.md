# EP3 · 3 · Workflow, disparadores y secretos

> **Realizado por:** Jose (estructura base, PR [#25](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/25)) y Felipe (jobs de seguridad, PR [#27](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/27))

## Dónde está el workflow

Ruta del archivo: **[`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml)**

GitHub Actions lee automáticamente todos los archivos `.yml` de la carpeta `.github/workflows`. Cada archivo es un workflow, y cada workflow tiene **jobs** (trabajos) formados por **steps** (pasos).

## Cuándo se ejecuta

```yaml
on:
  push:
    branches: [develop]
  pull_request:
    branches: [main, master]
  workflow_dispatch:
```

- **`push` a develop:** cada vez que se hace merge de una rama en develop, el pipeline corre completo y, si todo pasa, publica la imagen.
- **`pull_request` a main:** cuando se abre o actualiza un Pull Request hacia main, el pipeline revisa todo, incluidos SonarCloud y Dependency review, pero **no publica**. Es la revisión final antes de entregar.
- **`workflow_dispatch`:** permite ejecutarlo a mano con el botón *Run workflow*. No lo pide la pauta, pero sirve para pruebas.

Se incluyó `master` junto a `main` porque el repositorio original usaba ese nombre; en nuestra EP2 renombramos la rama a `main`.

## Dos detalles de configuración

**Permisos mínimos.** El workflow declara `permissions: contents: read`, es decir, por defecto solo puede leer el código. Únicamente el job de CodeQL pide un permiso extra para subir sus resultados a la pestaña de seguridad. Es el principio de **menor privilegio**: cada pieza tiene solo los permisos que necesita.

**Concurrencia.** Con `concurrency` y `cancel-in-progress: true`, si llega un cambio nuevo mientras el pipeline anterior todavía corre en la misma rama, el anterior se cancela. Así no se gastan minutos revisando una versión que ya quedó vieja. Por eso en el historial de Actions aparecen algunas ejecuciones canceladas.

## Cómo se ordenan los jobs

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    T["test"] --> DS["docker-scout"]
    T --> SC["sonarcloud<br/>(solo PR)"]
    TC["typecheck"]
    SN["snyk"]
    CQ["codeql"]
    DR["dependency-review<br/>(solo PR)"]
    SS["secret-scanning"]
    DS & SC & TC & SN & CQ & DR & SS --> P["publish<br/>(solo push a develop)"]
```

Los jobs sin flechas entre ellos corren **al mismo tiempo**, lo que acelera el pipeline. `docker-scout` y `sonarcloud` esperan a `test`: el primero porque revisa la imagen y el segundo porque usa el informe de cobertura que genera `test`. El job `publish` espera a **todos** los demás con `needs`.

## Secretos protegidos

El pipeline necesita claves para entrar a Docker Hub, SonarCloud y Snyk. **Ninguna está escrita en el código**: están guardadas como *Repository secrets* en **Settings, Secrets and variables, Actions**, y el workflow las usa así:

```yaml
username: ${{ secrets.DOCKERHUB_USERNAME }}
password: ${{ secrets.DOCKERHUB_TOKEN }}
```

GitHub muestra solo el nombre de cada secreto, nunca su valor, y lo oculta con asteriscos si aparece en los registros. Es una lección que aprendimos en la EP2, cuando SonarCloud encontró dos tokens escritos dentro del repositorio.

## Evidencias

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2002%20disparadores%20del%20workflow.png?raw=true" alt="Evidencia 02">
  <br>
  <em>Evidencia 02 · Disparadores del workflow</em>
</p>

<br>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2003%20secretos%20configurados%20en%20GitHub.png?raw=true" alt="Evidencia 03">
  <br>
  <em>Evidencia 03 · Secretos configurados en GitHub</em>
</p>

<br>

---
Anterior: [2 · Dockerfile multietapa](EP3-‐-02-Dockerfile-multietapa) · [Inicio](Home) · Siguiente: [4 · Build, pruebas y publicación](EP3-‐-04-Build-pruebas-y-publicacion)
