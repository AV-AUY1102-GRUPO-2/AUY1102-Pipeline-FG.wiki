# EFT · 7 · Hotfix 1.3.1

> **Realizado por:** Jose · Aprobado por Felipe en el Pull Request [#45](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/45)

## Hotfix 1.3.1: corrección urgente en producción

Con la versión 1.3.0 en producción encontramos un error real en `src/value-object/primitives/date-value-object.ts`. La condición que valida las fechas estaba invertida (`!Number.isNaN(...)`): rechazaba las fechas válidas y aceptaba las inválidas. Había llegado a producción porque ese archivo casi no tenía pruebas (6.66% de cobertura).

Como el error estaba en producción, la corrección se hizo en una rama `hotfix/1.3.1` creada **desde main**. Esa rama incluye la condición corregida, tres pruebas unitarias nuevas (`checkDateIsValid.test.ts`), la versión 1.3.1 en `package.json` y la entrada en el CHANGELOG. Antes de corregir, las tres pruebas fallaban. Con la corrección pasan todas.

El PR #45 hacia main pasó los 8 controles, pero el merge quedó bloqueado mientras faltaba la revisión obligatoria. Esto demuestra que, aunque el código esté correcto, nadie puede llevarlo a producción sin que otra persona lo revise.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2017%20-%20pull%20request%20bloqueado%20sin%20aprobacion.png?raw=true" alt="Evidencia 17">
  <br>
  <em>Evidencia 17 · Pull request bloqueado sin aprobacion</em>
</p>

Felipe revisó y aprobó el PR, y con eso se habilitó el merge.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2006%20-%20pull%20request%20de%20hotfix%20aprobado%20por%20Felipe.png?raw=true" alt="Evidencia 06">
  <br>
  <em>Evidencia 06 · Pull request de hotfix aprobado por Felipe</em>
</p>

Se publicó la Release `v1.3.1`.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2007%20-%20release%20v1%203%201%20publicada.png?raw=true" alt="Evidencia 07">
  <br>
  <em>Evidencia 07 · Release v1.3.1 publicada</em>
</p>

La etiqueta ejecutó el mismo flujo que la release (run #35): controles, pruebas de aceptación, aprobación manual y despliegue. La imagen `1.3.1` quedó en producción y `latest` pasó a apuntar a ella. Por último, el PR #46 llevó la corrección de main a develop.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2020c%20-%20despliegue%20del%20hotfix%201%203%201%20en%20produccion.png?raw=true" alt="Evidencia 20c">
  <br>
  <em>Evidencia 20c · Despliegue del hotfix 1.3.1 en produccion</em>
</p>

<br>

---
Anterior: [6 · Despliegue continuo](EFT-‐-06-Despliegue-continuo) · [Inicio](Home) · Siguiente: [8 · Observaciones y cierre](EFT-‐-08-Observaciones-y-cierre)
