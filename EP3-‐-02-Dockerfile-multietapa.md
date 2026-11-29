# EP3 · 2 · Dockerfile multietapa

> **Realizado por:** Jose · Pull Requests [#25](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/25) (Dockerfile y pipeline base) y [#26](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/26) (imagen segura)

## Qué pedía la pauta

Crear un **Dockerfile** que empaquete la aplicación, para que el pipeline pueda construir la imagen, probarla y publicarla.

## Conceptos

Una **imagen de Docker** es como una caja sellada que trae el programa y todo lo que necesita para funcionar. Un Dockerfile **multietapa** usa varias "estaciones de trabajo" dentro del mismo archivo: en las primeras se instala, se prueba y se compila, y en la última solo se guarda lo necesario para ejecutar.

Es como una **cocina de restaurante**: en la cocina hay ollas, cuchillos y restos de verduras, pero al cliente solo le llega el plato servido. La imagen final no lleva las herramientas de desarrollo ni las pruebas.

## Las 4 etapas

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    B["base<br/>npm ci con el lockfile<br/>+ código fuente"] --> T["test<br/>ejecuta las pruebas<br/>con cobertura"]
    B --> C["compile<br/>tsc genera dist/<br/>sin src/quality"]
    C --> R["runtime<br/>node:24-alpine limpio<br/>solo dependencias de producción<br/>usuario sin privilegios"]
```

1. **base:** parte de `node:24-alpine`, copia `package.json` y `package-lock.json` y ejecuta `npm ci --ignore-scripts`. `npm ci` instala exactamente las versiones del lockfile, y `--ignore-scripts` evita que se ejecute el hook de husky dentro del contenedor.
2. **test:** hereda de base y su comando es `npm run test:coverage`. El pipeline usa esta etapa para **ejecutar las pruebas unitarias dentro del contenedor**.
3. **compile:** compila TypeScript a JavaScript con `tsconfig.build.json`, que deja fuera las pruebas y la carpeta `src/quality` (los ejemplos de código inseguro del curso).
4. **runtime:** es la imagen final. Parte de nuevo desde `node:24-alpine`, instala solo las dependencias de producción y copia la carpeta `dist/` desde la etapa compile.

## Medidas de seguridad de la imagen final

- **Usuario sin privilegios:** la imagen se ejecuta con `USER node` y no como root. Si alguien lograra entrar al contenedor, no tendría permisos de administrador.
- **Paquetes de Alpine actualizados:** `apk upgrade` actualiza las librerías del sistema, como zlib, openssl y musl.
- **Sin npm, corepack ni yarn:** después de instalar las dependencias, se borran estas herramientas, porque para ejecutar el programa basta con `node`. Menos programas significa menos vulnerabilidades posibles. Este cambio (PR #26) se hizo porque Docker Scout encontró 12 vulnerabilidades en la imagen, parte de ellas dentro de esas herramientas (ver [página 7](EP3-‐-07-Docker-Scout)).
- **`.dockerignore`:** evita copiar a la imagen carpetas que no corresponden, como `node_modules`, `.git`, `.github`, `evidencias`, los documentos `.md` y archivos con credenciales como `.npmrc` y `.env`.

El resultado es una imagen de **alrededor de 63 MB**, frente a unos 281 MB de la imagen de pruebas.

<details>
<summary><b>Ver la etapa runtime completa</b> (clic para abrir)</summary>

```dockerfile
FROM node:24-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./

RUN apk upgrade --no-cache \
    && npm ci --omit=dev --ignore-scripts \
    && npm cache clean --force \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
    /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
    /opt/yarn-* /usr/local/bin/yarn /usr/local/bin/yarnpkg
COPY --from=compile /app/dist ./dist
USER node
CMD ["node", "-e", "console.log('exports:', Object.keys(require('./dist')))"]
```

El proyecto es una librería y no un servidor, por eso el comando final solo comprueba que el paquete compilado cargue correctamente.

</details>

## Evidencia

<p align="center">
  <img src="https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/main/evidencias/ep3/Evidencia%2001%20Dockerfile%20multietapa.png?raw=true" alt="Evidencia 01">
  <br>
  <em>Evidencia 01 · Dockerfile multietapa</em>
</p>

<br>

---
Anterior: [1 · Resumen del pipeline](EP3-‐-01-Resumen-del-pipeline) · [Inicio](Home) · Siguiente: [3 · Workflow y disparadores](EP3-‐-03-Workflow-y-disparadores)
