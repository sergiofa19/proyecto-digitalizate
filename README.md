# NovaCut Studio · Web de peluquería y barbería

![Captura de la web de NovaCut Studio](captura.png)

Web de una peluquería ficticia, **NovaCut Studio** (Alcalá de Henares), creada como caso práctico de mi formación en publicación de páginas web e inteligencia artificial aplicada a la empresa. Los datos del negocio (dirección, teléfono, redes) son de ejemplo.

## Qué incluye

- Página de una sola pantalla con secciones: Nosotros, Servicios (catálogo con precios), Experiencia, Instalaciones y Contacto.
- Menú de navegación adaptado a móvil.
- **Chatbot de reservas** de [Landbot](https://landbot.io) incrustado: el botón «Reservar cita» lo abre.
- Botón de música de fondo (solo suena si la persona lo pulsa).
- Accesible: `lang="es"`, textos alternativos en todas las imágenes, atributos ARIA en el menú y el botón de música, y respeto de `prefers-reduced-motion`.

## Tecnologías

HTML, CSS y JavaScript sin frameworks. Tipografías Fraunces y Manrope (Google Fonts). Chatbot de Landbot.

## Estructura

```
index.html    página única
styles.css    estilos (variables CSS, diseño adaptable)
script.js     menú móvil y botón de música
music.mp3     música de fondo
novacut-icon* favicons
captura.png  captura para este README
```

## Cómo verlo

Demo: https://sergiofa19.github.io/proyecto-digitalizate/

Abre `index.html` en el navegador, o publícalo con GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

## Créditos

- Fotografías: [Unsplash](https://unsplash.com), enlazadas directamente.
- Fuentes: [Fraunces](https://fonts.google.com/specimen/Fraunces) y [Manrope](https://fonts.google.com/specimen/Manrope), con licencia SIL Open Font License.
