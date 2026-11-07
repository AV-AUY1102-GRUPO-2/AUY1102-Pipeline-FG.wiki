# 2 · Script de pruebas unitarias y cobertura

> 👤 **Realizado por:** José · Pull Request [#12](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/pull/12), revisado y aprobado por Felipe

## 🎯 Qué pedía la pauta

Crear un script que ejecute las pruebas unitarias existentes y muestre por pantalla **tres cosas**: el porcentaje de cobertura, **qué pruebas fallan** y **qué parte del código no está cubierta** por pruebas.

## 🧩 Conceptos

Una **prueba unitaria** revisa una pieza pequeña del código por separado. La **cobertura** mide qué porcentaje del código se ejecuta durante esas pruebas.

> 💡 **Analogía:** si el código fuera un edificio, las pruebas unitarias revisan cada pieza antes de armarlo, y la cobertura responde *¿por cuántas salas pasó el inspector?* Un 40 % significa que más de la mitad del edificio nunca se revisó.

El proyecto ya usaba **Jest**, pero su salida mezcla los resultados con cientos de líneas. El script ejecuta Jest y luego **resume** solo lo importante.

## ⚙️ Cómo funciona el script

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A["npm run test:report"] --> B["Ejecuta Jest<br/>con cobertura"]
    B --> C["Lee los resultados<br/>(JSON)"]
    C --> D["❌ Pruebas que fallan"]
    C --> E["📊 % de cobertura"]
    C --> F["🔍 Líneas sin cubrir"]
    D --> G{"¿Falló alguna?"}
    G -- "sí" --> H["termina con código 1<br/>(sirve para un pipeline)"]
    G -- "no" --> I["termina con código 0"]
```

## 🛠️ Paso a paso

1. Se creó el archivo [`scripts/test-report.js`](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/scripts/test-report.js).
2. Se agregó el comando en `package.json`:

    ```json
    "test:report": "node scripts/test-report.js"
    ```

3. Se agregó `coverage` al `.gitignore` (el informe se genera en cada ejecución) y `scripts` al `.eslintignore`.
4. Se ejecuta con:

    ```bash
    npm run test:report
    ```

<details>
<summary>🔎 <b>¿Qué hace el script por dentro?</b> (clic para ver)</summary>

1. Ejecuta `jest --coverage --json`, que guarda los resultados de las pruebas y de la cobertura en archivos JSON dentro de `coverage/`.
2. Lee `test-results.json` y busca las pruebas con estado *failed*. Para cada una muestra el archivo, el nombre de la prueba y lo que se esperaba frente a lo que se recibió. También detecta los archivos de prueba que ni siquiera pudieron ejecutarse.
3. Lee `coverage-summary.json` y muestra el porcentaje total de líneas, instrucciones, funciones y ramas, con un color según el resultado: 🟢 80 % o más, 🟡 50 a 80 %, 🔴 menos de 50 %.
4. Lee `coverage-final.json` y agrupa las líneas que ninguna prueba ejecutó en rangos (por ejemplo, `3, 7-9, 13-15`).
5. Termina con código de salida **1** si alguna prueba falló, para que un pipeline de CI se detenga.

</details>

## ✅ Resultado

![Captura J1](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J01-script-test-report.png?raw=true)
*Captura J1 - Ejecución del script test:report*

- **Pruebas:** 10 archivos y 18 pruebas, todas en verde.
- **Cobertura total:** cerca del **42 %** de las líneas 🔴.
- **Lo más crítico:** `date-value-object.ts` tiene apenas **6,66 %** de cobertura: casi ninguna de sus funciones se prueba.
- La carpeta `src/quality` tiene 0 %: son los archivos de ejemplo inseguros del proyecto.

## 🧪 Prueba de que detecta fallas

Como todas las pruebas pasaban, para demostrar que el script **sí detecta fallas** se creó temporalmente una prueba rota a propósito (`expect(1 + 1).toBe(3)`), y luego se borró.

![Captura J2](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J02-script-detecta-falla.png?raw=true)
*Captura J2 - El script detecta una prueba que falla*

El script mostró la prueba fallida con **Expected: 3** y **Received: 2**.

## 🤝 Revisión del compañero

![Captura J3](https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG/blob/master/evidencias/captura-J03-pr12-aprobado-y-merge.png?raw=true)
*Captura J3 - Pull Request #12 aprobado por Felipe y unido a master*

> ✅ **Lo aprendido:** que todas las pruebas pasen **no significa** que el código esté bien probado. Aquí pasaban las 18, pero cubrían menos de la mitad del código. La cobertura muestra **dónde faltan pruebas**.

---
⬅️ [1 · Preparación](01-Preparacion) · 🏠 [Inicio](Home) · ➡️ [3 · npm audit](03-npm-audit)
