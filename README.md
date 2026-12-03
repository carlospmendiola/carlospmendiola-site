# carlospmendiola-site

Rediseño de [carlospmendiola.com](https://carlospmendiola.com): HTML + CSS + JavaScript, sin frameworks ni base de datos.

**En desarrollo:** todas las páginas llevan `<meta name="robots" content="noindex, nofollow">`.
Quitar esa línea de cada `index.html` cuando el sitio se publique en el dominio definitivo
(y actualizar `og:url` / `og:image`, que ahora apuntan a GitHub Pages).

## Estructura

```
index.html                         Home
eu/                                Versión en euskera (misma estructura, rutas en euskera)
en/                                Versión en inglés (about, services, case-studies, more-projects, contact)
sobre-mi/                          Trayectoria e historia
servicios/                         Servicios, proceso y FAQ
casos-de-estudio/                  Listado + eugenio-ibarzabal/ + carlospmendiola-com/
mas-proyectos/                     Proyectos por etapas
contacto/                          Contacto (enlace mailto)
404.html
assets/css/style.css               Todo el CSS
assets/js/main.js                  Menú móvil, animaciones, copiar email
assets/fonts/fraunces-latin.woff2  Única fuente web (titulares)
assets/img/                        Imágenes WebP optimizadas
```

Las rutas son relativas, así que funciona igual en GitHub Pages (`/carlospmendiola-site/`) que en la raíz de un dominio.

## Idiomas

Castellano en la raíz, euskera en `eu/` e inglés en `en/`. Cada página enlaza a sus equivalentes con el
desplegable de idiomas de la cabecera y con `<link rel="alternate" hreflang>`. Si cambias un texto en
castellano, cambia también sus páginas en `eu/` y `en/`.

## Ver en local

```
python3 -m http.server 8000
```
y abrir http://localhost:8000
