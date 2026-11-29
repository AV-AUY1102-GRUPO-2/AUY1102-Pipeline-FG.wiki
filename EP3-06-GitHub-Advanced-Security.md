# EP3 · 6 · GitHub Advanced Security

> **Realizado por:** Felipe (CodeQL y Dependency review, PR [#27](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/27) y [#28](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/28)) y Jose (Secret scanning, PR [#36](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/36))

## Qué pedía la pauta

Un workflow de **GitHub Advanced Security (GHAS)** para el **análisis de dependencias** y el **escaneo de secretos**. Lo integramos como tres jobs dentro del mismo pipeline, para que también puedan detener el despliegue.

## 1. CodeQL: análisis del código

CodeQL es el analizador de seguridad de GitHub. Revisa el código TypeScript con el conjunto de reglas `security-extended`, más estricto que el normal, y sube sus resultados a la pestaña *Security* del repositorio.

Por sí solo, CodeQL informa pero no detiene nada. Por eso Felipe agregó un paso que **lee el archivo de resultados (SARIF)** y cuenta las alertas con puntaje de severidad **7.0 o más** (altas y críticas). Si encuentra alguna, el job falla:

```bash
echo "Alertas CodeQL altas/críticas: $COUNT"
if [ "$COUNT" -gt 0 ]; then
  echo "::error::CodeQL encontró $COUNT alerta(s) de severidad alta o crítica"
  exit 1
fi
```

En el PR #28 se corrigió este paso para que leyera **cualquier** archivo `.sarif` de la carpeta de resultados, porque el nombre del archivo no era el que esperábamos.

El workflow `codeql.yml` que traía el repositorio original se eliminó, porque ahora CodeQL vive dentro de `ci.yml` y no tenía sentido ejecutarlo dos veces.

## 2. Dependency review: análisis de dependencias

Se ejecuta en los Pull Requests a main y compara las librerías del PR con las de main. Si el cambio **agrega una librería con vulnerabilidades altas o críticas**, el job falla (`fail-on-severity: high`). Además revisa que las licencias de las librerías sean compatibles.

Es como un **guardia en la entrada** que revisa a cada persona nueva que quiere entrar al edificio, en lugar de revisar todo el edificio cada vez.

**Resultado en el PR #29:** 0 paquetes vulnerables, 0 licencias incompatibles y 0 licencias desconocidas.

![Evidencia 8](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%208%20CodeQL%20y%20Dependency%20review.png?raw=true)
*Evidencia 8 · CodeQL y Dependency review*

El aviso de **OpenSSF Scorecard** que aparece en el resumen no es una vulnerabilidad. Es una nota informativa sobre las prácticas de mantenimiento de algunas librerías externas, por ejemplo si sus autores usan revisión de código, y no bloquea el pipeline.

## 3. Secret scanning: búsqueda de secretos

Este control **faltaba** cuando revisamos el pipeline contra la pauta, y se agregó en el PR #36 con **TruffleHog**, una herramienta gratuita que busca contraseñas, tokens y claves en el código **y en el historial de commits**.

```yaml
secret-scanning:
  name: GHAS - Secret scanning
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    - name: TruffleHog - buscar secretos en el código y el historial
      uses: trufflesecurity/trufflehog@main
      with:
        extra_args: --results=verified,unknown
```

- `fetch-depth: 0` descarga el historial completo, porque un secreto puede seguir ahí aunque se haya borrado del código actual.
- `--results=verified,unknown` hace fallar el job con secretos **confirmados como reales** o que no se pudieron comprobar. Ignora los ejemplos falsos, que no sirven para nada.

TruffleHog funciona como un **perro detector en un aeropuerto**: revisa todas las maletas, incluso las que ya pasaron antes.

Elegimos TruffleHog porque Gitleaks, la otra opción conocida, exige una licencia cuando el repositorio pertenece a una organización, como el nuestro. El job `publish` también depende de este control.

**Resultado:** `verified_secrets: 0` y `unverified_secrets: 0`.

![Evidencia 9](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%209%20secret%20scanning%20sin%20secretos.png?raw=true)
*Evidencia 9 · Secret scanning sin secretos*

---
Anterior: [5 · SonarCloud y Snyk](EP3-05-SonarCloud-y-Snyk) · [Inicio](Home) · Siguiente: [7 · Docker Scout](EP3-07-Docker-Scout)
