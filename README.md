# SAMAC construcciones — sitio web

Sitio estático (Netlify). `index.html` = landing, `blog.html` = blog.

- Los artículos del blog viven en `posts.js` (el más reciente primero, debajo de `// POSTS_START`).
- Una tarea programada de Claude agrega un artículo nuevo cada semana (jueves) y hace commit a `main`; Netlify vuelve a publicar solo.
