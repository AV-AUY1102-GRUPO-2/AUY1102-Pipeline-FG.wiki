# 1 · Preparación del entorno

> 👤 **Realizado por:** Felipe (fork y organización) y José (entorno de trabajo)

Antes de revisar la calidad del código, necesitábamos **nuestra propia copia del proyecto** y un lugar donde ejecutarlo.

## 🍴 El fork (Felipe)

Felipe creó la organización **AV-AUY1102-GRUPO-2** en GitHub y, dentro de ella, un **fork** del repositorio indicado por la docente. Un fork es una copia completa de un repositorio ajeno guardada en nuestra cuenta: tiene el código, el historial y nos permite hacer cambios sin tocar el original.

> 💡 **Analogía:** es como fotocopiar el cuaderno de recetas de alguien. En la fotocopia podemos anotar y corregir lo que queramos, y el original queda intacto.

## 💻 El entorno de trabajo (José)

José clonó el repositorio en su computador e instaló las dependencias del proyecto:

```bash
git clone https://github.com/AV-AUY1102-GRUPO-2/AUY1102-Pipeline-FG.git
cd AUY1102-Pipeline-FG
npm i
```

`npm i` lee el archivo `package.json` (la lista de compras del proyecto) y descarga unas 1.600 librerías, entre ellas **Jest**, la herramienta de pruebas.

<details>
<summary>☁️ <b>Trabajar sin instalar nada: GitHub Codespaces</b> (clic para ver)</summary>

Los computadores de la universidad se reinician y no tienen Git ni Node instalados. Para trabajar ahí usamos **GitHub Codespaces**: es VS Code dentro del navegador, con todo ya instalado.

1. En el repositorio: botón verde **Code** → pestaña **Codespaces** → **Create codespace on master**.
2. Se abre VS Code en el navegador y el Codespace ejecuta `npm install` automáticamente.
3. Se trabaja con ramas, commits y push igual que en un computador propio.

La parte de **npm audit** (página 3) se hizo completa desde un Codespace.

</details>

> ⚠️ **Detalle encontrado:** el archivo `package-lock.json` del repositorio estaba desincronizado con el `package.json`, por lo que el comando `npm ci` fallaba. `npm i` sí funciona, porque actualiza el archivo al instalar.

---
⬅️ [Inicio](Home) · ➡️ [2 · Script de pruebas](02-Script-de-pruebas)
