# EP3 · 8 · Barrera de despliegue y entrega final

> **Realizado por:** Jose y Felipe · Pull Request final [#29](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/29), abierto y fusionado por Felipe

## Qué pedía la pauta

**Interrumpir el despliegue** si se detectan problemas críticos de seguridad o de calidad, y entregar el trabajo en el repositorio del grupo, público y con la ruta del workflow indicada.

## La barrera funcionando de verdad

La mejor prueba de que la barrera funciona es que **la vimos actuar**. El 28 de noviembre, después de fusionar el PR #33 en develop, el pipeline se ejecutó (run #12) y **Snyk encontró todavía un XSS** en `src/quality/insecure-1-object.ts`.

El resultado fue:

- **Snyk en rojo:** falló al encontrar un problema alto.
- **Publicar en Docker Hub en gris:** el job se omitió y **no se publicó ninguna imagen**.
- Los demás controles siguieron en verde, porque cada uno revisa algo distinto.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2013%20pipeline%20bloquea%20el%20despliegue.png?raw=true" alt="Evidencia 13">
  <br>
  <em>Evidencia 13 · Pipeline bloquea el despliegue</em>
</p>

<br>

Es exactamente lo que pide la pauta: un problema de seguridad **detiene el despliegue de forma automática**, sin que nadie tenga que estar mirando. Después de corregir el XSS (PR #34), el pipeline volvió a pasar y la imagen se publicó.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A["PR 33 en develop"] --> B["Snyk encuentra XSS"]
    B --> C["Publicar: omitido<br/>no se despliega"]
    C --> D["PR 34: respuesta JSON"]
    D --> E["Todos los controles en verde"]
    E --> F["Imagen publicada<br/>en Docker Hub"]
```

## El Pull Request final hacia main

El PR #29 lleva todo el trabajo de develop a main. Como es un Pull Request a main, ejecuta **todos** los controles, incluidos SonarCloud y Dependency review, que no corren en develop. En la última ejecución (run #19) los **9 controles quedaron en verde**.

"Publicar en Docker Hub" aparece en gris también aquí, y es lo correcto: en un Pull Request el pipeline solo inspecciona; la publicación ocurre solamente con el push a develop.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2014%20PR%2029%20con%20todos%20los%20controles%20en%20verde.png?raw=true" alt="Evidencia 14">
  <br>
  <em>Evidencia 14 · PR 29 con todos los controles en verde</em>
</p>

<br>

Con todo aprobado, Felipe hizo el merge: **28 commits de develop entraron a main**.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2015%20PR%2029%20fusionado%20en%20main.png?raw=true" alt="Evidencia 15">
  <br>
  <em>Evidencia 15 · PR 29 fusionado en main</em>
</p>

<br>

## Entrega

- **Repositorio:** [AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG)
- **Ruta del workflow:** [`.github/workflows/ci.yml`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/.github/workflows/ci.yml)
- **Imagen publicada:** [joseyovera/auy1102-pipeline](https://hub.docker.com/r/joseyovera/auy1102-pipeline)
- **Visibilidad:** público.

El repositorio es un *fork* del repositorio público de Duoc UC. GitHub hace públicos automáticamente los forks de repositorios públicos y no permite cambiar su visibilidad; por eso el botón *Change visibility* aparece desactivado en la configuración, pero el repositorio ya tiene la etiqueta **Public**.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2016%20repositorio%20publico.png?raw=true" alt="Evidencia 16">
  <br>
  <em>Evidencia 16 · Repositorio publico</em>
</p>

<br>

---
Anterior: [7 · Docker Scout](EP3-‐-07-Docker-Scout) · [Inicio](Home) · Siguiente: [9 · Problemas y soluciones](EP3-‐-09-Problemas-y-soluciones)
