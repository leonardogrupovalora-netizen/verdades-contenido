# Verdades de Yucatán — contenido

Fuente de datos que el sitio https://verdadesdeyucatan.com descarga solo, con el plugin
**Verdades Sync**, para publicar las notas nuevas sin que nadie entre a WordPress.

- `content.json` — todas las notas y las secciones. El campo `version` es lo que el
  plugin compara para saber si hay algo nuevo.
- `img/` — las fotos de las notas recientes, en JPG, con el nombre que trae cada nota
  en `photo.file`. Las fotos viejas no se guardan aquí porque ya están en el sitio.

Dirección que se configura en el plugin (Ajustes → Verdades Sync):

```
https://raw.githubusercontent.com/leonardogrupovalora-netizen/verdades-contenido/main/
```

Este repositorio lo actualiza una tarea programada cada 2 horas. No se edita a mano.
