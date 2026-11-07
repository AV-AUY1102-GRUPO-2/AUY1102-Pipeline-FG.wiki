# 8 · Conclusiones

> 👤 **Realizado por:** José y Felipe

## 🔍 Qué aporta cada herramienta

Ninguna herramienta lo encontró todo. Cada una revisó una parte distinta del proyecto, y juntas dieron una visión mucho más completa.

```mermaid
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

**José:** aprendí que una herramienta en verde no siempre significa que todo está bien. Las pruebas pasaban con menos de la mitad del código cubierto, y Secret scanning no detectó los tokens que sí encontró SonarCloud. Lo importante es combinar herramientas y leer sus resultados con criterio.

**Felipe:** 🔧 COMPLETAR [un párrafo con lo que aprendió Felipe].

---
⬅️ [7 · Remediaciones](07-Remediaciones) · 🏠 [Inicio](Home) · 📖 [Glosario](Glosario)
