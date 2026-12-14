# EFT · 6 · Despliegue continuo

> **Realizado por:** Jose · Release 1.3.0 aprobada por Felipe en el Pull Request [#43](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/43)

## Parte 4 · Despliegue continuo

### 4.1 Entornos y política de aprobación

En *Settings, Environments* configuramos dos entornos:

- **`staging`** no tiene reglas. Recibe automáticamente cada push a develop que pasa todos los controles.
- **`produccion`** es el entorno de producción simulado. Exige que uno de los revisores (`joseyovera` o `Felipexsi`) apruebe manualmente cada despliegue. Además solo acepta despliegues que vengan de una etiqueta `v*`, así que no se puede desplegar a producción desde una rama cualquiera.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2016%20-%20entorno%20produccion%20con%20aprobacion%20obligatoria.png?raw=true" alt="Evidencia 16">
  <br>
  <em>Evidencia 16 · Entorno produccion con aprobacion obligatoria</em>
</p>

### 4.2 Release 1.3.0: revisión y aprobación

Desde develop se creó la rama `release/1.3.0`. En ella se subió la versión a 1.3.0 y se completó el CHANGELOG. El PR #43 hacia main pasó los 8 controles y quedó esperando la revisión obligatoria. Felipe lo revisó y lo aprobó, y recién entonces se pudo hacer el merge.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2004%20-%20pull%20request%20de%20release%20aprobado%20por%20Felipe.png?raw=true" alt="Evidencia 04">
  <br>
  <em>Evidencia 04 · Pull request de release aprobado por Felipe</em>
</p>

Después del merge se publicó la Release `v1.3.0` en GitHub, que crea la etiqueta de la versión. Esa etiqueta es la que activa el despliegue continuo.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2005%20-%20release%20v1%203%200%20publicada.png?raw=true" alt="Evidencia 05">
  <br>
  <em>Evidencia 05 · Release v1.3.0 publicada</em>
</p>

### 4.3 Pruebas de aceptación

La etiqueta ejecutó el pipeline (run #31). Primero se repitieron los controles, y luego el job **Pruebas de aceptación** construyó la imagen final (`runtime`) y ejecutó dentro de ella las pruebas de [`test/acceptance/acceptance.js`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/test/acceptance/acceptance.js). Las pruebas unitarias revisan piezas sueltas del código fuente. Las de aceptación, en cambio, revisan el paquete ya compilado, tal como lo recibiría un cliente. Son cinco:

1. la API pública expone las clases esperadas;
2. `StringValueObject` funciona;
3. `NumberValueObject` funciona;
4. `EnumValueObject` rechaza los valores inválidos;
5. `fetchData` exige la variable `API_KEY`.

Si alguna falla, el despliegue a producción no se ejecuta.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2018%20-%20pruebas%20de%20aceptacion%20aprobadas.png?raw=true" alt="Evidencia 18">
  <br>
  <em>Evidencia 18 · Pruebas de aceptacion aprobadas</em>
</p>

### 4.4 Aprobación manual y despliegue a producción

Con las pruebas de aceptación aprobadas, el job **Desplegar en producción** quedó detenido esperando revisión, porque el entorno `produccion` exige una aprobación.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2019%20-%20despliegue%20esperando%20aprobacion.png?raw=true" alt="Evidencia 19">
  <br>
  <em>Evidencia 19 · Despliegue esperando aprobacion</em>
</p>

Al aprobar el despliegue, el job publicó la imagen en Docker Hub con las etiquetas `1.3.0` y `latest`. Después la descargó y levantó el contenedor, lo que simula la puesta en producción. El run terminó en estado Success.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2020%20-%20despliegue%20a%20produccion%20exitoso.png?raw=true" alt="Evidencia 20">
  <br>
  <em>Evidencia 20 · Despliegue a produccion exitoso</em>
</p>

El log del job confirma la descarga de la imagen publicada, la ejecución del contenedor y el mensaje final `Versión 1.3.0 desplegada en el entorno produccion`.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2020b%20-%20log%20del%20despliegue%20en%20produccion.png?raw=true" alt="Evidencia 20b">
  <br>
  <em>Evidencia 20b · Log del despliegue en produccion</em>
</p>

<br>

---
Anterior: [5 · El pipeline falla y vuelve a pasar](EFT-‐-05-Falla-y-remediacion) · [Inicio](Home) · Siguiente: [7 · Hotfix 1.3.1](EFT-‐-07-Hotfix)
