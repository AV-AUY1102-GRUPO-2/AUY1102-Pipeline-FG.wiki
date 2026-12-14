# EFT · 2 · Ramas y versionado

> **Realizado por:** Jose · Reglas en Settings, Rules, Rulesets

## Parte 1 · Estrategia de ramas y versionado

### 1.1 Las ramas que usamos

Trabajamos con Git Flow. El detalle completo de cada rama está en [BRANCHING.md](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/BRANCHING.md); aquí va el resumen.

**`main`** es producción y solo recibe código desde `release/*` o `hotfix/*`. **`develop`** es la rama de integración, donde se juntan las funcionalidades terminadas. Las ramas **`feature/*`** nacen desde develop y vuelven a develop. Las ramas **`release/*`** preparan una versión: nacen desde develop y terminan en main. Las ramas **`hotfix/*`** nacen desde main para corregir un error urgente, sin arrastrar trabajo que todavía no está listo, y vuelven a main.

Cada vez que main cambia, abrimos un Pull Request de main hacia develop (el *back-merge*), para que develop no se quede atrás. Lo hicimos dos veces: en el PR #44, después de la release, y en el PR #46, después del hotfix.

### 1.2 Protección de la rama main

La rama main está protegida con el ruleset `proteccion-main` (*Settings, Rules, Rulesets*). Nadie puede subir cambios directo: todo entra por Pull Request. El PR necesita **1 aprobación** de otra persona, y si llega un commit nuevo después de aprobar, la aprobación se descarta y hay que volver a revisar. Además deben pasar los 8 controles del pipeline:

- Build + pruebas unitarias en contenedor
- TypeScript (tsc)
- Snyk
- GHAS - CodeQL
- GHAS - Dependency review
- GHAS - Secret scanning
- Docker Scout
- SonarCloud

Tampoco se puede borrar la rama ni reescribir su historial con un *force push*.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2001%20-%20regla%20de%20proteccion%20de%20main.png?raw=true" alt="Evidencia 01">
  <br>
  <em>Evidencia 01 · Regla de proteccion de main</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2001b%20-%20regla%20de%20main%20aprobacion%20obligatoria.png?raw=true" alt="Evidencia 01b">
  <br>
  <em>Evidencia 01b · Regla de main aprobacion obligatoria</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2001c%20-%20regla%20de%20main%20controles%20obligatorios.png?raw=true" alt="Evidencia 01c">
  <br>
  <em>Evidencia 01c · Regla de main controles obligatorios</em>
</p>

### 1.3 Protección de la rama develop

La rama develop tiene el ruleset `proteccion-develop`. También exige Pull Request y los mismos 8 controles, pero no pide aprobación. La razón es que develop es la rama de trabajo diario del equipo: el pipeline ya garantiza que no entre código roto, y la revisión humana se exige al pasar a main, que es lo que llega al cliente.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2002%20-%20regla%20de%20proteccion%20de%20develop.png?raw=true" alt="Evidencia 02">
  <br>
  <em>Evidencia 02 · Regla de proteccion de develop</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2002b%20-%20regla%20de%20develop%20pull%20request%20obligatorio.png?raw=true" alt="Evidencia 02b">
  <br>
  <em>Evidencia 02b · Regla de develop pull request obligatorio</em>
</p>

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2002c%20-%20regla%20de%20develop%20controles%20obligatorios.png?raw=true" alt="Evidencia 02c">
  <br>
  <em>Evidencia 02c · Regla de develop controles obligatorios</em>
</p>

### 1.4 Versionado semántico

Usamos el formato **MAYOR.MENOR.PARCHE**. El número MAYOR sube cuando un cambio rompe la compatibilidad, el MENOR cuando se agrega una funcionalidad sin romper nada, y el PARCHE cuando se corrige un error sin agregar nada nuevo.

El proyecto venía en la versión 1.2.0. El despliegue continuo es una funcionalidad nueva que no rompe nada, por eso la release fue la **1.3.0**. La corrección posterior no agrega funcionalidad, solo arregla un error, por eso el hotfix fue la **1.3.1**. En cada caso el número se cambió en `package.json` con `npm version X.Y.Z --no-git-tag-version`, se registró en el [CHANGELOG.md](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/CHANGELOG.md) y se marcó con una etiqueta `vX.Y.Z` al publicar la Release.

### 1.5 Commits documentados

Los mensajes siguen la convención *Conventional Commits*: un prefijo con el tipo de cambio (`feat`, `fix`, `ci`, `docs`, `test`, `chore`), un título corto y un cuerpo que explica qué se hizo y por qué. Este es, por ejemplo, el commit del hotfix:

```
fix: corregir validacion invertida en DateValueObject

La condicion de checkDateIsValue estaba al reves: lanzaba error con las
fechas validas y dejaba pasar las invalidas. El error estaba en produccion
(v1.3.0) porque el archivo no tenia pruebas.

Se corrige la condicion, se agregan 3 pruebas unitarias (fecha valida, fecha
invalida y comparacion de fechas) y se sube la version a 1.3.1: es una
correccion sin funcionalidad nueva, por eso sube el numero PARCHE.
```

Los mensajes van sin tildes a propósito, porque en la terminal de Windows las tildes pueden guardarse con caracteres dañados.

### 1.6 El historial real de ramas

La captura muestra el historial con `git log --graph`. Se lee de abajo hacia arriba y se distinguen las cuatro etapas del ciclo:

1. La rama `feature/despliegue-continuo` trae tres commits: el del pipeline, el del error intencional y el de su corrección. Entra a develop con el PR #42.
2. La rama `release/1.3.0` sube la versión y entra a main con el PR #43, marcado con la etiqueta `v1.3.0`.
3. El PR #44 lleva main de vuelta a develop.
4. La rama `hotfix/1.3.1` nace desde main y vuelve a main con el PR #45, marcado con la etiqueta `v1.3.1`. El PR #46 sincroniza develop otra vez.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2008%20-%20grafico%20de%20ramas%20git%20flow.png?raw=true" alt="Evidencia 08">
  <br>
  <em>Evidencia 08 · Grafico de ramas git flow</em>
</p>

<br>

---
Anterior: [1 · Resumen del ciclo](EFT-‐-01-Resumen-del-ciclo) · [Inicio](Home) · Siguiente: [3 · Integración continua con Docker](EFT-‐-03-Integracion-continua)
