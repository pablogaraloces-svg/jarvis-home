# Cómo publicar un cambio

1. Cambia `index.html`.
2. Sube el número en **dos sitios a la vez**: `const VERSION = "..."` dentro de `index.html` y `version.json`.
3. Sube los cambios a `main`. La app de la tablet lo detecta sola (cada 2 minutos o al abrirla) y se recarga.
