# EP3 · 7 · Docker Scout

> **Realizado por:** Jose · Pull Requests [#25](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/25), [#26](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/26), [#31](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/31) y [#35](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/35)

## Qué pedía la pauta

Usar **Docker Scout** para revisar las vulnerabilidades de la imagen de Docker.

## Qué hace Docker Scout

Snyk, CodeQL y SonarCloud revisan **nuestro código**. Docker Scout revisa **la caja completa**: el sistema operativo Alpine, Node.js y cada librería que va dentro de la imagen final. Las compara con bases de datos de vulnerabilidades conocidas (CVE).

Es como revisar no solo la comida de un plato, sino también el plato, los cubiertos y la bandeja en que se sirve.

## Cómo está en el pipeline

El job construye la etapa `runtime`, **sin publicarla**, y la analiza en dos pasos:

```yaml
- name: Docker Scout - informe de CVEs críticas y altas
  uses: docker/scout-action@v1
  with:
    command: cves
    only-severities: critical,high
    exit-code: false

- name: Docker Scout - barrera, falla solo con CVEs críticas
  uses: docker/scout-action@v1
  with:
    command: cves
    only-severities: critical
    exit-code: true
```

1. **Informe:** muestra las vulnerabilidades críticas y altas, pero no detiene nada (`exit-code: false`).
2. **Barrera:** mira solo las **críticas** y, si encuentra alguna, falla (`exit-code: true`) y detiene la publicación.

Ambos pasos tienen `write-comment: false`, por la razón explicada en la [página 9](EP3-‐-09-Problemas-y-soluciones).

## De 12 vulnerabilidades a 0 críticas

**Antes:** el primer análisis de la imagen encontró **12 vulnerabilidades**. Estaban en paquetes del sistema Alpine (como zlib, openssl y musl) y en **npm, corepack y yarn**, herramientas que vienen incluidas en la imagen oficial de Node pero que no se necesitan para ejecutar el programa.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2011%20docker%20scout%20antes%2012%20vulnerabilidades.png?raw=true" alt="Evidencia 11">
  <br>
  <em>Evidencia 11 · Docker scout antes 12 vulnerabilidades</em>
</p>

<br>

**La corrección (PR #26):** se agregó `apk upgrade` para actualizar Alpine y se eliminaron npm, corepack y yarn de la imagen final. Así quedó **1 sola vulnerabilidad alta**, en la librería del sistema **musl**, que todavía no tiene una versión corregida publicada para Alpine.

**La decisión (PR #31):** no podíamos corregir musl, porque el parche aún no existe. Bloquear el pipeline por eso habría detenido todo el trabajo sin ninguna forma de avanzar. Por eso separamos el control en dos pasos: las **altas se informan** para tenerlas a la vista, y solo las **críticas bloquean**. Cuando Alpine publique la versión corregida de musl, basta con volver a construir la imagen para que desaparezca.

**Después:** 0 críticas, 1 alta (musl), 0 medias y 0 bajas, en una imagen de 66 MB con 27 paquetes.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2012%20docker%20scout%20despues%20sin%20criticas.png?raw=true" alt="Evidencia 12">
  <br>
  <em>Evidencia 12 · Docker scout despues sin criticas</em>
</p>

<br>

En la captura se ven los dos bloques: el primero es el informe (critical 0, high 1) y el segundo es la barrera, que solo mira las críticas (critical 0) y por eso deja pasar la imagen.

---
Anterior: [6 · GitHub Advanced Security](EP3-‐-06-GitHub-Advanced-Security) · [Inicio](Home) · Siguiente: [8 · Barrera y entrega final](EP3-‐-08-Barrera-y-entrega-final)
