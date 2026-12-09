# Conquer Academy · Proyecto final de HTML

Web de una academia ficticia de desarrollo web, creada como **proyecto final del módulo de HTML** del Máster Full Stack de **Conquer Blocks**.

Está hecha **solo con HTML**, sin CSS ni JavaScript. El objetivo es practicar la estructura, la semántica y la accesibilidad.

🔗 **Ver la web:** https://carmendelgadomerlo.github.io/conquer-academy/

---

## 📄 Páginas

| Página        | Archivo              | Contenido                                       |
| ------------- | -------------------- | ----------------------------------------------- |
| Inicio        | `index.html`         | Presentación, últimos cursos y últimas noticias |
| Quiénes somos | `quienes-somos.html` | Misión, metodología y equipo                    |
| Cursos        | `cursos.html`        | Listado de cursos disponibles                   |
| Curso de HTML | `cursos-1.html`      | Temario, datos del curso y preguntas frecuentes |
| Curso de CSS  | `cursos-2.html`      | Temario, datos del curso y preguntas frecuentes |
| Blog          | `blog.html`          | Listado de noticias                             |
| Noticia 1     | `noticia-1.html`     | Noticia completa                                |
| Noticia 2     | `noticia-2.html`     | Noticia completa                                |
| Registro      | `registro.html`      | Formulario de alta con subida de foto           |
| Login         | `login.html`         | Formulario de acceso                            |
| Contacto      | `contacto.html`      | Datos de contacto, mapa y formulario            |
| Aviso legal   | `aviso-legal.html`   | Información legal del sitio                     |

---

## 🧱 Qué se ha trabajado

- **HTML semántico:** `header`, `nav`, `main`, `section`, `article`, `footer`, `figure`, `address` y `time`.
- **Navegación:** un menú común en todas las páginas y el logo enlazado a Inicio.
- **Imágenes responsive:** `picture`, `srcset` y `sizes`, con formato WebP y una JPG de reserva.
- **Tablas accesibles:** `caption`, `thead`, `tbody` y `th` con `scope`.
- **Listas** ordenadas y desordenadas, con sublistas.
- **Formularios:**
  - `label` asociados a cada campo.
  - Tipos `email`, `date`, `url`, `file` y `password`.
  - Validación nativa con `required`, `pattern` y `maxlength`.
  - `autocomplete`.
  - `method="post"` y `enctype` para subir archivos.
- **Elementos interactivos:** `details` y `summary` en las preguntas frecuentes.
- **Contenido incrustado:** mapa de Google Maps con `iframe`.
- **SEO básico:** `title` y `meta description` distintos en cada página.
- **Favicon** para navegador y dispositivos móviles.

---

## 📁 Estructura

```
conquer-academy/
├── index.html
├── quienes-somos.html
├── cursos.html · cursos-1.html · cursos-2.html
├── blog.html · noticia-1.html · noticia-2.html
├── registro.html · login.html · contacto.html
├── aviso-legal.html
├── favicon.ico · favicon.svg · favicon-96x96.png
├── apple-touch-icon.png · site.webmanifest
└── img/
```

---

## ▶️ Cómo verla en local

1. Descarga o clona el repositorio.
2. Abre `index.html` en el navegador, o usa la extensión **Live Server** de VS Code.

> Los formularios no envían datos a ningún servidor (`action="#"`), porque el proyecto no tiene backend.

---

## 👩‍💻 Autora

**Carmen Delgado Merlo** · Máster Full Stack · Conquer Blocks · 2026
