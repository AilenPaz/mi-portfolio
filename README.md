# Portfolio · Ailen Jazmin Paz

Sitio personal hecho con **HTML5** y **CSS3** puro, sin frameworks.
Aplica los conceptos de la materia *Diseño y Desarrollo Web* (UADE):
HTML semántico, CSS en cascada (hoja externa), arquitectura de sitio
estático y diseño responsive.

---

## 📂 Estructura de archivos

```
mi-portfolio/
├── index.html          ← estructura semántica (HTML)
├── css/
│   └── styles.css      ← presentación (CSS, hoja externa)
├── js/                 ← reservada para futuras interacciones
├── assets/             ← imágenes, íconos, etc.
└── README.md           ← este archivo
```

---

## 🚀 Subir el proyecto a GitHub — paso a paso

### 1. Crear el repositorio en GitHub

1. Entrá a [github.com](https://github.com) e iniciá sesión.
2. Click en **+ → New repository** (arriba a la derecha).
3. Configuración:
   - **Repository name**: `mi-portfolio` *(o el nombre que prefieras)*
   - **Description**: `Portfolio personal — Ailen Jazmin Paz`
   - **Public** ✅ *(obligatorio para GitHub Pages gratuito)*
   - **NO** marques "Add a README", "Add .gitignore" ni licencia
     (porque ya tenés tu README).
4. Click en **Create repository**.

### 2. Subir los archivos (opción fácil — desde la web)

1. En la página del repo recién creado, click en **uploading an existing file**.
2. Arrastrá toda la carpeta del portfolio (`index.html`, la carpeta `css/`, etc.).
3. En "Commit changes", escribí algo como `Primera versión del portfolio`.
4. Click en **Commit changes**.

### 2 (alternativa). Subir los archivos desde la terminal

Si preferís usar Git desde la consola:

```bash
# 1. Posicionate en la carpeta del proyecto
cd ruta/a/mi-portfolio

# 2. Inicializá un repositorio Git
git init
git branch -M main

# 3. Agregá todos los archivos al "stage"
git add .

# 4. Hacé el primer commit
git commit -m "Primera versión del portfolio"

# 5. Conectá con tu repo remoto (reemplazá TU-USUARIO)
git remote add origin https://github.com/TU-USUARIO/mi-portfolio.git

# 6. Subí los cambios
git push -u origin main
```

---

## 🌐 Activar GitHub Pages

1. En tu repositorio en GitHub, andá a la pestaña **Settings**.
2. En el menú izquierdo, click en **Pages**.
3. En **Source**, seleccioná:
   - Branch: **`main`**
   - Folder: **`/ (root)`**
4. Click en **Save**.
5. Esperá 1–2 minutos. GitHub te mostrará un mensaje verde:
   > Your site is live at `https://TU-USUARIO.github.io/mi-portfolio/`

---

## 🔗 Tu enlace final

Una vez activo, vas a poder compartir el sitio así:

| Sección       | URL                                                            |
|---------------|----------------------------------------------------------------|
| Inicio        | `https://TU-USUARIO.github.io/mi-portfolio/`                  |
| Sobre mí      | `https://TU-USUARIO.github.io/mi-portfolio/#sobre-mi`         |
| Habilidades   | `https://TU-USUARIO.github.io/mi-portfolio/#habilidades`      |
| Proyectos     | `https://TU-USUARIO.github.io/mi-portfolio/#proyectos`        |
| Contacto      | `https://TU-USUARIO.github.io/mi-portfolio/#contacto`         |

> **Ejemplo real**: si tu usuario de GitHub fuera `ailenpaz`, tu portfolio
> viviría en `https://ailenpaz.github.io/mi-portfolio/`

---

## ✏️ Personalización rápida

| Querés cambiar...        | Editá...                                          |
|--------------------------|---------------------------------------------------|
| Tu email                 | `index.html` — buscá `mailto:ailpaz@uade.edu.ar`  |
| Tu GitHub                | `index.html` — buscá `https://github.com/`        |
| Los colores              | `css/styles.css` — bloque `:root` (variables)     |
| Las tipografías          | `css/styles.css` — variables `--font-display` y `--font-body` |
| El texto de "Sobre mí"   | `index.html` — sección `<section id="sobre-mi">`  |

---

## 🛠️ Actualizar el sitio después de la primera publicación

**Desde la web de GitHub**: entrá al archivo, click en el lápiz ✏️,
editá, guardá. El sitio se actualiza solo en 1–2 minutos.

**Desde terminal**:
```bash
git add .
git commit -m "Actualizo sección de proyectos"
git push
```

---

© 2026 Ailen Jazmin Paz · UADE · Diseño y Desarrollo Web
