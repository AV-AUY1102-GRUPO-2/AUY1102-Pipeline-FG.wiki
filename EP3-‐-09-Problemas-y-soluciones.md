# EP3 · 9 · Problemas encontrados y soluciones

> **Realizado por:** Jose y Felipe

Un pipeline casi nunca funciona a la primera. Esta página reúne los problemas reales que aparecieron y cómo los resolvimos, porque fue la parte donde más aprendimos.

## 1. El lockfile desincronizado

**Problema:** `npm ci` fallaba, porque `package-lock.json` no coincidía con `package.json`. Además había dos librerías que nadie usaba, `chokidar` y `cosmiconfig`.

**Solución (Jose, PR #24):** se sincronizó el lockfile y se desinstalaron las librerías sin uso. `npm ci` es más estricto que `npm install` a propósito: en un pipeline queremos exactamente las mismas versiones cada vez.

## 2. Una prueba que fallaba al azar

**Problema:** la prueba `differentTo` creaba dos nombres aleatorios y comprobaba que fueran distintos. A veces el generador entregaba el mismo nombre dos veces y la prueba fallaba sin que el código tuviera ningún error. Una prueba así es peligrosa en un pipeline, porque puede bloquear un despliegue sin motivo.

**Solución (Jose, PR #24):** el segundo nombre se construye a partir del primero, agregándole `-distinto`, así que nunca pueden coincidir.

## 3. Docker Scout y la vulnerabilidad sin parche

**Problema:** Docker Scout encontró 12 vulnerabilidades en la imagen. Después de corregirlas quedó 1 alta en musl, que todavía no tiene versión corregida.

**Solución (Jose, PR #26 y #31):** se limpió la imagen y la barrera quedó en críticas, informando las altas. El detalle está en la [página 7](EP3-‐-07-Docker-Scout).

## 4. CodeQL no encontraba su archivo de resultados

**Problema:** el paso que cuenta las alertas de CodeQL buscaba un archivo con un nombre fijo, pero CodeQL lo guardaba con otro nombre, y el paso fallaba.

**Solución (Felipe, PR #28):** leer todos los archivos con `sarif-results/*.sarif`, sin depender del nombre exacto.

## 5. El XSS que Snyk seguía marcando

Este fue el problema más largo, y muestra cómo piensa una herramienta automática.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TB
    A["Intento 1: función propia<br/>escapeHtml"] -->|"Snyk no la reconoce<br/>como protección"| B["Sigue el XSS"]
    B --> C["Intento 2: librería escape-html<br/>(PR 32 y PR 33)"]
    C -->|"el dato igual termina<br/>en una página HTML"| D["Sigue el XSS"]
    D --> E["Intento 3: responder JSON<br/>(PR 34)"]
    E --> F["Snyk y SonarCloud<br/>en verde"]
```

**Problema:** el código recibía un nombre de usuario y lo devolvía dentro de una página HTML. Si alguien escribía `<script>` en vez de un nombre, el navegador podía ejecutarlo.

1. **Intento 1:** se escribió una función propia para escapar el texto. Funcionaba, pero Snyk no la reconoce como protección, porque no conoce funciones caseras.
2. **Intento 2:** se usó la librería conocida `escape-html`. Jose (PR #32) y Felipe (PR #33) hicieron el mismo cambio casi al mismo tiempo, y quedaron fusionados los dos. Snyk **igual** siguió marcando el XSS, porque el dato del usuario seguía terminando en una respuesta HTML.
3. **Intento 3 (Jose, PR #34):** la función responde con `res.json(...)` en vez de HTML. Un navegador nunca ejecuta como código el contenido de un JSON. Es como entregar el nombre dentro de un sobre cerrado en vez de pegarlo en un cartel. Se actualizaron las pruebas y Snyk quedó en verde. SonarCloud, que reprobaba por este mismo problema, también quedó aprobado.

**Lección:** no basta con que el código sea seguro; también hay que escribirlo de una forma que las herramientas automáticas puedan **reconocer** como segura.

## 6. Docker Scout fallaba solo en los Pull Requests

**Problema:** en develop, Docker Scout pasaba, pero en el PR #29 fallaba con el error `403 Resource not accessible by integration`. Scout no había encontrado vulnerabilidades críticas; intentaba **escribir un comentario** en el Pull Request con su informe y el workflow no tenía permiso para comentar.

**Solución (Jose, PR #35):** agregar `write-comment: false` a los dos pasos de Scout. Preferimos esto en vez de dar al workflow permiso de escritura en los Pull Requests, siguiendo el principio de menor privilegio.

## 7. Faltaba el escaneo de secretos

**Problema:** al revisar el pipeline contra la pauta, notamos que GHAS tenía análisis de código y de dependencias, pero nada que buscara secretos dentro del pipeline.

**Solución (Jose, PR #36):** se agregó el job de TruffleHog, explicado en la [página 6](EP3-‐-06-GitHub-Advanced-Security).

## 8. Ejecuciones canceladas

**Problema:** algunas ejecuciones aparecen como canceladas en el historial de Actions.

**Explicación:** no es un error. Por la regla de concurrencia, cuando dos cambios llegan seguidos a la misma rama, GitHub cancela la ejecución vieja y deja solo la más reciente. Pasó, por ejemplo, cuando el PR #33 se fusionó mientras todavía corría el pipeline del PR #32.

---
Anterior: [8 · Barrera y entrega final](EP3-‐-08-Barrera-y-entrega-final) · [Inicio](Home)
