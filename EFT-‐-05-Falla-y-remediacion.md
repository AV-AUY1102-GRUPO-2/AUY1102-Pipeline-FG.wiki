# EFT · 5 · El pipeline falla y vuelve a pasar

> **Realizado por:** Jose · Pull Request [#42](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/42)

## El pipeline falla, se corrige y vuelve a pasar

Esta sección muestra lo que faltó en la EP3: una evidencia de que el pipeline detiene un cambio con errores, se corrige y luego deja pasar el cambio.

En la rama `feature/despliegue-continuo`, el commit `8a2044e` (*test: introducir error intencional en isBiggerThan*) cambió a propósito la comparación `>` por `<` en `src/value-object/primitives/number-value-object.ts`. Así el método `isBiggerThan` respondía lo contrario de lo que debía. Al subir el commit, el PR #42 ejecutó el pipeline.

**Paso 1, el pipeline se detiene.** El job **Build + pruebas unitarias en contenedor** falló. Como SonarCloud y Docker Scout dependen de las pruebas, no se ejecutaron. El ruleset de develop bloqueó el merge del PR.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2013%20-%20pipeline%20detenido%20por%20prueba%20fallida.png?raw=true" alt="Evidencia 13">
  <br>
  <em>Evidencia 13 · Pipeline detenido por prueba fallida</em>
</p>

**Paso 2, el log muestra la causa.** En el log del job se ve qué pruebas fallaron y el resumen `Tests: 2 failed, 29 passed, 31 total`. Las dos pruebas que detectaron el error son justamente las que verifican `isBiggerThan`.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2013b%20-%20prueba%20unitaria%20fallida%20en%20el%20log.png?raw=true" alt="Evidencia 13b">
  <br>
  <em>Evidencia 13b · Prueba unitaria fallida en el log</em>
</p>

**Paso 3, la remediación.** El commit `e189044` (*fix: corregir comparacion en isBiggerThan*) devolvió la comparación a `>`. La pestaña Commits del PR muestra los tres commits en orden: la funcionalidad, el error y la corrección.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2014%20-%20commit%20de%20correccion.png?raw=true" alt="Evidencia 14">
  <br>
  <em>Evidencia 14 · Commit de correccion</em>
</p>

**Paso 4, el pipeline vuelve a pasar.** Con la corrección, todos los controles terminaron en verde y el merge se habilitó. El PR #42 se integró a develop.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2015%20-%20pipeline%20en%20verde%20tras%20la%20correccion.png?raw=true" alt="Evidencia 15">
  <br>
  <em>Evidencia 15 · Pipeline en verde tras la correccion</em>
</p>

El hotfix 1.3.1 de la Parte 4 es un segundo caso del mismo ciclo, pero con un error real: estaba en producción, las pruebas nuevas lo detectaron y la corrección pasó por todo el pipeline antes de volver a producción.

<br>

---
Anterior: [4 · Calidad y seguridad](EFT-‐-04-Calidad-y-seguridad) · [Inicio](Home) · Siguiente: [6 · Despliegue continuo](EFT-‐-06-Despliegue-continuo)
