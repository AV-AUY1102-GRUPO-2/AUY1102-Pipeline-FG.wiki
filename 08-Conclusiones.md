# 8 · Conclusiones

> 👤 **Realizado por:** José y Felipe

## 🔍 Qué aporta cada herramienta

Ninguna herramienta lo encontró todo. Cada una revisó una parte distinta del proyecto, y juntas dieron una visión mucho más completa.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TB
    Q["Calidad del software"]
    Q --> P["🧪 Pruebas unitarias + cobertura<br/>¿funciona? ¿cuánto se probó?"]
    Q --> SEC["🛡️ Seguridad"]
    SEC --> A["npm audit / Dependabot<br/>librerías vulnerables"]
    SEC --> SN["Snyk<br/>librerías e imagen Docker"]
    SEC --> SC["SonarCloud<br/>código inseguro y secretos"]
    SEC --> CQ["CodeQL<br/>código inseguro"]
```

- **Pruebas y cobertura:** todas las pruebas pasaban, pero cubrían menos de la mitad del código. La cobertura mostró dónde faltan pruebas.
- **npm audit y Dependabot:** encontraron decenas de vulnerabilidades, pero la mayoría estaba en herramientas de desarrollo. Filtrar por producción las redujo a 8.
- **SonarCloud:** detectó los dos tokens de GitHub, que Secret scanning no marcó.
- **Snyk:** mostró que una sola línea, la imagen de Docker, concentraba la mayoría de las vulnerabilidades del contenedor.

## ⏱️ Detección temprana de errores

Todas estas herramientas quedaron conectadas al flujo de trabajo: **revisan cada Pull Request antes del merge**. Un problema se detecta cuando el cambio todavía es pequeño y fácil de corregir, y no cuando ya llegó a producción.

> 💡 **Analogía:** es más barato arreglar el freno de un auto en la fábrica que llamar a revisión a todos los clientes que ya lo compraron.

## 🔄 Mejora continua

Las vulnerabilidades aparecen aunque el código no cambie: en un solo día, GitHub pasó de 25 a 28 alertas. Por eso la revisión no puede hacerse una sola vez; tiene que ser **automática y continua**.

## 🚧 Mejoras pendientes

- Actualizar Node 14 en los workflows, para que lint y test vuelvan a funcionar y las actualizaciones de Dependabot se puedan comprobar automáticamente.
- Enviar a SonarCloud el informe de cobertura que genera el script `test:report`.
- Eliminar las dependencias sin uso (`chokidar` y `cosmiconfig`).
- Reemplazar `npm install` por `npm ci --ignore-scripts` en los workflows y agregar un `.dockerignore`.
- Escribir pruebas para `date-value-object.ts`, que tiene apenas 6,66 % de cobertura.

## 💬 Lo que aprendimos

**José:** Lo que más me costó es que GitHub en general es un poco enredoso: hay que estar constantemente buscando por todos lados del repo y de la organización, viendo detalle tras detalle. Sé que más adelante, cuando seamos profesionales, vamos a trabajar con esto y costará un poco, pero hay que practicar constantemente. No sabía que en GitHub el trabajo en equipo es en tiempo real. Para las personas que no venimos de un ambiente tecnológico, lidiar con estas herramientas es nuevo, y saber más de esto te nutre, a tal punto que ya te vas adaptando. Me gusta cómo se trabaja en GitHub: el entorno es enredoso, pero también entretenido. Hacer PR, revisar y aprobar es algo que se usa en los proyectos de trabajo en equipo, y me gusta trabajar en equipo.

**Felipe:** Lo que más me costó fue modificar los archivos que estaban mal compartidos. Lo que no sabía y ahora sí es hacer PR y el proceso del merge. Y lo que me sirvió fue repasar lo aprendido en clase.

---
⬅️ [7 · Remediaciones](07-Remediaciones) · 🏠 [Inicio](Home) · 📖 [Glosario](Glosario)
