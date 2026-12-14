# EFT · 4 · Calidad y seguridad

> **Realizado por:** Jose · SonarCloud en el Pull Request [#43](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/43)

## Parte 3 · Calidad y seguridad en el pipeline

### 3.1 SonarCloud en el Pull Request a main

El job **SonarCloud** analiza el código en cada Pull Request y usa el informe de cobertura de las pruebas. Está configurado con `sonar.qualitygate.wait=true`: el pipeline espera el resultado del Quality Gate, y si no se cumple, el job falla y el merge queda bloqueado. La captura muestra el Quality Gate aprobado en el PR #43, de la release 1.3.0 hacia main.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2012%20-%20SonarCloud%20aprobado%20en%20pull%20request%20a%20main.png?raw=true" alt="Evidencia 12">
  <br>
  <em>Evidencia 12 · SonarCloud aprobado en pull request a main</em>
</p>

En esa captura la cobertura del código nuevo aparece en 0.0%. No es un problema: esa release no agregó código nuevo en `src/`, solo cambió la versión, el CHANGELOG y archivos del pipeline, y SonarCloud mide la cobertura sobre el código fuente. Lo explicamos en las [observaciones](EFT-‐-08-Observaciones-y-cierre).

### 3.2 GitHub Advanced Security

GHAS cubre tres frentes dentro del pipeline:

- **GHAS - CodeQL** analiza el código TypeScript con las consultas `security-extended`. Si encuentra una alerta de severidad alta o crítica (CVSS 7.0 o más), el job falla.
- **GHAS - Dependency review** revisa las dependencias que un Pull Request agrega o cambia, y falla si alguna tiene una vulnerabilidad de severidad alta o superior.
- **GHAS - Secret scanning** busca con TruffleHog claves y tokens en el código y en todo el historial de commits.

A eso se suma la protección del propio repositorio: en *Settings, Advanced Security* están activados **Secret Protection** y **Push protection**. Con Push protection, GitHub rechaza un `git push` que contenga un secreto antes de que llegue al repositorio.

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/eft/Evidencia%2011%20-%20secret%20scanning%20y%20push%20protection%20activados.png?raw=true" alt="Evidencia 11">
  <br>
  <em>Evidencia 11 · Secret scanning y push protection activados</em>
</p>

### 3.3 Controles complementarios

**Snyk** revisa el código (falla con severidad alta o superior) y las dependencias de producción (falla con severidad crítica). **Docker Scout** revisa la imagen final: informa las vulnerabilidades críticas y altas, y falla si encuentra alguna crítica. **TypeScript (tsc)** verifica los tipos de todo el código.

### 3.4 Cómo se interrumpe el flujo

Hay dos barreras. La primera es el propio pipeline: si un control falla, los jobs que dependen de él no se ejecutan, y la publicación y el despliegue solo corren cuando todo lo anterior terminó bien. La segunda son los rulesets: los 8 controles son obligatorios en main y en develop, así que un Pull Request con un control en rojo no se puede integrar, aunque alguien lo apruebe.

<br>

---
Anterior: [3 · Integración continua con Docker](EFT-‐-03-Integracion-continua) · [Inicio](Home) · Siguiente: [5 · El pipeline falla y vuelve a pasar](EFT-‐-05-Falla-y-remediacion)
